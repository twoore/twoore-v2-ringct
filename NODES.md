# Running a Twoore V2 (RingCT) node

Anyone can run this chain: build from source, run a daemon, mine, and join the
public mesh. No accounts, no permission needed - that is the point.

## Network status (2026-12-21)

- The public mesh is **being deployed** (four operator nodes, Tor hidden
  services). Until the endpoints are published in `SEEDS.md`, every node is
  standalone/solo. The first peer-to-peer link is already proven (two v1 nodes
  syncing over p2p on 2026-12-21).
- When the mesh is live, `SEEDS.md` lists the endpoints; point your daemon at
  them with `--add-exclusive-node` (see below).

## Build

```bash
# Ubuntu 22.04+ (see CI workflow for the full dependency list)
sudo apt-get install -y build-essential cmake pkg-config git \
  libboost-all-dev libssl-dev libzmq3-dev libunbound-dev libsodium-dev \
  libminiupnpc-dev liblzma-dev libreadline-dev libldns-dev libexpat1-dev \
  libgtest-dev libgpgme11-dev libnorm-dev libpgm-dev libhidapi-dev \
  libusb-1.0-0-dev libprotobuf-dev protobuf-compiler libcurl4-openssl-dev
git clone --recursive https://github.com/twoore/twoore-v2-ringct.git twoore && cd twoore
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF ..
make -j$(nproc) twoored
```

## Run a node

```bash
./build/src/twoored --data-dir ~/.twoore-v2 (ringct) \
  --p2p-bind-ip 0.0.0.0 --p2p-bind-port 9334 \
  --rpc-bind-ip 127.0.0.1 --rpc-bind-port 9333
```

- RPC stays on loopback: never expose 9333 to the internet unauthenticated.
- Firewall: only open the p2p port (9334); keep everything else closed.

## Join the network (once SEEDS.md is populated)

```bash
./build/src/twoored --data-dir ~/.twoore-v2 (ringct) \
  --p2p-bind-ip 0.0.0.0 --p2p-bind-port 9334 \
  --rpc-bind-ip 127.0.0.1 --rpc-bind-port 9333 \
  --add-exclusive-node <seed1>:9334 --add-exclusive-node <seed2>:9334
```

## Privacy mode (optional, recommended)

Run the daemon under torsocks so every connection and DNS lookup travels
through Tor (hide-my-port + allow-local-ip + no-igd). See Monero's official
Tor guide for the architecture:
https://docs.getmonero.org/running-node/monerod-tori2p/

## Mine

```bash
./build/src/twoored --start-mining <YOUR_WALLET_ADDRESS> --mining-threads 4
```
(or use the RPC `start_mining` with your own address - never share keys)

## Security

- Report vulnerabilities via GitHub private vulnerability reporting (SECURITY.md).
- Never run RPC beyond loopback without authentication.
- Verify releases against `twoore-signing-key.asc`.
