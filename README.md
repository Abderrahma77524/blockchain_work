Santos

# blockchain_work

A lightweight, educational blockchain simulation built with Python and Flask. This project demonstrates the core mechanics of a decentralized ledger, including **Proof of Work (PoW)**, **RSA digital signatures**, and a **consensus algorithm** for synchronizing multiple nodes in a peer-to-peer network.

## Key Features

- **Full Blockchain Management:** Initialize a chain with a genesis block and append new blocks via mining.
- **Proof of Work (PoW):** Implement a customizable difficulty-based mining algorithm to secure the network.
- **Digital Signatures:** Create and verify transactions using RSA public/private key cryptography (via `PyCryptodome`).
- **Consensus Protocol:** Resolve chain conflicts between distributed nodes by automatically selecting the longest and most valid chain.
- **Interactive Web Interfaces:**
  - **Main Node (`/blockchain`):** View the chain, manage pending transactions, mine blocks, and register other nodes.
  - **Client App (`/blockchain_client`):** Generate wallets, create signed transactions, and broadcast them to the network.

## Tech Stack

- **Language:** Python 3.7+
- **Web Framework:** Flask & Flask-CORS
- **Cryptography:** PyCryptodome (RSA key generation, signing, verification)
- **Networking:** Requests library for inter-node HTTP communication
- **Frontend:** HTML, CSS, JavaScript (served via Flask templates)

## Project Structure

```

blockchain_work/
├── blockchain/                 # Core blockchain node
│   ├── blockchain.py           # Main logic (chain, PoW, consensus, API routes)
│   ├── static/                 # CSS and client-side JS for the node UI
│   └── templates/              # HTML pages (dashboard, configuration)
├── blockchain_client/          # Transaction client & wallet manager
│   ├── blockchain_client.py    # Wallet creation, transaction signing & sending
│   ├── static/                 # CSS and JS for the client UI
│   └── templates/              # HTML pages (create wallet, send transaction)
├── LICENSE                     # MIT License
└── README.md                   # Project documentation

```

## Installation & Setup

Follow these steps to run the project on your local machine.

**1. Clone the repository:**
```bash
git clone https://github.com/Abderrahma77524/blockchain_work.git
cd blockchain_work
```

2. Create and activate a virtual environment (recommended):

```bash
python3 -m venv venv
source venv/bin/activate      # On Linux/Mac
# OR
venv\Scripts\activate         # On Windows
```

3. Install dependencies:

```bash
pip install flask flask-cors pycryptodome requests
```

Usage Guide (Step-by-Step)

1. Start the Main Blockchain Node

Open your first terminal and run:

```bash
python blockchain/blockchain.py
```

This starts the main server on http://127.0.0.1:8000. This interface displays the blockchain, pending transactions, and allows you to mine new blocks.

2. Start the Transaction Client

Open a second terminal (keep the first one running) and run:

```bash
python blockchain_client/blockchain_client.py -p 8001
```

This starts the client server on http://127.0.0.1:8001. This interface is used to manage wallets and create/sign transactions.

3. Create a Wallet (Generate RSA Keys)

· Navigate to http://127.0.0.1:8001.
· Click "Create New Wallet" (or go to /wallet/new).
· The system generates a Public Key (your address) and a Private Key (used for signing). Copy and save both in a secure text file for the next step.

4. Create and Send a Signed Transaction

· On the client interface (8001), go to "Make Transaction".
· Fill in the form:
  · Sender Public Key: Paste your generated public key.
  · Sender Private Key: Paste your private key (this signs the transaction).
  · Recipient Public Key: Paste another user's public key (or reuse your own for testing).
  · Amount: Enter any number (e.g., 10).
· Click "Send". The client will digitally sign the transaction and broadcast it to the main node (8000).

5. Mine the Pending Transaction

· Switch to the main node at http://127.0.0.1:8000.
· You will see your transaction listed under "Pending Transactions".
· Click the "Mine" button. The node solves the Proof of Work puzzle, creates a new block containing your transaction, and appends it to the chain.
· The block will now appear in the blockchain visualization.

6. Simulate a Multi-Node Network

· Open a third terminal and start another node on a different port:
  ```bash
  python blockchain/blockchain.py -p 8002
  ```
· Go to the main node (8000), navigate to the "Configure Nodes" section, and add http://127.0.0.1:8002 to the network.

7. Test the Consensus Algorithm

· Mine a few blocks on Node 1 (8000) so it has a longer chain.
· Open Node 2 (8002) in your browser. Its chain is shorter.
· On Node 2, click the "Resolve" button (or call /nodes/resolve).
· Node 2 will query Node 1, validate its longer chain, and automatically replace its own chain with the valid one. Consensus is achieved!

API Endpoints (RESTful)

Method Endpoint Description
GET /chain Returns the full blockchain in JSON format.
GET /mine Mines a new block containing all pending transactions.
POST /transactions/new Adds a new signed transaction to the pending pool.
POST /nodes/register Registers a new node in the network.
GET /nodes/resolve Triggers the consensus protocol to sync with the longest chain.

Configuration

· Mining Difficulty: Adjust the MINING_DIFFICULTY variable inside blockchain/blockchain.py (default is 2). Higher values (e.g., 4 or 5) increase the computational effort required to mine new blocks, simulating real-world blockchain behavior.
· Ports: Use the -p flag to run instances on different ports (e.g., -p 8002).

Important Notes

· In-Memory Storage: All data (blocks, transactions, wallets) is stored in memory. Restarting a server will reset its state. This is designed for educational demonstrations only.
· Educational Purpose: This project is built to help understand the underlying concepts of blockchain technology. It is not production-ready and does not include persistent databases or advanced security features.

License

This project is open-source and available under the MIT License. See the LICENSE file for more details.

---

Repository: github.com/Abderrahma77524/blockchain_work
