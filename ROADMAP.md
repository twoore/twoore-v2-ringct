# Twoore — Roadmap

## Current State

Twoore runs two independent mainnet chains:

- **L1** — CryptoNote, 120-second blocks, CPU-mineable, `Be…` addresses, RPC 9342, P2P 9343
- **V2** — RingCT + CryptoNote, 120-second blocks, CPU-mineable, `Bh…` addresses, RPC 9333, P2P 9334

Fair launch. No premine. No ICO. No founders' allocation. Every coin
was mined from block 1.

## What This Is Not

**Twoore is not quantum-resistant.** Both chains use classical
elliptic-curve cryptography — ring signatures (CryptoNote) and RingCT.
A sufficiently large quantum computer running Shor's algorithm could
break it. No post-quantum scheme is implemented.

**No third-party security audit has been performed.**
The code is open source and open to review.

## Post-Quantum Plan

Mirrors the structure Monero's research lab published in December 2026.
No dates — research stages do not have deadlines.

### Phase 1 — Mainnet (now)
CryptoNote L1, RingCT V2. Classical elliptic-curve cryptography.

### Phase 2 — Quantum-resistant signatures (research)
Hash-based signature schemes (SPHINCS+ / Bonsai-style) for transparent
outputs. Covers signatures only, not privacy.

### Phase 3 — Quantum-resistant privacy (research)
Post-quantum linkable ring signatures for private outputs. Lattice-based
constructions following the CryptoNote framework exist in academic
literature. Research-stage — requires a protocol change and a hard fork.

### Phase 4 — Migration
One-way turnstile: old coins move to the post-quantum protocol without
breaking supply audit.

## Known Limitations

- **Security audit** — not performed.
- **Network privacy** — Tor/I2P proxy support (`--proxy`, `--tx-proxy`)
  is not implemented. Peer IP addresses are visible to peers.
- **51% attack surface** — a young chain with small hashrate is
  vulnerable to a hashrate majority attack. Hardcoded checkpoints are
  the baseline defense.
- **Discovery** — seed nodes are hardcoded in `src/CryptoNoteConfig.h`.
  Multiple independent operators are required for resilience.
