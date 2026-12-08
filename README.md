# Energy Exchange Platform

**A decentralized multi-agent trading system**: autonomous device agents negotiate and settle peer-to-peer energy trades on a shared blockchain ledger. Built in Go on EdgeX Foundry, simulated with 8 auto-trading IoT devices.

## How it works

Each market participant runs an autonomous agent stack:

- **Device layer (EdgeX Foundry)** — real or virtual IoT devices (solar panels, batteries, meters) expose their state through EdgeX device services.
- **Trader agent** — the decision-maker. It watches its device's production/consumption, applies the participant's trade rules, and autonomously negotiates buy/sell transactions with other traders in the market.
- **Ledger service** — every trader runs a blockchain node that acts as its view of the market: a shared, append-only ledger of concluded trades. New nodes register with a registration service, receive the peer list, and sync chain state from any peer.
- **Registration service** — lightweight peer discovery: tracks nodes in the network and bootstraps new ledger nodes.

The interesting problems are agent-infrastructure problems: giving each agent a consistent view of a shared market, letting agents transact without a central coordinator, and keeping settlement correct when peers join, leave, or disagree.

## Running it

```
go run main.go <ip> <port> <label>
# example
go run main.go 127.0.0.1 6686 temper
```

### Bootstrapping a market
1. Run EdgeX device services
2. Run at least one registration service
3. For each market participant (one actor controls one EdgeX instance):
   - run a trader service
   - run a blockchain service for that trader (it registers with a registration service)
