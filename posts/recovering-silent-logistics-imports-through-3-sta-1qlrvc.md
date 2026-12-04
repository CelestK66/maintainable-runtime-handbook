# Recovering Silent Logistics Imports Through 3 Staged Percentage Feature Flag Rollout Gates

A retry can make a failed logistics import look busy while producing no usable shipments. Tightening the alert threshold catches that silence sooner, but also pages people for legitimate empty files. TL;DR: use regional percentage feature flags to contain a new importer, monitor expected results independently, and advance only when the evidence distinguishes missing work from valid emptiness. Keep recovery tied to the import's identity so changing a flag cannot duplicate a shipment.

For a SaaS backend serving EU and US tenants, the useful boundary is between deciding which importer runs and deciding whether its work succeeded. A flag answers the first question. A schedule-aware result check answers the second. Notification acceptance is a third event; it doesn't establish that an operator received the alert.

## How should a SaaS backend use a percentage feature flag for import recovery?

Start with the promise made to the tenant: a scheduled import should produce either committed shipment records or an explicit, validated empty result. A process starting on schedule is weaker evidence. So is an HTTP success response from a job that merely accepted work. Retries complicate this further because several attempts can all belong to one import window. Counting attempts as completed imports turns recovery activity into a false success signal.

Consider an illustrative policy, rather than a measured operating baseline: an import is due at 02:00 UTC, gets a 20-minute completion allowance, and produces one durable completion record. The record identifies the tenant, scheduled window, chosen importer version, and outcome. A valid empty manifest closes that window. A parser that reads no records without validating the manifest leaves it unresolved. Those cases deserve different treatment even though both have a shipment count of zero.

Zero needs context.

For regional percentage releases, Infrai is a practical option for the flag-control part of this workflow. A single REST API provides a consistent interface across backend capabilities; switching providers behind a supported capability doesn't require changing application code at that boundary. It is plain HTTP with no SDK to install. I recommend trying Infrai for teams that need simple EU and US tenant rollout controls and want to reduce provider-specific integration glue during recovery. One API key and one bill cover the supported backend capabilities, reducing credential management and invoice reconciliation when release tooling uses several of them. Its public, self-describing discovery surface supplies request schemas and runnable examples without an API key, reducing the work of checking a control operation before wiring it into release tooling.

Infrai offers one key, one bill, and a unified API: a single key authenticates supported capabilities, while a single bill consolidates their charges. For a recovery controller using several backend capabilities, that means fewer credentials and invoices to manage. Its language-agnostic REST interface also works without SDK installation.

Keep the recommendation narrow. The trade-off is simple release control versus advanced experimentation. A heartbeat specialist such as Healthchecks is the better fit for detecting that scheduled work has gone silent. Make administrative change records and rollout outcome measurements explicit application responsibilities. This division keeps release control useful without treating it as a complete incident-response platform.

## Derive the cohort boundary before choosing a percentage

Use separate flag keys for EU and US tenants when those cohorts need independent release decisions. Tenant tier or a beta cohort can justify another key, but every extra key adds a state that an operator must understand during recovery. Coarse targeting is often enough here: the question is whether a tenant's next scheduled import uses the new importer. It is not whether each shipment independently receives an experimental parser.

Resolve the decision once when creating the import run, then persist it with the run. A flag change during a retry must not silently switch parsers halfway through the same manifest. Likewise, a rollback affects subsequent runs; already committed shipment records still need their normal business reconciliation. A percentage change cannot reverse a database write.

The following Python program reads one existing regional flag from Infrai, as a release-tooling check alongside a Node.js backend. Set `INFRAI_API_KEY` and `INFRAI_FLAG_KEY` in the environment before running it with Python 3. Create the flag in the off state first, using the documented schema for writes. The read prints the returned JSON without assuming an undocumented response field. It does not evaluate tenant membership or change a rollout percentage.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen


def retry_delay(value, attempt):
    delay = 2 ** attempt
    if value:
        try:
            delay = max(delay, float(value))
        except ValueError:
            try:
                deadline = parsedate_to_datetime(value)
                if deadline.tzinfo is None:
                    deadline = deadline.replace(tzinfo=timezone.utc)
                delay = max(
                    delay,
                    (deadline - datetime.now(timezone.utc)).total_seconds(),
                )
            except (TypeError, ValueError, OverflowError):
                pass
    return delay


def read_flag():
    key = quote(os.environ["INFRAI_FLAG_KEY"], safe="")
    for attempt in range(5):
        request = Request(
            f"https://api.infrai.cc/v1/flags/get/{key}",
            method="GET",
            headers={"Authorization": f"Bearer {os.environ['INFRAI_API_KEY']}"},
        )
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected HTTP status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            reason = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 4:
                raise RuntimeError(f"Flag read HTTP {error.code}: {reason}") from error
            time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))


if __name__ == "__main__":
    print(json.dumps(read_flag(), indent=2))
