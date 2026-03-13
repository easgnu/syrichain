<p align="center">
  <img src="https://img.shields.io/badge/Gas%20Fees-$0-007A3D?style=for-the-badge" alt="Zero Gas"/>
  <img src="https://img.shields.io/badge/Block%20Time-30s-D4AF37?style=for-the-badge" alt="Block Time"/>
  <img src="https://img.shields.io/badge/EVM-Compatible-CE1126?style=for-the-badge" alt="EVM"/>
  <img src="https://img.shields.io/badge/Status-In%20Development-blue?style=for-the-badge" alt="Status"/>
</p>

# SyriChain

**Zero-gas-fee Layer 1 blockchain for Syrian diaspora remittances.**

SyriChain is a Substrate-based, EVM-compatible blockchain forked from the [Oslo Network](https://github.com/easgnu/Oslo) — purpose-built to let Syrians send money home instantly, freely, and without middlemen.

## The Problem

Syria's hawala networks — the informal money transfer systems millions relied on — are being shut down. Banks offer unfavorable rates. Western Union charges 5-12%. SWIFT takes days. The Syrian diaspora across 130+ countries needs a better way.

## The Solution

SyriChain strips out transaction fees at the protocol level. No gas. No middlemen. No dependency on infrastructure that can be shut down overnight.

| Feature | SyriChain | Hawala | Western Union | SWIFT | USDT on Ethereum |
|---------|-----------|--------|---------------|-------|------------------|
| **Fees** | $0 | 3-8% | 5-12% | $25-50 | $2-50 gas |
| **Speed** | ~30 sec | Hours-Days | 1-3 Days | 3-5 Days | Minutes |
| **Censorship Resistant** | Yes | No | No | No | Yes |

## Technical Architecture

Built on the **Polkadot SDK's Substrate framework** with the **Frontier EVM layer**:

- **Consensus:** Aura (block production) + GRANDPA (Byzantine finality)
- **Runtime:** 23 FRAME pallets including custom `gasless` transfer module
- **EVM:** Full Solidity smart contract support via Frontier
- **Governance:** On-chain democracy, council, and treasury pallets
- **Token:** SYC (native) + SYC-USD (dollar-pegged stablecoin)
- **Block Time:** 30 seconds
- **EVM Chain ID:** 19980

## Key Features

- **Truly Zero Gas Fees** — Not subsidized, not low. Zero. Built into the protocol.
- **Diaspora-First Design** — Bilingual Arabic/English. Mobile-first wallet.
- **USD Stablecoin** — SYC-USD for stable value transfer, not speculation.
- **Local Cash-Out Network** — Verified agents in Syrian cities for crypto-to-cash.
- **Decentralized** — Distributed validator set. No single point of failure.

## How It Works

1. **Load** — Download the wallet app, fund with bank transfer, card, or crypto
2. **Send** — Enter recipient's phone number or address. Zero fees. Done.
3. **Cash Out** — Recipient converts SYC-USD to cash via local agent

## Development

SyriChain is a fork of the [Oslo Network](https://github.com/easgnu/Oslo). See the Oslo repo for full build instructions.

```bash
# Clone
git clone https://github.com/easgnu/syrichain.git
cd syrichain

# Landing page (this repo)
open index.html
```

## Roadmap

- [x] Oslo Network fork and customization
- [x] Landing page with bilingual support
- [ ] Custom gasless pallet integration
- [ ] SYC-USD stablecoin contract
- [ ] Mobile wallet (iOS + Android)
- [ ] Testnet launch
- [ ] Local agent onboarding
- [ ] **Mainnet launch — Q3 2026**

## Built By

**[Syri Labs](https://github.com/easgnu)** — Miami, FL

---

<sub>SyriChain is under active development. SYC tokens have not been issued. This is not financial advice.</sub>
