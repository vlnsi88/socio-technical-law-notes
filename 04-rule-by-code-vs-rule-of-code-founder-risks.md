# 04. From *Rule by Code* to *Rule of Code*: Governance Blind Spots & Off-Chain Reality for Founders

> **Core Thesis:** Early internet pioneers assumed decentralization defeated state law, until governments turned ISPs, hosts, and domain registrars into compliance agents. Public blockchains strip away those chokepoints—shifting enforcement pressure straight onto **developers, governance signers, and fiat gateways**.

*Distilled founder-facing notes from Primavera De Filippi, Morshed Mannan, and Wessel Reijers, "Blockchain Technology and the Rule of Code: Regulation via Governance" (SSRN, 2024).*

---

## 1. Web 2.0 *Rule by Code* vs. Web 3.0 *Rule of Code*

In Web 2.0, large platform operators (Apple, Google, Yandex, VK, SAP, Deutsche Telekom) exercised unilateral sovereignty inside their own software—altering databases, restricting accounts, and censoring content by code. EU statutes such as the **DSA** and **DMA** were enacted specifically to break that arbitrary power and force platforms into transparent compliance procedures.

| Operational Dimension | Web 2.0 (*Rule by Code*) | Web 3.0 (*Rule of Code*) |
| :--- | :--- | :--- |
| **Who Controls Code Changes** | Platform owner rewrites servers and policies retroactively. | Changes require pre-encoded secondary rules and node consensus; even creators cannot patch unilaterally. |
| **Regulator's Order to Modify or Erase** | Expensive, yet technically executable on company servers. | Triggers a **technological deadlock** when deployed code can no longer be altered or erased by the team. |
| **Where State Pressure Lands** | Directly on the platform operator and infrastructure hosts. | On developers, front-end operators, and fiat on/off-ramps because the network itself cannot be served an injunction. |

Although De Filippi, Mannan, and Reijers examine whether legal order and code order can coexist as parallel systems, states naturally expand their perimeter—meaning regulatory pressure tightens wherever real value enters or exits.

---

## 2. Three Governance Illusions That Expose Founders

1. **Whale Concentration:** Many DAOs are decentralized only on paper; concentrated holders of governance tokens (*whales*) routinely push through proposals alone, turning nominal equality into bloc voting.
2. **Multisig Upgrade Power:** Critical contracts are frequently controlled by a small group of signers holding upgrade authority via a **multi-sig** wallet—giving regulators and litigants identifiable human targets.
3. **Hidden Rule-Maker Power:** Networks are never flatly egalitarian; protocol architects who draft rules and miners/validators who accept or reject them hold structural authority over everyone else.

---

## 3. Why Smart Contracts Cannot Replace Legal Agreements

* **No *Ad Idem* Assessment:** Traditional law checks mutual intent (*ad idem*), legal capacity, fraud, good faith, reasonable time, and *force majeure*. Code executes literally without reading human context.
* **No Chargebacks or Seizure by Default:** Once recorded, an erroneous or fraudulent transfer cannot be reversed like a card chargeback, and bailiffs cannot physically seize assets sitting inside a decentralized protocol.
* **Mandatory Paper Backstop:** Any business using smart contracts needs a companion off-chain agreement specifying remedies when *"the code executed differently from what the parties intended"*.
* **The Oracle Bottleneck:** Code handles simple deterministic transfers well, yet cannot independently verify off-chain performance quality without external data feeds or **legal oracles** (emergency-freeze triggers).

---

## 4. Two Stress Tests—and the Practical Compromise

* ***The DAO* (~$150M drain):** Without a board or executive organ to intervene, traditional corporate remedies failed. Recovering funds required an extraordinary, political hard fork coordinated across network nodes—proving human discretion overrides determinism during systemic crises, and underscoring the case for built-in **human oversight**.
* **Tornado Cash (OFAC sanctions, August 8, 2022):** Code cannot distinguish lawful privacy from money laundering. Even after sanctions, developer arrest, and DAO takedown, the underlying contracts stayed reachable—demonstrating resilience alongside severe personal liability for human operators.

**Founder Takeaway:** Absolutizing either state law (politicized and slow) or pure code (blind to real-world context) fails in practice. Treat protocol rules as **interactional law**—self-reproducing norms and *Schelling points* shaped by participant expectations—and pair deterministic code with explicit human oversight, legal oracles, and written dispute clauses.
