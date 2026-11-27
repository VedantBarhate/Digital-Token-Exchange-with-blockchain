# Digital Token Exchange with Blockchain

A command-line digital token exchange written in Python. Users can create accounts, buy and sell a custom token against a broker, send tokens to other users, and **mine blocks** with a proof-of-work blockchain to earn rewards. All state, including the chain itself, is stored in a MySQL database.

> Built as an educational project to demonstrate how an exchange, a bonding-curve-style price model, and a simple blockchain fit together. It is **not** intended for real money or production use (see [Limitations](#limitations)).

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Database Schema](#database-schema)
- [Limitations](#limitations)
- [Possible Improvements](#possible-improvements)
- [Author](#author)

---

## Features

- **User accounts**: sign up and log in with email and password. Each user gets a unique account number and a personal *transaction key* that must be entered to authorise every buy, sell or send.
- **Buy tokens** from the broker using your rupee (₹) balance.
- **Sell tokens** back to the broker and receive ₹ in your balance.
- **Send tokens** to any other user by account number, with a confirmation step showing the receiver's name.
- **Dynamic pricing**: the token price is recalculated after every buy or sell.
- **Price graph**: plots token price over time with Matplotlib.
- **Proof-of-work mining**: mine pending transactions into a new block and earn **50 tokens** as a reward.
- **Persistent blockchain**: blocks are hash-linked (SHA-256) and stored in MySQL; a genesis block is created automatically on first run.
- **Transaction history** per user, plus live token statistics (capital, total and available supply, price, market cap).

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3 |
| Database | MySQL |
| DB driver | `mysql-connector-python` |
| Hashing | `hashlib` (SHA-256) |
| Plotting | `matplotlib` |
| Interface | Command line (CLI) |

---

## How It Works

### Token pricing

The exchange starts with a fixed supply and a capital pool:

| Parameter | Initial value |
|-----------|---------------|
| Total tokens | 1,000,000,000 |
| Available tokens | 1,000,000,000 |
| Capital | ₹1,000,000,000 |
| Price | ₹1.00 |

On every trade the price is recomputed as:

```
price = capital / total_tokens
```

- **Buy**: capital increases by `tokens × price`, available supply decreases, so the price goes **up**.
- **Sell**: capital decreases by `tokens × price`, available supply increases, so the price goes **down**.
- Each change is written to the `price_graph` table and every user's personal market value (`tokens × price`) is refreshed.

### Transactions and mining

1. Buys, sells, sends and mining rewards are recorded in the `transactions` table with `in_block = 'False'` (pending).
2. A user chooses **Mine Block**. The miner bundles all pending transactions into a candidate block linked to the previous block's hash.
3. The miner increments a **nonce** until the SHA-256 hash starts with `0000` (difficulty 4).
4. If no other block was added while mining, the block is appended to `blockchain_db`, pending transactions are marked `in_block = 'True'`, and the miner receives **50 tokens**. Otherwise the miner gets no reward.

### Block format

Each block is stored as a single `&`-separated string:

```
index & previous_hash & timestamp & transactions & hash & nonce
```

The hash is `SHA-256(index + previous_hash + timestamp + data + nonce)`.

```
┌────────────┐   ┌────────────┐   ┌────────────┐
│  Genesis   │──▶│  Block 1   │──▶│  Block 2   │──▶ ...
│  prev: "0" │   │ prev: hash │   │ prev: hash │
└────────────┘   └────────────┘   └────────────┘
```

---

## Project Structure

```
Digital Token Exchange with blockchain/
├── main.py                # Entry point: auth flow, home menu, token stats, price graph
├── user.py                # User class: profile, buy, sell, send, mine, balance, history
├── blockchain.py          # Block and Blockchain classes, SHA-256 hashing, genesis block
├── token_fundamentals.py  # Reads/updates token stats (capital, supply, price, market cap)
├── token_transactions.py  # Pending / mined transaction records
├── pricegraph.py          # Price history storage
├── mysqlessentials.py     # Shared MySQL connection and cursor
└── databaseconfig.py      # One-time database and table creation
```

---

## Getting Started

### Prerequisites

- Python 3.8+
- A running MySQL server
- pip

### 1. Clone the repository

```bash
git clone https://github.com/VedantBarhate/Digital-Token-Exchange-with-blockchain.git
cd "Digital-Token-Exchange-with-blockchain/Digital Token Exchange with blockchain"
```

### 2. Install dependencies

```bash
pip install mysql-connector-python matplotlib
```

### 3. Configure database credentials

Connection details are currently hard-coded in **two** files. Update both to match your MySQL setup:

- `databaseconfig.py`
- `mysqlessentials.py`

```python
mysql.connector.connect(host="localhost", user="root", passwd="YOUR_PASSWORD", ...)
```

### 4. Initialise the database (run once)

```bash
python databaseconfig.py
```

This creates the `digitaltokenexchangewithblockchain` database, all tables, and the initial token statistics row.

> ⚠️ Run this script **only once**. It inserts the initial `token_stats` row every time it runs, so running it again would create duplicate rows.

### 5. Start the application

```bash
python main.py
```

---

## Usage

On launch you will see the authentication page:

```
1. Login
2. Create Account
3. Exit
```

After logging in, the home menu offers:

| # | Option | Description |
|---|--------|-------------|
| 1 | See Profile | Account number, balance, tokens, blocks mined, reward tokens, personal market value |
| 2 | Buy Tokens | Buy from the broker at the current price (requires transaction key) |
| 3 | Send Tokens | Transfer tokens to another account number |
| 4 | Sell Tokens | Sell tokens back to the broker for ₹ |
| 5 | Mine Block | Mine pending transactions and earn 50 tokens |
| 6 | Previous Transactions | Your full transaction history |
| 7 | See Current Stats for Tokens | Capital, total and available tokens, price, market cap |
| 8 | Add Balance | Top up your ₹ balance |
| 9 | See Price Graph | Plot of price against time |
| 10 | Exit | Close the connection and quit |

### Suggested first run

1. Create two accounts (e.g. Alice and Bob) with some starting balance.
2. Log in as Alice and **buy** some tokens, then check the price change under *Stats*.
3. **Send** tokens to Bob using his account number.
4. **Mine a block** to confirm the pending transactions and collect the reward.
5. Open the **price graph** to see how trades moved the price.

---

## Database Schema

| Table | Purpose | Columns |
|-------|---------|---------|
| `token_stats` | Global token state (single row) | Capital, Tokens, Available_Tokens, Price, Market_Cap, last_acc_no |
| `users` | Registered users | User_Id, Name, Email, Password, Account_no, Transaction_Key, Balance, Tokens, Blocks_Mined, Reward_tokens, Transactions, Personal_Cap |
| `transactions` | Every transaction, pending or mined | from_, to_, n, amount, date_time, in_block |
| `blockchain_db` | The chain | Block, Info, Mined_by, Date_time |
| `price_graph` | Price history | date_time, price |

---

## Limitations

This project is a learning exercise, and several design choices make it unsuitable for real-world use:

- **Plain-text passwords and transaction keys** are stored in the database; they should be hashed with something like bcrypt or argon2.
- **SQL queries are built with f-strings**, which is vulnerable to SQL injection. Parameterised queries should be used instead.
- **Hard-coded database credentials** in source files; these should come from environment variables or a config file.
- **Not fully atomic**: multi-step operations such as buy and send update several tables with intermediate commits, so a failure part-way can leave inconsistent data.
- **Single-node "blockchain"**: the chain lives in one MySQL table, so there is no peer-to-peer network or consensus, and no chain-validation routine is run.
- **Fixed mining difficulty** and a fixed reward of 50 tokens.
- **CLI only**, with recursive input handling that can be improved with loops.

---

## Possible Improvements

- Parameterised SQL queries and hashed credentials
- Environment-based configuration (`.env`) and a `requirements.txt`
- Database transactions (commit/rollback) around each trade
- Chain validation and integrity checks
- Order book and user-to-user trading at user-defined prices
- Web or GUI front end (Flask, Django or Tkinter)
- Unit tests

---

## Author

**Vedant Barhate**: [@VedantBarhate](https://github.com/VedantBarhate)
