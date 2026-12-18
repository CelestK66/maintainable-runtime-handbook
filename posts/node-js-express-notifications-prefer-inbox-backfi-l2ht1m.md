# Node.js Express Notifications: Prefer Inbox Backfill over Transport Replay for Cursors

A clinician reconnecting to a collaborative editor needs current cursor positions and any missed app notification. Before an Express handler can publish to a user channel, its Node.js backend needs to decide which events deserve durable recovery. Replaying yesterday's cursor movements won't answer that question.

**TL;DR:** For a Node.js Express backend, choose inbox backfill over transport replay as the recovery authority for user notifications. Create a channel per user on first use, treat an existing channel as success, publish server-side, and give the client a scoped subscription token. Write each notification to your inbox table in the same handler. For collaborative cursors, recover current editor state separately; historical cursor events should not become unread notifications.

That choice fits a healthtech editor where durable review requests must survive a disconnect while cursor positions can be replaced. It adds database work and a recovery contract. If the application only needs temporary cursor presence, an inbox for those movements would add persistence without a useful recovery benefit.

## What should a reconnect actually recover?

Start with the clinician's next action. A cursor says where a collaborator is working now. A notification says that something still needs attention. Both may arrive over a live connection, but their retention and acknowledgement rules should differ. A delivery receipt is not a read receipt. The same distinction matters in email, SMS, and OTP flows: reaching a delivery channel does not establish that the recipient completed the intended action.

Keep those meanings separate.

For this editor, define two application contracts. Cursor recovery fetches a fresh authorized snapshot and then accepts newer movement updates. Notification recovery reads persistent inbox records after an acknowledged position. These are proposed application behaviors, not promises that any particular realtime service stores history or reconstructs editor state. An editor snapshot must come from the component that owns the editor state.

Use synthetic identifiers such as `clinician-demo-7` and `editor-demo-2` in development. A channel name should not contain a patient name, diagnosis, or note text. That naming rule alone doesn't establish healthcare compliance: access control, retention, audit requirements, and contractual review still need explicit decisions. Limit what crosses the transport boundary to what the receiving view needs.

## How should Express publish an app notification to a user channel?

In the Express handler, derive the user channel from the authenticated recipient rather than accepting an arbitrary client-supplied channel. Lazily create it, interpreting an already existing channel as success. Persist the notification in the inbox table in that same handler and publish its event server-side. The browser subscribes using a token scoped to the authorized channel; it should not receive the backend credential.

Ordering these operations deserves more attention than choosing a client package. A database insert and an external publish do not automatically form one transaction. Design the inbox write to be idempotent using a stable application notification identifier. Then make publish retryable without duplicating the logical notification in the UI. An outbox is an application design option when publishing needs to continue independently of the request handler; it requires a worker and its own retry policy. Consider a review request committed immediately before the handler loses its connection: the inbox must still expose that request on reconnect, even if no live nudge reached the recipient. Conversely, a duplicate nudge must resolve to the same inbox item, not a second task. That's the trade-off: more persistence and reconciliation code in exchange for a recovery authority independent of connection continuity.

Persist first.

For transport failures or HTTP 429 responses, retry with bounded exponential backoff and honor Retry-After when supplied. Keep the notification identifier stable. An OTP analogy is useful here: retrying delivery should not mint a different logical challenge each time. The equivalent mistake in an inbox is turning one review request into several unread items.

A second edge case is quieter. If live event 42 arrives while the client is still backfilling record 41, advancing a recovery position to 42 too early can skip unread work. Treat a live message as a prompt to reconcile the inbox, and advance the recovery position only after processing the corresponding ordered database page. Don't use a device wall clock as that position.

The numbers 41 and 42 illustrate an application sequence; they are not provider event identifiers or measured behavior.

## Keep the publishing boundary narrow

The production entry point can remain Node.js Express. This Python standard-library example isolates its HTTP publishing boundary. Set `REALTIME_API_ORIGIN` to the HTTPS service origin, supply the backend credential through `INFRAI_API_KEY`, and set `PUBLISH_BODY_FILE` to a JSON file containing the channel and event payload in the service's published request schema. `NOTIFICATION_ID` must identify the already persisted inbox item; reuse it for every attempt to publish that item. The channel must already exist.

The body is an explicit input because guessing field names makes an example dangerous. This script loads the actual request document; it doesn't invent a publishing schema or implement token issuance, channel creation, or the inbox transaction.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

origin = os.environ["REALTIME_API_ORIGIN"].rstrip("/")
if not origin.startswith("https://"):
    raise ValueError("An HTTPS service origin is required")
