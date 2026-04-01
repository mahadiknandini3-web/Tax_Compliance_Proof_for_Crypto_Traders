# zkverify-tax-compliance

> **Prove you paid your crypto taxes. Without showing a single trade.**

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-prototype-orange.svg)
![zkVerify](https://img.shields.io/badge/zkVerify-integrated-green.svg)
![Horizen](https://img.shields.io/badge/Horizen-L3-purple.svg)

---

## 🧩 The Problem

India has 30% tax on crypto gains and 1% TDS on every trade. Globally, regulators are tightening crypto compliance rules fast.

But here's the painful reality for every honest trader today:

- To **prove compliance**, you must expose *everything* — every trade, every wallet, every rupee of profit
- Exchanges demand full financial history just to unlock higher limits
- DeFi protocols have no compliance layer at all — they're either fully open or fully closed
- Sensitive financial data, once shared, can be leaked, stolen, or misused

**The result?** Honest traders either avoid regulated platforms entirely, or sacrifice their privacy to participate. Neither is acceptable.

---

## 💡 The Solution

`zkverify-tax-compliance` lets a crypto trader generate a **zero-knowledge proof of tax compliance** — and submit it to any exchange or DeFi protocol to prove they're compliant, without revealing a single trade.

### What the proof says:
> *"This user's gains exceeded the threshold AND the correct tax was paid."*

### What the proof does NOT reveal:
- ❌ Exact profit or gain amount
- ❌ Individual trades or amounts
- ❌ Wallet addresses
- ❌ Exchange accounts
- ❌ Any raw financial data

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        USER DEVICE                          │
│                                                             │
│   Trade History ──► ZK Circuit (Circom/Noir) ──► Proof     │
│   (CSV / API)         (runs locally)           generated    │
└─────────────────────────────┬───────────────────────────────┘
                              │  Proof only (no raw data)
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        zkVERIFY                             │
│                                                             │
│   Receives proof ──► Verifies on-chain ──► Emits attestation│
│                      (trustless)            (verified ✅)   │
└─────────────────────────────┬───────────────────────────────┘
                              │  On-chain attestation
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              EXCHANGE / DeFi PROTOCOL                       │
│                                                             │
│   Smart contract reads attestation ──► Access granted 🔓   │
│   (Never sees raw data)                                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔗 zkVerify Integration

[zkVerify](https://zkverify.io) is the core trust layer of this project. Here's exactly how it's used:

| Step | What happens | Role of zkVerify |
|------|-------------|-----------------|
| 1 | User imports trade history (CSV or exchange API) | — |
| 2 | ZK circuit runs on user's device, generates proof | — |
| 3 | Proof is submitted to zkVerify via API | **Receives proof** |
| 4 | zkVerify verifies the proof on its dedicated chain | **Verifies on-chain** |
| 5 | Attestation is posted and bridged to EVM | **Posts result** |
| 6 | DeFi smart contract reads attestation, grants access | — |

**Why zkVerify and not direct Ethereum verification?**

Verifying ZK proofs on Ethereum costs significant gas — often $5–$50 per verification. zkVerify reduces this by up to **90%** by handling verification on a chain purpose-built for it. This is what makes the product viable at scale for everyday traders.

---

## 🌐 Horizen Integration

The compliance attestation is deployed on **Horizen's EVM-compatible L3**, which means:

- Any existing DeFi protocol on EVM can read the compliance result with zero changes
- 10-second block finality ensures traders aren't waiting long for access
- Privacy-first architecture aligns with the project's core values

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| ZK Circuit | Circom / Noir |
| Frontend | Next.js + TypeScript |
| Proof Verification | zkVerify API |
| Smart Contract | Solidity (EVM) |
| Deployment Chain | Horizen L3 / Base Sepolia |
| Proof Submission | zkVerifyJS SDK |

---

## 🚀 How to Run (Prototype)

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/zkverify-tax-compliance
cd zkverify-tax-compliance

# Install dependencies
npm install

# Run locally
npm run dev
```

> ⚠️ This is a prototype submission for the Zero Doubt: zkVerify hackathon. Full implementation in progress.

---

## 📁 Project Structure

```
zkverify-tax-compliance/
├── circuits/
│   └── tax_compliance.circom     # ZK circuit logic
├── contracts/
│   └── ComplianceGate.sol        # Smart contract that reads attestation
├── frontend/
│   └── app/                      # Next.js frontend
├── scripts/
│   └── submit_proof.js           # zkVerify proof submission script
└── README.md
```

---

## 🎯 Use Cases

- **Regulated Exchanges** — Gate KYC tier upgrades behind ZK compliance proof instead of raw document submission
- **DeFi Lending** — Unlock undercollateralized loans for users who can prove financial responsibility
- **Cross-border Compliance** — Adaptable to any country's crypto tax regime (India, US, EU)

---

## 🔮 Roadmap

- [x] Problem definition & architecture design
- [x] ZK circuit specification (Circom)
- [ ] Working proof generation from sample trade data
- [ ] zkVerify integration (proof submission + attestation)
- [ ] Smart contract deployment on Horizen L3
- [ ] Frontend demo with CSV upload

---

## 👤 Team

Built for the **Zero Doubt: zkVerify Hackathon**

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
