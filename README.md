# SquadGoo: Jobs & Marketplace

SquadGoo is an Australian app for local jobs, hiring, help at home and a Marketplace for second-hand physical goods. This plugin connects Claude to a member's own SquadGoo account and teaches Claude to use the SquadGoo connector well.

## What it does

- Checks the member's day: offers, jobs, requests, notifications and wallet.
- Explains offers, invites, quotes and requests and where each one stands.
- Browses Marketplace listings near the member, and shows their own listings, offers and orders.
- Shows the SG Coins wallet balance and recent activity (1 coin = A$1). It never moves money.
- Prepares everyday changes (for example marking notifications read) that the member confirms one at a time.
- Helps the member see what Claude can access, switch the connection to read-only, or disconnect.
- Never scores, ranks, shortlists or screens people, and never recommends who to hire or reject.

## What it connects to

The plugin uses SquadGoo's remote connector at https://api.squadgoo.com.au/mcp. The member signs in on SquadGoo's own page the first time. The plugin contains no scripts and no credentials, and sends nothing anywhere itself.

## Privacy and limits

- Only the signed-in member's own account is visible. Other members' contact details, documents and identity numbers are never returned.
- Payments, purchases, identity checks and contact details are always finished in the SquadGoo app, never in Claude.
- Actions are off by default. The member must allow them in the SquadGoo app, and each change shows an exact summary first.
- SquadGoo does not read or store Claude conversations.
- Requires a SquadGoo account (Australia, 18+).

Privacy policy: https://www.squadgoo.com.au/privacy
Terms: https://www.squadgoo.com.au/terms
Support: https://www.squadgoo.com.au/support

## Skills

| Skill | Use |
|---|---|
| check-my-squadgoo-day | Catch-up on what needs attention |
| review-my-offers | Offers, invites, quotes, requests and status |
| browse-the-marketplace | Marketplace listings, and the member's listings, offers and orders |
| wallet-and-sg-coins | Wallet balance and activity, read only |
| prepare-an-action-safely | The prepare, show, confirm flow |
| connection-and-access | What Claude can access, read-only switch, disconnect |

## Licence

MIT for the plugin files. See LICENSE. The SquadGoo service and name are not licensed by it.
