# 🚀 Blockchain Fundamentals
### Learning Journey Through the Bitcoin Whitepaper

![Bitcoin](https://img.shields.io/badge/Bitcoin-Whitepaper-orange?style=for-the-badge&logo=bitcoin)
![Ethereum](https://img.shields.io/badge/Ethereum-Smart_Contracts-627EEA?style=for-the-badge&logo=ethereum)

---

## 📌 Introduction

The **Bitcoin: A Peer-to-Peer Electronic Cash System** whitepaper, written by Satoshi Nakamoto in 2008, introduced a decentralized way to transfer digital money without banks or intermediaries.

This assignment explores how Bitcoin transactions work, how nodes and miners maintain the network, and how Ethereum extends blockchain through smart contracts.

---

## 📖 1. Key Concepts from the Bitcoin Whitepaper

- 🌐 **Peer-to-Peer Network:** Direct transactions between users without a central authority.
- 🔐 **Digital Signatures:** Private keys authorize transactions, while public keys help verify them.
- ⛓️ **Blockchain:** Blocks are connected using cryptographic hashes, making historical records difficult to modify.
- ⚙️ **Proof of Work:** Miners solve computational puzzles to produce valid blocks.
- 🤝 **Decentralization:** Independent nodes maintain and verify the blockchain.

---

## 💸 2. How a Bitcoin Transaction Works

**Example:** Sending `0.01 BTC` from one wallet to another.

```text
👤 Sender Wallet
       |
       ▼
🔐 Transaction Signed
       |
       ▼
🌐 Transaction Broadcast
       |
       ▼
🖥️ Nodes Validate
       |
       ▼
📥 Mempool
       |
       ▼
⛏️ Miners Perform Proof of Work
       |
       ▼
📦 New Block Created
       |
       ▼
🔍 Nodes Verify Block
       |
       ▼
⛓️ Blockchain Updated
       |
       ▼
✅ Transaction Confirmed
```

### Transaction Steps

1. **Creation:** Sender enters the receiver's address and amount.
2. **Signing:** Wallet signs the transaction using the private key.
3. **Broadcasting:** Transaction is shared with Bitcoin nodes.
4. **Validation:** Nodes check signatures, available UTXOs, and spending rules.
5. **Mempool:** Valid transactions wait to be included in a block.
6. **Mining:** Miners compete using Proof of Work.
7. **Confirmation:** The valid block is added to the blockchain.

Each subsequent block adds another confirmation.

---

## 🖥️ 3. Nodes vs Miners

| 🖥️ Nodes | ⛏️ Miners |
|---|---|
| Maintain blockchain data. | Create candidate blocks. |
| Validate transactions. | Select transactions. |
| Verify blocks. | Perform Proof of Work. |
| Reject invalid data. | Compete to add blocks. |

**Key Point:** Nodes verify the rules, while miners compete to produce new blocks. Not every node is a miner.

---

## 🔷 4. How Ethereum Extends Blockchain

Ethereum introduced a programmable blockchain where developers can deploy smart contracts and build decentralized applications.

| Concept | Description |
|---|---|
| 📜 Smart Contracts | Programs that execute predefined rules on the blockchain. |
| ⚙️ EVM | Environment for executing Ethereum smart contracts. |
| ⛽ Gas Fees | Fees paid for computational operations. |
| 🌍 DApps | Applications powered by smart contracts. |
| 🔒 Proof of Stake | Ethereum's consensus mechanism using validators and staked ETH. |

---

## ⚖️ 5. Bitcoin vs Ethereum

| Feature | Bitcoin | Ethereum |
|---|---|---|
| Purpose | Digital Currency | Programmable Blockchain |
| Consensus | Proof of Work | Proof of Stake |
| Participants | Miners | Validators |
| Smart Contracts | Limited Scripting | General-Purpose |
| Native Currency | BTC | ETH |

---

## 💡 6. Key Takeaways

Through this assignment, I understood:

- How decentralized payments work without banks.
- How cryptography protects transactions.
- How blockchain stores transactions in linked blocks.
- How nodes and miners maintain the Bitcoin network.
- How Proof of Work helps achieve consensus.
- How Ethereum enables smart contracts and DApps.

---

## 🎯 Conclusion

The Bitcoin Whitepaper helped me understand how blockchain creates trust without a central authority. Ethereum extended this idea by introducing smart contracts, making blockchain useful for much more than digital payments.

---

## 📚 References

- [Bitcoin Whitepaper – Satoshi Nakamoto](https://bitcoin.org/bitcoin.pdf)
- [Bitcoin Developer Documentation](https://developer.bitcoin.org/devguide/)
- [Ethereum Documentation](https://ethereum.org/en/developers/docs/)

---

<p align="center">
  <b>🚀 Learning Blockchain, One Block at a Time!</b>
</p>
