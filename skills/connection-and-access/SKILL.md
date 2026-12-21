---
name: connection-and-access
description: "Help with the SquadGoo connection itself: what Claude can see or do, switching to read-only, signing in, or disconnecting. Use when the user asks what the SquadGoo connector can access, wants to stop changes being made, or has a sign-in or permission problem."
---

# Connection and access

## What Claude can do

- Read the signed-in member's own SquadGoo information for their current persona.
- If the member allowed it when connecting, prepare everyday changes that they confirm one at a time.
- It cannot see other members' contact details, documents or identity numbers, move money, or run contracts and payments.

Use `get_my_product_capabilities` to describe what the current persona can do, and `get_profile` or `get_my_account_status` to say which account is connected. Describe only what those return.

## Common requests

- **"Stop Claude changing things"**: call `switch_my_connection_to_read_only`. It takes effect immediately and cancels anything still waiting for confirmation. Claude cannot undo it; the member can allow actions again from the SquadGoo app.
- **"Let Claude do things"**: call `request_squadgoo_actions_access` and give them the link. They approve in the SquadGoo app; Claude cannot approve it.
- **"Disconnect"**: they can remove SquadGoo from Claude's connector settings, or use Settings, then AI connections in the SquadGoo app.
- **Sign-in trouble**: sign-in happens on SquadGoo's own page. Never ask for a password or code in chat. Point them to https://www.squadgoo.com.au/support if it persists.

SquadGoo does not read or store the member's Claude conversations.
- Never score, rank, shortlist or screen people, and never recommend who to hire or reject. List records and facts only.
