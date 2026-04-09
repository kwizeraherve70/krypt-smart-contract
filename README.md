# Krypt — Web 3.0 Blockchain Application

A decentralized peer-to-peer Ethereum transfer application built on the Ethereum blockchain. Users can connect their MetaMask wallet, send ETH to any address with an attached message and keyword, and browse a live feed of all past transactions — each decorated with a matching GIF fetched from Giphy.

![Krypt](https://i.ibb.co/DVF4tNW/image.png)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 17, Vite, Tailwind CSS, Framer Motion |
| Blockchain client | ethers.js v5, MetaMask |
| Smart contract | Solidity ^0.8.0 |
| Contract toolchain | Hardhat, Hardhat-Waffle, Chai |
| External API | Giphy Search API |

---

## Features

- **MetaMask wallet integration** — connect/disconnect wallet with account detection on load.
- **Send ETH on-chain** — transfer ETH to any Ethereum address with an optional message and keyword.
- **On-chain transaction log** — every transfer stores metadata (sender, receiver, amount, message, keyword, timestamp) in the `Transactions` smart contract and is readable by anyone.
- **GIF per transaction** — the keyword attached to each transaction is used to fetch a contextual GIF from Giphy, displayed on the transaction card.
- **Transaction history feed** — all on-chain transactions are fetched and rendered in reverse-chronological order.

---

## Repository Structure

```
project_web3.0/
├── client/                   # React frontend (Vite)
│   └── src/
│       ├── context/
│       │   └── TransactionContext.jsx   # Global state & all blockchain logic
│       ├── components/                  # UI components
│       ├── hooks/
│       │   └── useFetch.jsx             # Giphy API integration
│       └── utils/
│           ├── constants.js             # Contract address & ABI import
│           └── Transactions.json        # Compiled contract ABI
└── smart_contract/           # Hardhat project
    ├── contracts/
    │   └── Transactions.sol  # On-chain transaction registry
    ├── scripts/
    │   └── deploy.js         # Deployment script
    └── hardhat.config.js     # Network & compiler config
```

---

## Prerequisites

- [Node.js](https://nodejs.org/) >= 14
- [MetaMask](https://metamask.io/) browser extension
- A [Giphy Developer](https://developers.giphy.com/) API key
- An [Alchemy](https://www.alchemy.com/) or Infura RPC endpoint for testnet deployment
- A funded testnet wallet (Ropsten/Sepolia ETH from a faucet)

---

## Getting Started

### 1. Smart Contract

```bash
cd smart_contract
npm install
```

Configure `hardhat.config.js` with your own RPC URL and deployer private key before deploying:

```js
networks: {
  ropsten: {
    url: 'YOUR_ALCHEMY_RPC_URL',
    accounts: ['YOUR_PRIVATE_KEY'],
  },
}
```

Compile and deploy:

```bash
npx hardhat compile
npx hardhat run scripts/deploy.js --network ropsten
# → Transactions address: 0x...
```

### 2. Wire the contract to the frontend

After deployment, update two files in `client/src/utils/`:

**`constants.js`** — paste the deployed address:
```js
export const contractAddress = "0xYourDeployedContractAddress";
```

**`Transactions.json`** — replace with the freshly compiled ABI from:
```
smart_contract/artifacts/contracts/Transactions.sol/Transactions.json
```
Copy the `abi` array into `Transactions.json` as `{ "abi": [...] }`.

### 3. Frontend

```bash
cd client
npm install
```

Create a `.env` file in `client/`:
```
VITE_GIPHY_API=your_giphy_api_key
```

Start the development server:
```bash
npm run dev       # http://localhost:3000
npm run build     # production build → dist/
npm run serve     # preview production build
```

---

## How It Works

### Sending a transaction

When a user clicks **Send now**, two sequential on-chain operations occur:

1. **ETH transfer** — `eth_sendTransaction` is called via MetaMask, moving the actual ETH between wallets.
2. **Metadata storage** — `Transactions.addToBlockchain()` is called on the smart contract, writing the sender, receiver, amount, message, keyword, and timestamp to contract storage and emitting a `Transfer` event.

These are separate transactions. The smart contract does **not** handle the ETH movement itself — it only stores the record.

### State management

`TransactionContext` (`src/context/TransactionContext.jsx`) is the single provider for all blockchain state. It wraps the entire app and exposes:

| Value | Description |
|---|---|
| `currentAccount` | Connected wallet address |
| `connectWallet` | Triggers MetaMask account request |
| `formData` / `handleChange` | Controlled send form state |
| `sendTransaction` | Executes the two-step send flow |
| `transactions` | All structured on-chain transactions |
| `isLoading` | True while awaiting transaction confirmation |
| `transactionCount` | Persisted in `localStorage` to trigger re-fetches |

### GIF resolution

The `useFetch` hook searches Giphy for the transaction's `keyword` and returns the first result's URL. If the API call fails or `VITE_GIPHY_API` is missing, a fallback GIF is shown.

---

## Smart Contract Reference

**`Transactions.sol`**

| Function | Visibility | Description |
|---|---|---|
| `addToBlockchain(receiver, amount, message, keyword)` | `public` | Appends a `TransferStruct` to storage and emits `Transfer` |
| `getAllTransactions()` | `public view` | Returns the full transaction array |
| `getTransactionCount()` | `public view` | Returns the total number of recorded transactions |

The contract emits a `Transfer(from, receiver, amount, message, timestamp, keyword)` event on every write.

---

## Environment Variables

| Variable | Location | Description |
|---|---|---|
| `VITE_GIPHY_API` | `client/.env` | Giphy API key for GIF search |

---

## License

This project is unlicensed and intended for educational purposes.
