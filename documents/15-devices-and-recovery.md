# Devices and Recovery

The [BondChain Interaction Model](04-bondchain-interaction-model.md) defines `bch` as one bounded interaction. Recovery therefore distinguishes identity/device authority from recovery of individual BondChain histories.

## Single Active Device

Each identity has exactly one active signing device. Activating another device revokes signing authority on the previous device; this is not a conventional session logout.

Key states:

| State | Contract |
|---|---|
| `active` | May sign; exactly one device |
| `dormant` | Encrypted and unable to sign; becomes `active` only through a transition signed by the `active` device, or through the recovery authority defined below |
| `dead` | Explicitly erased |

Each device keeps its own signing key, and a key never leaves the device that created it. A Bond MAY therefore hold several device keys, for example one for each [native device](02-glossary.md#native-device) and one for its [hosted device](#hosted-device), but exactly one of them is `active`.

Moving signing authority between a person's own devices does not move a key. The `active` device signs a transition that makes another of the Bond's devices `active` and itself `dormant`. The transition requires both devices online and two factors with separate purposes. Authentication on the device that becomes active, by a password or a provider sign-in, distinguishes the Bond's person from anyone else. Confirmation on the `active` device verifies the device that becomes active and brings its state current through the sync. The protocol MUST NOT create an asynchronous key archive.

A device transition changes future signing authority. It MUST NOT rewrite signatures already present in terminal BondChain histories.

## Hosted Device

Architectural decision: the operator custodies one device for each Bond that uses clients which keep no Bond state of their own. Those clients are hosted clients: a browser, the Telegram bot chat, a Telegram Mini App, or another host that keeps no Bond state. They all act for the Bond through its one hosted device.

- **One per Bond.** Every hosted client of a Bond uses the same hosted device, the same key and the same state. Keys are counted per device that holds one, not per physical device a person uses: however many hosted clients a Bond signs in to, on however many physical devices, it has at most one hosted device key. Ten physical devices that use only hosted clients give one key. Ten physical devices that each run a native app give ten keys. Ten native devices that also use hosted clients give eleven.
- **Key.** The hosted device generates its key and MUST NOT export it, to a native device, an operator role, another Bond, or an archive.
- **Signing.** The hosted device signs a human commitment under `sk_bond` only on the person's explicit action in the Bond's active hosted client, and only while it is the Bond's `active` device. It MUST NOT sign on its own initiative, on a schedule, or for the operator. While a native device is `active`, the hosted device key is `dormant` and cannot sign.
- **State.** The hosted device keeps the Bond's state encrypted at rest under a key scoped to that Bond. The operator MUST NOT combine the state of several Bonds' hosted devices into an index, a projection, or a social graph.
- **Transfer.** The hosted device decrypts the Bond's state and delivers it to a native device only within an activation the person started, and the native device encrypts it again under its own keys. A move from a native device to the hosted device is the same in reverse. The hosted device MUST NOT push Bond state to another device by itself.
- **No recovery.** A hosted device is not a recovery authority, an escrow service, or a recovery archive. It MUST NOT restore the authority of a lost native device; a lost `active` native device follows `REC-REQ`.

Custody is a technical capability, not authority under the [Protocol Laws](00-protocol-laws.md): holding the key lets the hosted device carry out the person's action and nothing else. It also means the operator's infrastructure can decrypt a hosted device's state. A person who needs a Bond whose state the operator cannot read uses only native devices.

## Single Active Client

The single-active rule also governs client sessions. A client session is either active or inactive. At any time a Bond has at most one active client. All hosted clients of a Bond count as one client, the hosted client, because they act through one [hosted device](#hosted-device) with one state. Every other client is one client, in one [host](02-glossary.md), on one device.

- While the hosted device is the Bond's `active` device, previously admitted hosted clients of the Bond may be active together. AIS authentication alone does not grant active status: a new login remains inactive until Core admits it under route 2. A browser, the Telegram bot chat, and a Telegram Mini App MAY act for the Bond at the same time, on one physical device or on several.
- While a native device is `active`, every hosted client is inactive.

Other authenticated clients of the same Bond MAY stay signed in as inactive. An inactive client can show what its host is authorized to show, but it cannot act for the Bond.

A client is presented to the person by device and host, for example `iPhone Air · 0x1`, `iPad · 0x1`, or, for the hosted client, `Telegram · Safari`.

### Hosted clients act together

After AIS verifies credentials, Core MUST keep a new hosted login inactive if another hosted session is active. One already active hosted surface of the same Bond must approve that specific login. This applies across authentication methods. Resuming an existing authorized session requires no new approval.

Core binds the pending decision to the Bond, requesting session, current hosted epoch and expiry. Only an active hosted product session of the same Bond and hosted device may decide: the approver Core recorded when issuing the request, or another hosted session of that device that is still active. A pending session cannot approve itself or act for the Bond. Repeated attempts for the same pending login return the same request. Core atomically accepts the first valid decision, rechecking eligibility, expiry and freeze state. A rejection, expiry, cancellation, requester logout, loss of all eligible approvers, epoch change or activation freeze grants no access. A stale or repeated decision cannot authorize a later login. No timeout implies consent.

Approval admits only the requesting surface. Telegram bot chat, a Telegram Mini App, and a browser therefore share the Bond's hosted device and epoch while retaining their own product sessions, whatever physical device each runs on. Admission creates no device activation request and advances no session epoch. Core owns this decision and the active or inactive state; neither a provider adapter nor UI may establish it.

Each hosted surface still authenticates on its own. A trusted Telegram Bot API update proves a Telegram **sender**, and it acts for a Bond only when that sender is the Telegram account linked to the Bond. Mini App signed `initData` verifies a provider launch, and it yields a session only after Core validates it. A WebView opened from the chat MUST present a fresh, short-lived, single-use Core-issued proof bound to the Bond and the authenticated provider subject. A username, `chat_id`, forwarded message, callback data, bare URL, or copied cookie alone MUST NOT qualify. Credentials and capability grants remain specific to each surface; no surface may reuse another's bearer token, browser cookie, or signing material. A surface Core cannot authenticate MUST remain unauthorized, show a typed failure, and never silently attach to the Bond.

Because hosted clients act together, the hosted device receives actions from several clients concurrently. It MUST apply a Bond's actions in one order. It MUST sign a human commitment only for an explicit action the person took in one hosted client, and MUST NOT sign it twice because two clients submitted it. [Protocol Constants and Open Questions](17-protocol-constants-and-open-questions.md#hosted-device-and-device-transitions) holds the conflict rules for concurrent hosted actions.

Activation between the hosted client and a native device, or between two native devices, passes only through one of these routes:

1. **Confirmation on the active client, then sync.** The requesting client sends an activation request that names its device and host. The active client shows that request with an explicit accept and decline. Accept starts a sync: the active client uploads its state and the requester receives it. The requester becomes active and the previous client inactive, still signed in, only when that sync completes. Decline, cancellation, expiry, or an interrupted sync changes nothing.
2. **Authentication on the `active` device.** A client that authenticates on the device that holds the Bond's `active` key becomes active when the Bond has no active session: a native client on that native device, or a hosted client when the hosted device is `active`. A hosted client that authenticates while the hosted device is `active` joins an active hosted client only after the approval above and only if no activation is frozen as [Activation freeze](#activation-freeze) defines. On every other device, every authentication method (a password today, a passkey later, a verified email, or host-supplied material) yields an inactive session only, and activation still requires route 1.

No active session does not mean no `active` device. When every session of a Bond ends, its `active` key stays where it is, and so does the authority to sign. A sign-in on another device MUST NOT take that authority by itself: it yields an inactive session, and activation requires route 1 with the `active` device, which the person signs in to again to confirm, or `REC-REQ` when that device is lost or unreachable.

No other route exists. The active client's confirmation requires no second factor. A silent active client is never overridden: an unanswered request expires, no objection window activates a client, and no authentication method substitutes for the active client's confirmation. Client activation has no recovery route of its own. Recovery exists only through a BondChain, as `REC-REQ` below defines.

```text
requester (inactive)
  -> activation request naming device and host
  -> active client: accept / decline
       accept                  -> sync: active client uploads, requester receives
                                  sync completes   -> requester active, previous inactive
                                  sync interrupted -> no change
       decline                 -> no change
       no answer within TTL    -> request expires, no change

authentication on the active device, no active session, outside freeze -> active
new hosted login while another hosted session is active
  -> inactive, hosted approval request
  -> active hosted product session: approve / decline
       approve, outside freeze  -> requester active, approver stays active, same epoch
       decline or expiry        -> requester remains inactive
authentication on any other device                  -> inactive
```

### Concurrent hosted actions

Hosted clients of a Bond act through one hosted device, so several of them can submit an action at the same time. The hosted device resolves this without any client's coordination:

- **One order.** The hosted device applies the Bond's actions one at a time, in the order it receives them. It keeps no state version and performs no version check: an action is applied against the state as it is when its turn comes, and the last write wins. A client MUST NOT assume that the state it displayed is the state its action meets.
- **One signature per action.** A client generates an `action_id` when the person starts an explicit action, and sends the same `action_id` with every retry of it. The hosted device keeps the outcome of each `action_id` for as long as the action can still be retried. A repeat of a known `action_id`, from a double tap, a reconnect, or another hosted client forwarding the same action, returns that outcome and signs nothing again. Two clients whose people each started the same action have different `action_id` values and are two actions.
- **An action that no longer applies.** The hosted device does not apply an action whose own rules no longer hold against the state it meets, for example an item that is gone. It answers with a typed refusal that carries the current state, applies nothing, signs nothing, and repeats nothing on its own. The client shows the current state, and the person decides whether to act again.
- **No effect on activation.** These rules apply while the hosted device is `active` and outside an activation freeze, which refuses every Bond write.

### Activation freeze

From the moment the active client approves an activation that moves the active device until the request ends, the activation is frozen:

- No client of the Bond may change Bond state. Core refuses every write, and the hosted client and the native client alike show the transfer card instead of the world.
- The `active` device MUST NOT sign a BondChain record or any other commitment, except the transition that completes the activation.
- A hosted client that authenticates during the freeze yields an inactive session. It still needs fresh hosted login approval if an active hosted session remains when the request ends without a switch: `declined`, `objected`, `cancelled`, `superseded`, `expired`, or `interrupted`. After a `completed` switch it stays inactive.
- A request still `pending` freezes nothing: the active client keeps acting until it approves.

### Activation across client types

Which client is active and which device holds the `active` key move together. Two hosted clients never activate each other: admitted hosted product sessions may act together; new logins require the separate approval above. What an activation carries depends on the two clients:

| Active client | Requesting client | What moves when the activation completes |
|---|---|---|
| hosted | native | The session, signing authority from the hosted device to the native device, and the Bond's state, decrypted by the hosted device and encrypted again by the native device. |
| native | hosted | The session, signing authority from the native device to the hosted device, and the Bond's state, uploaded by the native device and encrypted by the hosted device. |
| native | native | The session, signing authority between the two native devices, and the Bond's state. |

### Signing in on another client

A client on which the Bond holds no session first authenticates fully, with a password or a provider sign-in. On the device holding the `active` key, Core admits a new session directly only when no other session is active and no activation is frozen. A new hosted client that authenticates while another hosted session is active remains inactive until an active hosted product session approves it, as route 2 defines. In every other case authentication yields an inactive session.

A client that still holds the Bond's inactive session needs no new authentication.

When the activation moves the active device, the requesting client first asks the person to confirm that the game moves from the named active client, and only then sends the activation request. The active client, native or hosted, confirms it as route 1 defines. The authentication proves the person. The confirmation on the active client verifies the requesting client and starts the sync that brings its state current. These are the two factors of a transition between devices.

[Hosted-to-Native Client Activation UX](15-telegram-browser-session-handoff.md) applies these routes to a move between the hosted client and a native app and defines the sync, the terminal states, and the observable client states.

Returning to a native device or to the hosted client after another device was active is route 1: one control on the inactive client sends the request, and the active client confirms it. The protocol MUST NOT activate an inactive client without the active client's confirmation merely because both clients appear to be on the same device. Separate hosts on one device share no storage the server can treat as proof that they are co-located.

For seeds purchases, a [Single Active Client write-boundary check](product-direction/authoritative-seeds-wallet.md) MUST be performed inside the same authoritative transaction as the debit and product grant. A competing, genuine activation request before the lock cancels an uncommitted spend; a mere login attempt does not. A client activation cannot split a completed transaction.

Host-supplied authentication material, such as Telegram `initData` or a Discord embedded-host authorization, authenticates the Bond only when a session is established. It MUST NOT serve as the long-lived session credential. A verified launch yields a server-issued session whose active or inactive state follows this section. A short validity window for host-supplied material is therefore sufficient, and implementations MUST NOT widen it to keep a backgrounded host signed in.

An activation request MUST NOT reveal the requesting device, host, or Bond on a lock screen, matching the notification rule for `REC-REQ`.

Client activation moves a session and never mints signing authority. Hosted clients never activate each other, so an activation always involves a native device: the active client is the one on the device holding the `active` signing key, completing the activation moves signing authority by the transition in [Single Active Device](#single-active-device), and no key moves. A silent active device's signing authority moves only through `REC-REQ` and the live-device objection window.

## Device Transition

A device transition moves signing authority between two of a Bond's own devices. It is distinct from `DEVICE-REVOKE`, which invalidates a lost device.

```text
DEVICE-TRANSITION { transition_id, seq, prev_device_pk, next_device_pk, activation_digest, t, sig_prev, sig_next }
```

- `transition_id` is unique per transition, and `seq` increases by one for each transition of the Bond, so a replayed or reordered transition is rejected.
- `prev_device_pk` is the `active` device's key and `next_device_pk` the key of the device that becomes `active`. `sig_prev` is the `active` device's signature over every other field. `sig_next` is the receiving device's signature over the same fields, made only after it holds the whole synced state.
- `activation_digest` binds the transition to the completed sync it ends: the SHA-256 digest of the transferred payload, as the receiving client proved it. The transition is invalid without it.
- The transition is held by the Bond's own devices. The relay and the operator do not receive it, and a counterpart receives only the projection below.
- It takes effect when the activation completes and not before. While the activation is frozen the `active` device signs this record and nothing else. A hosted device signs it only on the person's explicit approval in an active hosted client.
- The previous device becomes `dormant` and cannot sign. Its key is unchanged and unrevoked, because the person's own transition is not a loss.

### Effect on BondChains

A transition starts no new key epoch by itself and forces no `REKEY`. A non-terminal BondChain learns of it lazily:

```text
DEVICE-SUCCEED { prev_device_pk, next_device_pk, seq, t, sig_prev }
```

- `DEVICE-SUCCEED` is the pairwise projection of a `DEVICE-TRANSITION`: it omits `transition_id`, `activation_digest`, and `sig_next`, so a counterpart learns the key succession and nothing about the sync or the devices.
- The first record that the new device signs in a non-terminal BondChain MUST be preceded by a `DEVICE-SUCCEED` in that BondChain. A counterpart accepts it only if `prev_device_pk` is the key it last accepted for that BondChain and `sig_prev` verifies.
- After several transitions while a BondChain was idle, the BondChain receives each link in `seq` order, each signed by its predecessor, before the new device's record.
- A counterpart takes no action and gives no consent. A `DEVICE-SUCCEED` does not need the counterpart online, which is why it replaces a `REKEY` handshake for a person's own transition.
- A terminal BondChain never receives a `DEVICE-SUCCEED`. Its signatures stay valid as signed.

Signing authority cannot move by a `DEVICE-SUCCEED` alone: a record signed by a device that was never `active` for the BondChain's last accepted key has no valid chain of succession and is rejected, as are records from a key a `DEVICE-REVOKE` has invalidated.

## Lost Device

A lost active device is invalidated through an authorized device transition:

```text
DEVICE-REVOKE { old_device_pk, pk_new, t }
```

Any non-terminal BondChain that permits continued interaction under a new key epoch requires its own authorized `REKEY` or recovery transition. A terminal BondChain remains immutable; recovery copies and verifies it rather than appending a device-change record after its terminal state.

Defensive rekey requests may fan out through the relay only for histories whose lifecycle permits extension. Remote engines may acknowledge a verified protective rekey under `sk_ack` where explicitly authorized; offline counterpart Bonds catch up when they next synchronize that specific non-terminal `bch`.

## Live-Device Objection Window

A `DEVICE-REVOKE` reached through `REC-REQ` (an assisted recovery, not the synchronous own-device handoff above) MUST NOT finalize while `old_device_pk`'s key state is `active`.

```text
old_device_pk state == active
  -> hold DEVICE-REVOKE as pending
  -> deliver a challenge to old_device_pk
  -> wait up to the objection window
       explicit objection  -> cancel the pending REC-REQ
       window elapses      -> finalize DEVICE-REVOKE
old_device_pk state == dormant or dead
  -> finalize DEVICE-REVOKE without a window
```

The challenge MUST NOT reveal the requester's identity or `pk_new` on the lock screen, matching the notification constraint already required for `REC-REQ` itself. Silence for the full window is treated as no objection, not as consent; it is what a genuinely lost device also produces.

This window defends the case an out-of-band code cannot: a counterpart who was honestly deceived still confirms a real requester, but that requester need not be the identity's rightful owner. Holding a still-`active` device's authority for the window gives the rightful owner, if they still hold that device, the only chance to say no. It does not defend against a requester who has also taken physical or session control of `old_device_pk` itself; that is a strictly stronger compromise no device-authority scheme can distinguish from a legitimate transfer.

## Recovery Philosophy

Recovery uses another human-authorized participant as the only non-cryptographic trust factor. There is no seed phrase, escrow service, phone-number identity primitive, or operator-owned relationship archive.

No counterparty restores the whole person. A counterparty can return only BondChain histories it legitimately participated in and still holds.

## REC-REQ

A recovery request identifies the target authority without inventing a permanent relationship object:

```text
REC-REQ = {
  counterpart_hint,
  bch_id,
  pk_new
}
```

`bch_id` is required, not a hint. A name alone MUST NOT authorize a recovery request. The assisting Bond MUST locate that exact `bch_id` in its own already-held `bond.chain` and verify that the identity now presented for recovery matches the handle-key binding fixed at that BondChain's genesis (`INIT`/`CONSENT`) before doing anything else. A requester who never held a genuine `bch` with this assisting Bond has no `bch_id` to name; this check fails closed rather than falling back to `counterpart_hint`.

Only once that local verification succeeds does authentication move out of band. A six-digit code derived from `pk_new` has a short TTL and must be read through a live channel or verified in person. The assisting person confirms only after matching the exact code. The code proves `pk_new` was not substituted in transit; it does not by itself prove a genuine prior relationship, which is why the `bch_id` verification above MUST come first.

`sk_ack` auto-approval is forbidden because no cryptographic proof yet binds the requester to the former participant.

Notifications MUST NOT reveal names on the lock screen. The application presents a recovery target, code, warning, and attempt count.

Rate limiting is counterpart-scoped rather than chain-count-scaled: creating many old BondChains with one person MUST NOT multiply recovery attempts against that person.

A clean device can discover an identity or counterpart but cannot reconstruct historical BondChains by itself. The first recovery link is therefore authenticated out of band: the new device presents `pk_new`, and the assisting Bond returns only the histories it is authorized to hold.

## BondChain History Recovery

Each recovered `bond.chain` is verified independently against its `bch_id`, participant identity bindings, signatures, hash links, and key epochs.

A single recovery ceremony MAY transfer several BondChain histories held by the same assisting Bond, but the histories remain independent protocol objects and MUST NOT be concatenated into one relationship chain.

For a terminal BondChain:

```text
recover bytes
-> verify complete terminal history
-> store immutable local copy
```

No semantic record is appended after the terminal state.

For a non-terminal BondChain whose owning interaction contract permits recovery continuation:

```text
recover history
-> verify complete prefix
-> authorize CONTINUE / REKEY
-> derive successor key epoch
```

## CONTINUE

`CONTINUE` applies only to a non-terminal BondChain whose lifecycle explicitly permits continuation after device recovery.

```text
CONTINUE { bch_id, pk_new } <- authorized recovery signatures
```

It appends to that same non-terminal `bond.chain`. It does not merge other BondChains, create a successor relationship object, or rewrite old signatures.

Ceremony:

1. establish a local channel and verify the people;
2. transfer the target encrypted or plaintext BondChain history locally according to the recovery transport contract;
3. verify the full history on the new device;
4. authorize CONTINUE where the target `bch` is non-terminal and recoverable;
5. reseal under the successor key epoch.

Deltas are fixed where CONTINUE remains eligible: `Delta level = 0`, recovering participant `Delta exp = 0`, assisting participant `Delta exp = +100`. The reward is a protocol constant, not a negotiable record field.

### Hosted key custody and state

- **Where the keys live.** The hosted device key and the key that encrypts a Bond's hosted state are created on the operator's server and live only there. Neither is ever transferred: not to a client, a native device, another Bond, or an archive. Hosted clients hold no key. They only initiate actions, and every signature is made on the server.
- **Signing isolation.** The hosted device key lives in a signing service that is separate from the application runtime and exports no key. The service signs only an action the person explicitly started in the Bond's active hosted client, applied in the order and at most once per `action_id` as [Concurrent hosted actions](#concurrent-hosted-actions) require, and it records each signature. Operator roles outside the service cannot read the key.
- **State key.** The state key is scoped to one Bond and is created when the Bond's hosted device is. It leaves the server in no form, so a hosted client never decrypts state itself.
- **Stage 1 state.** The server state that exists before native identity keys do is the beginning of the Bond's hosted state: it is migrated into the hosted device in one step, encrypted under the Bond's state key, and has no separate life afterwards. Its data is not kept in two places.

## Invariants

1. Device recovery does not rewrite terminal BondChain history.
2. Each recovered `bch` validates independently.
3. Multiple recovered BondChains MUST NOT be concatenated into a permanent relationship chain.
4. `CONTINUE` may extend only a non-terminal BondChain whose owning lifecycle permits recovery continuation.
5. The operator never holds the complete relationship projection or a recovery archive.
6. A counterparty can return only histories it legitimately participated in and still holds.
7. `sk_ack` cannot authenticate an unknown recovery requester.
8. Recovery rewards do not increase relationship depth.
9. `REC-REQ` MUST carry a `bch_id` the assisting Bond independently holds and verifies against that BondChain's genesis before out-of-band code confirmation; `counterpart_hint` alone MUST NOT authorize a request.
10. A `DEVICE-REVOKE` reached through `REC-REQ` MUST NOT finalize against an `active` `old_device_pk` before the live-device objection window elapses without objection.
11. At most one client of a Bond is active at a time, and all of its hosted clients count as one client; other authenticated clients MAY remain signed in as inactive and cannot act for the Bond.
12. A new authentication yields an active session only on the device that holds the `active` key, outside an activation freeze: directly when the Bond has no active session, or after admission when an active hosted product session approves a new hosted login. Everywhere else it yields an inactive session, and activation between devices requires the active client's confirmation and a completed sync, or `REC-REQ`.
13. Apparent co-location on one device never activates a client without the active client's confirmation.
14. Host-supplied authentication material establishes a session and MUST NOT act as the long-lived session credential.
15. A silent active client is never overridden: no objection window, second factor, or other authentication method activates another client, and client activation has no recovery route outside `REC-REQ`.
16. A device key never leaves the device that created it. Signing authority moves between a person's own devices only by a transition signed by the `active` device.
17. A Bond has at most one hosted device, and all of its hosted clients use it.
18. A hosted device signs only on the person's explicit action in the Bond's active hosted client, and never while another device is `active`.
19. A hosted device transfers Bond state to a native device only within an activation the person started.
20. A hosted device is not a recovery authority, an escrow service, or a recovery archive.
21. Hosted clients of a Bond are active together while the hosted device is `active`; each new login joining them requires one existing active surface’s approval outside an activation freeze, and the hosted device applies their actions in one order and signs each explicit action at most once.
22. Having no active session never moves or releases the `active` key; a sign-in on another device cannot take signing authority without the `active` device's confirmation and a completed sync, or `REC-REQ`.
23. While an activation is frozen, no client of the Bond changes its state, the `active` device signs nothing but the transition that completes the activation, and a client that authenticates in that time stays inactive; joining an existing hosted session after the freeze ends still requires fresh approval.
24. A device transition is a `DEVICE-TRANSITION` signed by both devices and bound to the completed sync. It starts no key epoch and forces no `REKEY`; non-terminal BondChains learn of it through `DEVICE-SUCCEED` before the new device's first record.
25. Hosted clients' concurrent actions are applied in one order by the hosted device with last-write-wins, each `action_id` is applied and signed at most once, and an action that no longer applies is refused with the current state.
26. The hosted device key and the per-Bond state key are created on the operator's server and never leave it; hosted clients hold no key, and the signing service exports none.

<!-- © 2026 aiaiaiai · aiaiaiai.org -->
