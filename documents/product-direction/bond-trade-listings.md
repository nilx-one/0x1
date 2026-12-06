# Bond trade listings

**Status:** product direction, non-normative. This proposal describes trade across 0x1 clients, with the Telegram group flow as its first detailed example.

## Purpose

A Bond can list items from its inventory for other Bonds to discover, buy for seeds, or propose an exchange for. A new listing can give someone a reason to browse the seller’s other offers, reply in a city group, or return to a familiar spot on the map. For example, a rare record might bring a collector to the seller’s listings, where they find another record they have been looking for.

## Shared trade flow

1. The authenticated seller opens their own inventory, chooses an eligible item, and confirms the listing. A fixed-price listing includes a price in seeds.
2. After publication is confirmed, the item appears in the seller’s public trade inventory, which contains all of that Bond’s currently active listings. Unlisted items stay private. Web, the map, and messenger clients use the same active listings.
3. The public trade inventory is sorted by publication time, newest first. Core assigns the publication time when it confirms the listing, never a client, and breaks ties by the Core-assigned listing id. What counts as the original time for a re-priced or re-listed item is open. Rarity and the listing that led the viewer there do not affect order. A newer listing moves above an older listing even when the older item is Exclusive.
4. The buyer opens an item to see its terms, then explicitly chooses to buy or make an exchange offer. Sold and withdrawn listings leave the public inventory. An old announcement still opens the seller’s current listings, with an empty state when none are active.

Core owns item eligibility, listing state and order, and the rules for completing a trade. Clients initiate actions and display the resulting state. Any client can link directly to the same seller’s public trade inventory. The listing and its announcement are unilateral. A trade requires the other Bond’s action under an interaction contract that does not exist yet (see Open Questions) and is recorded in one BondChain between the seller and the buyer upon completion. Browsing, a group reply, or an unaccepted offer does not complete a trade.

## Telegram group example

1. In the city group «0x1 • Kyiv», the seller sends `/trade@nilxone_bot`. The bot answers with a deep link or button into the seller’s private chat or Mini App, where the seller browses eligible items and chooses what to list using the same Core permissions. Nothing about eligible items is posted in the group; the group sees only the announcement, and only after publication is confirmed. The surrounding rules (addressed commands only, privacy mode retained, identity bound through the Identity Service) are in [Text-first Clients and Telegram Topics](text-first-telegram-topics.md).
2. For an Exclusive Skryabin record listed by the Bond with the handle `0x0skai`, the group sees exactly one line of message text and one button. The line is gender-neutral, for example:

   > 0x0skai: у продажу Exclusive платівка

   The handle is the Bond’s own handle and never a Telegram display name or group title. The item noun comes from a per-category localized form in the catalog and is not concatenated from strings.

   **Button:** «Подивитися»

   Item name, price, and terms appear in the trade interface. The announcement is an ordinary group message visible to the group.
3. «Подивитися» opens the complete public trade inventory of `0x0skai`. The Exclusive Skryabin record is first because it is the newest listing at that moment. If `0x0skai` lists another record before someone opens the announcement, that newer listing is first.

## Open Questions

These stay open until a contract or owner decision settles them:

- The Bond-to-Bond purchase and exchange contract. `04-bondchain-interaction-model.md` has a purchase example and no peer trade contract; the seeds wallet has no credit provenance for a peer seller; whose action completes a fixed-price purchase is undefined.
- What a listing does to an item: whether a listed item is reserved against a second listing, a drop or a move, whether it stays at loss risk, and whether a lost item withdraws its listing atomically and visibly to the seller. Who may withdraw, re-price or invalidate a listing.
- The read audience of a public trade inventory: any authenticated Bond, anyone with the link, or unauthenticated Web, and whether a seller can limit it. It publishes holdings, so it follows minimal disclosure.
- Pagination, a per-seller listing and announcement cap and rate, and price bounds against the resale values in the rarity economy.
- Whether a listing is a Creator offer, which the glossary already defines, or needs its own glossary term.

## Related Documents

- [Carrying Inventory, Containers, and Item Loss](inventory-carrying-and-loss.md)
- [City Exploration and Avaia Participation](city-exploration-and-avaia.md)
- [Text-first Clients and Telegram Topics](text-first-telegram-topics.md)
- [BondChain Interaction Model](../04-bondchain-interaction-model.md)
- [0x1 Core and Client Architecture](../18-core-and-client-architecture.md)
