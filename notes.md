# Blockchain Ticketing DApp — Project Notes

## Overview
A Web3 ticketing DApp deployed on the Ethereum Sepolia testnet. Users can create wallets, buy tickets, and transfer them at the door. Built with Solidity (smart contract) and plain HTML/CSS/JS (frontend).

## Tech Stack
- **Smart contract**: Solidity 0.8.x, deployed via Remix IDE
- **Frontend**: Plain HTML, CSS, JavaScript — no framework, no server needed
- **Blockchain library**: Web3.js (loaded via CDN)
- **Network**: Ethereum Sepolia testnet
- **RPC endpoint**: https://rpc2.sepolia.org

---

## Project Structure
```
blockchain-tickets/
    config.js        ← contract address, owner address, ABI (shared by all pages)
    wallet.html      ← create a wallet + download keystore
    balance.html     ← check balances (three roles)
    buy.html         ← buy a ticket
    transfer.html    ← transfer ticket to venue at door
```

---

## config.js
Three constants used by every page:
```javascript
const CONTRACT_ADDRESS = "0x..."; // address assigned when contract was deployed in Remix
const OWNER_ADDRESS    = "0x..."; // deployer's MetaMask wallet address (the venue)
const ABI              = [...];   // copied from Remix compiler panel after compilation
```

---

## Smart Contract — TicketToken.sol
- Implements the ERC-20 standard (same pattern as AndyToken from Lecture 3)
- Deployed once to Sepolia via Remix IDE
- `decimals = 0` — tickets are whole units, not divisible
- Total supply minted to owner wallet at deployment
- Ticket price set at deployment: `10000000000000000` Wei = 0.01 SETH

### Key functions
| Function | Type | What it does |
|---|---|---|
| `buyTicket()` | payable | Buyer sends exact SETH → receives 1 ticket token |
| `transfer(address, 1)` | standard ERC-20 | Buyer sends ticket back to venue at the door |
| `balanceOf(address)` | read only | Returns how many tickets a wallet holds |
| `totalSupply()` | read only | Returns total number of tickets |
| `withdraw()` | owner only | Venue pulls collected SETH out of the contract |

### Key Solidity concepts used
- `msg.sender` — whoever is calling the function
- `msg.value` — how much SETH was sent with the transaction
- `require()` — validates conditions, reverts transaction if false
- `payable` — allows a function to receive SETH
- `emit Transfer()` — fires the standard ERC-20 event

---

## wallet.html
- Generates a new keypair using `web3.eth.accounts.create()`
- Displays wallet address and private key on screen
- Encrypts private key with a user password using `web3.eth.accounts.encrypt()`
- Downloads the encrypted keystore as a JSON file
- Account stored in a variable outside the functions so it's accessible across both `createWallet()` and `downloadKeystore()`

---

## balance.html
Single page with a role selector dropdown at the top. Three different views:

### Buyer view
- User enters their own wallet address
- Shows: SETH balance (converted from Wei using `web3.utils.fromWei()`)
- Shows: ticket token balance via `contract.methods.balanceOf(address).call()`
- Shows ticket status as "You have a ticket" or "No ticket found"

### Doorman view
- User enters a buyer's wallet address
- Calls `balanceOf(address)` on the contract
- Shows a clear green ✅ "Valid ticket" or red ❌ "No ticket found"
- No numbers, just a clear yes/no for quick verification at the door

### Venue view
- Loads stats automatically using `OWNER_ADDRESS` from config.js — no input needed for stats
- Shows: tickets sold (total supply minus owner's current balance)
- Shows: tickets remaining (owner's current balance via `balanceOf(OWNER_ADDRESS)`)
- Shows: SETH collected (`web3.eth.getBalance(CONTRACT_ADDRESS)` converted from Wei)
- Also has an optional address lookup field — paste any address to check if they have a ticket

---

## buy.html
- User enters their private key and clicks Buy
- Page signs and sends a transaction calling `buyTicket()` on the contract
- Transaction sends exactly `ticketPrice` Wei with it (`msg.value`)
- Uses `web3.eth.accounts.signTransaction()` then `web3.eth.sendSignedTransaction()`
- Shows transaction hash and Etherscan link on success

---

## transfer.html
- User enters their private key and the venue wallet address
- Calls the standard ERC-20 `transfer(venueAddress, 1)` function
- Signs and sends the transaction the same way as buy.html
- Shows transaction hash and Etherscan link on success

---

## Three Actors & Their Wallets
The project requires three separate wallets for testing:

| Actor | Wallet | Uses |
|---|---|---|
| Venue / owner | Deployer MetaMask wallet | Deploys contract, receives SETH, receives tickets back |
| Buyer | Generated via wallet.html | Buys ticket, transfers ticket at door |
| Doorman | Generated via wallet.html | Checks buyer balance on balance.html |

All three wallets need a small amount of Sepolia ETH for gas. Use a Sepolia faucet (sepoliafaucet.com) to top them up.

---

## Key Decisions Made
- `decimals = 0` — tickets are whole objects, not divisible
- Ticket price: 0.01 SETH (set at deployment, not hardcoded in contract)
- Buying: exact price only — buyer must send exactly `ticketPrice`, no more no less
- No return policy in v1 — can be added later via a `returnTicket()` function
- `OWNER_ADDRESS` hardcoded in config.js — public info, not a security risk
- balance.html uses a single page with role selector rather than three separate pages
- Frontend connects to Sepolia via public RPC endpoint — no Alchemy/Infura account needed

---

## Important Notes
- **Never hardcode a private key** anywhere in the frontend code
- Wallet addresses are public — anyone can look them up on Etherscan
- Private keys are secret — they sign transactions and prove wallet ownership
- All balances from Web3.js come back in Wei — always convert with `web3.utils.fromWei()`
- Read-only contract calls use `.call()` — write transactions use `.send()` or `signTransaction()`
- Sepolia Etherscan: https://sepolia.etherscan.io

---

## Report Requirements
- Design description (the three actors and their roles)
- Code overview (contract + each frontend page)
- 3 Etherscan transaction links: contract deployment, ticket purchase, wallet top-ups
- Statement on Generative AI use