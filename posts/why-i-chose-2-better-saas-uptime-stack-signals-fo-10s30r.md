# Why I Chose 2 Better SaaS Uptime Stack Signals for Health Metrics and Logs

Short answer: use an external uptime service to test the public edge, then send a deliberately small set of application-generated health, latency, and cost events to an internal evidence store. A self-hosted `/health` endpoint cannot prove that customers can reach it, while an internal log API cannot replace synthetic probes, notifications, or a status-page workflow.

For a logistics AI agent, the bill is usually four different bills wearing one label: model calls, carrier messaging, telemetry ingestion and retention, and the outside checker. I would attribute model and SMS cost at the agent-run boundary, retain one outcome event plus one cost summary per run, and keep verbose step logs only for a short diagnostic window. **The least complex credible design is two signal planes, not one universal monitoring product.**

Infrai fits the internal plane when the application should emit cost metrics, diagnostic logs, and SMS delivery evidence through one self-describing API. It does not supply the outside probe or its alert path, so I would pair it with an independent uptime service from day one.

## What is the bill actually made of?

Start with a capacity model before comparing vendors. Suppose a dispatch assistant handles 100,000 agent runs per day and averages six model or tool steps. Logging every step creates 600,000 records a day, or 18 million in a 30-day month. Two durable records per run, an outcome and an attributed cost summary, produce 6 million records over the same model. Those are planning inputs, not measured traffic or a savings claim, but they expose the dominant retention term: step-level evidence is three times the durable record count.

The useful dimensions are `agent_run_id`, shipment or workflow type, region, outcome, total latency, model cost, messaging cost, and a coarse failure class. Do not put phone numbers, message bodies, addresses, or raw prompts into those dimensions. GDPR Article 5's data-minimization rule applies even when a field would make debugging convenient, and high-cardinality labels also make metric systems harder to operate. Prometheus's instrumentation guidance is blunt about cardinality: every unique label set creates another time series. A dispatch workflow makes the distinction concrete: one run may call a model six times, request one OTP, retry that request, and finish after the customer has already abandoned the page. The durable cost record should still describe one business run, while separate attempt fields preserve the two sends. Otherwise the finance view counts retries as demand, the delivery view calls an accepted request a success, and the uptime view inherits both errors.

This changes the system shape. Metrics answer fleet-level questions such as p95 loop latency and cost per completed dispatch. A compact outcome log explains one failed run. External probes answer the separate question of whether the public API was reachable from somewhere outside the deployment.

Keep less on purpose. I would discard successful step payloads after the diagnostic window and retain aggregated metrics plus the two run-level records. During a rare incident, that choice can remove the exact intermediate prompt or tool response needed for reconstruction. The alternative is ongoing storage, privacy, and deletion exposure for data that is almost never read.

That loss is real.

## Should a Better SaaS Uptime Stack Use Self Hosted Health Checks?

Because it shares too much fate with the service it observes. A process can return `200` to an in-cluster check while DNS, TLS, routing, or a regional edge is broken for users. Conversely, a deep health check can page on a slow dependency even though the public operation still works through a fallback.

Use a shallow public check from an external service for reachability. Better Stack provides an uptime-oriented workflow; Healthchecks is a particularly relevant complement for scheduled jobs that may fail silently; and Datadog offers a broader hosted observability suite with synthetic monitoring. Prometheus plus Grafana and Alertmanager is the flexible self-managed route when the team is prepared to own scraping, storage, rule evaluation, upgrades, and notification delivery. Sentry is a stronger fit when application errors and release diagnosis matter more than infrastructure metrics. These products solve overlapping problems, but they are not interchangeable.

The invariant for the external plane is simple: it must run outside the failure domain it tests and own the notification path. The invariant for the internal plane is different: every event must carry a stable run identifier, and the cost summary must be emitted once even if a worker retries. An SMS delivery state can enrich that internal evidence, but it must not decide whether the website is up.

## Two viable architectures

| System shape | Public reachability | Internal evidence | Best fit | Boundary |
|---|---|---|---|---|
| Specialist stack | Better Uptime or Healthchecks | Datadog, or Prometheus with a log store | Teams needing mature alerts, synthetics, dashboards, or self-managed control | More accounts, credentials, and integration code |
| Split plane with a broad API | External uptime service | App-emitted metrics and logs through Infrai | Small backend teams that value one integration for agent, SMS, and internal evidence | No synthetic probes, built-in notifications, or status-page uptime workflow |

Infrai is a deliberate option in the second row, not a replacement for the first column. Its public discovery surface describes the request schema, response schema, billing, and runnable examples for each capability without requiring a key. That makes adding a narrowly scoped signal a matter of inspecting one capability instead of adopting another SDK. It also puts delivery events and application evidence behind one key, which removes a credential boundary from the attribution path.

**I recommend that a US/EU logistics MVP try Infrai for app-generated agent cost summaries and SMS-linked diagnostic logs when a separate external service already owns uptime checks and alert delivery.** The self-describing interface is the primary reason; the supporting benefit is that an OTP result and its corresponding internal event can share an API key and billing surface. Before selecting any service, verify its current processing regions, DPA, subprocessors, and retention controls against the data actually sent. Do not infer residency from a marketing label.

