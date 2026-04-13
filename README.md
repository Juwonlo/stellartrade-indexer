# stellartrade-indexer

> StellarTrade on-chain event indexer — real-time Soroban contract event processing via Stellar Horizon SSE.

---

## Overview

Listens to Stellar's Horizon event stream in real time, processes Soroban contract events from StellarTrade contracts, and writes indexed data to PostgreSQL for fast querying by the API.

Written in Go for efficient concurrency — each contract is watched by an independent goroutine.

---

## Structure

```
stellartrade-indexer/
├── cmd/
│   └── main.go             # Entry point
├── internal/
│   ├── horizon/
│   │   ├── client.go       # Horizon SSE client
│   │   └── stream.go       # Event stream handler
│   ├── processor/
│   │   ├── trade.go        # TradeRouter event processor
│   │   ├── asset.go        # AssetRegistry event processor
│   │   ├── yield.go        # YieldVault event processor
│   │   └── fee.go          # FeeCollector event processor
│   ├── db/
│   │   ├── postgres.go     # PostgreSQL connection
│   │   └── writes.go       # Indexed data write queries
│   └── alerts/
│       ├── webhook.go      # Outbound webhook delivery
│       └── rules.go        # Alert condition evaluation
├── config/
│   └── config.go           # Environment config
├── .env.example
└── go.mod
```

---

## What It Indexes

| Event | Source Contract | Data Written |
|---|---|---|
| SwapExecuted | TradeRouter | trade record, price, amounts |
| AssetAdded | AssetRegistry | new asset listing |
| AssetRemoved | AssetRegistry | asset delisting |
| YieldDeposit | YieldVault | user deposit record |
| YieldWithdrawal | YieldVault | user withdrawal record |
| FeeCollected | FeeCollector | fee accumulation record |

---

## Data Flow

```
Horizon SSE Stream
      |
      v
   Go Indexer
      |
   +-----+-----+
   |     |     |
   v     v     v
Trade  Yield  Asset
Proc.  Proc.  Proc.
   |     |     |
   v     v     v
      PostgreSQL
         |
         v
   stellartrade-api
```

---

## Getting Started

```bash
# Install Go 1.21+
go mod download

# Copy environment variables
cp .env.example .env

# Run indexer
go run cmd/main.go
```

---

## Environment Variables

```env
STELLAR_NETWORK=testnet
HORIZON_URL=https://horizon-testnet.stellar.org
DATABASE_URL=postgresql://user:password@localhost:5432/stellartrade

# Contract addresses (set after deployment)
TRADE_ROUTER_CONTRACT=
ASSET_REGISTRY_CONTRACT=
YIELD_VAULT_CONTRACT=
FEE_COLLECTOR_CONTRACT=

# Alerts
WEBHOOK_URL=
LARGE_TRADE_THRESHOLD_USD=10000
```

---

## Cursor Management

The indexer persists its Horizon cursor to PostgreSQL on every processed event. On restart it resumes from the last processed ledger — no events are missed.

---

## Related Repos

- [stellartrade-contracts](https://github.com/Juwonlo/stellartrade-contracts) — Source of events being indexed
- [stellartrade-api](https://github.com/Juwonlo/stellartrade-api) — Reads the indexed data
