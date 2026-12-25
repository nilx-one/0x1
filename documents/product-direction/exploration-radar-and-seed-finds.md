# Exploration Radar, Cell Energy, and Seed Finds

**Status:** non-normative product direction and implementation TODO, discussed 2026-12-25. No new runtime capability, currency issuance, drop probability, subscription entitlement, or protocol revision is activated by this document. Numbers below are balancing candidates unless explicitly identified as an existing contract.

## Purpose

Make a short visit to 0x1 rewarding even without loading a graphical map: open a neighboring fog cell, discover a signal, approach it, inspect the find, choose whether to collect it, and return later after resting. The text client should reach full capability parity with cell exploration in Web; neither client gets extra claims or a separate economy. This is a discovery loop rather than an obligation to check a timer. Players can miss a session without losing earned progress or needing to buy a chance to recover it.

Profession-based work remains the intended predictable income source. Exploration can provide modest additional in-game income before professions are fully delivered.

## Current contracts versus proposed changes

| Existing source of truth | Current documented behavior | Proposed direction |
| --- | --- | --- |
| [Core Avaia proximity](https://github.com/nilx-one/core/blob/master/docs/avaia-proximity.md) | Distance is the observed Bond–Avaia distance. Reveal duration is 1–10 minutes; new work blocks at 5,000 m and is restored below 4,500 m with hysteresis. Artifact count affects duration. | Replace the hard distance-only reveal cutoff with slower distance-scaled reveal, subject to a separate reviewed capability revision. |
| [Core Avaia life](https://github.com/nilx-one/core/blob/master/docs/avaia-life.md) | Energy, hunger, return-home and recovery already exist; movement and study have costs. | Establish a finite cell-exploration energy budget with meaningful recovery and explicitly resolve its relation to existing needs. |
| [Core orb spills](https://github.com/nilx-one/core/blob/master/docs/orb-spills.md) | Five Common cell-centre orbs plus five per landmark; rated spills are versioned. Cell-orb pickup reach is 15 m inclusive; find trail orbs use the separate strict 15 m rule. | Preserve existing orbs, their identity, XP, range and claims. Add distinct optional money and item finds, not a replacement for historical orb rewards. |
| [Core find items](https://github.com/nilx-one/core/blob/master/docs/find-items.md), [find attestation](https://github.com/nilx-one/core/blob/master/docs/find-attestation.md), [economy](https://github.com/nilx-one/core/blob/master/docs/economy.md) | Existing find catalog already includes 15 Seeds small change; selling attested objects also credits the Identity wallet. Item pickup respects rarity preference and grid fit. | New versioned five-tier money pickup schedule, spatial discovery and an explicit inspect/pickup path in Telegram. Do not reprice legacy finds. |
| [xPing flight loot](xping-flight-loot.md) | Flight collectible and currency categories are proposed, with their own path geometry and trial budget. | Reuse the money-drop category and wallet claim semantics with flight-specific detection; do not change existing flight visibility/collision or gift-balloon rules. |

Documentation of an implementation is not evidence that the feature has been deployed or is available on a particular client.

## Cell opening: distance and time

- The selected neighboring cell is identified by the existing cell system, not by the button index or camera position. An eligible reveal request uses the correct actor, accepted world position, runtime capability, cell identity and artifact count.
- Keep the near reveal fast. At increasing Bond–Avaia distances, lengthen the time rather than rejecting a reveal solely because of distance. A distant Avaia exploring another city (for example, Saint Petersburg while the human Bond is in Kyiv) could need about an hour per cell. This is a tuning target, not a travel-time estimate.
- A candidate monotonic formula is `duration = min(cap, near_base + distance_term(distance_m) + artifact_term(distance_m, artifact_count))`. Start from the existing Core duration and artifact-count semantics; define continuous or piecewise-linear distance anchors, integer rounding and the proposed ceiling (about 60 minutes) in a versioned Core policy. A near baseline of 1–5 minutes is a candidate range; the current documented near baseline is 1 minute. Do not reset progress, accelerate a completed reveal, or add a discontinuity at the old 5 km boundary. The exact curve, crossing behavior for an already running job, and whether distance is fixed at start or sampled during active progress need a decision and tests.
- Removing the distance-only cutoff must not bypass observer-gated execution, active client authorization, return-home priority, unknown position failures, cancellation, or existing restrictions unrelated to distance. Core should compute a remaining duration from accepted progress. Closing Telegram or switching clients cannot invent movement, reveal work, or a claim. Use the hosted Core session where supported; preserve the current MANUAL/SPECTATE/OFFLINE semantics until separately revised.
- Opening a cell reveals existing orbs and eligible finds at their world positions. It does not relocate them next to the player or award them merely because the timer expired.

## Exploration energy and pacing

The player should not be able to reveal cells continuously without resting. One candidate balance:

| Parameter | Illustrative value |
| --- | ---: |
| Full exploration budget | 100% |
| Charge per successful accepted reveal start | 12.5% |
| Three reveals | 37.5% (approximately 40%) |
| Recharge while eligible to rest | 10 percentage points per hour |
| Recovery from a three-reveal charge | 3 h 45 min |
| Full recovery from empty | 10 h |

Charge/reserve once on an accepted start; concurrent requests, retries and client switching must not double-charge or exceed the available budget. Define cancellation, pause, reserved energy, refunds, and what counts as rest before implementation. If not enough energy, present the amount and the next eligible time. Do not take XP or confiscate items for missing a timer. A full budget is a cap on accumulation, not a requirement to spend.

Core already has Avaia needs and home-based recovery (and xPing has independent engine energy). Do not silently replace them or charge the same activity twice. Decide whether exploration is a sub-budget of Avaia's existing energy or a separate explicitly named allowance, and reconcile exhaustion/return-home behavior. Any wall-clock rest credit requires an explicit versioned recovery transition; it does not imply offline movement or completed jobs. Verify the authoritative clock, restart and cross-client behavior.

## Rewards: different categories, same world

| Rarity | Proposed direct money pickup (Seeds ₴€£) | Radar accent |
| --- | ---: | --- |
| Common | 10 | Gray |
| Uncommon | 30 | Cyan |
| Rare | 50 | Blue |
| Special | 100 | Violet |
| Exclusive | 150 | Gold |

The five-tier names and colors follow [rarity direction](five-tier-rarity-economy.md). The new money amounts are **direct currency pickups**, not the rarity-priced resale table of 10/40/160/640/2,560, not XP, and not a replacement for the legacy small-change value. Existing claims retain their original version and value. A money pickup credits the human Bond's Identity wallet once, including when the owned Avaia is its permitted finder; Avaia does not gain a second wallet. Money does not occupy a grid square. Keep the product currency distinct from fiat, subscriptions and `bnd`.

Three proposed discovery sources use the same money category and claim validation:
1. A chance find along actual eligible walking/movement.
2. A chance find along actual eligible xPing flight.
3. A chance find generated for an eligible opened cell, placed within that cell under valid world geometry.

Not every trial produces money. The spawn trial, its rarity, its actual pickup, and the wallet credit are separate facts. A cell may contain XP orbs, a craftable consumable, a craft fragment, a collectible, money, or combinations under the catalog. Prefer a meaningful craft/use for ordinary objects rather than multiplying XP or currency indiscriminately. Do not guarantee a full rare item every few cells. Optionally, a reviewed pity rule could guarantee a find or fragment after a configurable number of unique eligible empty reveals (illustrative: five empty cells, sixth has a find); define which category counts, reset and expiry behavior, and avoid giving a new pity entitlement on relogin. This remains an open design choice.

Use a shared, bounded issuance policy across all three sources. Core and the existing authoritative claim/wallet services own versioned trial weights, eligible movement/distance, drop identifiers, the accounting budget, collision/reach validation and replay protection; a client cannot mint currency by presenting a spawn. Keep source-specific eligibility and drop probabilities separate. Set actual odds, time/distance budgets, currency sinks, expected Seeds per active hour and entitlement rules only after simulation and review. Reconcile the existing five-tier entitlement proposal rather than silently granting or withdrawing Special/Exclusive eligibility. Do not sell random attempts, paid rerolls or using real money as the condition for a lucky cash return. Proposed amounts are not exchange rates or cash-out promises. Cap economy issuance without time-pressure nudges.

## Moving radar: eight sectors and a centre control

The radar is a relative view of real in-game world positions, not a grid of eight independently re-rolled loot boxes. It is anchored to the currently selected and authorized exploring character (Bond in MANUAL, or the permitted Avaia view/action in SPECTATE), explicitly labeled. Centre is the observer; north is up, east is right. Camera, manual map panning and GPS jitter do not move a find or count as qualifying travel. The radar is private to the authorized player. Physical, manual and simulated positions remain distinct.

```text
 NW   N   NE
 W   [⌨]  E
 SW   S   SE
```

The eight buttons represent sectors, not necessarily the eight geometrically adjacent fog cell IDs. In cell-opening mode a button maps through the Core projection to an actual eligible neighboring cell; in radar mode it shows the nearest eligible signal in its sector within range. If a sector contains multiple signals, select nearest by authoritative distance, using stable spawn ID as tie-breaker. An optional detail/list view can show other candidates always subject to the same disclosure range. Do not overwrite a selected target because the radar updates. Tapping a far signal shows direction and guidance; it does not teleport the character or claim a pickup. Movement uses existing authorized route/spectate operations; signal changes follow actual accepted position.

| Relative distance | Proposed view |
| --- | --- |
| Within roughly 30 m, but outside inspection distance | Direction and rarity only, e.g. NW · Uncommon |
| Within roughly 15 m | Reveal exact item identity or money amount and eligibility, and optionally whether it fits a known local recipe |
| Within the owning pickup reach | Allow explicit pickup; consult existing Core validators. Orb reach is already 15 m, with the documented inclusive/strict distinction. A tighter item-specific range is an open tuning decision. |
| Outside radar radius | No signal; remove it from the view rather than moving its world position |

For example: a find 25 m northwest becomes west when the character moves north, then southwest, then disappears from the radar once outside range. Its fixed world position and stable identity do not change. An opened cell whose finds are farther than detection radius can show an approximate direction to its known region or a route hint, not disclose hidden item details or place rewards around the observer. Use honest unknown/unavailable states when no valid coordinate or latest projection exists; avoid UI oscillation near range boundaries.

## Telegram interaction

Prefer a three-by-three **Reply Keyboard** during normal radar play, replacing the phone's normal keyboard; the centre button toggles out of play to ordinary text input. A manual command is expected to be uncommon. Button captions are compact, localized, and not color-only; use direction, rarity or availability. A separate status panel can show active actor, cell-opening/timer state, remaining energy, and action outcome. It should expose both inspect and explicit pickup and support skip/back without opening a Mini App. When the user presses the centre keyboard button, hide the custom keyboard and accept normal text/commands; **automatically restore the radar after the command is processed**, including a supported command error, if the user is still signed in, play is available and they have not explicitly exited radar mode. Dedicated login, confirmation or text-entry flows keep their necessary keyboard until terminal/cancelled. An explicit radar command/button reopens it if needed.

Telegram `ReplyKeyboardMarkup` is not `InlineKeyboardMarkup`: the former occupies the native keyboard area and is sent with a bot message, while message editing supports inline keyboards. Prototype the native show/hide toggle and update behavior on real iPhone Telegram; coalesce meaningful sector changes, avoid a message storm and honor rate limits. Reuse the current single-message panel for detail/confirmation where possible; if updating the reply keyboard requires a new message, use minimal accepted refreshes and clean up only observed, deletable UI messages. Do not promise a native keyboard toggle API or continuous per-frame refresh. Inline keyboard fallback remains available if the reply-keyboard approach cannot meet UX expectations.

Use chat-local state for presentation only. The underlying world, reveal jobs, energy, inventory and award status remain the same state and commands used by Web and native clients. Read [Text-first Clients and Telegram Topics](text-first-telegram-topics.md), [Messenger Bot Client Architecture](messenger-bot-client-architecture.md), [Core and Client Architecture](../18-core-and-client-architecture.md) and [hosted session handoff](../15-telegram-browser-session-handoff.md). The bot uses authenticated, typed Core requests and stable ids/revisions rather than a cell number embedded in a button. An expired/stale button refreshes the view instead of acting on a new target, and provider retries do not perform a second write. Login/recovery, inactive or revoked client, unknown state, insufficient energy and out-of-range outcomes remain explicit.

## Inventory, crafting and pickup

- A visible rarity is not a pickup command. At inspection distance the player can decide whether to approach/collect a particular catalog item. A Common or Uncommon ingredient can be more useful than Rare if a recipe needs it now. Rarity threshold/preferences are independent from actual value to the player; reuse the existing selector with version compatibility.
- Keep the current holder-specific pocket, backpack and bag geometry and item dimensions from [carrying inventory](inventory-carrying-and-loss.md). Show whether there is capacity or the reason for rejection. A full inventory does not prevent wallet-only money pickup; an item that does not fit stays where it was, without automatic discard, swap, pickup or XP duplication. Player can leave it or arrange inventory and try again, subject to the owning lifetime. Do not invent a completed craft or retroactively grant an item.
- Where the Core contract presently auto-collects permitted finds, explicitly decide how request/confirm/decline interacts with existing pickup settings; text client must not silently change the global preference. Preserve sighting XP as separate from item or money award per the existing contract.
- Core selects catalog identity, rarity, source, range and allowed transition. Service-backed issuance, immutable receipt, idempotent wallet credit and authorized inventory updates must agree across Telegram/Web/native. Reopening a cell, route replay, position spoofing, repeated button, display update, timer retry, reconnect or simultaneous clients cannot re-roll a claimable find or grant twice. Preserve actual signed/provenance state; no relationship depth or BondChain is created by a solo find, reveal, craft, simulated location or UI signal.

## Delivery and acceptance

1. **Baseline parity:** enumerate and expose the existing Core cell/open/progress/orb/find/inspect/pickup, rarity selection and wallet projections in the authorized text client, using the existing mechanics. A private chat can inspect and continue the same jobs as Web without loading a map.
2. **Radar:** ship a read-only sector projection and keyboard prototype, then authorized approach/inspect/pickup. Verify NW → W → SW → hidden for a fixed find, nearest-per-sector selection and tie breaks, boundary 30/15/actual reach, several candidates, stale callbacks, restored keyboard after a manual command, and no location leak in groups. Verify real iPhone presentation separately from API success.
3. **Cell pacing:** introduce the reviewed distance curve, shared energy recovery, pause/restart and cancellation policy behind a versioned compatibility boundary. Test close/far endpoints, old 4,500/5,000 m boundaries, artifact counts, monotonic durations, energy reservations, 3-cell example, eligibility failures, multiple clients and clock errors.
4. **Money/item finds:** version catalog and drop/claim tables, test direct 10/30/50/100/150 payouts distinct from resale and legacy 15, full inventory versus wallet-only pickup, Uncommon crafting ingredient, duplicate/retry and simultaneous claims, walking/flight/cell isolation and a shared budget. Simulate expected issuance and approved sinks before activating. Confirm existing orb and legacy artifacts still resolve correctly.

No implementation, launch, migration or deployment approval is implied. Keep the Core transition contract the same across clients and the numerical balance proposals revisable until explicitly approved.

<!-- © 2026 aiaiaiai · aiaiaiai.org -->
