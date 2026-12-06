# Mini DeFi Vault

A decentralized finance (DeFi) vault application that allows users to connect their Web3 wallet, deposit funds, check their vault balance, and withdraw assets on-chain.

**Live Demo:** [https://mini-defi-vault.vercel.app]

---

## Features
- **Wallet Connection:** Connect and disconnect Web3 wallets (e.g., MetaMask, HashPack, or browser-injected wallets).
- **Deposit Funds:** Deposit tokens/native currency securely into the smart contract vault.
- **Withdraw Funds:** Withdraw deposited balances back to the connected wallet.
- **Real-Time Balance Tracking:** View current wallet and vault balances directly from the blockchain.

---

## Tech Stack
- **Frontend:** [Next.js / React / HTML, CSS, JavaScript]
- **Web3 Integration:** Ethers.js
- **Smart Contract:** Solidity
- **Network:** [ Sepolia Testnet ]
- **Deployment:** Vercel

---

## Smart Contract Details
- **Network:** [Ethereum Sepolia Testnet]
- **Contract Address:** "0x11873b115e4c1260b962d53497baf1b54e994c42",]`

---

## How to Use (For Reviewers & Users)
1. **Desktop:** Open the [Live Demo](https://mini-defi-vaul.vercel.app) in a browser with a Web3 wallet extension installed (such as MetaMask).
2. **Mobile:** Open your wallet app's built-in **Browser / Explore** tab and navigate to `https://vercel.app`.
3. Switch your wallet network to **[Sepolia ethereum]**.
4. Click **Connect Wallet** and approve the connection prompt.
5. Enter an amount and click **Deposit** or **Withdraw** to interact with the vault.

---

## Local Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Eneojo1804/mini-defi-vault.git
   cd mini-defi-vault 
   ```

2. **Install dependencies:**
   ```bash
   npm install
   npm run dev
   ```

3. **Configure environment variables:**
   Create a `.env.local` file in the root directory and add your contract address:
   ```env
   NEXT_PUBLIC_CONTRACT_ADDRESS=[your_contract_address]
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
