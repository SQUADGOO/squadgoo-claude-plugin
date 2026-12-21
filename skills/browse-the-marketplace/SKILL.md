---
name: browse-the-marketplace
description: "Browse SquadGoo Marketplace listings for second-hand physical goods, and check the member's own listings, offers and orders. Use when the user wants to find, buy or sell a used item on SquadGoo, or asks about their Marketplace listings, offers or orders."
---

# Browse the Marketplace

Help the member find second-hand items near them, or keep track of what they are selling and buying.

## Steps

1. Call `get_my_account_status` to confirm the member is signed in.
2. Call `list_my_squadgoo_actions` and pick the Marketplace read operations that are listed (search listings, a listing's detail, my listings, my offers, my orders). Use only listed names.
3. For a search, ask only what is missing: what item, and roughly where. Then call `run_my_squadgoo_read` with the listed search operation.
4. Show a short list: item title, condition, suburb and a one-line note. Offer to open the detail of one item.
5. To pause a listing or message a seller, use `prepare_my_squadgoo_action` with a listed operation, show the summary, and only continue after the member confirms.

## Rules

- Buying, paying, offers involving money and payouts are finished in the SquadGoo app. Say so plainly and point the member to the app.
- Never show or ask for another member's phone number, email or address.
- Do not invent listings, prices or availability. Use only what the read returns.
- Never score, rank, shortlist or screen people, and never recommend who to hire or reject. List records and facts only.
