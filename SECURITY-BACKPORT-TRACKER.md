# SECURITY-BACKPORT-TRACKER (autonomous P0)

Base pin: Twoore "Genesis" (v0.13.0.2-e18e742) = Monero v0.13.0.2, 2019-era.
Upstream today (verified 2026-12-21 from GitHub releases): v0.18.5.5 (2026-12-07).
Gap: ~45 security-annotated upstream releases since base are NOT yet merged.
Already handled in-fork: torsion-point validation fix (hard fork v15, block 7000).

Upstream ladder (notes: point releases bundle security fixes = flag "SECURITY"):
| Release | Date | | Release | Date |
|---|---|---|---|---|
| v0.18.5.5 | 2026-12-07 | | v0.18.2.0 | 2023-03-01 |
| v0.18.5.4 | 2026-10-17 | | v0.18.1.2 | 2022-09-30 |
| v0.18.5.3 | 2026-10-06 | | v0.18.1.0 | 2022-08-11 |
| v0.18.5.1 | 2026-07-08 | | v0.18.0.0 | 2022-07-20 |
| v0.18.5.0 | 2026-05-12 | | v0.17.3.2 | 2022-04-29 |
| v0.18.4.6 | 2026-03-11 | | v0.17.3.0 | 2021-12-07 |
| v0.18.4.5 | 2026-01-11 | | v0.17.2.0 | 2021-04-11 |
| v0.18.4.4 | 2025-11-19 | | v0.17.1.9 | 2021-01-08 |
| v0.18.4.3 | 2025-10-09 | | v0.17.1.6 | 2020-12-08 |
| v0.18.4.2 | 2025-08-26 | | v0.17.1.0 | 2020-10-10 |
| v0.18.4.1 | 2025-07-25 | | v0.16.x | 2020 line |
| v0.18.4.0 | 2025-04-06 | | v0.15.x | 2020 line |
| v0.18.3.4 | 2024-08-22 | | v0.14.x | 2019-2020 line |
| v0.18.3.3 | 2024-04-02 | | v0.13.0.2 | BASE |

Method per release:
1. git diff v0.13.0.2..<tag> scoped to src/{crypto,cryptonote_core,p2p,rpc,wallet*,simplewallet,device}
2. identify security-relevant deltas; backport one at a time with CI verification
3. testnet consensus test before any mainnet merge; sign releases (twoore-signing-key.asc)

Auto-updates: .github/workflows/upstream-tracker.yml appends new upstream tags to UPSTREAM-LOG.md and opens a P0 issue whenever Monero ships a new release.
