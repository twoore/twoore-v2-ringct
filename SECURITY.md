# Security

## Audit status

**No third-party security audit has been performed on Twoore.**

The code is open source. Review, reproduction, and reports are welcome.

## How to report a vulnerability

Do not open a public issue for security-sensitive bugs. Open a
confidential report via GitHub Security Advisories:

- https://github.com/twoore/twoore-l1/security/advisories/new
- https://github.com/twoore/twoore-v2-ringct/security/advisories/new

Include: affected component, reproduction steps, impact. Do not include
exploit code publicly.

## Known limitations

- **Classical cryptography only.** Ring signatures and RingCT use
  classical elliptic-curve cryptography. Not quantum-resistant.
- **No network-layer privacy.** P2P traffic does not route through
  Tor/I2P by default. `--proxy` / `--tx-proxy` not implemented.
- **51% attack.** A young chain with low hashrate can be reorged.
  Hardcoded checkpoints in `src/CryptoNoteConfig.h` are the baseline
  defense.
- **No formal proof.** Consensus and cryptography have not been
  formally verified.

## Scope

In scope: consensus, transactions, ring signatures, RingCT,
key management, P2P protocol, wallet RPC, difficulty adjustment.

Out of scope: user-side operational security.

## Reporting vulnerabilities

Report security issues **privately** through GitHub's private vulnerability
reporting on this repository (Security -> Report a vulnerability) rather than
in public issues. Maintainers will acknowledge and coordinate fixes; releases
are signed with `twoore-signing-key.asc`.
