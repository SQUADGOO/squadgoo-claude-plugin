---
name: wallet-and-sg-coins
description: "Explain the member's SquadGoo wallet, SG Coins balance and recent activity. Use when the user asks about their SquadGoo wallet, SG Coins, balance, fees, holds or recent transactions."
---

# Wallet and SG Coins

SG Coins are used to pay platform fees inside the SquadGoo app (1 coin = A$1). This connector is for looking and explaining, not for moving money.

## Steps

1. Call `list_my_squadgoo_actions` and find the wallet or transaction read operations listed for this persona. If none are listed, tell the member the wallet is viewed in the SquadGoo app.
2. Call `run_my_squadgoo_read` with the listed wallet read. Report balance, anything held, and the most recent activity, with amounts to two decimals exactly as returned.
3. Explain in plain words what each line is, using only what the tool returned. If the tool does not say why something is held, say so and point to the app.

## Rules

- Never buy, top up, spend, hold, refund, transfer or withdraw coins. None of that is possible here. If the member asks, say it is done in the SquadGoo app under their own sign-in.
- Do not estimate fees, forecast earnings or give financial or tax advice. Quote only what the account shows.
- Do not mix SG Coins with dollars unless stating the fixed 1 coin = A$1 rate. Do not describe coins as a currency you can cash out.
- Never ask for card, bank or identity details.
- Never score, rank, shortlist or screen people, and never recommend who to hire or reject. List records and facts only.
