# 🛒 MarketBTC - Bitcoin-Native Decentralized Marketplace

**MarketBTC** is a fully decentralized marketplace protocol built on the **Stacks blockchain**, enabling seamless Bitcoin settlement for direct sales and auctions. It provides a trust-minimized environment for merchants and buyers, leveraging Clarity smart contracts and the security of Bitcoin via Stacks.

---

## 🔍 Overview

MarketBTC empowers users to:

* **Register and verify brands**
* **List products for direct sale or auction**
* **Bid on auctioned products**
* **Settle payments in STX with Bitcoin-finality**
* **Leave on-chain reviews**
* **Enforce escrow logic in auctions**

Platform fees are transparently enforced, and all value transfers are done via Clarity’s native STX functions. The marketplace is designed for composability and minimal trust.

---

## 🧱 System Architecture

```
+-------------------------+         +----------------------------+
|     Buyers & Bidders    |<------->|      MarketBTC Contract     |
+-------------------------+         +----------------------------+
                                            |         ^
                                            v         |
                                +---------------------------+
                                |    STX Transfers & Fees    |
                                +---------------------------+
                                            |
                                            v
                                  +---------------------+
                                  |   Bitcoin Settlement |
                                  |  (via Stacks Layer)  |
                                  +---------------------+
```

---

## ⚙️ Contract Architecture

### Constants

| Name             | Description                         |
| ---------------- | ----------------------------------- |
| `contract-owner` | Owner address (set at deploy time)  |
| `platform-fee`   | Platform fee (e.g., 2.5% = 25/1000) |
| Error constants  | Structured error handling for UX    |

---

### Data Variables

* `platform-fee`: Platform's cut from each transaction (default: 2.5%)
* `product-counter`: Auto-incremented ID for product listings

---

### Maps & Storage

| Map        | Key(s)                                  | Value Fields                                                           |
| ---------- | --------------------------------------- | ---------------------------------------------------------------------- |
| `Brands`   | `principal`                             | `name`, `verified`, `created-at`                                       |
| `Products` | `uint (product-id)`                     | `brand`, `name`, `description`, `price`, `available`, `is-auction`     |
| `Auctions` | `uint (product-id)`                     | `end-block`, `min-price`, `highest-bid`, `highest-bidder`, `is-active` |
| `Reviews`  | Composite Key: `{product-id, reviewer}` | `rating`, `comment`, `timestamp`                                       |

---

### Public Functions

#### 🔹 Brand Management

* `register-brand(name)`: Register brand (non-verified by default)
* `verify-brand(brand)`: Contract owner verifies brand authenticity

#### 🔹 Direct Sale

* `list-product(name, description, price)`: List a product for fixed-price sale
* `purchase-product(product-id)`: Purchase product directly (STX settlement)

#### 🔹 Auction

* `create-auction(...)`: List product as an auction with a minimum price and duration
* `place-bid(product-id, amount)`: Place a bid with STX, managed through contract escrow
* `end-auction(product-id)`: Finalize auction, distribute funds and update product status

#### 🔹 Reviews

* `add-review(product-id, rating, comment)`: Leave a review on a product (max rating: 5)

---

### Read-Only Functions

* `get-product(product-id)`
* `get-brand(principal)`
* `get-auction(product-id)`
* `get-review(product-id, reviewer)`

These are view functions for frontend integrations or indexers.

---

## 🔄 Data Flow (For Auctions)

```mermaid
graph TD
A[Seller creates auction] --> B[Contract stores product & auction data]
C[User places bid] --> D[STX transferred to contract as escrow]
D --> E[Previous bidder refunded if applicable]
F[Block height >= end-block] --> G[Seller or anyone ends auction]
G --> H[Funds distributed: platform fee + seller payout]
H --> I[Product marked unavailable & auction closed]
```

---

## 🔐 Security Considerations

* **Escrow Logic**: All bids are held in contract custody until auction ends.
* **Fee Enforcement**: Fees are calculated and deducted automatically from each transaction.
* **Authorization**: Brand verification is restricted to contract owner.
* **Replay Safety**: Listing and auction IDs are monotonic and stored on-chain.

---

## 📦 Extensibility & Future Features

* NFT integration for digital goods
* Dispute resolution mechanisms
* Decentralized moderation (DAO-based)
* Off-chain indexing for scalable search/filter
* Lightning payments via sBTC integration

---

## 📜 Deployment Notes

* Written in Clarity (Stacks smart contract language)
* Deployed on [Stacks Blockchain](https://www.stacks.co)
* Bitcoin-native settlement via Stacks’ Proof-of-Transfer (PoX)

---

## ✅ Testing & Auditing

* All transactional paths include `asserts!` and `unwrap!` safety checks
* Test cases should include:

  * Brand registration & verification
  * Listing & purchasing products
  * Auction lifecycle with multiple bids
  * Edge cases: low bids, expired auctions, zero balances

---

## 📄 License

This smart contract is open-source under the MIT License. Use at your own risk. Security audits are recommended before production deployments.
