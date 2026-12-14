# transparency-analyzer-# Project Transparency Analyzer

**Live Tool:** [https://project-transparency-analyzer.netlify.app](https://project-transparency-analyzer.netlify.app)

An inconsistency-first Web3 verification tool built by **OxSergey Research** (`@Sergey007S`).

> **Visibility is not verification.**  
> **Trust is a claim. Reproducibility is evidence.**

---

## What It Does

Paste a project's name, public claims, and submitted links. The analyzer surfaces **gaps, missing disclosure, centralized trust assumptions, and unreproducible claims** without assuming anything outside what was provided.

### Key Capabilities

- **Claim vs. Evidence Cross-Check:** Detects major claims (TPS / throughput, security audits, open-source status, doxxed team, multi-chain support, live token, funding) and checks whether verifiable supporting artifacts were provided.
- **Reproducibility Enforcement:** Distinguishes between *visibility* (marketing docs or a block explorer) and *reproducibility* (whitepapers, benchmark methodology, and inspectable code).
- **Centralized Trust Detection:** Flags reliance on multisigs, admin keys, upgradeable proxies, or governance actors in project claims.
- **Live Registry & Source Intelligence:** Cross-checks projects in real time against **GitHub**, **CoinGecko**, and **DefiLlama**, plus provides instant cross-check links for **CertiK Skynet**, **CryptoRank**, **CoinMarketCap**, and **X**.
- **Auditor Markdown Export:** One-click export of structured audit findings for GitHub issues or research archives.

---

## Scoring Summary (0–100)

| Pillar | Max Points | What It Measures |
| :--- | :---: | :--- |
| **Verifiability** | 40 | Ratio of supported claims + project identity disclosure |
| **Data Completeness** | 30 | Identity, social channels, technical disclosure, and trust signals |
| **Performance Transparency** | 30 | Whether throughput/latency claims have reproducible methodology |

### Severity Caps
- **1 High-severity gap:** Final score capped at **74 / 100 (`Mixed`)**
- **2+ High-severity gaps:** Final score capped at **49 / 100 (`Weak`)**

For full scoring rules and gap definitions, see [METHODOLOGY.md](METHODOLOGY.md).

---

## What This Tool Does Not Claim

- A low score does **not** prove fraud or protocol failure.
- A high score does **not** constitute a smart contract security audit.
- It measures **public verifiability and reproducibility** based strictly on available artifacts.

---

**Author:** OxSergey Research  
**X:** [@Sergey007S](https://x.com/Sergey007S)  
**Principle:** *Truth > Narrative. Don't trust. Verify.*
