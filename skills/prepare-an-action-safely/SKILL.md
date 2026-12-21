---
name: prepare-an-action-safely
description: "Safely carry out an everyday SquadGoo change (such as marking notifications read or updating a profile) using the prepare then confirm flow. Use whenever the user asks Claude to change something in their SquadGoo account."
---

# Prepare an action safely

Changes go through two steps: prepare, show, confirm. Nothing changes until the member says yes to the exact summary.

## Steps

1. Call `list_my_squadgoo_actions`. Only use an action name it lists for this persona. If the action the member wants is not listed, say it is not available here and, where sensible, that it can be done in the SquadGoo app.
2. If action tools are not offered, the connection is read-only. Call `request_squadgoo_actions_access`, give the member the approval link it returns, and explain that they must open it in the SquadGoo app, sign in and choose whether to allow actions. Do not say access was granted until the tools appear.
3. Call `prepare_my_squadgoo_action` with the listed `actionName` and the member's arguments. This changes nothing in their account.
4. Show the member the exact summary the tool returns, in their words. Ask a clear yes or no. Do not paraphrase away details such as who, what and when.
5. Only after an explicit yes, call `confirm_my_squadgoo_action` with the `requestId` and `confirm: true`. If they say no or change their mind, call `cancel_my_squadgoo_action`.
6. After confirming, report the outcome the tool gave. If a response was lost or unclear, call `get_my_squadgoo_action_status` with the `requestId` before trying again, so nothing runs twice.

## Rules

- Never confirm on the member's behalf, never assume consent from earlier messages, and never reuse a requestId for a different change.
- Money, fees, identity, contracts and contact details are finished in the SquadGoo app. If a prepare result says the action must be completed in the app, pass on the link and say it has not been done yet. Never claim it ran.
- Say "done" only when `confirm_my_squadgoo_action` or `get_my_squadgoo_action_status` reports it completed.
- Some actions are public (for example a forum post or a review). Remind the member that others will see it before they confirm.
- Never score, rank, shortlist or screen people, and never recommend who to hire or reject. List records and facts only.
