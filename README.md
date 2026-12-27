# Strike Markets backend

The API, trading engine and market data behind **Strike Markets**, a prediction market platform where people trade on politics, sports, crypto and culture.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

![Strike Markets: a football match with live odds for both teams and a draw, and a panel for buying Yes or No](images/strike-desktop.jpg)

**Stack:** TypeScript · Node.js · Express · PostgreSQL 16 · WebSockets · Clerk

## What it does

- **Market data from two venues.** Polymarket and Kalshi side by side: catalogues, live order books over WebSocket, a REST poller as the fallback, price history, sports scores, crypto spot prices and market resolution.
- **Trading and settlement.** Market orders against live books, positions, payouts, voided markets and an append-only ledger. Money is a whole number of micro-dollars, so no balance ever passes through a float.
- **Challenge accounts.** Funded accounts with their own balance and a rule engine: trailing drawdown, daily loss, position limits, profit targets and weekly targets. The core is a pure function with no clock and no database, and every comparison is exact.
- **Copy trading.** Follow a trader and mirror their buys and sells, with a cap per trade and in total.
- **An API for bots.** Scoped keys, client order ids so a retry never trades twice, and separate demo and algo accounts.
- **Social.** Profiles, a leaderboard, follows, comments, watchlists and notifications.
- **Staff.** Roles, an audit log for every action, and corrections that keep the history consistent.

## How it fits together

```
 Polymarket REST/WS ─┐                               ┌─ REST   accounts, trading, markets, staff
                     ├─► ingestion ─► PostgreSQL ─►  ├─ WS     prices, sports, spot
 Kalshi REST/WS ─────┘       │            ▲          └─ WS     notifications
                             ▼            │
                      in-memory prices ─► trade core ─► challenge rules
```

## The rest of the platform

- [Web app](https://github.com/notKeallen/polymarketfront)
- [Admin panel](https://github.com/notKeallen/apanel)
- [Algo trading platform](https://github.com/notKeallen/algoback)
