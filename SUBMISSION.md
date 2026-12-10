# SquadGoo Claude plugin: submission guide (for the Owner)

Nothing has been submitted, committed or published. Prepared 11 Dec 2026.

## How submission works (Anthropic docs, read 11 Dec 2026)

- Submit at the developer portal https://claude.ai/directory/manage then Submit new then **Plugin bundle**. (The older Console form and the clau.de form are superseded.) Source: https://claude.com/docs/plugins/submit
- **A GitHub repository is required.** The directory reads plugins from github.com, and your GitHub account must be connected on claude.ai with push access. The repo may be private while validating and submitting, but **must be public before the listing goes live**. For a private repo the Claude GitHub App must be installed and you accept source upload for scanning.
- Plan and role: any paid Claude plan; on Team/Enterprise the Owner submits (as for the connector).
- Checklist: https://claude.com/docs/plugins/pre-submission-checklist
- Manifest fields: https://code.claude.com/docs/en/plugins/manifest-reference (icon, documentationUrl, supportUrl, privacyPolicyUrl, termsOfServiceUrl are read from plugin.json for the listing).
- Policy and terms: Anthropic Software Directory Policy and Terms (linked from the submit page).

## Decisions only you can make

1. **GitHub repo.** Create it (suggest `SQUADGOO/squadgoo-claude-plugin`) and make the contents of this folder the repo root (so `.claude-plugin/plugin.json` is at the root). Then optionally add `"repository": "<url>"` to plugin.json.
2. **Licence.** I used MIT for these plugin files (they are instructions only) because the directory requires a LICENSE or `license` field. Change it if you prefer something else.
3. **Connector first.** The plugin's MCP server is already the published connector at https://claude.ai/directory/squadgoo, so no second connector submission is needed. Anthropic's guidance says to submit a referenced server separately if not yet listed.

## Portal steps and filled-in text

**Source:** Repository `SQUADGOO/squadgoo-claude-plugin` (or your chosen name). Plugin path: leave empty (root). Branch: `main`. Press **Validate**, fix any Blocks, re-validate after each push.

**Listing details** (read from the repo, not typed):
- Name `squadgoo`, display name SquadGoo, version 1.0.0 (raise with every release)
- Description: Check your SquadGoo work and hiring account from Claude: offers, jobs, requests, wallet and notifications. Prepare everyday actions that you confirm.
- README: README.md (over 40 words, no listing claims about being official)
- Icon: .claude-plugin/icon.png (512x512)
- Links: documentation https://www.squadgoo.com.au/ai-connections , support https://www.squadgoo.com.au/support , privacy https://www.squadgoo.com.au/privacy , terms https://www.squadgoo.com.au/terms

**Data handling (suggested answers; confirm they are true before submitting):**
- Reads or stores personal data? The plugin itself stores nothing. Through the SquadGoo connector it reads the signed-in member's own account data (profile, offers, wallet, notifications) on request. SquadGoo does not store Claude conversations.
- Sends data to services other than declared connectors? No. The only destination is api.squadgoo.com.au (the declared connector).
- Retention: the plugin keeps nothing; SquadGoo retains account data under its privacy policy.
- Intended for under 18? No. SquadGoo accounts are 18+.

**Compliance:** contact email (use an inbox you monitor, e.g. support@squadgoo.com.au or your own), tick all four acknowledgements.

**Review and submit:** choose GitHub push webhook (default) or scheduled check, then **Submit for review**. After it scans and passes, press **Publish** (a reviewer publishes it). Updates: merge to the tracked branch and raise `version`.

## What validation will see (self-check done)

- `claude plugin validate ./claude-plugin-squadgoo --strict` : passed (Claude Code 2.1.292).
- No scripts, hooks, launchers, binaries or secrets. `.mcp.json` is a plain `https` remote server with no headers.
- README over 40 words, LICENSE present, no .DS_Store, one icon PNG only, all files text except the icon.
- Name `squadgoo` is the distinctive product name. Risk: portal reports "Name is taken" if the name is already used by another organisation; the connector listing is separate and should not clash.

## Things to watch

- The directory does not accept money transfers. The skills say wallet use is read only and every money, fee and contract action finishes in the app; this matches the connector (protected actions return an app handoff).
- If the connector's tool list or wording changes, update the skills (they name the 11 tools and the "list actions first" approach).
- The portal runs more checks than the local validator; if it reports a Blocks finding, send it to me and I will fix it.
