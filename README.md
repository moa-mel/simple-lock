# simple-lock

A JavaScript/TypeScript dApp demonstrating the `hash-lock` smart contract on CKB.

## Overview

This project demonstrates a full-stack dApp using the CKB JavaScript VM (ckb-js-vm).
It includes a `hash-lock` contract and a web frontend for interacting with it.

## Screenshots


### 1. Contract Deployment

The `hash-lock` contract was successfully built and deployed to the CKB Devnet.

![Contract Deployment](images/01-contract-deployment.png)

---

### 2. Configure the Frontend

Copied the generated `scripts.json` file into the `frontend/deployment` directory before running the frontend.

![script.json in deployment directory](images/02a-scripts-json-frontend.png)
![script.json copied to Frontend](images/02-scripts-json.png)


---

### 3. Simple Lock Frontend

The Simple Lock dApp running locally after starting the frontend.

![Simple Lock Homepage](images/03-simple-lock-homepage.png)

---

### 4. Deposit 300 CKB

Deposited **300 CKB** into the generated Hash Lock address using the OffCKB CLI.

![Deposit Terminal](images/04-deposit-terminal.png)

---

### 5. Hash Lock Address Funded

The frontend showing the Hash Lock address with **300 CKB** available for unlocking.

![300 CKB Deposited](images/05-300ckb-deposited.png)

---

### 6. Successful Unlock and Transfer

Successfully unlocked the Hash Lock by providing the correct preimage (`Hello World`) and transferred **100 CKB**.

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

