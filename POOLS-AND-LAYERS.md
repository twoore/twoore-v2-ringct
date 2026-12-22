# Twoore V2 (RingCT): mining pools & building layers

Anyone may mine, run a pool, or build a service on this chain - no permission,
no accounts. The chain is decentralized and private by design.

## Mine with CPU

Proof of work is Cryptonight-family (CPU-friendly; no GPU/ASIC advantage
inherent to the algorithm):

- v2 node: `twoored --start-mining <YOUR_WALLET_ADDRESS> --mining-threads N`
  (RPC: `start_mining` on 127.0.0.1:9333).
- v1 node: `./build/src/miner --address <YOUR_WALLET_ADDRESS>
  --daemon-address 127.0.0.1:9333 --threads N`.
- Third-party CPU miners (e.g. xmrig-family) can be pointed at the chain once
  the exact Cryptonight variant parameters are matched against the node
  source (`src/crypto/hash-ops.h` / `hash.h`); parameter mismatches are the
  classic cause of rejected shares - compare, then patch if needed.
  Maintainers welcome miner-compatibility PRs.

## Operate a pool

Pool operators need a full node with RPC on loopback and translate stratum
from miners to the daemon's JSON-RPC:

- `get_block_template` - build work for miners
- `start_mining` - direct node-side mining (single miner)
- block submission: use the daemon's submit interface (verify the exact
  RPC name in the release build with the RPC `help` command; conventions
  follow the Monero/CryptoNote lineage this fork derives from)

Privacy notes for pool operators:

- A pool observes miners' addresses and timestamps. Mitigations:
  fresh subaddress per payout, hidden-service (onion) pool endpoints,
  or a P2Pool-style design (solo-share pool without an operator) which
  removes the metadata hub entirely - a suitable architecture for a
  privacy chain.
- Never log more than the protocol requires; publish your retention policy.

## Discover the network

- Public endpoints are published and signed in `SEEDS.md` (maintainers only,
  verified against `twoore-signing-key.asc`).
- Miners/pool nodes join with `--add-exclusive-node <seed>:9334`.
- Optional later: community node registries, wallet peers.

## Build layers on top

The RPC surface supports wallets, explorers, payout processors and more:
wallets (`twoore-wallet-cli` / `twoore-wallet-rpc`), block explorers
(snapshot and chain RPC), payment processors (subaddresses are the
accounting primitive). Fork freely - BSD-3-Clause, no CLA.

## Ground rules

- Loopback-only RPC unless authenticated (`--rpc-login`).
- Hard-fork/consensus changes are scheduled explicitly (see FORK.md / ROADMAP).
- Security findings go through private vulnerability reporting (SECURITY.md).
