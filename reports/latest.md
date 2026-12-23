# Solana Ecosystem Pulse

_Generated 2026-12-23T23:07:17Z · schema `solana.ecosystem.pulse.v1` · status **watch**_

## Executive snapshot

| Metric | Value |
|---|---:|
| Network health | ok |
| Recent TPS / non-vote TPS | 1,908.8 / 1,908.8 |
| Recent slot time | 212.0 ms |
| Epoch progress | 9.2% |
| Active / delinquent validators | 641 / 49 |
| Delinquent stake | 0.035% |
| Nakamoto coefficient (33%) | 18 |
| SOL price (24h) | $58.77 (-4.51%) |
| DeFi TVL | $4.04B |
| Stablecoin supply | $12.32B |
| DEX volume, 24h | $1.45B |

## Anomalies

- **WARNING: source.solana_news:** solana_news failed; output is partial. (HTTPError: HTTP Error 429: Too Many Requests)
- **INFO: dex_volume_change_24h_pct:** DEX volume changed at least 35% day over day. (fixed threshold)

## Validator concentration

| Rank | Vote account | Stake | Commission |
|---:|---|---:|---:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,735,594 SOL | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,308,047 SOL | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,091,278 SOL | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,473,619 SOL | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,878,026 SOL | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,256,039 SOL | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,923,483 SOL | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,127,460 SOL | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,412 SOL | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,576,669 SOL | 5% |

## Ecosystem updates

### Official Solana news


### Agave releases

- [Release v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) (2026-12-23T03:12:18Z)
- [Release v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) (2026-12-22T06:35:41Z)
- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) (2026-12-16T16:07:38Z)
- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) (2026-12-08T21:55:58Z)
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) (2026-12-08T14:53:34Z)

## Source health

| Source | Status | Latency | Checked |
|---|---|---:|---|
| [agave_releases](https://api.github.com/repos/anza-xyz/agave/releases?per_page=5) | ok | 477 ms | 2026-12-23T23:07:10Z |
| [coingecko](https://api.coingecko.com/api/v3/simple/price?ids=solana&vs_currencies=usd&include_24hr_change=true&include_market_cap=true) | ok | 182 ms | 2026-12-23T23:07:10Z |
| [defillama_chains](https://api.llama.fi/v2/chains) | ok | 136 ms | 2026-12-23T23:07:10Z |
| [defillama_dex](https://api.llama.fi/overview/dexs/Solana?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true&dataType=dailyVolume) | ok | 167 ms | 2026-12-23T23:07:10Z |
| [defillama_stables](https://stablecoins.llama.fi/stablecoinchains) | ok | 130 ms | 2026-12-23T23:07:10Z |
| [simd_updates](https://api.github.com/repos/solana-foundation/solana-improvement-documents/commits?per_page=5) | ok | 389 ms | 2026-12-23T23:07:10Z |
| [solana_news](https://solana.com/rss.xml) | error | 107 ms | 2026-12-23T23:07:10Z |
| [solana_rpc](https://api.mainnet-beta.solana.com) | ok | 6957 ms | 2026-12-23T23:07:10Z |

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
