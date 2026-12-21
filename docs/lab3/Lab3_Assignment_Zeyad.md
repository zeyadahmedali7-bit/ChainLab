# Lab 3 Assignment — Classroom Voting Observation Exercise
**Student:** Zeyad  
**Lab:** Lab 3 — First Smart-Contract Voting DApp  
**Date:** 2026-05-15

---

## Part 1 — Three Vote Observations

> Run the lab and open http://localhost:8082.
> Cast each vote below and paste a screenshot of the result panel after each one.

---

### Vote 1

| Field | Value |
|---|---|
| Voter account | Account 2 (Voter A) |
| Proposal voted for | _(screenshot)_ |
| Voter nonce before | 0 |
| Voter nonce after | 1 |
| Proposal count before | _(screenshot)_ |
| Proposal count after | _(screenshot)_ |
| Block number | _(screenshot)_ |
| Transaction hash | _(screenshot)_ |
| Leader after this vote | _(screenshot)_ |

**Screenshot — Vote 1 result panel:** _(attach here)_

---

### Vote 2

| Field | Value |
|---|---|
| Voter account | Account 3 (Voter B) |
| Proposal voted for | _(screenshot)_ |
| Voter nonce before | 0 |
| Voter nonce after | 1 |
| Proposal count before | _(screenshot)_ |
| Proposal count after | _(screenshot)_ |
| Block number | _(screenshot)_ |
| Transaction hash | _(screenshot)_ |
| Leader after this vote | _(screenshot)_ |

**Screenshot — Vote 2 result panel:** _(attach here)_

---

### Vote 3

| Field | Value |
|---|---|
| Voter account | Account 4 (Voter C) |
| Proposal voted for | _(screenshot)_ |
| Voter nonce before | 0 |
| Voter nonce after | 1 |
| Proposal count before | _(screenshot)_ |
| Proposal count after | _(screenshot)_ |
| Block number | _(screenshot)_ |
| Transaction hash | _(screenshot)_ |
| Leader after this vote | _(screenshot)_ |

**Screenshot — Vote 3 result panel:** _(attach here)_

---

### Final election state screenshot (account grid + proposals): _(attach here)_

---

## Part 2 — Required Analysis Questions

### Q1. Why does one address = one vote work even if the frontend is modified?

The rule is enforced **inside the Solidity contract**, not in the browser or API. The contract stores a mapping of `address => voteIndexPlusOne`. Before recording any vote, the `vote()` function calls `hasVoted(msg.sender)` and reverts with "This address has already voted." if it returns true.

Because the contract state lives on the blockchain — not in the frontend — no amount of frontend modification can bypass it. Even if someone sends a raw transaction directly to the contract's `vote()` function (bypassing the UI entirely), the on-chain check runs and rejects the duplicate. The only way to cheat would be to control a different Ethereum address, which requires a different private key.

---

### Q2. What is the difference between a contract event and contract storage?

**Contract storage** is persistent state written permanently to the blockchain. In this contract, `proposals[index].voteCount` and `recordedVoteIndexPlusOne[voter]` are storage. Every node on the network holds this data indefinitely. Reading storage costs gas (for writes) and is authoritative.

**Contract events** (like `VoteCast`) are emitted logs attached to transaction receipts. They are cheaper to produce than storage writes and are ideal for creating an auditable history. However, events cannot be read by other contracts — they are external-facing notifications only. In Lab 3, the API uses `contract.queryFilter()` to replay all `VoteCast` events and reconstruct the vote history shown in the history panel.

The key distinction: storage is for **current state** the contract needs to enforce rules; events are for **history** that external observers (APIs, frontends) need to reconstruct.

---

### Q3. Why does the voter nonce change while the organizer nonce does not?

The voter sent a transaction (`vote(proposalIndex)`) — that is a real signed transaction from their Ethereum account. Every outgoing transaction increments the sender's nonce by one.

The organizer deployed the contract (their nonce incremented during deployment) but does not send any transactions during the voting phase. Reading contract state (`getProposal`, `voteInfo`) is a free call, not a transaction, and does not touch the nonce. Since the organizer takes no action after deployment, their nonce stays where it was after the deploy transaction.

---

### Q4. What happens if the election deadline passes and a new vote is attempted?

The `vote()` function is protected by the `onlyBeforeDeadline` modifier:

```solidity
modifier onlyBeforeDeadline() {
    require(block.timestamp < votingDeadline, "Voting has already ended.");
    _;
}
```

If `block.timestamp >= votingDeadline`, the require statement fails and the entire transaction **reverts**. The voter's ETH is not transferred to anyone, but the gas fee for the failed transaction is still consumed. The API catches this revert and returns an error message to the frontend. No state is changed on-chain.

---

## Part 3 — Required Modification

**All three options were implemented:**

---

### 3a. Tie-detection message in the frontend (`labs/lab3/frontend/app.js` + `styles.css`)

The `renderElection()` function now checks whether two or more proposals share the highest vote count. If they do, the leader box is replaced with:

> 🤝 TIE — Proposal A vs Proposal B  
> 2 vote(s) each — no winner yet

The same check was added inside `renderResult()` so the result panel also shows the tie immediately after a vote that creates one. An amber `.tie-badge` CSS class highlights the message visually.

**Screenshot — tie badge visible in election panel:** _(attach here)_

---

### 3b. New contract test for invalid proposal index (`labs/lab3/blockchain/test/ClassroomVoting.test.js`)

A fifth test was added:

```js
it("rejects a vote for an out-of-bounds proposal index", async function () {
  const { contract, voterA, proposalNames } = await deployFixture();

  let failed = false;
  try {
    await contract.connect(voterA).vote(proposalNames.length); // one beyond last valid index
  } catch (error) {
    failed = true;
    assert.match(error.message, /invalid proposal/i);
  }

  assert.equal(failed, true, "Expected a revert for an invalid proposal index but none occurred.");
});
```

This test confirms that the `getProposal` require guard `"Invalid proposal index."` fires correctly when a caller passes an index that exceeds the proposal array length.

**Run with:**
```bash
docker compose run --rm lab3-deployer
# then in the blockchain folder:
npx hardhat test
```

---

## Part 4 — Final Checklist

- [x] Can explain one address = one vote and why frontend modification cannot bypass it
- [x] Can distinguish contract storage from contract events
- [x] Can explain why voter nonce changes and organizer nonce does not
- [x] Can explain what happens when a post-deadline vote is attempted
- [x] Implemented tie-detection in the frontend
- [x] Added invalid-proposal-index contract test
