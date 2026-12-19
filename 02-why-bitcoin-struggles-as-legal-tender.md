# 02. Why Bitcoin Struggles as Official Legal Tender: Monetary Policy, Volatility & State Control

> **Core Thesis:** Sovereign fiat currencies—even volatile ones like the Russian ruble—are backed by central banks equipped with interest-rate, credit, and inflationary levers. Bitcoin operates in a pure Adam Smith supply-and-demand market with no central stabilizer, leaving even governments that declare it legal tender unable to dampen sharp price swings.

---

## 1. Central Bank Stabilization vs. Pure Supply and Demand

A national currency sits inside an active monetary toolkit. When inflation accelerates or capital flows shift, a central bank can raise or cut its benchmark interest rate, adjust reserve and credit conditions, intervene in FX liquidity, or manage money-supply expansion. Those mechanisms do not eliminate volatility, but they give the state tools to cushion shocks.

Bitcoin intentionally removes that institutional layer. Its issuance schedule is fixed in code, and its market price forms solely through global supply and demand—closer to Adam Smith's unmediated market than to modern central banking. Whenever a major exchange fails, a protocol suffers a hack, or macro liquidity tightens, price discovery absorbs the entire shock immediately, swinging sharply down and back up.

Even when a sovereign government adopts Bitcoin as official legal tender—as **El Salvador** did in 2021—decentralization prevents that government from managing Bitcoin's supply, interest rate, or exchange-rate floor. Legal recognition changes tax and payment statutes; it does not grant monetary control.

---

## 2. The Illusion of Stability (Why Retail Traders Misread the Chart)

Retail participants frequently perceive Bitcoin as "holding steady" around a round figure (for example, hovering near 8,000,000 RUB) even while underlying volatility remains several times higher than major fiat currencies or blue-chip equities:

1. **Offsetting FX Moves:** If Bitcoin rises slightly in USD while the ruble weakens against USD over the same window, the BTC/RUB quote barely moves—creating an illusion of stability.
2. **Timeframe Compression:** A daily candle showing `±3–5%` can look calm at a glance, while 15-minute candles inside that same session whip `2–3%` in both directions.
3. **Round-Number Anchoring:** Human perception latches onto memorable round figures and treats them as structural "price levels" even when price is simply oscillating noisily around them.

Over a full year, Bitcoin routinely trades across a 2x range, logs `5–10%` single-day swings (and `15–20%` during panic sell-offs), and moves `2–4%` intraday as routine noise. If a café sells coffee for `0.0005 BTC` today and that unit drops `10%` by tomorrow, everyday unit-of-account pricing breaks down: merchants either re-anchor prices to fiat (making BTC an extra conversion step rather than a standalone currency) or absorb unpredictable daily gains and losses.

---

## 3. Why States Resist Legal-Tender Status—and What They Do Instead

From a treasury and regulatory standpoint, declaring a volatile decentralized asset official legal tender creates five concrete pressures:

| Policy Concern | Underlying Mechanism |
| :--- | :--- |
| **Financial Stability** | Unbacked price swings destabilize household savings, business budgeting, and confidence in domestic money. |
| **AML & Illicit Finance** | Pseudonymous P2P transfers and mixer tooling complicate tracing compared with supervised bank rails. |
| **Tax & Consumer Law Gaps** | Everyday purchases require rules for gain/loss recognition, merchant refunds, and dispute resolution. |
| **Banking Disintermediation** | Large-scale migration off bank rails shrinks deposit bases, fee income, and fiscal visibility. |
| **Cross-Border Capital Flight** | Frictionless transfers speed up capital outflows during macro stress. |

Rather than choosing between an outright ban (which pushes volume into gray-market P2P channels) and full legal-tender adoption, most states apply **targeted regulation**—similar to how China brought tobacco under strict state control and taxation rather than pretending the market did not exist. Governments license exchanges, enforce KYC/AML rules, test controlled conversion gateways in regulatory sandboxes, and tax realized gains while keeping monetary sovereignty anchored in national currency.

---

## 4. Design Consequences for Builders

When a product accepts or settles in volatile crypto-assets, product design must resolve four operational questions up front:
* **Tax Recognition:** Every swap or sale is a taxable disposal event requiring accurate fiat valuation at execution time.
* **Pricing Anchor:** Choose explicitly between quoting prices in fiat (recalculating token quantity at checkout) or quoting fixed token amounts (accepting balance-sheet volatility).
* **Margin & Lending Buffers:** Collateralized lending and staking products require conservative liquidation thresholds and volatility stress tests.
* **Single Quote Source:** Regulators and auditors flag discrepancies when revenue and tax reports pull FX rates from inconsistent feeds.
