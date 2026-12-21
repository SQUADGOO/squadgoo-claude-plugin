# SquadGoo: Jobs & Marketplace

SquadGoo is an Australian marketplace that connects recruiters, businesses, service providers and customers with verified jobseekers for shifts and tasks. This plugin connects Claude to a member's own SquadGoo account and teaches Claude to use the SquadGoo connector well.

## What it does

- Checks the member's day: offers, jobs, requests, notifications and wallet.
- Explains offers, invites, quotes and requests and where each one stands.
- Shows the SG Coins wallet balance and recent activity (1 coin = A$1). It never moves money.
- Prepares everyday changes (for example marking notifications read) that the member confirms one at a time.
- Helps the member see what Claude can access, switch the connection to read-only, or disconnect.

## What it connects to

The plugin's `.mcp.json` points to SquadGoo's remote connector at `https://api.squadgoo.com.au/mcp`. The member signs in with SquadGoo's own OAuth page the first time. The plugin contains no scripts, no hooks and no credentials, and sends nothing anywhere itself. Its only network destination is that connector.

## Privacy and limits

- Only the signed-in member's own account is visible. Other members' contact details, documents and identity numbers are never returned.
- Payments, fees, offers, identity checks, contracts and contact details are always finished in the SquadGoo app, never in Claude.
- Actions are off by default. The member must allow them in the SquadGoo app, and each change shows an exact summary first.
- SquadGoo does not read or store Claude conversations.
- Requires a SquadGoo account (Australia, 18+).

Privacy policy: https://www.squadgoo.com.au/privacy
Terms: https://www.squadgoo.com.au/terms
Support: https://www.squadgoo.com.au/support (support@squadgoo.com.au)

## Skills

| Skill | Use |
|---|---|
| `check-my-squadgoo-day` | Catch-up on what needs attention |
| `review-my-offers` | Offers, invites, quotes, requests and status |
| `wallet-and-sg-coins` | Wallet balance and activity, read only |
| `prepare-an-action-safely` | The prepare, show, confirm flow |
| `connection-and-access` | What Claude can access, read-only switch, disconnect |

## Install locally for testing

From the folder that contains this plugin folder:

```bash
claude plugin validate ./claude-plugin-squadgoo
claude --plugin-dir ./claude-plugin-squadgoo
```

Or as a local marketplace, add a `.claude-plugin/marketplace.json` in a parent folder listing `./claude-plugin-squadgoo`, then run `/plugin marketplace add <parent-folder>` and `/plugin install squadgoo@<marketplace-name>`. Run `/mcp` to sign in to SquadGoo.

## Licence

MIT for the plugin files. See LICENSE. The SquadGoo service and name are not licensed by it.