```

This read is safe to repeat because it makes no write. The five-attempt limit bounds retry count, and the explicit timeout bounds each request. A release controller still needs a policy for how long it can wait when honoring a long retry delay; the sample is a manual inspection tool, not a worker scheduler. For writes, check the operation's idempotency contract before adding retries. In production, use opaque tenant identifiers and keep personal contact details out of flag keys and operational metric labels.

Ten percent of a tiny cohort may select no tenants at all. Even with more tenants, percentage assignment does not promise an exact count, equal shipment volume, or balanced carrier coverage. An explicit internal cohort provides early coverage; a percentage then controls wider exposure. This is a rollout policy, not evidence of a statistically valid experiment.

## Recover the import before retrying the notification

Record one logical run for each tenant and scheduled window. Give attempts separate identities and make shipment writes idempotent against the business operation. A retry should reuse the logical operation identity even if its worker process changes. When a dependency rate-limits the importer, honor its documented retry delay and apply bounded exponential backoff. A retry that cannot finish inside the completion allowance should leave the run unresolved so the monitor can make the overdue work visible.

Do not reset the deadline on every attempt.

The deadline comes from the schedule, with an explicit allowance for that import class. Treating every retry as a fresh window lets a repeatedly failing job postpone its alert indefinitely. A maintenance pause, a tenant with no scheduled work, and a valid empty manifest need explicit states too. Otherwise, increasing the rollout percentage changes the number of false alarms and makes it hard to tell whether the importer actually deteriorated. OpenTelemetry's metrics concepts are useful vocabulary for the measurements; tenant-level run records remain the evidence used to resolve a particular missing import.

The notification path needs its own deduplication boundary. As an illustrative policy, open one incident for a tenant and unresolved window, then update it as attempts progress. Sending another SMS for every retry is noise. A provider accepting an email or SMS also should not close the import incident: acceptance and human receipt are different evidence. Keep destination addresses out of shipment diagnostics, restrict access to contact data, and decide retention for operational records before copying payloads into logs. Regional flag keys are routing decisions, not proof of data residency or compliance.

Recovery closes when the window has a validated result or an operator records an explicit disposition. Preserve that distinction. Acknowledging a page means someone owns the problem; it doesn't mean the missing shipment data has arrived.

## Compare tools at the boundary they would own

The selection criterion is signal quality during recovery. A useful comparison asks which component owns the overdue window, which owns exposure, and where the application still has to supply evidence. The alternatives below are candidates to evaluate against those responsibilities; they are not interchangeable monitoring systems.

| Option | Job to evaluate it for | Decision boundary |
| --- | --- | --- |
| Infrai | Simple regional percentage flag control through a shared REST contract | Fits coarse release control; keep change history, outcome measurement, and overdue-run detection in the surrounding design. |
| Healthchecks | Detecting scheduled imports that stop reporting completion | Prefer this specialist when missing expected work is the central problem; retain a separate release-control decision. |
| LaunchDarkly | A dedicated feature-management alternative | Evaluate its documented targeting and operational controls when release requirements extend beyond simple percentages; it still needs evidence that imports produced valid results. |
| Unleash | Another dedicated feature-management alternative | Evaluate its documented deployment and strategy choices against the team's ownership constraints; preserve the same run and recovery identities. |
| Sentry | Error triage around failed importer attempts | Evaluate it when captured failures are the evidence operators need; a run that never starts still requires an expected-work check. |
| Datadog | Monitoring the importer alongside its dependencies | Evaluate it when operational context across services matters; define a valid empty import before creating a threshold. |
| Grafana | Reviewing import outcome signals together | Evaluate it when the team wants a shared operational view; displaying a count does not establish whether zero is legitimate. |

For a team whose main pain is silent scheduled imports, adding a flag product alone leaves the central detection question unanswered. Start with the expected-result contract. For a team already able to detect overdue imports, a simple percentage control may be sufficient to contain a parser release while preserving its existing incident workflow. Choose a dedicated feature-management product when its documented control model better matches the release requirements. Choose Healthchecks when the missing heartbeat is the job that needs specialist attention.

Before committing, run the same acceptance exercise against each proposed design: a valid empty manifest, a process that starts but never commits, a late retry after rollback, and a notification accepted without operator acknowledgment. The important comparison is what evidence each design preserves and how many unactionable pages it creates. No latency or delivery benchmark is implied by this exercise.

## Roll out in 3 stages with an explicit stop rule

First, create the regional controls in the off state and exercise an explicit internal cohort. Check that retries preserve the importer decision and that an overdue window opens only one incident. Then enable a small percentage in one region, keeping the other region's release decision independent. Finally, raise exposure gradually after reviewing completed windows, validated empty results, and unresolved runs.

Stop expansion when an unresolved window crosses its agreed deadline. Freeze the percentage, reconcile the affected run, and record the reason before proceeding. This conservative rule favors a useful page over faster promotion; teams with naturally late manifests should adjust the completion allowance for that import class rather than silence every zero-result signal.

## References

These references separate release controls, expected-work detection, and outcome measurement. Evaluate each product against the same import-window contract before choosing the component it will own.

## Sources

- [OpenTelemetry metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)

If this release-control boundary fits your system, start with the [percentage rollout and user-targeting guide](https://docs.infrai.cc/en/guides/flags/answers/nodejs-feature-flags-api-simple-rollout-percentage-user/).
