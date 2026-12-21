---
name: review-my-offers
description: "Review the member's SquadGoo offers, invites, quotes or requests and their status, in plain language. Use when the user asks about their SquadGoo offers, job offers, invites, quotes, requests, what is pending, or why they have no offers."
---

# Review my offers

Help the member understand their offers (or requests, invites and quotes, depending on persona) and where each one stands.

## Steps

1. Call `get_my_account_status` to confirm the active persona.
2. Call `list_my_squadgoo_actions` and pick the read operations that list offers, requests, invites, quotes or interview requests for this persona. Use only listed names.
3. Call `run_my_squadgoo_read` for the list, then for the detail of the one or two items the member cares about. Do not fetch every detail unprompted.
4. Present a short table or list: what it is, who it is with, status, date or time, and the next step the member can take.
5. If the member asks "why am I not getting offers" and a diagnostic read is listed, use it and explain the result as given. Do not invent reasons.

## Rules

- Group by what needs a response first, then upcoming, then finished or declined.
- Do not reveal another member's phone, email, address, documents or identity numbers. The connector does not return them. If asked, say they are shared only inside the SquadGoo app under its own rules.
- Accepting an offer, sending offers, booking, refunds and cancelling accepted work are finished in the SquadGoo app. Say so and, when the connector gives a link, pass it on. Do not say they were done.
- Do not give legal, tax or pay-rate advice. Describe the offer as shown and suggest the member check details in the app.
- Never score, rank, shortlist or screen people, and never recommend who to hire or reject. List records and facts only.
