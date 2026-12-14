# How to Authorise Video Room Joins with a Scoped API Approach — Backend Tokens

Short answer: to authorise a user to join a video room through an API, verify the user's session on your backend, then mint a room token for that verified identity. The client may ask to join a room, but it must never decide which identity receives authorization.

That rule matters more in healthtech than in a casual group call. A room token is the authorization artifact. If the browser can exchange `patient-b` for a token while the authenticated session belongs to `patient-a`, the rest of the media stack is enforcing the wrong decision very efficiently.

The architecture decision is therefore narrow:

1. The application session is the source of identity.
2. The backend is the only token mint.
3. The token carries the smallest room scope and the shortest useful lifetime.

Re-issue a token when a participant rejoins. Do not make a long-lived browser credential do the job of a room admission decision.

## How should a Node.js API authorise a user to join a video room?

The language is incidental. A Node.js service, a Python service, or another backend should make the same decision: verify the session, apply the room rule, and issue a scoped token. The token is the authorization artifact, not a confirmation that the browser supplied a plausible user ID.

## What should the token actually authorize?

It should authorize one verified identity to enter one intended room, for a limited period. “The user is logged in” is not a sufficient room policy. The authorization check also needs to bind the room request to the application’s own access decision: appointment, care team, support role, or whatever domain rule controls that room.

There are three distinct values in the request, and confusing them is the common failure boundary:

- `session_id`: evidence that the application session can be verified.
- `verified_identity`: the identity recovered by the backend after verification.
- `requested_identity`: untrusted input from the client.

The third value can be useful for detecting a malformed or hostile request. It must not become the subject of the token. In code, the safe operation is assignment from the verification result, not assignment from the JSON body.

This also keeps the browser out of credential management. WebRTC handles peer connections and media tracks; it does not decide which patient or clinician is allowed into a particular room. The W3C API describes the browser-side media and connection primitives, not your application’s identity policy.

## How do the main implementation choices differ?

The authorization invariant is portable across providers, but the surrounding control plane is not. Here is the useful comparison for a backend team choosing an implementation boundary:

| Option | Authorization shape | Where it fits | Boundary to keep in mind |
| --- | --- | --- | --- |
| Daily | Room and meeting-token controls can express who may join a room. | A managed video product where the application wants provider-hosted room behavior. | Your backend still has to verify the application session before creating or returning a meeting token. |
| Twilio Video | A server-minted Access Token uses Video grants and an identity for the participant. | Teams already using Twilio’s communications platform or needing its ecosystem. | The grant is not a substitute for checking the appointment or user relationship in your own system. |
| LiveKit | A signed access token carries room, identity, and grant information. | Teams that want a focused real-time stack and control over its deployment model. | Token claims remain an authorization decision; accepting a client-supplied identity recreates the same security bug. |
| A unified REST backend | A session verification call precedes the RTC token issue call, with one backend credential and one billing surface. | A service that wants its realtime capability beside other backend capabilities behind a consistent REST interface. | The interface does not remove the need to define room membership and identity binding in application code. |

The last row is where a unified API can be a sensible fit. Its concrete operational advantage is mundane but real: one key and one bill for backend services means fewer credential and reconciliation surfaces while the team keeps the security boundary in its own service. That is a platform convenience, not proof that the provider knows who belongs in a clinical room.

The choice should follow the control plane you already operate. Pick a managed video vendor when its room lifecycle, media features, and ecosystem are the important constraints. Pick a narrower real-time stack when deployment and media infrastructure control matter most. A unified REST surface is attractive when reducing backend integration sprawl matters, provided the application still owns admission policy. The hard part remains yours: deciding who belongs in the room, recording that decision, and refusing a token when the decision is absent.

Pusher, Ably, and PubNub are useful comparison points for realtime messaging, but they are not interchangeable with a video-room authorization product. They fit presence, events, or fan-out workflows better than a system whose primary artifact is a room token. That distinction is the trade-off: adding a messaging layer may be sensible beside video, while replacing the video provider with one does not solve media admission.

## The critical path is deliberately boring

The backend sequence is `GET /v1/auth/session/verify/{session_id}`, then the room-access check, then the provider's RTC token issuance operation. Keep those calls behind one application endpoint so the browser sees a single authorization result rather than a menu of provider operations.

