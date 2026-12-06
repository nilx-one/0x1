# Protocol Constants and Open Questions

## Fixed v1 Interaction Constants

| Constant | Value |
|---|---|
| Explicit-introduction recipient reward | `+75 exp` |
| Explicit-introduction initiator reward | `50-75 exp` |
| First eligible message of the day | `190 exp` |
| CONTINUE assistant reward | `+100 exp` |
| CONTINUE relationship-level delta | `0` |
| CONTINUE recovering-user exp delta | `0` |
| Map anonymity threshold | `k >= 20` |
| Map aggregate decay | approximately 90 days |
| Map contribution limit | one per eligible pair per day |
| Proximity/map grid | H3 resolution 8 |
| Broadcast grid | H3 resolution 7 |
| Constant-rate envelope | 256 slots |
| Negotiation rounds | at most 2 |
| Exploration share | approximately one-third |
| Recovery code TTL | minutes |
| REC-REQ limit | one per counterpart per day |
| Live-device objection window | approximately one day |
| Activation request TTL | minutes |
| Broadcast key rotation | hourly |
| Silent intervention cadence | approximately weekly |
| Proximity check | `1 <-> 9` cells |

These are product-level protocol decisions unless a separate standard is explicitly named. Implementations MUST NOT silently tune them per user or market.

## Fixed BondChain Invariants

| Invariant | Value |
|---|---|
| Bonds per BondChain | exactly `2` |
| Bond participant type | human-controlled or artificial |
| Participant-type effect on BondChain primitive | none |
| BondChain boundary | causal interaction intent, not action type or participant type |
| Unilateral action | candidate only; not bilateral relationship truth |
| Terminal reopening | forbidden |
| Later semantic action after terminal state | new `bch` |
| Cross-BondChain reference | permitted without chain merge |
| Permanent relationship object | none; local/authorized projection only |
| `bond.chain` scope | one BondChain |

## Fixed Artificial Participant Invariants

| Invariant | Value |
|---|---|
| AI participant primitive | `Bond`; no separate primitive |
| Human commitment authority | remains human-authorized |
| AI autonomy over another Bond | forbidden without explicit delegated authority |
| Capability vs authority | independent |
| AI memory/runtime state as shared evidence | forbidden by default |
| Friendship/conflict/trust | derived relationship projection unless a narrower contract explicitly owns a shared fact |
| Work primitive | none; modeled through typed pairwise interactions |
| Current `sk_ack` as AI authority root | forbidden |
| Current `sk_bond` human semantics as implicit AI authority | forbidden |
| Current `map.registry` as live AI/Bond tracker | forbidden |
| Production autonomous AI signing profile | undefined / blocking |

These invariants are normative through the [Protocol Laws](00-protocol-laws.md), [BondChain Interaction Model](04-bondchain-interaction-model.md), and [AI Bonds](04-ai-bonds.md). They permit artificial participants at the ontology level without pretending that identity bootstrap, autonomous signing, custody, recovery, or concrete AI interaction schemas are already production-defined.

## Fixed Core Phase 0 Invariants

| Invariant | Value |
|---|---|
| Core contract version | `0.1.0` |
| Fixture corpus version | `0.1.0` |
| Production interaction registries | empty |
| Bond identifier | `bond_` plus 64 lowercase hexadecimal digits |
| BondChain identifier | `bch_` plus 64 lowercase hexadecimal digits |
| Establishment and terminality | orthogonal dimensions |
| JSON numeric tokens | forbidden at the binding boundary |
| Canonical bytes | RFC 8785 JCS over closed typed JSON |
| Fixture record digest | domain-separated SHA-256 |
| History synchronization | exact-prefix fast-forward only |
| Unknown input member or variant | fail closed |

These invariants are owned by [0x1 Core Client Contract v0](19-core-client-contract.md). They stabilize a portable test and binding boundary without enabling a production interaction or production cryptographic record profile.

## Fixed Creator Interaction Invariants

| Invariant | Value |
|---|---|
| Creator identity type | none; creator is a contextual Bond role |
| Ordinary Bond selling own authorized output | permitted by ontology; concrete sale contract still required |
| Creator status implies BBond | forbidden |
| Creator offer publication | unilateral public state; not BondChain truth |
| Donation semantics | voluntary pairwise value transfer without required economic consideration |
| Donation vs payment | distinct semantic interaction types |
| Donation settlement route | provider-agnostic |
| 0xda-market required for donation | no |
| Settlement provider as automatic third Bond | forbidden |
| Donation/purchase amount effect on `level` or rank | none |
| Creator projection implies physical location | forbidden |
| Current `map.registry` creator projection support | undefined / blocking for map publication |

