# Solana Ecosystem Pulse

_Generated 2026-12-06T07:42:52Z · schema `solana.ecosystem.pulse.v1` · status **watch**_

## Executive snapshot

| Metric | Value |
|---|---:|
| Network health | ok |
| Recent TPS / non-vote TPS | 1,092.3 / 1,092.3 |
| Recent slot time | 212.8 ms |
| Epoch progress | 71.6% |
| Active / delinquent validators | 638 / 36 |
| Delinquent stake | 0.059% |
| Nakamoto coefficient (33%) | 18 |
| SOL price (24h) | $58.86 (2.10%) |
| DeFi TVL | $4.05B |
| Stablecoin supply | $11.76B |
| DEX volume, 24h | $2.26B |

## Anomalies

- **WARNING: defi_tvl_usd:** defi_tvl_usd is unusually below its recent baseline. (robust z=-5.11, median=4.665e+09, n=48)
- **WARNING: sol_price_usd:** sol_price_usd is unusually below its recent baseline. (robust z=-6.39, median=71.56, n=48)
- **WARNING: source.solana_news:** solana_news failed; output is partial. (HTTPError: HTTP Error 429: Too Many Requests)

## Validator concentration

| Rank | Vote account | Stake | Commission |
|---:|---|---:|---:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,348,281 SOL | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,113,945 SOL | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,313,499 SOL | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,150,719 SOL | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,001,630 SOL | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,016,646 SOL | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,863,798 SOL | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,924,552 SOL | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,929,095 SOL | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,367,830 SOL | 5% |

## Ecosystem updates

### Official Solana news


### Agave releases

- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) (2026-11-27T18:56:05Z)
- [Release v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) (2026-11-27T19:04:56Z)
- [Release v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) (2026-11-25T19:04:00Z)
- [Release v5.0.0-alpha.1](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) (2026-11-19T20:57:32Z)
- [Release v4.5.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0) (2026-11-06T08:17:22Z)

## Source health

| Source | Status | Latency | Checked |
|---|---|---:|---|
| [agave_releases](https://api.github.com/repos/anza-xyz/agave/releases?per_page=5) | ok | 254 ms | 2026-12-06T07:42:46Z |
| [coingecko](https://api.coingecko.com/api/v3/simple/price?ids=solana&vs_currencies=usd&include_24hr_change=true&include_market_cap=true) | ok | 83 ms | 2026-12-06T07:42:46Z |
| [defillama_chains](https://api.llama.fi/v2/chains) | ok | 91 ms | 2026-12-06T07:42:46Z |
| [defillama_dex](https://api.llama.fi/overview/dexs/Solana?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true&dataType=dailyVolume) | ok | 812 ms | 2026-12-06T07:42:46Z |
| [defillama_stables](https://stablecoins.llama.fi/stablecoinchains) | ok | 80 ms | 2026-12-06T07:42:46Z |
| [simd_updates](https://api.github.com/repos/solana-foundation/solana-improvement-documents/commits?per_page=5) | ok | 196 ms | 2026-12-06T07:42:46Z |
| [solana_news](https://solana.com/rss.xml) | error | 73 ms | 2026-12-06T07:42:46Z |
| [solana_rpc](https://api.mainnet-beta.solana.com) | ok | 5889 ms | 2026-12-06T07:42:46Z |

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
