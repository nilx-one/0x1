# TODO: Matrix, Memory, and City Encounters

**Status:** product proposal, not a protocol amendment, enabled feature, or release approval.

## What already exists

| Contract | Already covered | This proposal adds |
| --- | --- | --- |
| [Offers and Matrix Engine](../08-offers-and-matrix-engine.md) | A local human Bond `matr.ix`, typed negotiation, authority, and ranking constraints | A separate way for Core to offer places or introductions before any interaction |
| [Avaia Evolution](../04-avaia-evolution.md) and [Local-first intelligence](avaia-distributed-intelligence.md) | Replaceable runtimes, owner-versus-Avaia preferences, and permission-gated remote inference | A concrete Web-to-Telegram flow and the decision to retain a typed fragment rather than a whole response |
| [City exploration](city-exploration-and-avaia.md), [location](../12-bond-location-state.md), and [catalog](../12-world-content-catalog.md) | Authorized location inputs, virtual versus physical participation, sourced places, and voluntary introductions | Local evidence for a favorite-place hypothesis, and a first encounter experiment |
| [Business Bonds](../13-business-bonds-and-presence.md), [economics](../10-economics-and-payments.md), [orb rarity](rarity-coefficient.md), and [seeds wallet](authoritative-seeds-wallet.md) | Business authority, economic boundaries, eligible progression, and wallet ownership | A proposed real venue promotion, a seeds offer, and optional later checkout |

## Matrix first; Avaia is optional

The product premise is **0 and 1: oneself and a second participant**. City discoveries give two people a reason to talk; contact is a core use of the product, not an incidental reward. The earlier Matrix idea was an engine available across clients, with a Bond-scoped view of permitted information, not a central observer of everyone. Shared Core logic could produce a suggestion that the client shows as a map card, a feed item, or an opt-in notification. Avaia is a separate AI Bond and can also present or participate, but every suggestion need not be from her. Do not redefine the existing negotiation engine or make adoption of an AI model a prerequisite for this path.

## Compute, context, and memory

- [ ] Separate model weights, temporary task or session context, durable Bond or Avaia memory, product/project knowledge, and user settings. Weights change through training, not because someone explained a park or project in the current chat. Keep owner preferences, Avaia's own tendencies, and personally configured rules distinguishable.
- [ ] Web path: download an eligible small model to the device and run inference locally through WebGPU/WebLLM where supported. A model of roughly 0.5B to a few billion parameters is an experiment, not a requirement. Give it bounded tasks such as classifying a request, drafting a question, or summarizing supplied facts; take place facts from the catalog. If the local model is insufficient, clarify or stop unless a separate remote policy permits a fallback.
- [ ] Telegram path: authenticate the hosted client and delegate the task to Core running in that runtime. Core selects allowed context and invokes a provider-neutral port if remote use is permitted. A server-side adapter calls an eligible provider such as Anthropic or OpenAI and returns a typed result. Telegram provenance is not blanket permission to transmit user data. Keep provider choice, limits and credentials outside the Core domain.
- [ ] Put durable product memory under the appropriate 0x1 product-data boundary, with authorized cross-client sync; do not turn Identity into a generic knowledge store. Identity still owns its existing account, authentication and wallet contracts. A model swap does not create another Avaia. Sending context for inference, provider retention and model training are separate questions; apply policy to each before forwarding context.
- [ ] Split output into user-visible text and typed proposals. A proposal carries a subject, source, observation time, and scope; a request to add a map marker is not a preference, and a catalog correction is not personal memory. Resolve a place to its canonical ID rather than trusting a generated coordinate. Apply separate authorization and validation for a marker, a confirmed preference update, and a catalog edit. Persist only the minimal authorized result, not the whole generated response as durable memory. Keep suggestions and facts distinct; allow viewing, correcting, and removing retained preferences.

## From a visit to a favorite

- [ ] Use consented, app-visible signals: sufficiently accurate location mapped to an existing place, visits on different days, dwell rather than a pass-through, and positive actions such as saving a place, requesting a return route, or explicitly confirming it. Respect live/manual/simulated provenance. Sparse samples are unknown, not proof of absence. A park-level fix is not a cafe visit; a visit is not a purchase; a purchase is not a favorite. Use a verified or user-reported purchase only if separately permitted.
- [ ] Start with rules, not an LLM or arbitrary scoring. Compute short-lived per-place evidence on the device where feasible, avoid collecting or sharing raw routes for this feature, and use conservative minimum evidence and a cooldown before asking. Tune thresholds using fixtures before rollout.
- [ ] Keep **observed**, **candidate**, and **confirmed** distinct. Example: repeat visits to Mariinsky Park → candidate → “Add this park to your favorites?” An explicit “this is my favorite park now” can update an authorized preference, preserving its provenance. Old observations can expire; they cannot silently erase or replace a preference the user confirmed.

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
2. **Remember:** one confirmed favorite and one marker request through separate typed paths. Test pass-through, inaccurate location, out-of-date evidence, explicit correction, model failure, and Web-to-hosted continuity without publishing a route.
3. **Connect:** one opt-in morning coffee occasion or one mutual introduction around a finding. Verify that declining is neutral and neither participant learns the other's private location or routine. Track accepted introductions and repeat voluntary visits, not simply push opens.
4. **Promote:** one documented seeds campaign without live funds to verify authorization, idempotency, cancellation, transparent totals, and accounting boundaries. Paid placement and live checkout are separately gated proposals, not dependencies for the first three slices.

<!-- © 2026 aiaiaiai · aiaiaiai.org -->
