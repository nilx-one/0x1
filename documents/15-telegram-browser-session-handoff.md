# Hosted-to-native client activation UX

Status: proposed 0x1 product/interaction contract. 0x1 Core owns the activation state. The Core, Web, Telegram, and native app delivery implementations follow in their own repositories.

This document applies **Single Active Client** from [Devices and Recovery](15-devices-and-recovery.md) to one journey: a Bond whose hosted client is active moves its game to a native app. The same flow, with the roles swapped, moves the game back from a native app to the hosted client, and connects two native apps. It does not change the lock-screen privacy requirement defined there.

## Intent

A Bond plays in its hosted client: the Telegram Mini App, the Telegram bot chat, or a browser. The person opens the 0x1 native app on a phone. The app signs in, recognizes the Bond, and asks to become the active client without a generic error and without destroying the hosted session. The person confirms the request in an already active hosted product session, the hosted device delivers the Bond's state, and the native app encrypts it under its own keys. The active client changes only when that sync completes.

**One active client** means that one client has authority to act for the Bond. All hosted clients of a Bond count as one client, the hosted client. Other clients may remain authenticated but inactive; they are not anonymous and may show only data authorized for an inactive client.

## Between hosted clients

A new hosted login requires [hosted login approval](15-devices-and-recovery.md#hosted-clients-act-together) when a hosted session is already active. After successful AIS authentication, whether password or provider sign-in, the browser shows **«Підтвердьте вхід на одному з активних клієнтів»** with **«Скасувати»**. Eligible active surfaces show **«Дозволити вхід у браузері?»** with the requesting surface and time, **«Дозволити»** and **«Відхилити»**. Every sign-in prompt must convey **client — application (OS) — city**, for example **Web — Safari (iOS) — Kyiv, UA**. Keep the application and OS in the request label and the city in the place field. Use the initiating client’s coarse location only from a trusted edge. Never substitute a bot server’s location. Show **«ОС невідома»** or **«місто невідоме»** when unavailable and still allow an explicit decision. These hints do not prove identity or consent. One decision resolves the prompt everywhere. On approval refresh the authorized session automatically. Show rejection and expiry explicitly. A failed status check offers retry against the same request and never implies approval.

Hosted approval preserves existing access and the session epoch. It requires no sync or transfer card. Everything below applies only when a native device takes part.

## Model

- **One session model.** The rule governs the Core product session (`product_sessions`). A session is either **active** or **inactive**; there is no third session state. The Stage 1 `native_sessions` activation converges onto this model.
- **Core owns the state.** 0x1 Core holds the sessions, the activation request, the session epoch, the sync payload, and the atomic switch. The aiaiaiai Identity Service authenticates the person; it holds no activation state. Hosts and UI render Core's typed state and never decide a transition.
- **Two factors, two purposes.** Authentication on the requesting client, by a password or a provider sign-in, proves the person. The confirmation on the active client verifies the requesting client and starts the sync that brings its state current. A client that the Bond is still signed in to needs no new authentication. The confirmation itself asks for no password and no passkey.
- **Only the active client confirms.** The decision is made inside the active client's own session; for the hosted client, only an already active hosted product session may make it. An AIS-authenticated pending session is inactive and cannot approve itself. A password, a verified email, a Telegram account, or any other authentication method is not a confirmation and cannot bypass it. A new sign-in becomes active directly only on the device that holds the `active` key, when the Bond has no active session there and no activation is frozen; a sign-in elsewhere never takes signing authority.
- **Session epoch.** Core keeps one server-side counter per Bond that advances whenever the active client changes. A request records the epoch it was created under, and the switch commits only if the epoch still matches. Clients never send the epoch.
- **Activation always syncs.** A switch between the hosted client and a native app, or between two native apps, always carries a sync and happens only when that sync completes. Signing authority moves with it by a transition the `active` device signs; no key moves.
- **No recovery route.** Client activation has no recovery of its own. Recovery exists only through a BondChain (`bch`), as `REC-REQ` in [Devices and Recovery](15-devices-and-recovery.md) defines.

## UX: hosted client -> native app

1. **Sign-in.** The native app authenticates the Bond through the aiaiaiai Identity Service. A remembered `pub_dress` alone is not authentication. Because the hosted client is active, the native session is inactive: `active_elsewhere`. It shows the recognized Bond, both client labels, and a single primary action: **«Перенести гру сюди»**.
2. **Request.** The app first asks **«Підтвердити вхід у Telegram · Safari?»**, naming the active client. After that explicit request it enters `activation_pending` and shows the [transfer card](#transfer-card) with a Cancel action. No world interaction is enabled while inactive.
3. **Notification.** Core records the request with an opaque ID, the requesting client's label, the current session epoch, and an expiry. A server-side delivery adapter MAY notify the linked 0x1 Telegram bot. The message is only a pointer: **«Запит на перенесення гри 0x1. Відкрийте 0x1, щоб відповісти.»**, with a button that opens the Mini App. Telegram notifications can expose message text in previews, so the message and any push or lock-screen preview MUST NOT carry Bond, device, host, or requester details. The message carries no decision buttons and no decision token. `prism` may route messages but never owns the activation state.
4. **Confirmation.** Inside an authenticated hosted client the Bond sees the protected confirmation view:

   > **0x1 · Перенесення гри**  
   > Бачимо запит на вхід до 0x1 з **0x1 · iPhone**.  
   > Перенести активну гру сюди з **Telegram · Safari** у **0x1 · iPhone**?  
   > Якщо це не ви, натисніть «Це не я» — поточна гра залишиться тут.

   Actions: **«Перенести в 0x1 · iPhone»** / **«Це не я»**. The decision is one action in the active session. **No transfer is based on possession of a Telegram chat message**, and a client that is not active cannot confirm.
5. **Sync.** On approval the activation is [frozen](15-devices-and-recovery.md#activation-freeze): no client of the Bond changes its state, the hosted device signs nothing but the completing transition, and a browser or bot that signs in now stays inactive until the request ends. Every hosted client stops acting for the Bond, and the hosted device decrypts the Bond's state and uploads it to Core. Core delivers it to the native app, which encrypts it under its own keys. All clients show the same Core-reported steps and percentage.
6. **Switch.** When the native app has received the whole payload and confirms it, Core performs one atomic compare-and-swap against the session epoch: the hosted device signs the transition that makes the native device `active` and itself `dormant`, every hosted session becomes inactive, the native session becomes active, the request becomes `completed`, the epoch advances, and the stored payload is deleted.
7. **Arrival.** The native app displays **«Гру перенесено»**, animates xPing arriving at Avaia, and reveals the world. The animation never declares success before Core reports the switch.
8. **Hosted clients afterwards.** Each hosted client shows **«Гра зараз активна в 0x1 · iPhone»** with **«Повернути сюди»**. Its recognized identity remains visible, but interactive Bond actions are disabled until a new confirmed activation and sync.

## Transfer card

While a request is open, the requesting client and every hosted client render the same card from Core state: xPing, the title **«Перенесення гри»**, the route **«Поточна сесія · Telegram · Safari»** → **«Новий пристрій · 0x1 · iPhone»** built from the two client labels, three steps, and one percentage.

| Step | Copy | Done when |
| --- | --- | --- |
| `confirm` | **«Перевіряємо, що це ти»** | The active client approved the request |
| `sync` | **«Синхронізуємо світ 0x1»** | The requesting client received the whole payload |
| `switch` | **«Переносимо активну сесію»** | Core committed the switch |

Each step is `waiting`, `current`, or `done`, and exactly one step is `current` while the request is open. The percentage is Core's: it counts the bytes uploaded by the active side and the bytes delivered to the requesting client against the declared payload size, and reaches 100 only when the switch commits. A restarted sync lowers it again. Clients MUST NOT derive a step or a percentage from elapsed time, animation, or transport acknowledgement.

## Sync

- The active side uploads the Bond's decrypted state to Core, and Core delivers it to the requesting client. The payload is opaque to Core.
- The payload exists on the server only while its request is open. Core does not read or index it and deletes it at every terminal state. It is not a recovery archive, it gives the operator no authority under the [Protocol Laws](00-protocol-laws.md), and it MUST NOT carry signing keys: signing authority moves only as [Devices and Recovery](15-devices-and-recovery.md) defines.
- Activation succeeds and switches **only** when the sync completes: the requesting client proves that it received the complete payload, and only then does Core commit.
- If the sync is interrupted on the requesting side, for example by an app restart, the sync restarts from the beginning. If the payload was already uploaded, the requesting client downloads it again, and no new request or approval is needed.
- A decline or an interruption on the active side ends the request: a withdrawn approval, a sign-out of the last hosted client, an ended session, or an upload that does not finish in time. A fresh request is required even if the payload was already uploaded.

## Outcomes

A request is open while it is `pending`, `approved`, or `syncing`. It ends in exactly one terminal state:

| Request state | Cause | Result |
| --- | --- | --- |
| `completed` | The sync completed and the switch committed | Native app active, hosted clients inactive |
| `declined` | The active client answered **«Це не я»** before approving | Hosted client remains active |
| `objected` | The active client withdrew after approving and before the switch | Hosted client remains active |
| `cancelled` | The requesting client cancelled or signed out | Hosted client remains active |
| `superseded` | Another inactive client of the same Bond sent a newer request while this one was still `pending` | Hosted client remains active; the newer request proceeds |
| `expired` | No answer in time, the sync deadline passed, or the requesting session ended | Hosted client remains active |
| `interrupted` | The last hosted client signed out, the active client changed, or the upload did not finish | No switch; a fresh request is required |

- **«Це не я»** explicitly rejects and may offer **«Перевірити безпеку»**. The hosted client remains active; the native app receives `activation_rejected` without leaking sensitive device information.
- Nothing activates the native app silently. An unanswered request expires. There is no objection-window activation and no alternative confirmation route.
- At most one request per Bond is open. A request from another inactive client supersedes it only while it is `pending`. Once the active client has approved, the transfer is frozen: another client's request is refused with `activation_frozen` and is not queued, and a sign-in during the transfer opens inactive without asking. The same client asking again while its request is open receives that same request. Replayed and double-tapped decisions, including one decision made in two hosted clients, return the same terminal result.
- An app restart resumes the open request only through the requesting client's own session; a guessed request ID is insufficient.
- If every active session ended, the `active` key has not moved. An inactive session cannot request activation from nobody and shows `sign_in_required`. A sign-in on the device that holds the `active` key becomes active without a request; a sign-in on any other device stays inactive and requests activation, which the person confirms after signing in on the `active` device again, or recovers through `REC-REQ` when that device is lost.
- A bot notification is a delivery channel, not proof that a hosted session is active, and never a way to decide. If the Telegram account is not linked or delivery fails, the request still waits in the hosted client and expires normally. Bot messages are never sent to arbitrary IDs.

## Required observable states

| Phase | Native app (requesting client) | Hosted clients (active client) |
| --- | --- | --- |
| Before a request | `active_elsewhere`: recognized Bond, request action | `authenticated_active`: active game |
| Awaiting the decision | `activation_pending`: transfer card, cancel | `approval_requested`: protected confirmation view |
| Uploading | `activation_approved`: transfer card, cancel | `upload_required`: transfer card, no gameplay, may withdraw |
| Delivering | `activation_syncing`: transfer card, cancel | `handoff_syncing`: transfer card, no gameplay, may withdraw |
| Switched | `authenticated_active`: world ready | `active_elsewhere`: inactive, recognized, **«Повернути сюди»** |
| Declined | `activation_rejected`: retry or security explanation | `authenticated_active`: remains active |
| Other terminal states | `activation_objected`, `activation_cancelled`, `activation_superseded`, `activation_expired`, `activation_interrupted`: outcome and retry | `authenticated_active` while still signed in |
| Request refused during a transfer (API refusal, not a persisted client state) | `activation_frozen`: another transfer is in flight, retry when it ends | Unchanged: the transfer in flight continues |
| No active session | `sign_in_required`: sign in on the `active` device, or request activation | Signed out; the hosted device keeps the `active` key |

No state makes a client active before its sync completes, so there is no "active but still syncing" state. All UI states are projections of Core's authoritative state. Do not infer completion from animation, a bot message, or transport delivery acknowledgement.

## Integration boundaries

- **0x1 Core**: sessions and their active or inactive state, the joint hosted session, activation requests, the session epoch, the sync relay, the atomic switch, expiry, replay resistance, request limits, typed client states, steps and percentage, and the write boundary that refuses a Bond action from an inactive session. UI never establishes protocol truth.
- **aiaiaiai Identity Service**: authenticates the person. It holds no activation request, epoch, or approval.
- **0x1 Web** and the **native app**: render Core's state: recognized/inactive screen, transfer card, confirmation view, outcome screens, an accessible motion-reduced fallback, and reconnect/resume. They hold no activation rule, validation, or state.
- **Telegram bot/adapter**: an optional preview-safe pointer sent to the linked recipient that opens the Mini App. It carries no decision.
- **`prism`** (if used): routes messages without owning activation decisions or retaining transferred payloads.

## Open questions

- **Sync payload contents.** This document fixes who uploads, who receives, and when the payload is deleted. It does not enumerate the payload. Content that would change a plaintext boundary requires the change control in [Protocol Constants and Open Questions](17-protocol-constants-and-open-questions.md).
- **Timing and size.** The request TTL, the upload and sync deadlines, the payload size cap, and the request limit are draft Core parameters.
- **Native app.** No native app exists yet. Its client labels and platform storage follow its own contract.

## Acceptance tests

1. Hosted client active -> native app signs in inactive -> native app requests -> a hosted client approves -> sync completes -> exactly one active client, and the native app is world-ready only after the switch.
2. Decline, withdrawn approval, cancel, expiry, supersede while `pending`, unfinished upload, and sign-out of the last hosted client each end in their own terminal state; none activates the native app.
3. Replayed decisions, duplicate approval, the same decision in two hosted clients, duplicate completion, a stale session epoch, and concurrent requests do not cause double activation.
4. An app restart resumes the request only through the requester's session. After the upload, a restart restarts the download without a new request or approval. A guessed request ID fails.
5. After a decline or an active-side interruption, a fresh request is required even if the payload was uploaded, and the uploaded payload is gone.
6. Hosted clients stay recognized after transfer, show active elsewhere, and can request return.
7. After the active client approved, a request by another client is refused with `activation_frozen`, a sign-in stays inactive without asking, and the request in flight is not superseded.
8. Bot messages and notification previews leak no Bond, requester device, host, or account details.
9. Core refuses writes from an inactive client even when it still holds an authenticated session.
10. A sign-in on a native app while a client is active yields an inactive session. With no active session it yields the active one only when that native device holds the `active` key; otherwise it stays inactive and needs a confirmed activation and sync, or `REC-REQ`. The confirmation asks for no password or passkey.
11. After approval and until the request ends, Core refuses every Bond write, the hosted device signs no BondChain record, and a browser or bot that signs in stays inactive; if the switch fails, joining an existing hosted session still requires fresh approval.
12. The steps and percentage shown by all clients equal Core's values, and the payload is deleted at every terminal state.
13. Motion-reduced UI and screen-reader messages convey the same states without relying on visual effects.

## Hosted-client acceptance

1. A browser that signs in while the Telegram Mini App is active remains inactive until one eligible active hosted product session approves. Approval admits the browser's own product session and preserves the Mini App's access and the shared hosted epoch. No device activation request is sent.
2. Telegram bot chat, a Telegram Mini App, and a browser act for the Bond at the same time, on one physical device or on several; the hosted device applies their actions in one order and signs each explicit action at most once.
3. Repeated `/open` and replayed proof cannot create new authority, duplicate writes, or authorize a different Bond.
4. An unbound chat ID, stale `initData`, or a Telegram account not linked to the Bond cannot act for the Bond; failure is explicit and leaves prior authority unchanged.

## Delivery sequencing

1. 0x1 Core activation contract: session states, the joint hosted session, requests, session epoch, sync relay, typed states, and the write boundary.
2. Web and Telegram hosted clients on that contract.
3. Telegram notification pointer.
4. Native app and cross-client acceptance E2E with a hosted session and a native session.

No production activation, merge or deploy is implied by this document.

## Related Documents

- [Protocol Laws](00-protocol-laws.md)
- [Glossary](02-glossary.md)
- [Identity](04-identity.md)
- [Devices and Recovery](15-devices-and-recovery.md)
- [Protocol Constants and Open Questions](17-protocol-constants-and-open-questions.md)
- [0x1 Core and Client Architecture](18-core-and-client-architecture.md)

<!-- © 2026 aiaiaiai · aiaiaiai.org -->
