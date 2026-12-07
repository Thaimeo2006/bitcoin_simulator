# 🪙 Python Bitcoin Simulator

A Bitcoin-inspired blockchain and cryptocurrency network simulator written entirely in Python. This project is designed for educational purposes to demonstrate the core mechanisms of a decentralized cryptocurrency system, including elliptic-curve cryptography, Proof-of-Work (PoW) consensus, peer-to-peer (P2P) networking, and wallet management.

## ✨ Features

- **Cryptography & Wallets**: Generates SECP256k1 public/private key pairs using the `ecdsa` library with DER-encoded signatures and SHA-256 hashing.
- **Transactions**: Creates, signs, and verifies peer-to-peer transactions, prevents duplicate `txid`s, validates sender balances across both the confirmed chain and the mempool, and supports coinbase reward transactions (`50` coins per block) for miners.
- **Mining & Blocks**:
  - Proof-of-Work consensus (searching for a valid 32-bit `nonce` below the difficulty target).
  - Merkle root calculation over block transactions.
  - Automatic difficulty target adjustment (`adjust_target`) every `2016` blocks based on block timestamps (using a lower initial genesis target `2000ffff` for local simulation).
- **Peer-to-Peer (P2P) Network**:
  - Uses Flask to expose HTTP API endpoints for node-to-node and wallet-to-node communication.
  - Synchronizes blockchain state on startup and resolves chain conflicts using the **Longest Chain Rule**.
  - Broadcasts new transactions (mempool) and newly mined blocks to peer nodes concurrently using threads.
  - Runs the HTTP listener and mining loop in parallel via Python `multiprocessing`, interrupting active mining when a valid block is received from the network.
- **Interactive CLI Wallet**: Command-line interface (`wallet.py`) to inspect the blockchain, view your wallet address, check balances, and create/broadcast transactions.

## 📁 Project Structure

- `core.py`: Core blockchain primitives (`Wallet`, `Transaction`, `Block`), Merkle tree computation, and compact target encoding/decoding (`target_to_num`, `num_to_target`).
- `miner.py`: P2P node server, Flask HTTP API, blockchain & mempool state management, conflict resolution, mining process, and state persistence (`chain.json`, `my_wallet.json`).
- `wallet.py`: Interactive CLI wallet client for querying nodes and sending transactions.
- `node_ips.json`: JSON list of peer node URLs (e.g., `["http://127.0.0.1:5000"]`).
- `requirement.txt`: Python package dependencies (`ecdsa>=0.9`, `flask>=3.1`, `requests>=2.32`).
- `report.pdf`: Project report.

## 🚀 Installation

1. Clone this repository:

```bash
git clone https://github.com/Thaimeo2006/bitcoin_simulator.git
cd bitcoin_simulator
```

2. Install the required dependencies (Python 3.x recommended inside a virtual environment):

```bash
pip install -r requirement.txt
```

## 🛠 Usage

### 1. Start a Miner Node

Each node uses `node_ips.json` to discover peers in the network (for example, `["http://127.0.0.1:5001"]`). If you are running a single standalone node, you can leave it as `[]` or omit it.

Start a node on a specified port (default is `5000`):

```bash
python miner.py 5000
```

On the first run, the node automatically creates a wallet file (`my_wallet.json`) and, if no running peer or saved `chain.json` is found, mines the Genesis Block. Pressing `Ctrl+C` cleanly shuts down the node and saves the current chain and target to `chain.json`.

**Running multiple nodes locally (to test P2P):**

Run separate working directories (or machines) with `node_ips.json` pointing each node to the other's address and port, for example:
- Node 1: `python miner.py 5000` (with `node_ips.json` containing `["http://127.0.0.1:5001"]`)
- Node 2: `python miner.py 5001` (with `node_ips.json` containing `["http://127.0.0.1:5000"]`)

### 2. Use the Interactive CLI Wallet

Ensure `node_ips.json` contains at least one active node URL (e.g., `["http://127.0.0.1:5000"]`), then open a new terminal and run:

```bash
python wallet.py
```

The interactive menu will appear:

```plaintext
BLOCKCHAIN CLI WALLET
...
Make a choice by enter the number...
1. Check the current chain
2. Show your public key
3. Show your balance
4. Make new transaction
5. Exit
```

**Notes when sending a transaction:**
- Copy the recipient's wallet address (the hex-encoded public key printed by option `2` or on startup).
- Enter an integer (`int`) transaction amount.
- The transaction is added to the node's mempool, broadcast to peers, and triggers mining (miners wait for at least one transaction in the mempool before mining a new block). Balances update immediately in queries as `chain + mempool` balance and are confirmed once included in a mined block.

## 🌐 Node HTTP API Endpoints

`miner.py` exposes the following Flask endpoints:

- `GET /receive_chain` — Returns the node's current `target` and full `chain`.
- `POST /get_new_block` — Validates and appends a mined block from a peer, or triggers Longest Chain conflict resolution.
- `POST /make_new_transaction` — Validates a transaction's signature, `txid`, and sender balance, adds it to the mempool, and broadcasts it to peers.
- `GET /balance/<public_key>` — Returns the combined confirmed and mempool balance for a given hex public key.

## ⚠️ Disclaimer

This is a simulation project built strictly for educational and research purposes. Its networking layer (HTTP API instead of raw TCP sockets), local persistence (unencrypted JSON files for `my_wallet.json` and `chain.json`), and Flask debug mode are **not** hardened or suitable for production use. Do not use this codebase to store or transact real assets.

## 🤝 Contributing

Contributions, issue reports, and pull requests are welcome to help make this project a better learning resource.