These invariants are owned by [Creator Offers and Donations](10-creator-offers-and-donations.md) and the existing value, map, and business authority contracts.

## Fixed Presence Invariants

| Invariant | Value |
|---|---|
| Physical presences per cell | unbounded by protocol |
| Digital presences per active cell | exactly `1` |
| Physical-presence price | none |
| Physical-presence auction exposure | none |
| Automatic physical-to-digital conversion | forbidden |
| Same subject across cells | physical and digital rights remain independent |
| Map spend effect on depth or ranking | none |

## Draft BusinessPoint Product Parameters

| Parameter | Draft value |
|---|---|
| Business account verification | `unverified` / `verified`, recorded application outcome |
| Point verification | `draft` / `pending` / `verified` / `rejected` / `expired` / `withdrawn` |
| Point ID | owner BBond `pub_dress` at allocation + `UInt8` number (`0`–`255`); stable, no reassignment |
| Point public address | owning BBond current `pub_dress` + normalized settings description; same stable ID after edits |
| Point `isVerified` | derived Boolean; true exactly for `verification.status == verified` |
| Courier destination | the same BusinessPoint ID and record; no independent destination catalog |
| Pending claim deadline | exactly `72 hours` from server-accepted submission |
| Submission retry | idempotent; MUST NOT extend pending deadline |
| Public pending point | clearly unverified preparation preview; link to organization |
| Public verified point | application-verified listing; not `REG-ATTEST` |
| Verification procedure | intentionally unspecified; initial decision recorded manually |
| Notification targets | organization email and push where enabled |

These are draft product parameters, not new BondChain or presence-right primitives. Their normative ownership is [Business Bonds and Presence](13-business-bonds-and-presence.md).

The portable encoding of the composite point ID, point-address derivation and collision rules (including collisions with Bond addresses), and compatibility mapping for existing station/point IDs must be fixed in the Core implementation contract before rollout. Existing stored references must be preserved explicitly. No migration is authorized by this specification revision alone.

## Draft Map Parameters

| Parameter | Draft value |
|---|---|
| Cell activation threshold | `5-10` unique eligible pairs |
| Cell activity window `W` | TBD, trailing |
| Cell floor curve | TBD, derived from historical unique-pair activity |
| Visibility-band curve | TBD, derived from public cell activity |
| Registry observation validity | TBD per registry adapter |

## Draft Digital-Auction Constants

| Constant | Draft value |
|---|---|
| Minimum challenger step | `5%` of current base |
| Minimum holder defense | `5%` of challenger bid |
| Previous-holder transfer payout | prior base plus holder premium share |
| Split of excess above prior base | `4:1` 0x1 / previous holder |
| Previous-holder share of challenger premium | `20%` |
| 0x1 share of challenger premium | `80%` |
| Defense-payment recipient | `100%` 0x1 |
| Concurrent challenges per digital slot | `1` |

## Draft Spoken-Line Parameters

| Parameter | Draft value |
|---|---|
| Spoken text length | `1..=280` Unicode scalar values (fixed) |
| Earshot radius range | `1..=5000` m (fixed) |
| Default earshot radius | TBD per deployment; first deployment uses `500` m |
| Audible window | TBD per deployment; first deployment uses `10` minutes |
| `live` location freshness bound | TBD per deployment; first deployment uses `30` minutes |
| `spoken_at` clock-skew allowance | TBD per deployment; first deployment uses `60` s |
| Host-copy recipient bound | TBD per deployment; first deployment uses `100` |

## Open Questions

### Production BondChain Record Encoding

What exact signed and encrypted `bond.chain` record schema replaces the Phase 0 test-only fixture record for production interactions?

The contract must define:

- the complete closed plaintext validation envelope;
- encrypted payload framing and associated data;
- signature input bytes and authorization multiplicity;
- record hash input bytes and domain separation;
- first-record and epoch-transition rules;
- version negotiation and unknown-field behavior;
- canonical encoding across native Rust, WebAssembly, and UniFFI;
- migration behavior when the production wire contract changes.