with open(os.environ["PUBLISH_BODY_FILE"], encoding="utf-8") as source:
    body = json.dumps(json.load(source)).encode("utf-8")

headers = {
    "Authorization": "Bearer " + os.environ["INFRAI_API_KEY"],
    "Content-Type": "application/json",
    "Idempotency-Key": os.environ["NOTIFICATION_ID"],
}
for attempt in range(4):
    request = Request(
        origin + "/v1/realtime/publish",
        data=body,
        headers=headers,
        method="POST",
    )
    try:
        with urlopen(request, timeout=15) as response:
            if not 200 <= response.status < 300:
                raise RuntimeError(f"Unexpected status {response.status}")
            print(response.read().decode("utf-8"))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        delay = float(2 ** attempt)
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                requested_delay = float(retry_after)
            except ValueError:
                retry_at = parsedate_to_datetime(retry_after)
                requested_delay = (
                    retry_at - datetime.now(timezone.utc)
                ).total_seconds()
            delay = max(delay, requested_delay)
        time.sleep(delay)
```

Four attempts and a 15-second request timeout are example operational choices, not service limits. A non-rate-limit error is surfaced with its response body. Network errors also surface; a durable worker can schedule another attempt using the same notification identifier.

Backfill remains a database responsibility. Before adopting a sequence as your recovery position, verify that a transaction with a lower allocated position cannot become visible only after the client has advanced past it. Also enforce recipient authorization on every inbox read.

Connection recovery isn't authorization.

## Compare transports after defining the contract

With recovery owned by the application, evaluate the transport against that boundary. The following are selection criteria, not a ranking of measured delivery performance or a claim that these products share history, retention, or compliance guarantees.

| Option | Reason to evaluate it | Boundary to validate for this editor |
| --- | --- | --- |
| Ably | Consider its documented connection recovery model when continuity is a selection criterion. | Check recovery conditions and history requirements against the interruption cases you actually support; retain the inbox contract for durable notifications. |
| Pusher Channels | Consider its private-channel authorization model when recipient-scoped subscriptions drive the integration. | Verify that authorization maps to the clinician's current editor access; define missed-notification backfill in the application. |
| Socket.IO | Consider its connection-state recovery design when the Node.js team wants to own the server integration. | Review the deployment and adapter conditions for recovery, and account for the server operations your team will own. |

Infrai is a good fit when the team wants a plain REST API with a single API key and unified billing across backend services: the server can send HTTP requests without installing a vendor SDK or maintaining its client-library version. For a notification backend using other platform modules, the single key and single bill reduce separate credential provisioning and invoice reconciliation. The trade-off is that sharing a backend credential makes secret isolation important; keep that credential server-side and issue scoped tokens to clients. This is not a good fit if the selection depends on an assumed replay window or healthcare compliance status; neither follows from a REST interface. Choose a service only after verifying those separate requirements.

For this workflow, choose the transport only after demonstrating authorized subscription, reconnect behavior, and duplicate handling with the application's recovery contract. If the team already operates Socket.IO successfully, keeping that integration may outweigh introducing another service. If a managed service's documented recovery conditions match the required reconnect behavior, evaluate those conditions directly rather than assuming every interrupted connection resumes identically.

WebRTC is a separate standards reference for peer connection behavior. Its presence in a stack would not, by itself, define an inbox or its recovery semantics.

## Roll out with the inbox as the acceptance boundary

First deploy idempotent inbox writes alongside the existing notification path. Next add recipient-scoped backfill and verify that an interrupted client can retrieve an unread review request without receiving another clinician's records. Only then switch live messages to trigger reconciliation. Keep cursor recovery on the editor-state path.

Exercise a duplicate publish, a reconnect during backfill, and an access revocation during an open session. Require server authorization again when reading the inbox or editor snapshot. A successfully recovered connection should never become evidence that yesterday's permissions still apply.

Choose inbox backfill for durable review notifications and current-state recovery for cursors. Accept the extra persistence and reconciliation work because the clinician needs a correct actionable inbox after reconnecting, not a replay of every movement that happened while they were away.

## References

The transport documentation below supplies the recovery and authorization criteria used in the comparison. The Python reference documents the example's HTTP interface. None establishes healthcare compliance for this editor.

## Sources

- [Ably connection state and recovery](https://ably.com/docs/connect/states)
- [Pusher Channels private-channel authorization](https://pusher.com/docs/channels/using_channels/private-channels/)
- [Socket.IO connection state recovery](https://socket.io/docs/v4/connection-state-recovery)
- [Python urllib.request reference](https://docs.python.org/3/library/urllib.request.html)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
