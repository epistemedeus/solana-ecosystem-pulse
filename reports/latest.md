# Solana Ecosystem Pulse

_Generated 2026-12-15T14:01:32Z · schema `solana.ecosystem.pulse.v1` · status **watch**_

## Executive snapshot

| Metric | Value |
|---|---:|
| Network health | ok |
| Recent TPS / non-vote TPS | 1,594.1 / 1,594.1 |
| Recent slot time | 216.6 ms |
| Epoch progress | 35.4% |
| Active / delinquent validators | 636 / 46 |
| Delinquent stake | 0.223% |
| Nakamoto coefficient (33%) | 18 |
| SOL price (24h) | $56.28 (-2.22%) |
| DeFi TVL | $3.93B |
| Stablecoin supply | $12.70B |
| DEX volume, 24h | $972.04M |

## Anomalies

- **WARNING: delinquent_stake_pct:** delinquent_stake_pct is unusually above its recent baseline. (robust z=5.75, median=0.0373, n=48)
- **WARNING: sol_price_usd:** sol_price_usd is unusually below its recent baseline. (robust z=-3.68, median=70.33, n=48)
- **WARNING: source.solana_news:** solana_news failed; output is partial. (HTTPError: HTTP Error 429: Too Many Requests)
- **INFO: dex_volume_change_24h_pct:** DEX volume changed at least 35% day over day. (fixed threshold)

## Validator concentration

| Rank | Vote account | Stake | Commission |
|---:|---|---:|---:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,495,182 SOL | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,378,457 SOL | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,161,811 SOL | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,337,340 SOL | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,973,181 SOL | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,154,687 SOL | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,879,307 SOL | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,071,577 SOL | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,919,730 SOL | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,454,112 SOL | 5% |

## Ecosystem updates

### Official Solana news


### Agave releases

- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) (2026-12-08T21:55:58Z)
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) (2026-12-08T14:53:34Z)
- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27T18:56:05Z)
- [Release v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) (2026-11-27T19:04:56Z)
- [Release v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) (2026-11-25T19:04:00Z)

## Source health

| Source | Status | Latency | Checked |
|---|---|---:|---|
| [agave_releases](https://api.github.com/repos/anza-xyz/agave/releases?per_page=5) | ok | 614 ms | 2026-12-15T14:01:26Z |
| [coingecko](https://api.coingecko.com/api/v3/simple/price?ids=solana&vs_currencies=usd&include_24hr_change=true&include_market_cap=true) | ok | 266 ms | 2026-12-15T14:01:26Z |
| [defillama_chains](https://api.llama.fi/v2/chains) | ok | 131 ms | 2026-12-15T14:01:26Z |
| [defillama_dex](https://api.llama.fi/overview/dexs/Solana?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true&dataType=dailyVolume) | ok | 671 ms | 2026-12-15T14:01:26Z |
| [defillama_stables](https://stablecoins.llama.fi/stablecoinchains) | ok | 160 ms | 2026-12-15T14:01:26Z |
| [simd_updates](https://api.github.com/repos/solana-foundation/solana-improvement-documents/commits?per_page=5) | ok | 486 ms | 2026-12-15T14:01:26Z |
| [solana_news](https://solana.com/rss.xml) | error | 146 ms | 2026-12-15T14:01:26Z |
| [solana_rpc](https://api.mainnet-beta.solana.com) | ok | 6153 ms | 2026-12-15T14:01:26Z |

## Coverage and interpretation

Included:

- network performance and epoch state
- validator delinquency and stake concentration
- SOL price and market capitalization
- DeFi TVL, stablecoin supply, and DEX volume
- official Solana news, Agave releases, and SIMD repository updates

Not yet included (reported explicitly instead of approximated):

- Dune dashboards requiring credentials or fragile scraping
- X/Twitter sentiment requiring an API key
- daily active addresses and tokenized-equity volume without a stable keyless API
- median transaction fees until a bounded direct-RPC sampler is added

> Public RPC and free market-data endpoints can rate-limit or disagree. This report preserves source-level health and never replaces a missing metric with fabricated data. It is operational telemetry, not financial advice.
