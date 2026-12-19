# 01. Pre-Launch Compliance Classification & Tax-Architecture Report

> **Core Thesis:** Compliance belongs inside the **architecture and product hypothesis** before the first line of production code is written—not bolted on after launch. Instead of claiming *"we comply with the law,"* a team should produce a verifiable audit report: *"we tested N criteria, implemented control X for each, and logged evidence Y."*

---

## 1. Purpose & Methodological Principles

This report template operationalizes a **Pre-Launch Compliance Classification Framework** (*Early-Stage Risk & Control Matrix*) across four principles:

1. **Systemic Design:** Combining legal classification, jurisdictional mapping, and a risk-control matrix cuts regulatory uncertainty before capital is committed.
2. **Procedural Repeatability:** Every stage converts into checklists, disclosure templates, and automated verification scripts.
3. **Engineering Actionability:** Legal mandates are translated into concrete technical controls (*"implement X and test Y"*), never vague reminders to *"follow the law."*
4. **Scenario Adaptability:** Controls scale by product model (DeFi aggregator, NFT marketplace, custodial wallet) and lifecycle stage (MVP, public release, cross-border expansion).

---

## 2. Step-by-Step Pre-Launch Classification Algorithm

### Step 1. Product Decomposition
Break the product into discrete technical and user-facing components:
* **Token / Asset Layer (if any):** Utility token, stablecoin, security-like token, or NFT.
* **Smart Contract / Execution Logic:** Swap, staking, derivative, lending, or aggregation.
* **Infrastructure Layer:** Wallets, oracles, indexers, and RPC gateways.
* **User Flows:** Onboarding, KYC, withdrawals, and transaction limits.

**Deliverable:** Component table (`Component -> Function -> Risk`).

### Step 2. Legal Classification
Evaluate each decomposed component against core regulatory questions:
* Does it qualify as a **security / investment contract** (*Howey* criteria, EU MiCA boundaries, SEC posture)?
* Does it operate as a **payment instrument** (PSD2 / PSP rules)?
* Does it function as a **commodity or derivative** (CFTC, MiCA)?
* Does it constitute a **regulated financial service** (MiFID II, BaFin)?
* Does any component **hold client funds or private keys** (custody dramatically raises licensing and operational thresholds)?

**Deliverable:** Classification matrix (`Component -> Legal Category -> Applicable Regimes`).

### Step 3. Jurisdiction Map
List every target market (e.g., EU Member States under MiCA and national transpositions, Germany under GwG / BaFin / KMAG, the United States under SEC / CFTC / FinCEN, and additional regions) and document:
* Licensing and registration triggers;
* AML / KYC onboarding thresholds;
* Travel Rule (FATF) originator/beneficiary data-sharing obligations;
* Sanctions lists and geo-blocking requirements;
* Data protection constraints (GDPR minimization, storage, and access rules).

**Deliverable:** Jurisdictional table (`Jurisdiction -> Requirement -> Threshold -> Penalty`).

### Step 4. Risk & Control Matrix

| Risk | Normative Source | Technical / Process Control | Verification Test |
| :--- | :--- | :--- | :--- |
| **AML / Sanctions Evasion** | German GwG, FATF Travel Rule | Onboarding KYC, address screening (e.g., Chainalysis), IP geo-blocking, Travel Rule payload exchange | Attempt a simulated transfer from a sanctioned address or jurisdiction -> confirm automated block |
| **Security Reclassification** | EU MiCA, U.S. SEC (*Howey*) | No guaranteed-yield logic in contracts, no investment-return promises in copy, scoped utility | Review offer wording, disclaimers, and contract functions via legal-technical audit |
| **Personal Data Exposure** | GDPR | Data minimization, EU-hosted encrypted storage separated from public ledger data, privacy notice | Inspect DPA documentation, storage isolation, and access logs |
| **Smart Contract Exploits** | General security standards | External audit, bug bounty program, governed pause mechanism | Audit report sign-off and incident-response drill |
| **Unpaid or Misreported Taxes** | Russian Tax Code / EU tax law | Automated transaction log export module for accounting software | Reconcile exported logs against test trades and official FX rates |

**Deliverable:** Engineering-ready verification checklist.

### Step 5. Implementation Plan & Metrics
Assign a compliance owner, set delivery deadlines for each control point, and track measurable KPIs before and after launch:
* Percentage of onboarded users completing required KYC;
* Share of transactions screened against sanctions lists (preferring behavioral analysis over rigid static rules to reduce false friction for legitimate users);
* Total compliance/security incidents and mean time to respond.

**Deliverable:** Pre-launch and post-launch execution roadmap.

---

## 3. Tax-Legal Model of the Product (Built Into Architecture)

Tax treatment cannot be treated as an afterthought once revenue arrives. Build it directly into product classification:

1. **Tax Status of the Asset:** Classify whether the token represents income/dividend, royalty, property/good, or a digital right—this determines personal income tax, corporate profit tax, or VAT exposure.
2. **User Interaction Model:** Separate **asset purchase/sale** from **service fee payment** (platform commission), because each creates a distinct tax base.
3. **Automated Accounting Exports:** Specify output schemas at design time (`CSV` / `JSON`) containing timestamp, asset amount, and fiat value converted at the central bank rate (or recognized quote feed) on the transaction date.
4. **Tax Residency Tracking:** Where tax rules depend on residency, collect residency attributes during KYC to apply the right rate.
5. **Accounting API Integration:** Expose structured hooks for external accounting systems (such as 1C or equivalent ERP tools).

**Worked Example (DeFi Aggregator Fee):** When an aggregator charges a swap fee, that fee is taxable revenue for the operator. Tag every fee transfer with `tax-event` by default and display a clear UI notice stating that users remain responsible for reporting taxes in their own jurisdiction.

---

## 4. Exchange-Rate & Quote-Locking Rule

Because crypto prices swing sharply intraday, pricing and tax records require a deterministic quote rule:
* Pull fiat conversion rates from a recognized quote aggregator API with an explicit `timestamp`.
* Enforce a maximum quote Time-To-Live (TTL) (for example, `30–60 seconds`).
* Persist `timestamp`, `exchange_rate`, `quote_source`, `token_amount`, and `fiat_amount` in every operation log to prevent customer pricing disputes and tax audit discrepancies.

---

## 5. Product Archetypes, Risk Tiers & MVP Boundaries

| Product Archetype | Primary Risk | Core Pre-Launch Controls | Risk Tier |
| :--- | :--- | :--- | :--- |
| **DeFi Aggregator** | Classification as a regulated financial service | Clear disclaimers, zero custody of user funds, geo-blocking of high-risk jurisdictions | **Medium** |
| **NFT Marketplace** | Utility vs. security tokens; P2P AML exposure | Seller verification, suspicious-pattern monitoring, asset-function screening | **Medium** |
| **Custodial Wallet** | Unlicensed custody and commingling | Full license, KYC, segregated key storage (multisig/isolation), FIU reporting | **High** |

* **Risk-Tier Scaling (`Low / Medium / High`):** Higher scores mandate stricter technical controls and longer pre-launch timelines.
* **MVP Gate:** Ship non-custodial UI, logging, disclaimers, and screening hooks early; defer public retail offerings, pooled custody, and fiat rails until required licenses are active.
* **Case Check:** Decomposing a product early exposes custody modules (requiring segregation and multisig), flags EU availability (requiring MiCA stablecoin controls such as `freeze`/`wipe` where applicable), and favors behavioral AML scoring over brittle static rules.
