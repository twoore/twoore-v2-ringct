# Security Fork — Torsion-Point Fix

RingCT v2 contained the 2017 Monero "inflation bug" — unpatched
verification allowed torsion-point commitments to verify repeatedly,
enabling undetectable inflation.

## Required action

All v2 miners and nodes must upgrade to the patched binary before
block height **7000**.

## Upgrade instructions

1. Pull latest `twoore-v2-ringct` source
2. Rebuild: `mkdir -p build && cd build && cmake -DMANUAL_SUBMODULES=1 .. && make -j$(sysctl -n hw.ncpu)`
3. Restart daemon from new `build/bin/twoored`

## Verify you are patched

    grep -n isInMainSubgroup src/ringct/rctSigs.cpp
    # must show 5 matches: 2 in verRctSemanticsSimple, 3 in verRctNonSemanticsSimple

## Hard fork

This fix is enforced by a hard fork at block height **7000** (fork version **15**).
Blocks at height ≥ 7000 carry `major_version: 15`. Nodes running pre-fork code
(version 14 max) will reject v15 blocks and be orphaned at height 7000.
