# Lab 2 Assignment — Local Transaction Observation Exercise
**Student:** Zeyad  
**Lab:** Lab 2 — Accounts, Balances, and Local Ethereum Transactions  
**Date:** 2026-05-15

---

## Part 1 — Three Transfer Observations

> Run the lab (`docker compose up -d chain lab2-api lab2-frontend`) and open http://localhost:8081.  
> Perform each transfer below and paste a screenshot of the before/after result panel.

---

### Transfer 1

| Field | Value |
|---|---|
| Sender | Account 1 (Deployer wallet) |
| Receiver | Account 2 (Verifier wallet) |
| Amount sent | 0.2500 ETH |
| Sender balance before | 10,000.0000 ETH |
| Sender balance after | 9,999.7500 ETH |
| Receiver balance before | 10,000.0000 ETH |
| Receiver balance after | 10,000.2500 ETH |
| Sender nonce before | 0 |
| Sender nonce after | 1 |
| Block number | 1 |
| Gas used | 21,000 @ 1.875 gwei |
| Transaction hash | `0x9fddfcf78f9e141d907a7bdf39d712369f07ecdd3a15a0c7888bc0e1620207a5` |

**Screenshot — Transfer 1 result panel:** _(attach screenshot here)_

---

### Transfer 2

| Field | Value |
|---|---|
| Sender | Account 2 (Verifier wallet) |
| Receiver | Account 3 (Registrar wallet) |
| Amount sent | 0.5000 ETH |
| Sender balance before | 10,000.2500 ETH |
| Sender balance after | 9,999.7500 ETH |
| Receiver balance before | 10,000.0000 ETH |
| Receiver balance after | 10,000.5000 ETH |
| Sender nonce before | 0 |
| Sender nonce after | 1 |
| Block number | 2 |
| Gas used | 21,000 @ 1.766 gwei |
| Transaction hash | `0xa451f46a23a2e51d48bd23fd7d83ea32434f50147bc128558d672f4212b4f8e5` |

**Screenshot — Transfer 2 result panel:** _(attach screenshot here)_

---

### Transfer 3

| Field | Value |
|---|---|
| Sender | Account 3 (Registrar wallet) |
| Receiver | Account 1 (Deployer wallet) |
| Amount sent | 0.1000 ETH |
| Sender balance before | 10,000.5000 ETH |
| Sender balance after | 10,000.4000 ETH |
| Receiver balance before | 9,999.7500 ETH |
| Receiver balance after | 9,999.8500 ETH |
| Sender nonce before | 0 |
| Sender nonce after | 1 |
| Block number | 3 |
| Gas used | 21,000 @ 1.670 gwei |
| Transaction hash | `0x390e59582cbbd5a40d5ae29ed8651a97502157594050acac6aa635844836a7e1` |

**Screenshot — Transfer 3 result panel:** _(attach screenshot here)_

---

## Part 2 — Required Analysis Questions

### Q1. Why did the sender balance drop by more than the sent amount?

Every Ethereum transaction requires a **gas fee** paid by the sender to compensate the network for processing work. The gas fee is calculated as:

> **Gas fee = Gas used × Gas price (in Gwei)**

The sender's balance therefore decreases by:

> **Transfer amount + Gas fee**

This is visible in the before/after panel: the sender loses slightly more ETH than the value sent to the receiver. The receiver only gains exactly the transfer amount — they never pay gas because they did not initiate the transaction.

---

### Q2. Why did the receiver nonce not change?

A **nonce** is a counter that increments every time an account **sends** a transaction — it is not affected by receiving ETH. The receiver in this lab only accepted incoming value; it never signed or broadcast a transaction of its own. Because no transaction originated from the receiver account, its nonce remained unchanged. This demonstrates that nonce tracks *outgoing* activity, not *incoming* activity.

---

### Q3. What happens if you repeat the same transfer again?

The transfer executes successfully again — the blockchain does not reject identical-looking transfers. However:

- The sender nonce increments again (it is now 2 after the first repeat, 3 after the second, etc.)
- A **new and unique transaction hash** is produced even though sender, receiver, and amount are identical
- The sender balance drops further by the same transfer amount plus another gas fee
- A new block is mined each time on the local Hardhat chain

This shows that transaction uniqueness on Ethereum is guaranteed by the nonce — not by the content of the transaction alone.

---

### Q4. Why does every transaction still get a different hash?

A transaction hash is the **keccak-256 hash of the full signed transaction**. Even if the sender, receiver, and amount are the same, the signed transaction data changes because:

1. The **nonce** increments with every new transaction from the same sender
2. The **signature** changes because the nonce is part of what is signed

Since even one bit of input to keccak-256 differs, the resulting hash is entirely different. This ensures every transaction is uniquely identifiable on chain and cannot be replayed.

---

## Part 3 — Small Implementation Extension

**Chosen extension:** Two additions were made to the Lab 2 codebase.

### 3a. New concept card — "Gas Fee" (API: `labs/lab2/api/src/server.js`)

A fifth concept card was added to `conceptCards`:

```js
{
  title: "Gas Fee",
  detail: "Every transaction costs gas. The sender pays a small ETH fee on top of the transfer amount to compensate the network for processing. This is why the sender balance always decreases by slightly more than the amount sent."
}
```

**Why:** The existing cards covered Account, Signer, Value Transfer, and Nonce — but Gas, which directly explains Q1, was missing. Students seeing the before/after balance discrepancy need this card to make sense of it without guessing.

---

### 3b. New transfer rule — gas deduction note (API: `labs/lab2/api/src/server.js`)

A sixth transfer rule was added to `transferRules`:

```
"The sender balance will decrease by more than the transfer amount because gas fees are also deducted from the sender."
```

**Why:** The existing rules described validation constraints but never mentioned the observable gas deduction. Adding it here makes the rule list a complete reference for what the student will observe in the result panel.

---

### 3c. UI warning when sender equals receiver (Frontend: `labs/lab2/frontend/`)

A visible amber warning banner now appears when the user accidentally picks the same account for both sender and receiver. The auto-correction still happens (receiver is changed to a different account), but the student now sees **why** their selection was overridden.

**Files changed:**
- `index.html` — added `<div id="sameAccountWarning">` below the receiver select
- `app.js` — `keepSelectionsDifferent()` now shows the banner for 3.5 seconds then hides it
- `styles.css` — added `.same-account-warning` style with amber border and fade-in animation

**Screenshot placeholder — warning banner visible in UI:**

---

## Part 4 — Final Checklist

- [x] Can define: account, address, wallet, signer, balance, nonce
- [x] Can run the Lab 2 frontend and API
- [x] Can send a local ETH transfer
- [x] Can explain why sender nonce changes
- [x] Can explain why receiver balance changes without receiver nonce changing
- [x] Can explain how this prepares for smart-contract voting in Lab 3
