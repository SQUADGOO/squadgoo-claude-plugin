---
name: check-my-squadgoo-day
description: "Summarise what needs the member's attention on SquadGoo today. Use when the user asks \"what's happening on SquadGoo\", \"check my SquadGoo day\", \"what needs my attention\", or wants a quick catch-up on offers, jobs, requests, notifications and wallet."
---

# Check my SquadGoo day

Give the member a short, honest catch-up on their own SquadGoo account. Use the SquadGoo connector tools only. If they are not available, say the SquadGoo connector needs to be connected and stop.

## Steps

1. Call `get_my_account_status` to learn the active persona (Jobseeker, Recruiter, Service Provider or Customer) and whether verification or availability gates limit normal use.
2. Call `list_my_squadgoo_actions` once. It returns the exact read operation names for this persona. Only use names it lists; never guess an operation name.
3. Using `run_my_squadgoo_read` with listed operations, gather what fits the persona. Keep it light, a handful of reads at most:
   - offers or requests that are waiting on the member, or that changed recently
   - upcoming or active jobs and shifts
   - unread notifications and anything the account says needs attention
   - wallet balance and recent activity, if a wallet read is listed
4. Reply with a short list, most urgent first: what is waiting on them, what is coming up, what changed. Then say what they could do next.

## Rules

- Show only what the tools returned. If a read returns nothing, say there is nothing to report there. Do not fill gaps.
- Amounts are SG Coins (1 coin = A$1). Quote them as returned. Times are as returned by the tool, so state the time zone it gives.
- If the account is limited (verification not complete, profile locked), say so plainly and say it can be finished in the SquadGoo app.
- Do not offer to take actions during the summary. If the member asks for one, follow the prepare-an-action-safely skill.
- Never show or ask for passwords, codes or identity documents.
- Never score, rank, shortlist or screen people, and never recommend who to hire or reject. List records and facts only.
