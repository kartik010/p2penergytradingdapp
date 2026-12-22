# P2P Energy Trading DApp

A prototype for trading renewable energy peer to peer on the Solana devnet, built alongside a research paper published on IEEE Xplore.

**Live demo:** https://p2penergytradingdapp.vercel.app · **Paper:** [Smart Grids on Blockchain Using Solana as a Ledger](https://ieeexplore.ieee.org/document/11241475/) · **Case study:** https://kartiksharma-dev.framer.website/projects/smart-grids-on-blockchain

![Home page](./Capture.PNG)
![Trading page](./Capture1.PNG)

## Features

- Connect a Phantom wallet
- Enter an amount of energy in kWh and see the total cost
- Send a transfer on the Solana devnet with Solana Web3.js
- See recent transactions, linked to Solana Explorer

> This is a research prototype. It runs on devnet with test SOL. Energy prices, and the amounts shown for past trades, are simulated.

## Tech stack

Next.js, React, TypeScript, Tailwind CSS, Solana Web3.js, Solana Wallet Adapter

## Run it locally

```bash
git clone https://github.com/kartik010/p2penergytradingdapp.git
cd p2penergytradingdapp
npm install
npm run dev
```

Open http://localhost:3000, set Phantom to devnet, and get test SOL from https://faucet.solana.com.
