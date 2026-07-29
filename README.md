# Simple Lock

This repository contains my completed **Build a Simple Lock** tutorial for the CKB OffCKB campaign. It demonstrates building, deploying, and interacting with a custom `hash-lock` smart contract on the CKB Devnet using the JavaScript VM (`ckb-js-vm`).

The tutorial covers:
- Building the `hash-lock` contract
- Deploying the contract to the CKB Devnet
- Running the frontend dApp
- Depositing CKB into the generated hash-lock address
- Unlocking and transferring CKB using the correct preimage

## Overview

This project demonstrates a full-stack dApp using the CKB JavaScript VM (ckb-js-vm).
It includes a `hash-lock` contract and a web frontend for interacting with it.

## Proof of Tutorial Completion

### 1. Contract Deployment

The `hash-lock` contract was successfully built and deployed to the CKB Devnet.

![Contract Deployment](images/01-contract-deployment.png)

---

### 2. Copy Deployment Artifacts to the Frontend

Copied the generated `scripts.json` file from the `deployment` directory into the `frontend/deployment` directory before starting the frontend.

![script.json in deployment directory](images/02a-scripts-json-frontend.png)
![script.json copied to Frontend](images/02-scripts-json.png)


---

### 3. Simple Lock Frontend

The Simple Lock dApp running locally after starting the frontend.

![Simple Lock Homepage](images/03-simple-lock-homepage.png)

---

### 4. Deposit 300 CKB

The frontend confirmed that the Hash Lock address contained **300 CKB**, showing that the deposit was successfully committed on the Devnet.

![Deposit Terminal](images/04-deposit-terminal.png)

---

### 5. Verify the Deposit

The frontend showing the Hash Lock address with **300 CKB** available for unlocking.

![300 CKB Deposited](images/05-300ckb-deposited.png)

---

### 6. Successfully Unlock and Transfer CKB

Transferred **100 CKB** from the Hash Lock address by providing the correct preimage (`Hello World`). The transaction hash confirms that the custom lock script successfully verified the preimage and accepted the transaction.

![Successful Transfer](images/06-successful-transfer.png)


## Project Structure

```
simple-lock/
├── contracts/           # Smart contract source code
│   └── hash-lock/       # Hash-lock contract
│       └── src/
│           └── index.ts # Contract implementation
├── frontend/            # Next.js web frontend
│   └── app/
│       └── hash-lock.ts # Frontend integration
```

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- pnpm package manager

### Installation

1. Install dependencies:
   ```bash
   pnpm install
   ```

### Building Contracts

Build all contracts:

```bash
pnpm run build
```

