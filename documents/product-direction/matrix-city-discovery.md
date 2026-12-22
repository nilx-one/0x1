# Matrix, Memory, and City Encounters

**Status:** product proposal, not a protocol amendment, enabled feature, or release approval.

## What already exists

| Contract | Already covered | This proposal adds |
| --- | --- | --- |
| [Offers and Matrix Engine](../08-offers-and-matrix-engine.md) | `matr.ix` decision, ranking, negotiation, exploration and well-being rules, implemented in Core | Suggestions of places or introductions before any interaction, and the interest artifacts that feed them |
| [Avaia Evolution](../04-avaia-evolution.md) and [Local-first intelligence](avaia-distributed-intelligence.md) | Evidence classes, owner-versus-Avaia preferences, replaceable runtimes, and permission-gated remote inference | A concrete Web-to-Telegram flow and the decision to retain a typed fragment rather than a whole response |
| [City exploration](city-exploration-and-avaia.md), [location](../12-bond-location-state.md), and [catalog](../12-world-content-catalog.md) | `live` and `manual` location provenance, virtual versus physical participation, sourced places, and voluntary introductions | Place-resolved visit evidence without routes, a favorite lifecycle, and a first encounter experiment |
| [Business Bonds](../13-business-bonds-and-presence.md), [economics](../10-economics-and-payments.md), [orb rarity](rarity-coefficient.md), and [seeds wallet](authoritative-seeds-wallet.md) | Business authority, economic boundaries, eligible progression, and wallet ownership | A proposed real venue promotion, a seeds offer, and optional later checkout |

## `matr.ix` is the social engine; Avaia is optional

The product premise is **0 and 1: oneself and a second participant**. City discoveries give two people a reason to talk; contact is a core use of the product, not an incidental reward.