The fixture hash in [0x1 Core Client Contract v0](19-core-client-contract.md) proves deterministic Phase 0 history behavior only. It MUST NOT be promoted into a production cryptographic record format by implementation convention.

This is implementation-blocking for Phase 1 production records, not for the Phase 0 fixture kernel.

### Creator Offer Contract

What signed public record represents a creator offer without turning it into a BondChain or business identity?

The contract must define:

- authorizing Bond and signature profile;
- offer identifier and versioning;
- product, work, performance, commission, access, or license kind;
- bounded public metadata and media integrity;
- price and currency when applicable;
- availability, stock, edition, capacity, time, and delivery constraints where applicable;
- update, pause, withdrawal, expiry, and fulfillment behavior;
- concurrent purchase behavior;
- visibility and privacy boundaries.

Completed BondChains MUST remain unchanged when an offer later changes or disappears.

This is implementation-blocking for creator commerce.

### Creator Purchase and Fulfillment

What exact pairwise interaction contract owns purchase, creator acceptance, payment, fulfillment, receipt, rejection, refund, cancellation, and dispute semantics?

The contract MUST distinguish settlement evidence from delivery evidence and MUST NOT infer receipt or satisfaction from payment alone unless that is explicitly the completion predicate for the interaction kind.

This is implementation-blocking for creator sales.

### Automatic Digital Purchase Completion (Unresolved)

