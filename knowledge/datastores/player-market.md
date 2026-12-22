---
title: Player market listings (unverified)
topic: datastores/player-market
scope: generic
source: community-lesson
tags: market trading listing auction buy sell player shop updateasync memorystore datastore race duplicate purchase seller payout
---
# Player market listings

The `UpdateAsync` behaviour below is from the Roblox docs. The market design is an unverified tip from outside reading, not tested by us.

**The risk.** Buyers on several servers can try to buy one listing at the same moment, and a MemoryStore index can still show listings that are already sold.

- **One saved record per listing** (one DataStore key per listing id) holds the seller, item, price and a state: open, sold, paid. It is the only source of truth.
- **Change the state only inside `UpdateAsync`.** If the record is still open, the callback returns it marked sold with the buyer's id. If not, it returns the record unchanged. When another server writes first, Roblox runs the callback again on the new value, so a second buyer sees "sold". Keep the callback free of side effects, because it can run more than once.
- **Decide from the record you get back.** The buyer won only if the returned record names them.
- **MemoryStore is for browsing only.** Use it as a fast list to show, never to decide who owns a listing.
- **Pay sellers from the record.** Check their sold listings when they join and on a timer, so a missed cross-server message never loses money. Move sold to paid the same way, so each listing pays once.

Test with two servers buying the same listing together. Related: datastores/safe-saving, datastores/session-locking.
