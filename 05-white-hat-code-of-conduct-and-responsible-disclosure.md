# 05. A White-Hat Code of Honor: Property Boundaries, Natural Obligations & Responsible Disclosure

> **Triggering Case — The Liquid Network Exploit (September 6, 2026):** On September 6, 2026, attackers exploited a range-proof verification cache bug in Elements validation software to mint roughly 4,000 unbacked L-BTC and withdraw approximately 4,000 BTC from Blockstream's Liquid Network federation reserves via SideSwap. Claiming to act as "white hats," they returned 3,400 BTC after the bug was patched on September 7—while keeping **598.5 BTC** (roughly **$47 million** at September prices) as a self-awarded bounty.
>
> **Why This Is Wrong:** Unilaterally taking funds that belong to other people and deciding your own fee is not white-hat security research. It is an unauthorized intrusion into third-party property rights. This code of honor draws an unambiguous line between ethical security researchers and opportunistic actors operating in the grey or criminal zone.

---

## 1. Three Zones of Security Actors: Black, Grey, and White Hats

Not everyone who discovers a critical vulnerability belongs in the same category:

| Category | Defining Conduct | Long-Term Standing |
| :--- | :--- | :--- |
| **Black Hat** | Exploits vulnerabilities to steal funds or cause harm without authorization. | Criminal liability and permanent exclusion from legitimate security work. |
| **Grey Hat** | Operates on the edge of extortion—imposing unsolicited "rescues," withholding a cut of user funds (as in Liquid Network), or trading silence for payment. | Treated with suspicion; serious protocols avoid inviting grey hats into private audits due to leak and leverage risks. |
| **White Hat** | Never touches third-party funds, keeps findings strictly confidential, discloses without threats or deadlines, and walks away if a team declines to pay. | Preserves an irreplaceable long-term asset: **name and reputation**. |

In security research, **your name is worth more than any single payout**. A black hat burns trust once; a grey hat trades credibility for short-term leverage; a white hat guards honor early so that protocols, audit platforms, and institutional teams can trust them with sensitive codebases over an entire career.

---

## 2. Rule One: Zero Touching of Third-Party Funds

A white hat **never withdraws, moves, or "rescues" funds** from a live protocol—not even with the intention of sending them back later.

* **Absolute Protection of Title (*Erga Omnes*):** Ownership and lawful custody over pooled assets are protected against all third parties. Discovering an unlocked door grants no right to walk inside and empty the vault.
* **Custodial Duty to End Users:** Exchanges, bridges, and federations hold assets under obligations to depositors and bear operational responsibility for keeping balances whole. Taking assets out of a pool harms both the operator and the users relying on it.
* **Self-Help vs. Theft:** Civil law doctrines of unlawful interference / self-help (*samoupravstvo*; cf. *verbotene Eigenmacht*, § 858 BGB) address unauthorized enforcement of an existing or claimed right. A researcher holds **zero pre-existing right** to pool deposits—so "I took it to protect users and claim a bounty" does not turn an unauthorized withdrawal into lawful self-defense, and pushes the act straight into criminal exposure.
* **Proof Without Impact:** Demonstrate impact using a local fork and reproducible Proof-of-Concept (PoC) test rather than interacting with live user balances.

---

## 3. Rule Two: Bounties Are Voluntary (*Obligatio Naturalis*)

A right to compensation exists **only when the asset owner voluntarily agrees to pay it**—either through a pre-published bug bounty program (with explicit rules and safe-harbor terms) or through a voluntary post-report agreement.

* **Natural Obligation Without Compulsion:** Absent a published bounty offer, any thank-you payment rests in the domain of a **natural obligation (*obligatio naturalis*)**: the protocol has no legally enforceable duty to pay, though if it chooses to reward the researcher voluntarily, the payment is lawful.
* **Refusal Is a Reputational Issue, Not a License to Attack:** If a protocol declines to pay for a valid unsolicited report, that choice reflects on the protocol's own reputation. A white hat never retaliates, hacks the project out of resentment, or confiscates user funds—they simply move on to the next project.
* **Boundary With Extortion:** The moment a researcher conditions silence or the return of funds on payment, voluntary reward disappears and extortion begins.

---

## 4. Rule Three: Immediate Veto on Public Disclosure

From the moment a vulnerability is identified, the researcher is bound by a strict **veto on public disclosure**:

* Do not post hints, charts, screenshots, or write-ups on X, Discord, Telegram, blogs, or public repositories.
* Treat unpatched vulnerability details as **confidential proprietary information** belonging to the affected protocol (aligned with trade-secret protection principles such as Directive (EU) 2016/943).
* Weaponizing potential publication to extract payment or concessions crosses directly into blackmail and extortion.

---

## 5. Rule Four: Responsible Disclosure Without Ultimatums

Once a bug is verified locally, contact the protocol promptly through its official security channel (`security.txt`, security email, or official bounty portal):

1. **State Urgency and Confidentiality Clearly:** Inform the team that a vulnerability was found, that nothing has been published or shared with third parties, and that reproducible PoC tests are ready to share under **responsible disclosure**.
2. **Set No Threatening Deadlines:** Do not attach ultimatums such as *"patch within 7 days or I publish on X."* The goal is protecting the protocol's integrity, not forcing compliance under pressure.
3. **Support Formal Confidentiality:** If the protocol requests a **Non-Disclosure Agreement (NDA)** before receiving full technical details or issuing a voluntary reward, execute it cleanly so both sides operate within clear legal boundaries.

---

## 6. Rule Five: Unsubmitted Findings From Competitive Audits

If a researcher discovers a potential vulnerability during a competitive audit contest (such as Code4rena or Sherlock) but cannot submit it before the contest window closes:

* Keep the finding completely private while the contest is live and during judging.
* Wait until the competition officially concludes.
* Re-verify whether the issue remains valid and unaddressed; if it still poses a real risk, submit it privately to the team under **responsible disclosure**—with zero pressure, threats, or payment demands.
