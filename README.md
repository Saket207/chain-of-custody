# 🔗 Chain of Custody

**A blockchain-based supply chain tracking system.**

A decentralized web application that ensures **transparency, authenticity, and traceability** in product delivery across the supply chain — from **Seller → Distributor → Customer** — using **Blockchain** and **QR-based verification**.

---

## 🎬 Demo

https://github.com/user-attachments/assets/3c18c61f-8dc7-404a-961a-b948cbc3b776



## 🚀 Features

- **Seller Registration & Product Upload**
  - Seller adds an item with details (name, description, price, etc.).
  - A **unique hash** is generated and stored on the blockchain.
  - A **QR code** is created for each item, representing its digital identity.

- **QR-Based Tracking**
  - At every stage (Seller, Distributor, Customer), the QR is scanned.
  - Each scan records **timestamp**, **location**, and **role** (who scanned) on the blockchain.
  - The system verifies if the item’s hash matches the original — ensuring **no tampering**.

- **Audit Trail (Blockchain Log)**
  - All transactions are publicly verifiable.
  - Shows the complete history of the product from seller to customer.

- **Tamper Detection**
  - If anyone tries to replace or alter data, the hash mismatch will immediately show as **“Tampered”**.
  - Tamper-evident QR labels can be used physically for additional protection.

---

## 🧭 How it works

1. The admin registers an item. The backend saves it in the `AuditLog` smart contract and returns a QR code.
2. A handler scans the QR code and signs the scan in MetaMask (an EIP-712 signature).
3. The backend checks that the signature really came from that handler, then writes the handover to the contract.
4. The audit page reads the item's full history back from the contract.

## 🛠️ Tech stack

| Part | Tools |
|---|---|
| Frontend | React 19, Vite, Ethers.js, Framer Motion, jsQR |
| Backend | Node.js, Express, Ethers.js, QRCode |
| Smart contract | Solidity 0.8.24, OpenZeppelin `Ownable`, Hardhat |
| Network | Sepolia test network |

## 🚀 Run it

You need Node.js, MetaMask, a Sepolia RPC URL (for example from Alchemy or Infura) and a **new wallet that only holds test ETH**.

```bash
git clone https://github.com/Saket207/chain-of-custody.git
cd chain-of-custody
```

**1. Deploy the contract**

```bash
cd hardhat-contract
npm install
cp .env.example .env      # add your RPC URL and test wallet key
node scripts/deploy-sepolia.mjs
```

Copy the contract address it prints.

**2. Start the backend**

```bash
cd ../backend
npm install
cp .env.example .env      # add the RPC URL, key and contract address
npm start                 # http://localhost:3001
```

**3. Start the frontend** (in a new terminal, from the project folder)

```bash
cd frontend
npm install
npm run dev               # http://localhost:5173
```

On Windows, `start.ps1` starts the backend and frontend together once they are set up.

## ⚠️ Known limits

- This is a student project on a test network.
- The backend authorises a new handler automatically the first time they sign a scan. A real system would need an admin to approve them.

## 👤 Author

**Saket Kumar** · [Portfolio](https://madebysaket.xyz) · [LinkedIn](https://www.linkedin.com/in/saketkumar207/)
