# People Ledger

> A decentralized professional identity protocol where employers cryptographically attest to your work history, you own those attestations in your wallet, and an AI agent automatically generates privacy-preserving proofs that match you to jobs.

**Live demo:** [https://sanoojcools.github.io/people-ledger/app.html](https://sanoojcools.github.io/people-ledger/app.html)

This repository is a single-page demo. The application lives in `app.html` and is published with GitHub Pages. Opening the demo needs a browser; there is no compile or package-install step.

---

## The Problem

Reference checks are broken. When Sarah, a senior engineer at AWS, wants to join Stripe, here is what happens:

- Stripe asks for her performance review. Her manager is on paternity leave and does not respond for 10 days.
- AWS HR will not share ratings externally. They confirm dates and title only.
- Stripe can only verify her title and dates. So they down-level her offer from L7 to L5.
- She loses $80,000 in year-one compensation because a PDF could not be trusted.

This happens every day. The people who built the systems cannot prove they built the systems.

---

## The Solution

People Ledger is a three-layer protocol:

| Layer | What It Does | What this repo actually ships |
|-------|---------------|-------------------------------|
| **Trust Layer** | Employers issue credentials. Employees hold them in a wallet. | `app.html` talks to a Sepolia contract through MetaMask and ethers.js. Solidity sources are not in this repository. |
| **Privacy Layer** | Prove you meet a threshold without revealing the exact value. | The ZK tab generates a **simulated** proof in the browser. Circom/Groth16 circuits are not included. |
| **Intelligence Layer** | Parse job descriptions and performance reviews into structured fields. | Local keyword parsers in `app.html`, with an optional fallback to `https://people-ledger-api.vercel.app`. |

---

## Architecture

The demo is one HTML file. The browser loads Tailwind CSS and ethers.js from CDNs, connects MetaMask, and calls a contract already deployed on Sepolia.

```
Browser (app.html on GitHub Pages or a local static server)
    |
    |-- MetaMask wallet
    |-- ethers.js 6.9.0 (CDN)
    |
    |-- Sepolia testnet
    |     Contract: 0xe923F4254303d3AC0d6f09bc35ff2a2079B2275b
    |     registerIssuer / issueCredential / verifyCredential
    |     getEmployeeCredentials / credentials / issuers
    |
    |-- AI Match + AI Extract
    |     1. Try POST https://people-ledger-api.vercel.app
    |     2. If that request fails, use the in-page local parser
    |
    |-- ZK Proof tab
          Simulated level >= threshold proof (not a real SNARK)
```

On-chain reads and writes used by the UI:

- **Issue:** register the connected wallet as an issuer, then mint a credential (`employee`, `role`, `level`, `hash`)
- **Wallet:** list credential hashes for the connected address and read each record
- **Verify:** look up a credential hash and show issuer, timestamp, or revoked/invalid
- **Protocol:** show Sepolia network, contract address, and Etherscan links

The ABI in `app.html` also includes `revokeCredential`. The current UI does not expose a revoke action.

---

## File structure

```
people-ledger/
├── README.md    Project overview, architecture, and run instructions
├── LICENSE      MIT license
└── app.html     Complete demo UI (HTML, CSS, and JavaScript in one file)
```

GitHub Pages serves this repository at:

[https://sanoojcools.github.io/people-ledger/app.html](https://sanoojcools.github.io/people-ledger/app.html)

---

## Features

The demo has seven tabs.

### 1. Issue
Connect MetaMask on Sepolia, register as an issuer, then mint a credential with employee address, role, level (1-10), credential hash (`0x` + 64 hex characters), and optional off-chain performance JSON.

### 2. Wallet
After connecting a wallet, load credentials issued to that address and show role, level, hash, issuer, issue date, and active/revoked status.

### 3. Verify
Paste a credential hash and check it on-chain. A valid credential shows issuer and issue time. A missing or revoked hash is reported as invalid.

### 4. ZK Proof
Enter a credential hash and a minimum level. The page waits briefly, then shows a simulated proof result. The in-app note states that a production version would use a ZK circuit such as Circom + SnarkJS.

### 5. AI Match
Paste a job description. The page tries the Vercel API (`/api/parse-job`). If that backend is unavailable, a local parser extracts level, tenure, team size, and skills.

### 6. AI Extract
Paste performance-review text. The page tries the Vercel API (`/api/extract-review`). If that backend is unavailable, a local parser extracts rating, tenure, team size, skills, and highlights.

### 7. Protocol
Shows Sepolia, the deployed contract address, the deployment transaction, and Etherscan links.

---

## Tech stack

| Component | Technology in this repository |
|-----------|-------------------------------|
| Application | Single file: `app.html` |
| UI | HTML, CSS, Tailwind CSS (CDN), Inter and JetBrains Mono |
| Wallet / chain | MetaMask, ethers.js 6.9.0, Sepolia testnet |
| Contract | Address `0xe923F4254303d3AC0d6f09bc35ff2a2079B2275b` (source not in this repo) |
| ZK proofs | Browser simulation only |
| AI layer | In-page local parsers, optional `people-ledger-api.vercel.app` |
| Hosting | GitHub Pages |

---

## Setup and run

No Node.js, Hardhat, or package install is required.

### Use the live demo

Open [https://sanoojcools.github.io/people-ledger/app.html](https://sanoojcools.github.io/people-ledger/app.html).

For Issue, Wallet, Verify, and Protocol:

1. Install [MetaMask](https://metamask.io).
2. Switch MetaMask to the Sepolia testnet.
3. Fund the wallet with Sepolia ETH if you want to send transactions.
4. Click **Connect Wallet**.

AI Match, AI Extract, and the simulated ZK tab work without a wallet.

### Run locally

```bash
git clone https://github.com/sanoojcools/people-ledger.git
cd people-ledger
python3 -m http.server 8000
```

Then open [http://localhost:8000/app.html](http://localhost:8000/app.html).

You can also open `app.html` directly in a browser. A local static server is more reliable for wallet and `fetch` behavior.

---

## Roadmap

- [x] Single-file demo UI (`app.html`) with Issue, Wallet, Verify, ZK Proof, AI Match, AI Extract, and Protocol tabs
- [x] MetaMask connection and Sepolia contract calls
- [x] GitHub Pages demo
- [x] Local AI parsers for job descriptions and performance reviews
- [x] Simulated ZK threshold proofs
- [ ] Solidity contract source in this repository
- [ ] Real Circom/Groth16 proof generation and verification
- [ ] Production AI backend (the demo already points at a Vercel URL and falls back locally)
- [ ] Revocation workflow in the UI

---

## The Story

> "Sarah doesn't send her review. She doesn't beg her manager. She connects her wallet. Stripe's AI agent reads the job description, queries the chain, and finds her. She generates a zero-knowledge proof. Stripe sees the proof. They never see the number. Offer extended in 48 hours."

---

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Sanuj Krishnan.

---

Built by [Sanooj Cools](https://sanoojcools.github.io) -- ex-Amazon, ex-AWS, ex-Swvl. I saw reference checks fail talented people every day. This is my attempt to fix it.