`matr.ix` is the social component of the 0x1 engine. Its rules are versioned Core logic, identical for every client; they are not reimplemented per platform. It runs per Bond, on the device that holds that Bond's state. A browser, a Telegram Mini App and the Telegram bot chat are one hosted client: they keep no Bond state, share one `matr.ix` instance and one store on the Bond's [hosted device](../15-devices-and-recovery.md#hosted-device), and have nothing to sync between them. A native client runs Core locally and has its own instance and store on its native device. An instance sees only what its Bond is permitted to see, never another Bond's instance state, and there is no central observer of everyone. Running in a hosted runtime grants no authority that the owning contract does not define.

`matr.ix` can produce a suggestion that the client shows as a map card, a feed item, or an opt-in notification. Avaia is a separate AI Bond and can also present or participate, but every suggestion need not be from her. Do not redefine the existing negotiation contract or make adoption of an AI model a prerequisite for this path.

- [ ] The glossary and [Offers and Matrix Engine](../08-offers-and-matrix-engine.md) still call `matr.ix` a "local" engine. Clarify, in a separate pull request, that "local" means Bond-scoped (run for one Bond, on its hosted device or on a native device) rather than bound to the person's hardware.

## Compute, context, and memory

- [ ] Separate model weights, temporary task or session context, durable Bond or Avaia memory, product/project knowledge, and user settings. Weights change through training, not because someone explained a park or project in the current chat. Keep owner preferences, Avaia's own tendencies, and personally configured rules distinguishable.
- [ ] Web path: the browser may contribute compute, not a second Bond store. Download an eligible small model to the device and run inference locally through WebGPU/WebLLM where supported. A model of roughly 0.5B to a few billion parameters is an experiment, not a requirement. Give it bounded tasks such as classifying a request, drafting a question, or summarizing supplied facts; take place facts from the catalog. If the local model is insufficient, clarify or stop unless a separate remote policy permits a fallback.
- [ ] Telegram path: authenticate the hosted client and delegate the task to the same hosted Core that serves the browser. Core selects allowed context and invokes a provider-neutral port if remote use is permitted. A server-side adapter calls an eligible provider such as Anthropic or OpenAI and returns a typed result. Telegram provenance is not blanket permission to transmit user data. Keep provider choice, limits and credentials outside the Core domain.
- [ ] Put durable product memory under the appropriate 0x1 product-data boundary, held by the hosted device or by a native device; do not turn Identity into a generic knowledge store. Identity still owns its existing account, authentication and wallet contracts. A model swap does not create another Avaia. Sending context for inference, provider retention and model training are separate questions; apply policy to each before forwarding context.
- [ ] Split output into user-visible text and typed proposals. A proposal carries a subject, source, observation time, and scope; a request to add a map marker is not a preference, and a catalog correction is not personal memory. Resolve a place to its canonical ID rather than trusting a generated coordinate. Apply separate authorization and validation for a marker, a confirmed preference update, and a catalog edit. Persist only the minimal authorized result, not the whole generated response as durable memory. Keep suggestions and facts distinct; allow viewing, correcting, and removing retained preferences.

## Interest artifacts

`matr.ix` decides that a place, a venue, a Bond or an Avaia is a **favorite** or **potentially interesting** from a small set of stored artifacts. Each one answers who creates it, who reads it, and how it ends. None of them is a BondChain fact, a Relationship, a `map.registry` entry, or a catalog edit, and none is ever readable by the subject Bond or by any third party.

**Subject** is a canonical reference: a catalog place ID, a Business Bond or venue ID, a Bond, or an Avaia. A generated name or coordinate is never a subject.

| Artifact | Contents | Created by | Lives in | Ends |
| --- | --- | --- | --- | --- |
| **Visit episode** | Subject (place or venue), local day, dwell bucket (pass-through, short, long), location mode (`live` or `manual`), accuracy class. No coordinate, route or neighbouring samples. | The Bond's `matr.ix` instance, resolving an accepted location observation to a catalog place. | The store of the device that accepted the observation: the hosted store for any hosted client, or the native device's own store. | Deleted when the evidence window closes. |
| **Interaction signal** | Subject, signal kind, time, client. Kinds: save, open details, request a return route, share a finding, accept or decline a suggestion; for a Bond or Avaia, only interactions the owner took part in. | Core, when it executes the owner's command. Clients do not submit counters. | The same store as visit episodes. | Same window as visit episodes. |
| **Interest evidence** | One derived record per subject: distinct days, dwell distribution, signal counts by class, last observation, and a state of `observed`, `candidate` or `dismissed`. | `matr.ix`, recomputed from the two artifacts above. | The same store. Browser and Telegram use count together because they share the hosted store. | Decays and expires. Deleting it loses nothing authoritative. |
| **Prompt record** | Subject, when the owner was asked, outcome (`confirmed`, `declined`, `ignored`), and the time before asking again. | `matr.ix`, when it shows a question such as "Add this park to your favorites?" | The same store, so a question answered in Telegram is not asked again in the browser. | Expires after the cooldown. A decline suppresses the question but never lowers progression or ranking. |
| **Confirmed preference** | Subject, kind (`favorite`, `interested`, `not_interested`), source (a prompt, an explicit statement, or a correction), confirmation time, visibility (private by default). | Only the owner, by an explicit action. | Product data in the same store. | Removed only by the owner. Expired evidence never erases or replaces it. |
| **Interest projection** | Categories such as parks or coffee, derived from confirmed preferences and catalog categories. | `matr.ix`. | The same store; recomputable. | Recomputed when its inputs change. |

Moving any of these between the hosted device and a native device is not defined here. State crosses that boundary only in an [activation](../15-devices-and-recovery.md) sync, and adding interest artifacts to its payload is a separate protocol decision. Until then, each side keeps its own.

The lifecycle is **observed → candidate → asked → confirmed or dismissed**. Example: visits on different days with long dwell in Mariinsky Park make the subject a candidate; `matr.ix` asks once; "this is my favorite park now" creates a confirmed preference with its source. An explicit statement may skip the earlier stages.

- [ ] **Places and venues.** Count only consented, app-visible signals mapped to an existing place: visits on different days, dwell rather than a pass-through, and positive actions. Sparse samples are unknown, not proof of absence. A park-level fix is not a cafe visit; a visit is not a purchase; a purchase is not a favorite. Use a verified or user-reported purchase only if separately permitted.
- [ ] **Hosted clients.** Visit episodes come only from explicit `live` or `manual` submissions as defined for [Bond location state](../12-bond-location-state.md); there is no background tracking. The hosted `matr.ix` resolves the submission to a place and keeps only the episode. The submitted coordinate remains the Bond's current location under that contract and is not copied into interest artifacts.
- [ ] **Bonds and Avaia.** Evidence comes only from interactions the owner took part in: accepted shared activities, exchanged messages, completed interactions. Never use the other Bond's location, routine, or interactions with third parties. A potentially interesting Bond is a private owner-side bookmark. It is never disclosed to that Bond, does not imply consent or a relationship, and does not rank anyone's relationships. The owner's interest in an Avaia is not that Avaia's own preference; an Avaia's own tendencies stay under [Avaia Evolution](../04-avaia-evolution.md).
- [ ] **Rules before models.** Promote to candidate with deterministic rules, not an LLM or arbitrary scoring. A model may draft the question but cannot create an artifact. The minimum distinct days, dwell bucket, evidence window, decay and cooldown are open values; record them as such and tune them with fixtures before any implementation relies on them.
- [ ] **Owner control.** The owner can view each confirmed preference and the evidence summary behind a candidate, correct or remove them, and turn evidence collection off per subject kind. Turning it off deletes existing episodes and interaction signals for that kind.

## A reason to meet

- [ ] Support independent rhythms. Suggest a park to one Bond or coffee to another without inferring that partners avoid one another, deducing whom someone would rather date, or using a third party's private routine. If people independently opt into a shared walk, match their stated interests rather than exposing their histories.
- [ ] Test serendipity without falsely claiming a coincidence or disclosing live presence. Two people can independently opt into local introductions. Offer a public, real coffee window or a conversation about a shared finding with no names, routines, exact presence, or promise that a specific person will show up. If both choose a specific introduction, the appropriate interaction contract owns the subsequent reciprocal actions. A suggestion, a notification, a reward claim, and co-location do not establish a BondChain, consent, or a relationship.
- [ ] A venue hint or notification should have standalone value. Do not disguise a location-triggered rendezvous with a targeted person as a generic coffee tip. Notification controls and declining an introduction must not penalize progression.

## Business offer, seeds, and later settlement

- [ ] Present a useful, verified local Business Bond offer, first as a map card. The visitor discovers something, the business can receive a visit, and 0x1 can learn whether the experience is useful. Keep paid placement distinct from organic relevance; a venue's contribution or use of payment rails does not buy relationship ranking. A sponsored placement surface, if pursued, needs its own decision against the existing ranking and map contracts.
- [ ] Explore an opt-in campaign such as “coffee day”: the venue can offer a discount or a defined redemption funded under explicit terms. Show how many `seeds` are spent and the full cash total, if any, before confirmation. Reuse the authorized Identity wallet and Core rules; no client-side balance mutation, unbacked redemption, or implied exchange rate. Keep `exp`, `seeds`, `bnd`, and external settlement distinct.
- [ ] If actual checkout is later approved, assess 0xda-market as one possible provider, not an activation or a required owner of policy. Record merchant commission separately from any fee charged to the visitor; show the buyer's total up front and document merchant settlement, receipts, refunds, accounting and tax treatment before enabling it. Do not use in-game currency to conceal a sale, compensation, or tax obligation.

## Small delivery slices

1. **Discover:** one fixture park, three sourced or clearly labeled game findings, optional BBond card, and one reviewed `exp` path if already authorized. A fixture may calculate the proposed award but must not activate issuance. Check that the discovery is useful even without another participant.
2. **Remember:** one place carried through every interest artifact to a confirmed favorite, and one marker request through a separate typed path. Test pass-through, inaccurate location, out-of-date evidence, a declined prompt, explicit correction, disabling collection, model failure, and one shared result across browser and Telegram with no sync and no stored route.
3. **Connect:** one opt-in morning coffee occasion or one mutual introduction around a finding. Verify that declining is neutral and neither participant learns the other's private location or routine. Track accepted introductions and repeat voluntary visits, not simply push opens.
4. **Promote:** one documented seeds campaign without live funds to verify authorization, idempotency, cancellation, transparent totals, and accounting boundaries. Paid placement and live checkout are separately gated proposals, not dependencies for the first three slices.

<!-- © 2026 aiaiaiai · aiaiaiai.org -->