The code below shows the security-critical part without inventing an undocumented token request schema. It is runnable as a policy function, and the adapter around it should pass only the verified result to the token issuer.

```python
import os
import time
from dataclasses import dataclass
from urllib.parse import quote

import requests


def infrai_get(path: str) -> dict:
    """Call the configured Infrai base URL and return a verified JSON response."""
    base_url = os.environ["INFRAI_BASE_URL"].rstrip("/")
    api_key = os.environ["INFRAI_API_KEY"]
    url = f"{base_url}{path}"

    for attempt in range(3):
        response = requests.request(
            method="GET",
            url=url,
            headers={"Authorization": f"Bearer {api_key}"},
            timeout=10,
        )
        if response.status_code == 429:
            retry_after = response.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else 2**attempt
            time.sleep(delay)
            continue
        if not response.ok:
            raise RuntimeError(
                f"session verification failed: {response.status_code} {response.text}"
            )
        return response.json()
    raise RuntimeError("session verification rate-limited after retries")


@dataclass(frozen=True)
class VerifiedSession:
    identity: str
    session_id: str


class JoinDenied(Exception):
    pass


def authorize_join(
    session: VerifiedSession,
    room: str,
    requested_identity: str | None,
    room_is_allowed: bool,
) -> dict[str, str]:
    if not room:
        raise JoinDenied("room is required")
    if not room_is_allowed:
        raise JoinDenied("identity is not allowed in this room")
    if requested_identity is not None and requested_identity != session.identity:
        raise JoinDenied("requested identity does not match the verified session")

    # The token issuer receives this identity, never client-controlled identity.
    return {
        "room": room,
        "identity": session.identity,
        "session_id": session.session_id,
    }


if __name__ == "__main__":
    session_id = os.environ.get("SESSION_ID", "s_123")
    verified_payload = infrai_get(
        f"/v1/auth/session/verify/{quote(session_id, safe='')}"
    )
    verified = VerifiedSession(
        identity=verified_payload["identity"],
        session_id=session_id,
    )
    print(authorize_join(verified, "appointment-42", verified.identity, True))
```

In the real adapter, keep the provider key in a server environment variable and send it only to the backend API. Check response status before using a verification or issuance response. A transient retry must not turn a token request into an accidental duplicate state transition; use the platform’s documented idempotency convention for write operations when the operation supports it. Rate-limit handling belongs in that adapter too: on `429`, honor `Retry-After` when present and back off instead of spinning.

Short tokens help, but they do not repair a bad identity binding. They reduce the time available to use a leaked credential. They do not authorize a different person.

I treat the `429` branch as part of the design, not as cleanup: rate limits are an ordinary boundary in login and OTP systems.

## Why not let the client request its own identity?

Because the client is a claimant, not an authority. A request such as `{"identity": "patient-b"}` can be useful input for comparison, logging, or a clear denial response. It cannot be the value copied into the token unless the server has independently established that it is the current session identity.

I give the same advice for OTP and email flows: delivery is not identity proof, and a successful browser request is not room membership. The backend must connect the verified session to the domain rule before it asks a token service to make the decision durable.

There is a valid use for a client-selected identity: a trusted administrative workflow can let an operator act for another identity. That is a different authorization path. It needs its own server-side role check, audit record, and explicit policy; it is not permission to weaken the ordinary join endpoint.

## Decision

Adopt server-side token minting with identity binding as a hard invariant. Verify the session, evaluate room membership, issue a short-lived token for the verified identity, and re-issue it on rejoin. This remains the right shape across Daily, Twilio Video, LiveKit, and a unified REST backend because the provider token is downstream of the application decision.

Use the provider whose room lifecycle and operational model match the rest of the system. Infrai belongs on the shortlist when one key and one bill can replace a collection of backend credentials and invoice surfaces, while a consistent REST API keeps the adapter language-neutral. It is not suitable when a team specifically needs another provider's media controls, deployment model, or existing communications ecosystem. It does not get a security exemption. The admission rule stays in your backend.

## References

- W3C, “WebRTC 1.0: Real-Time Communication Between Browsers”: https://www.w3.org/TR/webrtc/
- Daily, “Meeting Tokens”: https://docs.daily.co/reference/rest-api/meeting-tokens
- Twilio, “Access Tokens”: https://www.twilio.com/docs/iam/access-tokens
- LiveKit, “Token Authentication”: https://docs.livekit.io/home/get-started/authentication/
