# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Krypt** is a full-stack Web3 application that lets users send Ethereum transactions with an attached message and keyword. Each transaction is recorded on-chain and displayed with a GIF fetched from Giphy matching the keyword.

The repo has two independent workspaces:
- `client/` — React 17 + Vite frontend
- `smart_contract/` — Solidity contract + Hardhat toolchain

---

## Commands

### Client (`cd client/`)

```bash
npm run dev       # start Vite dev server (http://localhost:3000)
npm run build     # production build → dist/
npm run serve     # preview production build
npx eslint src/   # lint
```

### Smart Contract (`cd smart_contract/`)

```bash
npx hardhat compile                              # compile Solidity
npx hardhat run scripts/deploy.js --network ropsten  # deploy to Ropsten
npx hardhat test                                 # run tests (chai/waffle)
npx hardhat run scripts/deploy.js               # deploy to Hardhat local network
```

### Environment variables (client)

Create `client/.env`:
```
VITE_GIPHY_API=<your_giphy_api_key>
```

---

## Architecture

### Data flow

```
MetaMask (browser extension)
    ↕ window.ethereum
TransactionContext.jsx   ←→   Transactions.sol (on-chain)
    ↓
React components
    ↓
useFetch hook → Giphy API (per-transaction GIF)
```

### Smart contract → frontend wiring

After deploying the contract, two files in `client/src/utils/` must be updated:

1. **`constants.js`** — update `contractAddress` to the new deployment address.
2. **`Transactions.json`** — copy the compiled ABI from `smart_contract/artifacts/contracts/Transactions.sol/Transactions.json` (the `abi` field).

The contract ABI is imported directly: `import abi from "./Transactions.json"`.

### TransactionContext (`client/src/context/TransactionContext.jsx`)

This is the single source of truth for all blockchain state. It:
- Detects MetaMask via `window.ethereum`
- Manages wallet connection (`connectWallet`)
- Sends ETH via two sequential steps: `eth_sendTransaction` (native ETH transfer) then `addToBlockchain()` (on-chain metadata storage — these are separate transactions)
- Fetches and structures all past transactions from the contract on load
- Persists `transactionCount` in `localStorage` and re-runs effects when it changes

Everything is exposed via `useContext(TransactionContext)`.

### `useFetch` hook (`client/src/hooks/useFetch.jsx`)

Fetches a single GIF from Giphy using the transaction's `keyword` field. Requires `VITE_GIPHY_API` env var. Falls back to a hardcoded fallback GIF URL on error.

### Smart contract (`smart_contract/contracts/Transactions.sol`)

- `addToBlockchain(receiver, amount, message, keyword)` — stores a `TransferStruct` and emits a `Transfer` event. Called **after** the actual ETH transfer, so it records metadata only; the ETH moves separately via MetaMask.
- `getAllTransactions()` / `getTransactionCount()` — read-only accessors.

### Network

Currently configured for **Ropsten** testnet (deprecated). To switch networks, update `hardhat.config.js` and reconnect MetaMask to the matching network. The Alchemy RPC URL and deployer private key in `hardhat.config.js` are example/test values and must be replaced before deploying.
