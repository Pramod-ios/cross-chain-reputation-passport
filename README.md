# Cross-Chain Reputation Passport

This is a prototype web app that aggregates cross-chain trust signals into a single "Reputation Passport".

## Features
- Wallet connect (via ethers.js)
- Proofs: DAO votes, GitHub commits, validator uptime, contract deploys, social POAPs
- Reputation score & badges
- Local persistence via localStorage

## Run locally
Just open `index.html` in a browser.

## About App

The Cross-Chain Reputation Passport is a human-friendly identity layer for Web3.
It lets users showcase their contributions, trust signals, and activity across multiple blockchains in a unified profile that feels as familiar as LinkedIn, but powered by verifiable blockchain receipts.

✨ Why It Matters

In today’s multi-chain world, reputation is fragmented — DAO votes live on one chain, developer commits on GitHub, NFT interactions elsewhere. Users need a way to prove their intent, contributions, and trustworthiness without being locked into a single chain or platform.

The Cross-Chain Reputation Passport solves this by acting as a portable proof-of-reputation:

Users own their identity (wallet + proofs).

Projects can verify trust without re-building reputation systems.

Communities benefit from transparent, interoperable reputation signals.

🛠️ Core Features

Unified Profile → wallet, ENS/GitHub handles, multi-chain activity.

Reputation Score → dynamically computed from verified proofs.

Badges System → roles like Builder, Validator, Contributor automatically derived.

Intent Resolver → converts natural language (e.g. “I want to prove I contributed to a DAO”) into structured proofs.

Proofs Management → add, verify, and weight contributions with cryptographic receipts.

Import/Export JSON → portable identity that moves across wallets, dApps, and chains.

Multi-Chain Ready → designed to work across Ethereum, Cosmos, Anoma, and beyond.

## 🎯 Vision

The best intent-centric applications don’t just solve problems — they anticipate user needs.
With the Reputation Passport, every interaction — a DAO vote, a GitHub commit, a validator action — becomes a building block of trust, stitched together into a profile that works across chains and communities.
