# Scoring & Verification Methodology

The **Project Transparency Analyzer** evaluates projects strictly on submitted claims and verifiable artifacts (`Input-only audit`).

---

## 1. Link Classification

Submitted URLs are automatically classified by host and path patterns:

- **Technical:** `github`, `docs`, `whitepaper`
- **Trust & On-Chain:** `audit` (CertiK, Trail of Bits, PeckShield, Quantstamp, Hacken, OpenZeppelin, etc.), `explorer` (domain or `/explorer`, `/block-explorer`, `/scan` paths)
- **Social & Identity:** `website`, `twitter`, `discord`, `telegram`, `medium`, `app`

---

## 2. Claim Detection & Required Evidence

| Claim Category | Required Supporting Evidence |
| :--- | :--- |
| **TPS / Throughput / Low Latency** | `whitepaper` or reproducible benchmark specification |
| **Security Audit** | `audit` report URL (named auditors require matching domain/PDF) |
| **Open Source** | `github` repository link |
| **Live Token** | `explorer`, `app`, or `website` |
| **Multi-Chain Support** | `explorer`, `docs`, or `whitepaper` |
| **Decentralized** | `github`, `explorer`, or `docs` |
| **Centralized Trust Model** | Flags `multisig`, `upgradeable`, `admin key`, `proxy`, `dao`, `governance` |
| **Superlatives ("best", "#1", "fastest")** | Marked `Not verifiable` (subjective marketing signal) |

---

## 3. Performance Transparency Standard

A block explorer or general documentation page demonstrates **visibility**, not **reproducibility**.

- **TPS / Latency claims without a whitepaper or benchmark methodology** score **0 / 30** on Performance Transparency (`Not verifiable`) and trigger **High-severity** reproducibility gaps.
- Specific numerical claims (e.g., `50,000 TPS`, user counts, funding amounts) trigger targeted verification gaps when supporting artifacts are missing.

---

## 4. Gap Categories

1. **Claims vs. Available Evidence:** Assertions lacking matching public links or named-auditor verification.
2. **Missing Data Required for Verification:** Absent identity, social, technical, or trust links.
3. **Lack of Reproducibility:** Performance, open-source, or audit claims without inspectable artifacts.
4. **Trust Assumptions:** Governance, multisig, or upgradeability dependencies disclosed in claims.

---

## 5. Final Score & Ratings

- **80–100 (`Strong` — Green):** Claims supported by primary technical artifacts with zero High-severity gaps.
- **50–79 (`Mixed` — Yellow):** Partial disclosure or one High-severity verification gap.
- **0–49 (`Weak` — Red):** Unverified claims, missing technical disclosure, or 2+ High-severity gaps.
