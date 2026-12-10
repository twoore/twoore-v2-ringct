# Twoore V2 (RingCT)

Private digital cash with RingCT. Fair launch. No premine. No ICO.

## What it is

Twoore V2 is a privacy-preserving blockchain with RingCT (Ring Confidential
Transactions) — amounts and sender identity are hidden by cryptography.
Every coin that exists was mined. No premine, no ICO, no founders allocation.

Mining is built into the daemon. There is no separate miner binary.

## Network parameters

| Parameter | Value |
|-----------|-------|
| Algorithm | ASIC-resistant proof-of-work |
| Block time | 120 seconds |
| Address prefix | `Bh...` |
| RPC port | 9333 (localhost only) |
| P2P port | 9334 |
| Coinbase maturity | 60 confirmations |
| Premine | None |

## Build from source

**macOS:**

```bash
xcode-select --install
sudo port install cmake boost libevent openssl pkgconfig autoconf automake libtool
```

**Linux (Ubuntu / Debian):**

```bash
sudo apt update
sudo apt install -y build-essential cmake pkg-config libboost-all-dev libssl-dev libzmq3-dev libunbound-dev libsodium-dev libunwind8-dev liblzma-dev libreadline6-dev libldns-dev libexpat1-dev git autoconf automake libtool
```

### Build

```bash
git clone https://github.com/twoore/twoore-v2-ringct.git
cd twoore-v2-ringct
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF
make -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)
```

Binaries:

- `build/bin/twoored` — node and miner
- `build/bin/twoore-wallet-cli` — wallet CLI

## Run a full node

```bash
mkdir -p ~/.twoore-v2
~/twoore-v2-ringct/build/bin/twoored --data-dir ~/.twoore-v2 --p2p-bind-port 9334 --rpc-bind-port 9333 --add-peer PEER_IP:9334 --detach
```

Replace `PEER_IP` with a current peer. Peer list: https://twoore.org

## Create a wallet

```bash
~/twoore-v2-ringct/build/bin/twoore-wallet-cli --daemon-address 127.0.0.1:9333 --generate-new-wallet ~/.twoore-v2/wallets/mywallet.keys
```

Choose a password and write down the 25-word seed. The seed is the only recovery — lose it and the coins are gone.

The wallet prints its address (starting with `Bh...`). Save it.

```bash
cp -a ~/.twoore-v2/wallets ~/twoore-v2-wallet-backup-$(date +%Y%m%d)
```

## Mine to your own address

Mining is built into `twoored`. Once the node is running:

```bash
curl -s http://127.0.0.1:9333/start_mining -d {"miner_address":"YOUR_V2_ADDRESS","threads_count":4}
```

Expected: `{"status": "OK"}`

The miner address must be in the JSON body. The `--start-mining` CLI flag is not supported in this release.

## Verify mining

```bash
curl -s http://127.0.0.1:9333/mining_status | python3 -m json.tool
```

## Check balance

```bash
~/twoore-v2-ringct/build/bin/twoore-wallet-cli --daemon-address 127.0.0.1:9333 --wallet-file ~/.twoore-v2/wallets/mywallet.keys
```

Inside the wallet, run `refresh` then `balance`. Coins unlock after 60 confirmations.

## License

See [LICENSE](LICENSE).
