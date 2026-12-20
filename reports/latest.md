# Solana Signal — Ecosystem Report

Generated: `2026-12-20T21:33:55.427117Z` · Health: **Healthy** · Schema: `1.0.0`

## Executive signal

- Throughput: **1,281.72 TPS**
- Average slot time: **0.21 seconds**
- Active / delinquent validators: **641 / 46**
- SOL price: **60.02 USD** (-0.25 % over 24h)
- DeFi TVL: **4.09B USD** · DEX volume: **855.19M USD**

## Network

| Metric | Value | Provenance |
|---|---:|---|
| TPS | 1,281.72 TPS | live · Solana RPC · getRecentPerformanceSamples |
| Slot time | 0.21 seconds | live · Solana RPC · getRecentPerformanceSamples |
| Block height | 461.95M blocks | live · Solana RPC · getBlockHeight |
| Epoch | 1,120 | live · Solana RPC · getEpochInfo |
| Epoch progress | 26.08 % | live · Solana RPC · getEpochInfo |
| SOL supply | 639.62M SOL | live · Solana RPC · getSupply |

## Validator health

The stake concentration coefficient is **18**: the minimum ranked validator count controlling at least 33% of activated stake.

| Rank | Identity | Stake (SOL) | Share | Commission | Status |
|---:|---|---:|---:|---:|---|
| 1 | `AgasPtDaFpC1b9Zuj2xG5CzppnnySEE6F59Yk9KszXzZ` | 16,693,080 | 4.04% | 7% | Current |
| 2 | `HEL1USMZKAL2odpNBj2oCjffnFGaYwmbGmyewGv1e2TU` | 16,293,916 | 3.94% | 0% | Current |
| 3 | `DRpbCBMxVnDK7maPM5tGv6MvB3v1sRMC86PZ8okm21hy` | 11,080,303 | 2.68% | 0% | Current |
| 4 | `7jtWrBuj9k2E5RnoHGWSBosBwqwjZMvEnhe9qGLJdhT4` | 10,425,377 | 2.52% | 10% | Current |
| 5 | `E1r4Psq84tHfQ6aPTvvDka4U3u8zPVD7gEUrH25RdxHL` | 9,986,984 | 2.42% | 0% | Current |
| 6 | `E8fRwe9kbkZLYVMq218BAD5fuTqQQe2ukr97cDSwbNTE` | 9,214,016 | 2.23% | 7% | Current |
| 7 | `JUPiTERkf97eKN222JwY7bkpWuJnwqKtT44fsbJfhkr` | 8,955,737 | 2.17% | 5% | Current |
| 8 | `EvnRmnMrd69kFdbLMxWkTn1icZ7DCceRhvmb2SJXqDo4` | 8,065,415 | 1.95% | 7% | Current |
| 9 | `Awes4Tr6TX8JDzEhCZY2QVNimT6iD1zWHzf1vNyGvpLM` | 6,935,059 | 1.68% | 0% | Current |
| 10 | `5pPRHniefFjkiaArbGX3Y8NUysJmQ9tMZg3FrFGwHzSm` | 6,553,987 | 1.59% | 5% | Current |

## Economy

| Metric | Value | Provenance |
|---|---:|---|
| SOL price | 60.02 USD | live · CoinGecko |
| DeFi TVL | 4.09B USD | live · DefiLlama |
| Stablecoin supply | 12.37B USD | live · DefiLlama Stablecoins |
| DEX volume · 24h | 855.19M USD | live · DefiLlama DEX |
| Application fees · 24h | 5.14M USD | live · DefiLlama Fees |
| Median priority fee | 0.00 micro-lamports/CU | derived · Solana RPC · getRecentPrioritizationFees |
| Daily active addresses | 595,926 addresses | derived · Solana Data · Dune, Goldsky, Top Ledger |
| Tokenized assets | 2.80B USD | curated · Solana Ecosystem Roundup · May 2026 |

## Alerts

- **INFO · System — Within thresholds**: No configured network or market anomaly is active. Rule: `all rules evaluated`

## Upgrade radar

- **[Alpenglow · Votor](https://solana.com/upgrades/alpenglow)** — Target: Q3 2026; Under development. Consensus redesign targeting roughly 150ms finality with a 20+20 resilience model.
- **[SIMD-0525 · Shorter slots](https://github.com/solana-foundation/solana-improvement-documents/pull/525)** — Target: Q3 2026; Proposal merged. Cuts target slot duration from 400ms to 200ms for faster confirmation and greater capacity.
- **[BLS pubkeys + VAT](https://solana.com/upgrades)** — July 2026; Live / action required. Prepares validators for Alpenglow admission and aggregate signatures; introduces a 2,000 validator cap.

## Source map

- [Solana mainnet RPC](https://solana.com/docs/rpc) — live · keyless
- [PublicNode RPC fallback](https://publicnode.com/) — live · keyless
- [DefiLlama](https://defillama.com/chain/Solana) — live · keyless
- [CoinGecko](https://www.coingecko.com/en/coins/solana) — live · keyless
- [Solana Data](https://solana.com/data) — linked · canonical
- [Solana News](https://solana.com/news) — curated · official
- [Solana Improvement Documents](https://github.com/solana-foundation/solana-improvement-documents) — curated · primary

## Partial-fetch log

- `solana_data: HTTP Error 429: Too Many Requests`

---
Values marked `live` were fetched during this run; `derived` values are computed from live inputs; `curated` values are dated primary-source observations. Missing values remain unavailable rather than estimated.