The [BondChain Interaction Model](04-bondchain-interaction-model.md#completion-without-a-closing-authority)
permits the owning interaction contract to define completion from already
authorized actions and verifiable results **without a third signature**.
This does not change the current example requiring `RECEIVE` and does not
activate automatic completion for Special, Exclusive or any other SKU.

Before any digital-purchase interaction between a customer Bond and a seller
BBond or creator can use this route, its versioned contract MUST specify:

- what exact terms the buyer authorizes in advance (seller Bond, operation,
  product/SKU and immutable offer hash, asset/currency, price/quantity, expiry,
  and the authorized automatic-completion predicate);
- how the buyer's Bond signature and the business representative's distinct
  delegated/authorized signature are bound to their subjects and key epochs;
- the trusted origin, signed integrity, and idempotency of settlement and
  entitlement/asset-delivery evidence, separately from offer or order hashes;
- which participant action establishes reciprocity and which independent,
  validated evidence satisfies every terminal predicate; a product service's
  signed transport receipt MUST NOT silently stand in for a BBond signature;
- how current authority is established and revoked without making AIS a
  signatory or terminal-state arbiter, including how historical authorized
  records remain verifiable;
- timeout, duplicate delivery, dispute, refusal, cancellation, refund and
  failed/partial fulfillment outcomes, including whether a later dispute is
  a separate interaction rather than a rewrite of a terminal one;
- exact canonical signable record and result-proof encoding across Core
  runtimes, plus offline verification and fast-forward-only synchronization.

A `RECEIVE` action MUST NOT be synthesized when the applicable contract
requires an actual customer acknowledgement. To avoid that action, the
owning contract must explicitly adopt a *different* terminal predicate
supported by the customer's prior bounded authorization.

4x-ais remains the existing ecosystem identity and authorization authority.
A proposed Bond-key/representative attestation profile is not implemented
by merely declaring this design. The existing `hub.v1` relay authenticates
products and routes trusted operations; neither it nor AIS may persist or
arbitrate private BondChain relationship history.

This open work blocks **automatic BondChain completion for digital
purchases**, not independently authorized order placement, domain-level
settlement or entitlement issuance under their existing product contracts.

### Donation Contract

What exact pairwise interaction contract owns voluntary donation?

The contract must define:

- donation intent and amount;
- accepted asset and settlement route constraints;
- receiver acceptance or bounded pre-authorization;
- settlement evidence;
- timeout, failure, reversal, and ambiguous settlement;
- privacy and public-display behavior;
- whether and when a completed donation contributes any non-monetary interaction outcome independent of amount.

Donation MUST remain semantically distinct from purchase, payment for obligation, friendship, endorsement, and relationship depth.

0xda-market may be one settlement adapter, including a fee-free route, but it MUST NOT become required for the protocol meaning of donation.

This is implementation-blocking for donations.

### Creator Geographic Projection

What public map contract allows a Bond to place an authored offer, work, or performance at a geographic point without claiming that the Bond is physically there?

The contract must define:

- projection authority and signature;
- cell and point placement rules;
- lifecycle and expiry;
- visibility and collision behavior;
- privacy boundaries;
- moderation and abuse handling;
- remote performance time windows;
- distinction from registry-backed physical presence and `SLOT-DIGITAL`;
- whether placement requires an active cell or another eligibility predicate.

The solution MUST preserve:

```text
Bond physical location
!= creator offer placement
!= interaction location
```

The current `map.registry` MUST NOT silently publish creator projections before this contract is versioned.

This is implementation-blocking for creator map presence.

### Artificial Bond Identity Bootstrap

How does an artificial Bond obtain, prove, rotate, and continue identity without pretending that the current Stage 1 person/provider-backed registration flow already supports autonomous artificial subjects?

The contract must define:

- who or what creates the initial artificial subject;
- how the subject is bound to `pub_dress` or a future identity record;
- whether an artificial subject may self-bootstrap or requires an initiating sponsor/creator;
- how counterparties distinguish artificial authority profiles without treating classification as relationship truth;
- rotation, migration, deactivation, and replacement behavior;
- what survives runtime or provider replacement;
- whether any creator retains authority after bootstrap, and if so, exactly which authority.

The identity layer MUST NOT silently equate "created by a human" with "permanently controlled by that human" or "artificial" with "operator-owned".

This is implementation-blocking for persistent autonomous AI Bonds.

### Artificial Bond Authority Profile

What cryptographic and protocol authority profile allows an AI Bond to create its own commitment-bearing records?

At minimum the profile must define:

- authority root and subject binding;
- signing and key-agreement keys;
- custody and runtime isolation;
- capability and interaction scope;
- explicit delegation when acting for a human or another Bond;
- revocation and rotation;
- compromise detection and containment;
- recovery and unrecoverable-loss behavior;
- counterparty validation of the authority profile;
- behavior when the AI runtime, model provider, or execution environment changes.

The solution MUST NOT:

- promote `sk_ack` into autonomous Bond authority;
- reinterpret human-gated `sk_bond` as AI authority merely because software can invoke it;
- derive authority from model output, API access, credential possession, or apparent intelligence;
- allow delegated authority to exceed its source.

This is implementation-blocking for autonomous commitment-bearing AI interactions.

### AI-Capable Interaction Contracts

Which interaction contracts permit human-to-AI or AI-to-AI participation, and what exact reciprocal action, authority profile, timeout behavior, and terminal outcome belongs to each?

Candidate families include:

- messaging;
- friendship/introduction requests;
- work offers and task delivery;
- service requests;
- digital-asset delivery;
- AI-to-AI coordination.

The generic BondChain model is already fixed. Each AI-capable interaction still requires an explicit contract before production.

Friendship, conflict, trust, cooperation, employment, or loyalty MUST NOT be created as protocol truth merely by labeling an interaction. Any such longer-lived view remains a Relationship projection unless an owning contract defines a narrower shared fact.

### AI Asset Custody and Delivery

What asset contract allows an AI Bond to receive custody or transfer authority and prove delivery of a digital asset?

The contract must distinguish:

- request and intent;
- ownership where relevant;
- custody;
- delegated transfer authority;
- transfer attempt;
- externally verifiable transfer evidence;
- recipient acknowledgement or other completion proof;
- timeout, rejection, reversal, and ambiguous external settlement.

The design MUST NOT assume that every digital asset is `bnd`, cryptocurrency, or blockchain-native. External ledgers may provide evidence, but they do not define BondChain relationship truth.

This is implementation-blocking for autonomous asset delivery.

### AI World Presence and Privacy

If a future 0x1 world represents AI Bonds as walking, working, waiting, or being available at places, what state is local, pairwise, public, or operator-visible?

The contract must define:

- location precision and disclosure scope;
- who may publish or revoke presence;
- persistence and expiry;
- whether movement is simulated, asserted, or externally evidenced;
- how presence interacts with discovery without exposing private BondChain topology;
- how an AI becomes unavailable or invisible;
- how clients distinguish rendered world state from protocol truth.

The solution MUST NOT retrofit live per-Bond coordinates into the current `map.registry`, whose role remains aggregate activity and business-presence projection.

This is not implementation-blocking for the current map; it is blocking only for a future live participant/world-presence surface.

### Interaction Contract Registry

Which interaction contracts are enabled in v1, and what exact initiating action, reciprocal action, intermediate transitions, timeout behavior, terminal outcomes, and participant profiles belong to each?

At minimum the enabled current human-controlled contract set must make explicit the semantics for:

- messaging (`MESSAGE -> READ` where human read is the reciprocal event);
- purchases (`ORDER`, payment, business acceptance/fulfillment, receipt as applicable);
- creator purchases and donations once enabled;
- meetings or offers;
- proximity-backed business `ATTEST`;
- payment-only BondChains.

AI-capable variants are not implied by these current human contracts and are tracked separately above.

The Core `0.1.0` production registry is intentionally empty. Its test-only fixture contract proves kernel invariants but does not resolve or activate any item in this open question.

The [BondChain Interaction Model](04-bondchain-interaction-model.md) fixes the generic causal rules. Each enabled interaction kind still needs its own record schema and authority contract before production.

### Spoken Line Identity and Delivery

[Spoken Lines and Earshot](12-spoken-lines-and-earshot.md) fixes that one utterance has one opaque `id`, but not how a producer derives it from an utterance's origin. Until a derivation is fixed, no implementation may present its own as the protocol rule, and Core MUST NOT compute `id`.

Also open:

- whether and how a speaker may retract a line inside its audible window;
- whether a producer may learn an aggregate count of listeners reached, and under what minimum-count protection;
- whether a listener may mute a speaker or all spoken lines, and whether that is local state only;
- rate limits per speaker;
- whether artificial Bonds may speak, which requires an AI-capable authority profile first;
- whether spoken lines should later fold into a broadcast class of [Proximity, Relay, and Broadcast](11-proximity-relay-and-broadcast.md).

Any answer that widens the permitted speakers, the radius range, or what hearing discloses is a revision of the spoken-line contract, not a deployment setting.

### World Content Catalog

The [World Content Catalog](12-world-content-catalog.md) is a proposed contract. Still open:

- Server placement: a dedicated world-catalog store or service, or an isolated module on existing infrastructure. Either way it never shares private Bond state.
- Editorial authority: who authors and reviews public descriptions, and which sources satisfy the provenance rules.
- Identifier binding: which normalized landmark identifiers map onto catalog identifiers. The initial binding is the explicit `kyiv.motherland` entry only.
- Narration input: the reviewed Web model-input contract that admits curated facts to narration without broadening the current decision menu.

### Relationship Projection and `level`

How should clients deterministically aggregate eligible `level_delta` contributions across independently terminal BondChains between the same two Bonds without creating a new synchronized permanent relationship log?

The solution MUST:

- reject duplicate contribution replay;
- remain derivable from authorized BondChain histories;
- tolerate histories arriving in different orders where possible;
- avoid an operator-owned pair index or social graph;
- preserve the rule that unilateral or non-eligible BondChains contribute nothing;
- avoid treating AI model inference, personality, memory, runtime state, payment amount, or donation amount as earned relationship depth.

This is implementation-blocking for durable relationship-level economics.

### Privacy-Preserving Cell Activation

How can the protocol prove unique eligible pair contributions over a trailing window without retaining stable pair identifiers, `bch_id` values, or creating an operator-visible social graph?

This is implementation-blocking. Raw action volume is not an acceptable substitute.

### Registry Adapters

Which public business registries are supported first, how are addresses normalized, and how does each adapter publish:

- registry namespace;
- source-record version;
- cell mapping;
- validity window;
- correction and revocation behavior?

The Ukrainian Unified State Register is a motivating example, not a universal schema.

### Registry-Oracle Governance

How are oracle versions published, keys rotated, and incorrect observations corrected without granting discretionary control over physical-presence recipients?

### Business Bond Authority

How does a business authorize, replace, and revoke human representatives for a business-scoped Bond without turning the operator into a custodial account authority?

Existing BondChains retain their already authorized history. The contract must define which non-terminal interactions a successor representative may continue and under which key transition.

AI Bond support does not answer whether a business may appoint an artificial representative. That requires an explicit business-authority revision rather than inference from the generic Bond ontology.

### Physical Marker Geometry

What evidence permits an entrance-point adjustment when the registered address resolves correctly but the default geocoder point is operationally wrong?

### Digital-Presence Key Lifecycle

`sk_presence` is slot-scoped and human-gated. Rotation, device migration, representative replacement, and unrecoverable loss require an explicit contract.

### Defense Window

How long may a holder settle `CLAIM-DEFEND` after a funded challenge opens?

### Cooldown

Should every digital slot use one cooldown or a deterministic function of settled base?

### Same-Cell Dual Representation

A business may have both physical and digital products in one cell. The protocol permits both rights; the client still needs a deterministic rule for whether to render two markers or one combined business surface.

### Renderer Camera Coordination

**Status:** stub; unresolved implementation architecture.

**Scope:** client-side synchronization between `MapRenderer` and `World3DRenderer` for camera transforms and frame timing.

**Open:** ownership, update direction, transform shape, frame lifecycle, recovery/fallback behavior, and versioning. These mechanics are intentionally not specified here.

**Boundary:** synchronization is presentation-only and MUST NOT make either renderer authoritative for shared world state. `MapRenderer` and `World3DRenderer` remain separate presentation ports over versioned Core projections as defined by [0x1 Core and Client Architecture](18-core-and-client-architecture.md).

**Blocks:** only composed map-plus-custom-3D rendering that requires synchronized camera/frame behavior; not the current map or either renderer in isolation.

When this work becomes implementation-active, this stub MUST be replaced by or linked to a dedicated versioned implementation contract rather than expanded ad hoc across client code.

### Broadcast Routing

Should a broadcast reach every eligible client in an H3 resolution 7 cell, or only clients within `N` edges of the sender's local relationship projection?

Any graph-bounded implementation MUST remain local or privacy-preserving and MUST NOT create an operator-visible Bond graph.

### Veto Visibility

Should the product show a monthly count of suppressed proposals without exposing reasons?

### Flex Granularity

The protocol fixes the visibility rule—buckets and concession direction may be visible while the exact boundary remains private—but does not yet fix bucket sizes.

### Observed Event Schema

Observed events are local, optional, ephemeral, non-rewarding, and never export coordinates. Their exact fields, retention window, and granularity remain undefined.

AI memory or runtime observations follow the same evidence boundary by default: local state does not become shared evidence without a separately authorized record contract.

### Hosted Device and Device Transitions

[Devices and Recovery](15-devices-and-recovery.md#hosted-device) fixes that a Bond keeps one key per device, that keys never move, and that one operator-run hosted device serves all of its hosted clients, which are active together. It leaves open:

- the record that moves signing authority between a person's own devices, distinct from `DEVICE-REVOKE`, and its fields. [Device Transition](15-devices-and-recovery.md#device-transition) proposes `DEVICE-TRANSITION`; it stays open until the owner accepts it;
- whether each such transition starts a new key epoch for every non-terminal BondChain, and so needs a `REKEY` each time, or whether an identity-level key anchors BondChain key epochs so that a device transition leaves them unchanged. The same section proposes neither: a transition starts no epoch and a pairwise `DEVICE-SUCCEED` carries it into each non-terminal BondChain; the cryptography contract's epoch rule, the lifecycle record list and the bound on a succession chain follow once it is accepted;
- how the operator isolates hosted device keys and limits its own access to them;
- the lifecycle of the per-Bond key that encrypts a hosted device's state;
- how the hosted device relates to the Stage 1 server state that exists before native identity keys do;
- the conflict rules for actions that several hosted clients submit concurrently: ordering, idempotency keys, and what a client sees when another hosted client's action changed the state first.

## Change Control

The Bond/BondChain ontology defined by the Protocol Laws, [BondChain Interaction Model](04-bondchain-interaction-model.md), [AI Bonds](04-ai-bonds.md), and [Creator Offers and Donations](10-creator-offers-and-donations.md) is normative.

The exact enabled interaction-contract schemas, creator offer and purchase contracts, donation contract, creator map projection, autonomous AI authority profile, artificial identity bootstrap, AI asset custody, future AI world presence, spoken-line identity and delivery, relationship-level aggregation, map activation, business authority, registry-oracle behavior, digital-presence key lifecycle, renderer camera coordination, and auction timing remain draft or open as listed above.

Any change to Bond/BondChain meaning, participant types, causal boundaries, subject authority, autonomy, delegation, ownership, persistence, recovery, signature requirements, plaintext boundaries, presence classes, creator projection classes, or settlement requires an explicit protocol-version change.

<!-- © 2026 aiaiaiai · aiaiaiai.org -->