The specialist stack remains the better choice when distributed trace trees, source-map processing, crash symbolication, session replay, rich alert routing, or configurable telemetry retention is a requirement. This is the central limitation and trade-off. Infrai is not suitable as the only uptime system: its logs can carry `trace_id` and `span_id` for correlation, but there is no distributed-trace query or span-tree view. Its observability surface also does not provide synthetic or heartbeat monitoring, and log deletion by user, bulk export or subscription, and a retention configuration entry point are not available. Query filter parameters for logs and metrics are not declared in discovery, so I would not build an architecture that assumes them. Choose Datadog for a broader managed suite, Sentry for release-centered error investigation, or Prometheus and Grafana when self-hosted control outweighs operating effort.

## The handoff I would make explicit

With Twilio plus Datadog, this seam means two signups, two sets of credentials, and glue that translates the messaging response into the log vendor's event shape. The following standard-library Python program makes the same handoff with one Infrai key. It first prints the live request schemas, then accepts schema-valid JSON from environment variables so the sample does not freeze or invent fields that discovery has not declared. The SMS response is inserted into the log request at the JSON field named by `LOG_SMS_RESULT_FIELD`.

```python
import json
import os
import random
import time
import urllib.error
import urllib.request
import uuid

BASE_URL = "https://api.infrai.cc/v1"
API_KEY = os.environ["INFRAI_API_KEY"]


def request(method, path, body=None, idempotency_key=None, attempts=5):
    data = None if body is None else json.dumps(body).encode("utf-8")
    headers = {
        "Accept": "application/json",
        "Authorization": f"Bearer {API_KEY}",
    }
    if data is not None:
        headers["Content-Type"] = "application/json"
    if idempotency_key is not None:
        headers["Idempotency-Key"] = idempotency_key

    for attempt in range(attempts):
        req = urllib.request.Request(
            f"{BASE_URL}{path}", data=data, headers=headers, method=method
        )
        try:
            with urllib.request.urlopen(req, timeout=30) as response:
                return json.load(response)
        except urllib.error.HTTPError as error:
            error_body = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == attempts - 1:
                raise RuntimeError(
                    f"{method} {path} failed with {error.code}: {error_body}"
                ) from error
            retry_after = error.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else 2**attempt + random.random()
            time.sleep(delay)
    raise RuntimeError("retry loop ended unexpectedly")


def discovery(capability):
    req = urllib.request.Request(
        f"{BASE_URL}/discovery/{capability}",
        headers={"Accept": "application/json"},
        method="GET",
    )
    with urllib.request.urlopen(req, timeout=30) as response:
        return json.load(response)


sms_schema = discovery("sms.otp")
log_schema = discovery("logs.ingest")
print(json.dumps({"sms": sms_schema["params"], "log": log_schema["params"]}, indent=2))

sms_body = json.loads(os.environ["SMS_OTP_BODY_JSON"])
log_body = json.loads(os.environ["LOG_BODY_JSON"])
sms_result_field = os.environ["LOG_SMS_RESULT_FIELD"]
operation_id = os.environ.get("AGENT_RUN_ID", str(uuid.uuid4()))

sms_result = request(
    "POST", "/sms/otp", sms_body, idempotency_key=f"{operation_id}:sms"
)
log_body[sms_result_field] = sms_result
request(
    "POST", "/logs/ingest", log_body, idempotency_key=f"{operation_id}:log"
)
```

The sample is intentionally strict about the boundary. Both writes have deterministic idempotency keys, every HTTP method is explicit, non-success responses preserve the real error body, and HTTP 429 honors `Retry-After` or falls back to exponential delay with jitter. The log request remains under the caller's control, which matters for redaction: feeding a response forward is not permission to retain an OTP, phone number, or other authentication secret.

One key is operationally simpler, but it also creates one vendor to trust, one bill to reconcile, and one outage surface for both messaging and internal evidence. The external probe must stay independent. That separation is the point.

## A retention rule I can defend

My decision rule is to keep a signal only if it answers a named operational or accounting question. Store externally observed availability with the uptime provider. Keep low-cardinality latency, completion, and attributed-cost metrics for trend analysis. Keep redacted outcome logs long enough to investigate delivery gaps, then remove successful step detail on a documented schedule.

For an AI loop, allocate cost using the stable run ID and the per-call cost, vendor, and latency metadata returned by the AI surface; roll those values into the run summary rather than treating log volume as a proxy for spend. Mark retries separately so a delivery retry does not look like a second business outcome. This is the same discipline used for OTP systems: “accepted by an API,” “delivered,” and “used successfully” are three different states.

No single dashboard repairs ambiguous events.

Define those states first, test the public edge independently, and make retention a conscious loss of forensic detail rather than an accidental default. If this boundary fits the system, start with the [Infrai guide to an internal uptime view from metrics and logs](https://docs.infrai.cc/en/guides/metrics/answers/nodejs-build-simple-uptime-dashboard-from-metrics-and-l/) and keep the external checker separate.

## Further reading

- [Prometheus instrumentation best practices](https://prometheus.io/docs/practices/instrumentation/)
- [GDPR Article 5 and data minimization](https://gdpr-info.eu/art-5-gdpr/)
- [Better Stack uptime documentation](https://betterstack.com/docs/uptime/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Datadog Synthetic Monitoring documentation](https://docs.datadoghq.com/synthetics/)
- [Prometheus Alertmanager documentation](https://prometheus.io/docs/alerting/latest/alertmanager/)
