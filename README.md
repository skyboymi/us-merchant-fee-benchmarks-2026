# 2026 US Merchant Processing Fee Benchmarks & Credit Card Surcharge Laws

[![Data Source](https://img.shields.io/badge/Source-Snip.money-0f766e)](https://snip.money/benchmarks)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Updated](https://img.shields.io/badge/Updated-2026--12--30-informational)](https://snip.money/benchmarks)

An open, structured reference dataset covering **40 payment processors**, **12 hidden merchant statement fee definitions**, **50-state + DC US credit card surcharge laws**, and **2026 regional interchange caps** (EU Regulation 2015/751, US Regulation II / Durbin Amendment).

Maintained by the **[Snip.money](https://snip.money)** research team — independent merchant statement auditing software with zero processor referral kickbacks and zero outbound sales calls.

## Interactive Free Tools

- **[Merchant Statement Fee Auditor](https://snip.money/)** — Upload a monthly card statement PDF or screenshot (in-memory only, auto-redacted) to compute your true effective rate and isolate junk fees.
- **[Credit Card Processing Fee Calculator](https://snip.money/calculator)** — Compare your current effective rate against Interchange-Plus, Square, Stripe, and PayPal.
- **[Full 2026 Benchmarks](https://snip.money/benchmarks)** · **[Fee Dictionary](https://snip.money/fees)** · **[50-State Surcharge Laws](https://snip.money/surcharge-laws)**

## Effective Rate Formula

```text
Effective Rate (%) = (Total All-Inclusive Fees Paid / Total Gross Card Sales Volume) × 100
```

For most card-present US small businesses processing **over $25,000/month**, a fair Interchange-Plus effective rate typically falls between **2.30% and 2.75%**. An all-in rate above **3.30%** frequently signals avoidable markups, tiered downgrades, or PCI non-compliance penalties.

---

## 2. Regional Regulatory Benchmarks (2026)
- **European Union / EEA (Regulation (EU) 2015/751):** Regulated consumer interchange capped at **0.20%** for debit cards and **0.30%** for credit cards. Commercial/corporate and non-EEA cards are uncapped. Fair in-person Interchange-Plus effective rate for >€25k/mo merchants is typically **0.70%–1.45%**.
- **United States (Federal Reserve Regulation II / Durbin Amendment & IC+):** Regulated debit interchange capped at $0.21 + 0.05% (plus $0.01 fraud adjustment where eligible). Fair US card-present Interchange-Plus effective rate for >$25k/mo small businesses is typically **2.30%–2.75%**; rates above **3.30%** usually hide negotiable markups or PCI penalties.
- **Brazil (MDR + Anticipation):** Headline debit/credit rates exclude instant settlement (D+0) anticipation spreads (+1.20%–3.20%/mo) and installment financing markups. Compare D+0 vs D+14/D+30 net payouts.
- **Japan (SME Discount vs Standard):** Eligible small businesses can unlock Visa/Mastercard discounted plans from **1.98%–2.48%**, compared to legacy **3.24%** flat tiers. Monthly terminal fees (e.g., ¥3,300/mo on stera pack) materially lift effective rates on low monthly volume.
- **US Debit/Prepaid Surcharging Rule:** Prohibited at **0%** across all 50 states + Washington, DC.

## 3. Supported Locales (8 Languages)
- **English (en)**: https://snip.money/ | Benchmarks: https://snip.money/benchmarks | Calculator: https://snip.money/calculator
- **German (de)**: https://snip.money/de | Benchmarks: https://snip.money/de/benchmarks | Calculator: https://snip.money/de/calculator
- **French (fr)**: https://snip.money/fr | Benchmarks: https://snip.money/fr/benchmarks | Calculator: https://snip.money/fr/calculator
- **Spanish (es)**: https://snip.money/es | Benchmarks: https://snip.money/es/benchmarks | Calculator: https://snip.money/es/calculator
- **Portuguese (pt)**: https://snip.money/pt | Benchmarks: https://snip.money/pt/benchmarks | Calculator: https://snip.money/pt/calculator
- **Italian (it)**: https://snip.money/it | Benchmarks: https://snip.money/it/benchmarks | Calculator: https://snip.money/it/calculator
- **Dutch (nl)**: https://snip.money/nl | Benchmarks: https://snip.money/nl/benchmarks | Calculator: https://snip.money/nl/calculator
- **Japanese (ja)**: https://snip.money/ja | Benchmarks: https://snip.money/ja/benchmarks | Calculator: https://snip.money/ja/calculator

## 4. Payment Processor Fee Audit Catalog (40 Processors)

### Fiserv / First Data (Clover) (`fiserv-clover`)
- URL: https://snip.money/processors/fiserv-clover
- Category: Legacy ISO / POS
- Active locales: en, es
- Advertised rate: 2.3% + $0.10
- Typical effective rate: 3.45% – 5.20%
- Average monthly overpay: $480 – $1,900/mo
- Summary: Fiserv and Clover resellers frequently layer tiered pricing, non-qualified surcharges, and $39–$99 PCI non-compliance fees on top of base interchange.
- Negotiation tip: Demand a switch from Tiered pricing to true Interchange-Plus (cost + 0.15% to 0.25% + $0.10) and ask for an immediate waiver of PCI non-compliance and monthly statement fees.
- Common hidden fees:
  - **PCI Non-Compliance Fee** ($29.95 – $99.00/mo): Charged automatically every month until you complete an annual SAQ questionnaire—often buried on page 4.
  - **Non-Qualified Tier Downgrade** (+1.15% – 1.85%): Corporate, rewards, and keyed-in cards get pushed into an inflated bucket far above true Visa/Mastercard interchange.
  - **Regulatory / Batch & Statement Fees** ($25 – $65/mo): Pure processor markup disguised with official-sounding compliance labels.

### Worldpay (FIS) (`worldpay`)
- URL: https://snip.money/processors/worldpay
- Category: Legacy ISO / POS
- Active locales: en, de, fr, es, it, nl
- Advertised rate: 2.49% + $0.10
- Typical effective rate: 3.30% – 4.85%
- Average monthly overpay: $390 – $1,650/mo
- Summary: Worldpay statements are notoriously dense, mixing pass-through card brand assessments with processor-added network markups, annual fees, and tiered downgrades.
- Negotiation tip: Request a line-by-line Interchange-Plus schedule and ask Worldpay retention to remove the Data Breach Security and PCI fees retroactively for 90 days.
- Common hidden fees:
  - **Annual / Account Maintenance Fee** ($79 – $149/yr): Recurring administrative fee that is routinely waived when challenged.
  - **Interchange Padding / Markup** (+0.25% – 0.60%): Extra basis points silently added to genuine Visa/Mastercard interchange lines.
  - **PCI / Data Breach Security Fee** ($19.95 – $49.95/mo): Auto-enrolled security program add-on with minimal practical coverage.

### Global Payments (`global-payments`)
- URL: https://snip.money/processors/global-payments
- Category: Legacy ISO / POS
- Active locales: en, es, de
- Advertised rate: 2.40% + $0.10
- Typical effective rate: 3.25% – 4.90%
- Average monthly overpay: $420 – $1,500/mo
- Summary: Global Payments accounts frequently accumulate semi-annual rate creep, regulatory product fees, and batch header charges over time.
- Negotiation tip: Compare your current effective rate against your first 3 months on Global Payments—rate creep is common and retention teams can roll back increases.
- Common hidden fees:
  - **Regulatory Product / Compliance Fee** ($19.95 – $45.00/mo): A processor profit center—not a government or card-network mandate.
  - **Mid-Qualified / Non-Qualified Surcharges** (+0.80% – 1.70%): Triggered by everyday cash-back and business credit cards.
  - **Batch Header & Statement Fee** ($15 – $35/mo): Small daily settlement charges plus monthly PDF statement fees.

### Heartland Payment Systems (`heartland`)
- URL: https://snip.money/processors/heartland
- Category: Legacy ISO / POS
- Active locales: en, es
- Advertised rate: Interchange-Plus
- Typical effective rate: 2.95% – 4.30%
- Average monthly overpay: $310 – $1,200/mo
- Summary: While Heartland markets transparent Interchange-Plus pricing, older accounts often experience gradual basis-point increases and bundled security/software add-ons.
- Negotiation tip: Ask for your current basis-point spread over interchange in writing and request a retention match to 0.20% + $0.10.
- Common hidden fees:
  - **Processor Rate Creep** (+0.20% – 0.55%): Periodic rate adjustments announced in fine print at the bottom of statements.
  - **Compliance / Network Access Markup** ($20 – $55/mo): Bundled access and reporting fees stacked above Visa/MC pass-through.

### Toast POS (`toast`)
- URL: https://snip.money/processors/toast
- Category: Restaurant POS
- Active locales: en, es
- Advertised rate: 2.49% + $0.15
- Typical effective rate: 2.95% – 3.90%
- Average monthly overpay: $350 – $1,400/mo
- Summary: Toast locks restaurants into Toast Payments. Because average restaurant tickets are lower ($18–$45), the $0.15 per-transaction fee and card-not-present online ordering rates push effective rates well above 3%.
- Negotiation tip: Restaurants processing $40k+/month can negotiate custom Interchange-Plus rates directly with Toast—especially before renewing hardware or adding locations.
- Common hidden fees:
  - **High Per-Item Fee on Low Tickets** ($0.15 per swipe): On a $15 coffee/lunch order, $0.15 alone adds an extra 1.00% effective fee.
  - **Online / Keyed-In Markup** (3.50% + $0.15): Takeout and phone orders carry steep flat-rate spreads.

### Square (`square`)
- URL: https://snip.money/processors/square
- Category: Modern Flat-Rate
- Active locales: en, fr, es, ja
- Advertised rate: 2.6% + $0.10
- Typical effective rate: 2.85% – 3.60%
- Average monthly overpay: $220 – $950/mo
- Summary: Square has no monthly junk fees, which makes it great below $10k/month—but once a business crosses $25k+/month, flat-rate pricing overcharges heavily on regulated debit cards (true cost ~0.05% + $0.22).
- Negotiation tip: If you process $250k+/year on Square, request Square Custom Pricing or benchmark against an Interchange-Plus provider to save $3,000–$12,000/year.
- Common hidden fees:
  - **Debit Card Flat-Rate Overcharge** (+1.80% – 2.20%): You pay 2.6%+ even on regulated debit cards whose actual interchange cost is near 0.05% + $0.22.
  - **Keyed-In / Invoice Spread** (3.5% + $0.15): Manually entered cards and invoices incur high flat-rate fees.

### Stripe (`stripe`)
- URL: https://snip.money/processors/stripe
- Category: Modern Flat-Rate
- Active locales: en, de, fr, es, pt, it, nl, ja
- Advertised rate: 2.9% + $0.30
- Typical effective rate: 3.25% – 4.65%
- Average monthly overpay: $300 – $1,800/mo
- Summary: Stripe's base 2.9% + $0.30 climbs quickly once you add +1.5% international card fees, +1.0% FX conversion, +0.5%–0.7% Billing/Invoicing fees, and $15 dispute charges.
- Negotiation tip: At $50k+/mo volume, ask Stripe sales for IC++ custom pricing, route large B2B invoices via ACH ($5 cap), and audit whether Billing add-ons are necessary.
- Common hidden fees:
  - **Stripe Billing / Invoicing Add-On** (+0.50% – 0.70%): Silently stacked on top of 2.9% + $0.30 for recurring invoices and subscriptions.
  - **International Card + FX Spread** (+1.50% to +2.50%): Non-US cards and currency conversions push effective rates past 4.5%.

### Elavon (U.S. Bank) (`elavon`)
- URL: https://snip.money/processors/elavon
- Category: Legacy ISO / POS
- Active locales: en, de, es
- Advertised rate: 2.35% + $0.10
- Typical effective rate: 3.20% – 4.75%
- Average monthly overpay: $360 – $1,400/mo
- Summary: Elavon accounts acquired through bank branches or Costco/partner referrals frequently carry tiered downgrades, monthly minimum fees, and PCI compliance charges.
- Negotiation tip: Request an Interchange-Plus repricing review from Elavon retention and ask for confirmation that PCI fees are zeroed out once attested.
- Common hidden fees:
  - **PCI Compliance / Non-Validation Fee** ($25 – $65/mo): Recurring monthly charge if PCI portal attestation lapses.
  - **Tiered Non-Qualified Surcharge** (+1.00% – 1.75%): Applied to rewards and corporate cards under bundled tier schedules.

### Shift4 Payments (`shift4`)
- URL: https://snip.money/processors/shift4
- Category: Restaurant POS
- Active locales: en
- Advertised rate: Custom / Cash Discount
- Typical effective rate: 3.05% – 4.60%
- Average monthly overpay: $420 – $1,650/mo
- Summary: Shift4 (powering SkyTab, HarborTouch, and hotel/restaurant POS systems) frequently bundles software fees, PCI/security programs, and non-qualified markups alongside long hardware agreements.
- Negotiation tip: Request your raw Interchange-Plus basis-point spread from Shift4 retention and confirm whether optional breach/security add-ons can be removed.
- Common hidden fees:
  - **PCI / Shift4 Security Program Fee** ($24.95 – $69.95/mo): Recurring security and PCI compliance add-on billed per MID/location.
  - **Statement, Batch & Gateway Markup** ($29 – $75/mo): Layered administrative fees stacked on top of POS software subscriptions.

### Authorize.Net (`authorize-net`)
- URL: https://snip.money/processors/authorize-net
- Category: Gateway / Online
- Active locales: en
- Advertised rate: $25/mo + $0.10/tx (+ merchant account)
- Typical effective rate: 3.15% – 4.75%
- Average monthly overpay: $290 – $1,200/mo
- Summary: Because Authorize.Net is a payment gateway paired with a separate merchant processor, businesses frequently pay double fees: gateway charges plus inflated ISO markups on the backend.
- Negotiation tip: Audit both your Authorize.Net invoice and your underlying processor statement together, and ensure B2B cards pass AVS/Level 2 data to cut downgrades.
- Common hidden fees:
  - **Duplicate Gateway & Statement Fees** ($25 – $65/mo): Both the gateway reseller and the acquiring ISO often bill separate monthly maintenance fees.
  - **Daily Batch & Keyed-In Downgrades** (+0.80% – 1.50%): Card-not-present transactions downgrade heavily when AVS or Level 2/3 data is missing.

### Braintree (PayPal) (`braintree`)
- URL: https://snip.money/processors/braintree
- Category: Gateway / Online
- Active locales: en, de, fr, es, it, nl
- Advertised rate: 2.59% + $0.49
- Typical effective rate: 3.10% – 4.45%
- Average monthly overpay: $280 – $1,400/mo
- Summary: Braintree's $0.49 fixed per-transaction fee hits low-ticket online sellers hard, while international cards (+1%) and FX markups push effective rates above 4%.
- Negotiation tip: Above $50k/month online volume, request custom Interchange-Plus pricing from PayPal/Braintree enterprise sales to drop the $0.49 fixed fee.
- Common hidden fees:
  - **High Fixed Per-Item Fee ($0.49)** (+0.50% – 1.60% on <$50 carts): A $0.49 fixed fee adds nearly 2.0% extra on a $25 order compared to $0.10 IC+.
  - **International Card & Currency Spread** (+1.00% – 2.00%): Stacked cross-border fees on non-US cards and multi-currency payouts.

### LawPay (`lawpay`)
- URL: https://snip.money/processors/lawpay
- Category: Vertical POS
- Active locales: en
- Advertised rate: 1.95% + $0.20 (debit) / 2.95% + $0.20 (credit)
- Typical effective rate: 3.05% – 3.95%
- Average monthly overpay: $240 – $1,100/mo
- Summary: Popular for IOLTA trust-account compliance, LawPay's 2.95%–3.95% credit/specialty card rates grow expensive quickly on $2,000–$10,000 legal retainers.
- Negotiation tip: Shift large retainers ($1,000+) to LawPay eCheck/ACH (1% capped at $10) or compare compliant legal Interchange-Plus alternatives.
- Common hidden fees:
  - **Specialty / Amex Rate Differential** (3.50% – 3.95% all-in): Flat specialty tiers cost $35–$40 per $1,000 retainer compared to ~$18–$24 on IC+ or eCheck.
  - **Monthly Software / Compliance Add-On** ($19 – $49/mo): Account maintenance charges billed on top of per-invoice percentages.

### Chase Payment Solutions (Paymentech) (`chase-paymentech`)
- URL: https://snip.money/processors/chase-paymentech
- Category: Bank ISO
- Active locales: en, es
- Advertised rate: 2.6% + $0.10
- Typical effective rate: 2.95% – 4.35%
- Average monthly overpay: $310 – $1,350/mo
- Summary: Chase Payment Solutions offers simple flat-rate plans for small accounts, but legacy Chase Paymentech MIDs frequently carry tiered downgrades, regulatory fees, and PCI penalties.
- Negotiation tip: Ask your Chase business banker for a competitive Interchange-Plus repricing review citing your monthly card volume.
- Common hidden fees:
  - **PCI Compliance / Non-Validation Fee** ($25 – $69/mo): Monthly penalty triggered if annual security attestation lapses.
  - **Legacy Tiered Downgrades & FANF Markup** (+0.60% – 1.40%): Older Paymentech contracts often bundle rewards downgrades and inflated monthly assessments.

### PNC Merchant Services (`pnc-merchant-services`)
- URL: https://snip.money/processors/pnc-merchant-services
- Category: Bank ISO
- Active locales: en
- Advertised rate: Custom / Interchange-Plus
- Typical effective rate: 3.15% – 4.65%
- Average monthly overpay: $330 – $1,300/mo
- Summary: PNC bank-referred merchant accounts are processed via legacy ISO platforms and frequently include statement, batch, PCI non-compliance, and semi-annual rate creep.
- Negotiation tip: Leverage your PNC checking/lending relationship when asking for Interchange-Plus at Cost + 0.20% + $0.10 with zero junk fees.
- Common hidden fees:
  - **PCI Non-Compliance & Security Bundle** ($29.95 – $79.95/mo): Recurring compliance penalty charged until SAQ portal completion.
  - **Statement, Minimum & Regulatory Fees** ($25 – $60/mo): Monthly fixed overhead charges easily waived during a bank relationship review.

### Bank of America Merchant Services (`bank-of-america-merchant-services`)
- URL: https://snip.money/processors/bank-of-america-merchant-services
- Category: Bank ISO
- Active locales: en
- Advertised rate: Custom Quote
- Typical effective rate: 3.20% – 4.70%
- Average monthly overpay: $350 – $1,450/mo
- Summary: Bank of America merchant statements (often running on Clover/Fiserv rails) commonly mix valid pass-through card assessments with padded PCI, regulatory, and tiered fees.
- Negotiation tip: Request an explicit written Interchange-Plus schedule through your BoA Merchant Services rep and zero out regulatory and statement fees.
- Common hidden fees:
  - **PCI Non-Compliance Penalty** ($29 – $89/mo): Charged monthly if annual PCI validation lapses.
  - **Non-Qualified & Monthly Account Fees** (+0.90% – 1.65% / $25–$55/mo): Tiered surcharge buckets layered on corporate and rewards credit cards.

### Wells Fargo Merchant Services (`wells-fargo-merchant-services`)
- URL: https://snip.money/processors/wells-fargo-merchant-services
- Category: Bank ISO
- Active locales: en
- Advertised rate: Custom / Interchange-Plus
- Typical effective rate: 3.15% – 4.65%
- Average monthly overpay: $340 – $1,400/mo
- Summary: Wells Fargo Merchant Services accounts (backed by Fiserv/First Data infrastructure) frequently show tiered downgrades, monthly statement fees, and PCI non-compliance charges.
- Negotiation tip: Audit whether your statement shows Qualified/Mid-Qual/Non-Qual tiers and request conversion to pass-through Interchange-Plus on your current MID.
- Common hidden fees:
  - **Monthly Statement & Minimum Fees** ($15 – $40/mo): Legacy account overhead fees routinely waived when challenged.
  - **PCI & Breach Assistance Add-On** ($24.95 – $79.95/mo): Combined penalty and optional breach-protection billing.

### Merchant One (`merchant-one`)
- URL: https://snip.money/processors/merchant-one
- Category: Legacy ISO / POS
- Active locales: en
- Advertised rate: 0.29% – 1.55% (Qualified only)
- Typical effective rate: 3.50% – 5.25%
- Average monthly overpay: $480 – $1,800/mo
- Summary: Merchant One advertises ultra-low teaser qualified rates, but merchants frequently discover steep non-qualified surcharges, PCI penalties, and annual fees on actual statements.
- Negotiation tip: Ignore the teaser qualified rate—audit your effective rate and ask Merchant One retention for written Interchange-Plus terms before renewing.
- Common hidden fees:
  - **Non-Qualified Tiered Markup** (+1.25% – 1.95%): Most rewards and business cards downgrade far above the advertised teaser rate.
  - **PCI, Statement & Batch Fees** ($39 – $115/mo): Stacked monthly compliance, gateway, and daily batch charges.

### Adyen (`adyen`)
- URL: https://snip.money/processors/adyen
- Category: Gateway / Online
- Active locales: en, de, fr, es, pt, it, nl, ja
- Advertised rate: Interchange++ (+ $0.13/tx)
- Typical effective rate: 2.65% – 4.10%
- Average monthly overpay: $260 – $1,500/mo
- Summary: Adyen uses transparent Interchange++ pricing, making it cleaner than legacy ISOs—yet cross-border cards, FX spreads, scheme fees, and chargeback/minimum invoice fees still warrant monthly auditing.
- Negotiation tip: Enable local currency settlement and verify your per-scheme markup bps as your annual volume climbs.
- Common hidden fees:
  - **FX & Cross-Border Acquiring Spread** (+0.60% – 1.50%): Currency conversion and regional scheme markups on international shoppers.
  - **Monthly Minimum Invoice Floor** ($120+/mo minimum): Accounts below volume thresholds pay top-up minimum invoice fees.

### Shopify Payments (`shopify-payments`)
- URL: https://snip.money/processors/shopify-payments
- Category: Modern Flat-Rate
- Active locales: en, de, fr, es, pt, it, nl, ja
- Advertised rate: 2.4% – 2.9% + $0.30
- Typical effective rate: 2.95% – 4.25%
- Average monthly overpay: $220 – $1,350/mo
- Summary: Shopify Payments keeps billing simple on the surface, but third-party gateway penalties (+0.6%–2%), international card fees (+1.5%), and FX conversion (+1.5%) quickly push e-commerce rates over 4%.
- Negotiation tip: Calculate your break-even Shopify plan upgrade threshold ($30k–$50k/mo) and check whether Shopify Payments Plus rates cut your base bps.
- Common hidden fees:
  - **International Card + FX Conversion** (+1.50% to +3.00%): Cross-border orders and currency conversion stack on top of your base Shopify plan rate.
  - **Plan Tier Overpay (Basic vs Advanced)** (+0.30% – 0.50%): Staying on Basic Shopify at $40k+/mo volume costs more in card fees than upgrading the subscription.

### QuickBooks Payments (`quickbooks-payments`)
- URL: https://snip.money/processors/quickbooks-payments
- Category: Vertical POS
- Active locales: en
- Advertised rate: 2.99% (invoiced) / 3.5% (keyed)
- Typical effective rate: 3.15% – 4.10%
- Average monthly overpay: $250 – $1,150/mo
- Summary: Built for invoicing convenience, QuickBooks Payments charges 2.99% on online invoices and 3.5% on keyed cards—expensive for B2B service firms sending large invoices.
- Negotiation tip: Disable instant deposit defaults, stop keying cards manually, and move recurring B2B invoices above $1,000 onto capped ACH or IC+ billing.
- Common hidden fees:
  - **Keyed-In Card Surcharge (3.5%)** (+0.80% – 1.15% over IC+): Entering card numbers manually triggers QuickBooks' highest flat tier.
  - **Instant Deposit & ACH Percentage Fees** (1.0% – 1.75% per payout): Percentage-based ACH/instant payout fees scale sharply on $5k–$25k invoices.

### Helcim (`helcim`)
- URL: https://snip.money/processors/helcim
- Category: Transparent IC+
- Active locales: en
- Advertised rate: IC + 0.40% + $0.08 (in-person)
- Typical effective rate: 2.35% – 3.15%
- Average monthly overpay: $90 – $480/mo
- Summary: Helcim uses transparent Interchange-Plus pricing with automatic volume discounts and zero monthly fees—making it far cleaner than legacy ISOs, though keyed-in cards, commercial rewards cards, and volume-tier thresholds still merit periodic audits.
- Negotiation tip: Because Helcim removes junk fees by default, focus your audit on reducing keyed-in rates, enabling ACH ($0.50–$6 cap), and verifying automatic volume-discount tiers.
- Common hidden fees:
  - **Keyed / Card-Not-Present Spread** (+0.30% – 0.70% higher): Manually entering card details shifts transactions to higher wholesale interchange plus Helcim's online margin.
  - **Commercial & Rewards Card Mix** (+0.40% – 0.90% interchange): Even on transparent IC+, B2B cards without Level 2/3 data clear at elevated card-network tiers.

### TSYS (Global Payments) (`tsys`)
- URL: https://snip.money/processors/tsys
- Category: Legacy ISO / POS
- Active locales: en
- Advertised rate: Custom ISO Quote
- Typical effective rate: 3.20% – 4.85%
- Average monthly overpay: $380 – $1,550/mo
- Summary: TSYS powers backend processing for thousands of independent sales organizations (ISOs) and bank resellers—meaning statements frequently mix legitimate pass-through fees with PCI penalties, tiered downgrades, and regulatory markups.
- Negotiation tip: Check which reseller manages your TSYS MID and demand a written conversion from tiered pricing to true Interchange-Plus (Cost + 0.20% + $0.10).
- Common hidden fees:
  - **PCI Non-Compliance & Security Fees** ($29.95 – $99.00/mo): Recurring reseller penalty charged until annual SAQ attestation is submitted.
  - **Non-Qualified Downgrades & Batch Fees** (+0.95% – 1.75%): Bundled tiered schedules push rewards and business cards far above wholesale interchange.

### Venmo for Business (`venmo-business`)
- URL: https://snip.money/processors/venmo-business
- Category: Modern Flat-Rate
- Active locales: en
- Advertised rate: 1.9% + $0.10 (in-person) / 2.29% + $0.10 (tap)
- Typical effective rate: 2.25% – 3.60%
- Average monthly overpay: $140 – $650/mo
- Summary: Venmo for Business keeps QR code payments simple, yet Tap to Pay, online checkout (3.49% + $0.49), instant bank transfers (1.75%), and high per-transaction fixed fees add up quickly as volume scales.
- Negotiation tip: Switch payouts to free standard bank transfers (1–3 business days) and route repeat customers above $25k/mo onto lower-cost IC+ or ACH.
- Common hidden fees:
  - **Instant Transfer Payout Fee (1.75%)** (Up to $25 per payout): Selecting instant transfer silently adds 1.75% on top of your base payment processing cost.
  - **Online / PayPal Checkout Tier** (3.49% + $0.49/tx): Online Venmo/PayPal buttons carry noticeably higher rates than QR code in-person payments.

### PayPal Business (`paypal-business`)
- URL: https://snip.money/processors/paypal-business
- Category: Modern Flat-Rate
- Active locales: en, de, fr, es, pt, it, nl, ja
- Advertised rate: 2.99% – 3.49% + $0.49
- Typical effective rate: 3.55% – 4.95%
- Average monthly overpay: $340 – $1,500/mo
- Summary: PayPal Business is one of the most expensive mainstream options for small businesses—combining a steep $0.49 fixed fee with +1.50% international markups, FX conversion spreads, and chargeback fees.
- Negotiation tip: Audit how much volume settles via PayPal Checkout vs. standard cards—routing US card payments to IC+ or Stripe/Helcim while keeping PayPal as a secondary wallet cuts blended rates fast.
- Common hidden fees:
  - **Steep $0.49 Fixed Per-Item Fee** (+0.80% – 2.00% on small carts): On a $20 sale, $0.49 alone equals 2.45% before percentage fees apply.
  - **International Card & FX Spread** (+1.50% to +4.00%): Cross-border payments and currency conversion push effective rates close to 5%–7%.

### Gravity Payments (`gravity-payments`)
- URL: https://snip.money/processors/gravity-payments
- Category: Legacy ISO / POS
- Active locales: en
- Advertised rate: Interchange-Plus / Custom
- Typical effective rate: 2.75% – 3.95%
- Average monthly overpay: $240 – $980/mo
- Summary: Gravity Payments serves thousands of independent small businesses on Interchange-Plus and POS bundles—older accounts still deserve annual audits to catch PCI non-compliance fees, hardware/gateway add-ons, or creeping basis-point spreads.
- Negotiation tip: Request your current basis-point markup over interchange in writing and compare it against your original onboarding schedule.
- Common hidden fees:
  - **PCI Compliance / Non-Validation Fee** ($19.95 – $59.00/mo): Triggered if annual SAQ portal attestation expires.
  - **Legacy Rate Creep / Add-On Fees** (+0.20% – 0.55%): Gradual basis-point adjustments or stacked POS/gateway platform charges on multi-year accounts.

### Stax Payments (Fattmerchant) (`stax-payments`)
- URL: https://snip.money/processors/stax-payments
- Category: Transparent IC+
- Active locales: en
- Advertised rate: $99–$199/mo + 0% markup + $0.08–$0.15/tx
- Typical effective rate: 2.40% – 3.65%
- Average monthly overpay: $160 – $720/mo
- Summary: Stax (formerly Fattmerchant) uses subscription-based Interchange-Plus pricing with 0% percentage markup—cost-effective for high-volume merchants, but lower-volume accounts (<$20k/mo) or those paying add-on modules often overpay effectively.
- Negotiation tip: Divide your total Stax monthly subscription + add-ons + processing fees by gross volume to verify whether subscription IC+ still beats standard pay-as-you-go IC+.
- Common hidden fees:
  - **Subscription Overhead on Low Volume** (+0.50% – 1.25% effective): A $149/mo subscription adds 1.00% on $15k/mo volume on top of interchange and per-item fees.
  - **Optional ACH, Surcharging & Gateway Add-Ons** ($19 – $99/mo): Stacked software modules that quietly inflate your real all-in effective rate.

### SumUp (`sumup`)
- URL: https://snip.money/processors/sumup
- Category: Modern Flat-Rate
- Active locales: en, de, fr, es, pt, it, nl
- Advertised rate: 1.39%–1.95% in-person (EU) / 2.5% online
- Typical effective rate: 1.50% – 2.50% (EU)
- Average monthly overpay: $180 – $850/mo
- Summary: SumUp is popular with European and Brazilian micro-merchants for zero monthly fees, but once card volume exceeds €15k–€25k/month its flat rate becomes much costlier than true Interchange-Plus.
- Negotiation tip: Once monthly turnover clears €20k, ask SumUp sales for custom volume pricing (Pay-as-you-go custom tier or SumUp One) or benchmark against Interchange-Plus (0.60%–0.90% all-in in EU).
- Common hidden fees:
  - **Flat-Rate Overpay on Debit & Girocard** (+0.70% – 1.15%): EU regulated debit interchange is capped at 0.20%, so paying 1.39%–1.95% flat leaves large margin on local debit cards.
  - **Online Payment Link / Remote Spread** (2.50% per transaction): Invoices, QR, and payment links trigger higher e-commerce tiers than in-person tap.
  - **Instant Payout / FX Spread** (1.0% – 1.5%): Cross-currency settlements and expedited transfers quietly lift your effective cost.

### Zettle by PayPal (`zettle`)
- URL: https://snip.money/processors/zettle
- Category: Modern Flat-Rate
- Active locales: en, de, fr, es, it, nl
- Advertised rate: 0.95%–1.75% (EU) / 2.29% + $0.09 (US)
- Typical effective rate: 1.75% – 2.75%
- Average monthly overpay: $150 – $720/mo
- Summary: Zettle offers simple tap-to-pay pricing backed by PayPal, yet higher-volume retailers and restaurants frequently pay 2× more than necessary on debit and domestic credit transactions.
- Negotiation tip: Export 3 months of card mix data showing debit vs. credit volume and compare Zettle against custom PayPal/IC+ quotes before renewing POS hardware.
- Common hidden fees:
  - **Standard Credit / Debit Flat Markup** (+0.65% – 1.25%): Flat pricing ignores the 0.20% debit / 0.30% credit interchange caps mandated across the EEA.
  - **Payment Link & Manual Entry Rate** (2.50% – 3.49%): Remote links and keyed-in orders carry substantially higher processing percentages.

### Mollie (`mollie`)
- URL: https://snip.money/processors/mollie
- Category: Gateway / Online
- Active locales: en, nl, de, fr
- Advertised rate: €0.29–€0.32 iDEAL / 1.8% + €0.25 EU cards
- Typical effective rate: 1.85% – 3.25% (cards)
- Average monthly overpay: $220 – $1,100/mo
- Summary: Mollie is the go-to Dutch and European e-commerce PSP for iDEAL, Bancontact, and SEPA, but its non-EU commercial cards, Klarna add-ons, and FX conversion quietly raise effective rates.
- Negotiation tip: Once your webshop clears €50k/month, contact Mollie account management for volume discounts on iDEAL and custom IC+ pricing for card payments.
- Common hidden fees:
  - **Non-EEA & Corporate Card Tier** (2.9% – 3.25% + €0.25): UK, US, and commercial cards billed significantly above standard EU consumer card rates.
  - **Currency Conversion & FX Spread** (+1.0% – 2.0%): Auto-converted settlements in GBP, USD, or CHF erode cross-border store margins.
  - **High Fixed Per-Item on Low AOV** (€0.25 – €0.32 per tx): On sub-€20 orders, fixed iDEAL and card fees add 1.5%+ to total cost.

### Nexi (incl. Concardis / Nets) (`nexi`)
- URL: https://snip.money/processors/nexi
- Category: Legacy ISO / POS
- Active locales: en, it, de
- Advertised rate: 0.70%–1.89% + terminal rental
- Typical effective rate: 1.55% – 2.85%
- Average monthly overpay: $240 – $1,150/mo
- Summary: Nexi dominates Italian POS acquiring and operates across DACH (via Concardis/Nets). Monthly terminal rentals, minimum fees, and non-EEA card markups routinely hide behind promotional starter rates.
- Negotiation tip: Request your full fee schedule broken down by PagoBANCOMAT/Girocard, EU consumer debit, EU credit, and extra-EEA cards—and challenge monthly minimums or terminal fees at renewal.
- Common hidden fees:
  - **Monthly POS Rental & Service Fee** (€15 – €49/mo per terminal): Recurring hardware and maintenance charges that quietly double effective costs for lower-volume shops.
  - **Commercial & Non-EEA Card Surcharge** (+0.80% – 1.75%): Tourist and corporate cards trigger sharp markups above domestic PagoBANCOMAT/EU debit rates.
  - **Settlement / Account Administration Fees** (€5 – €19/mo): Legacy bank-acquirer administrative charges added alongside transaction commissions.

### myPOS (`mypos`)
- URL: https://snip.money/processors/mypos
- Category: Modern Flat-Rate
- Active locales: en, it, fr, nl, de, es
- Advertised rate: 1.20% – 1.75% + €0.05 (EU)
- Typical effective rate: 1.45% – 2.95%
- Average monthly overpay: $180 – $890/mo
- Summary: myPOS attracts European merchants with instant settlement into a free business account, but non-EEA card fees, bank transfer payouts, and inactivity or FX spreads add up quickly.
- Negotiation tip: Track external bank withdrawal fees and non-EEA card mix separately—then compare all-in monthly cost against local IC+ acquirers offering direct IBAN settlement.
- Common hidden fees:
  - **Commercial & Non-EEA Card Tier** (2.65% – 3.50%): International tourist and corporate cards are billed well above the headline domestic rate.
  - **Payout / SEPA & FX Transfer Fees** (€3 – €5 per withdrawal / FX spread): Moving funds out to an external bank or converting currencies quietly eats into margins.

### PAYONE (`payone`)
- URL: https://snip.money/processors/payone
- Category: Legacy ISO / POS
- Active locales: en, de
- Advertised rate: 0.75%–1.59% + monthly bundle
- Typical effective rate: 1.50% – 2.65%
- Average monthly overpay: $230 – $1,080/mo
- Summary: PAYONE (Worldline & DSV Group) is one of Germany's largest terminal acquirers. Multi-page PDF invoices mix Girocard/ELV fees, Kreditkarten-Disagio, PCI/Service bundles, and fixed transaction charges.
- Negotiation tip: Ask PAYONE for an explicit Interchange-Plus (IC++) offer separating Girocard, Visa/Mastercard consumer, commercial, and extra-EEA—and waive recurring PCI/reporting add-ons.
- Common hidden fees:
  - **PCI-DSS / Sicherheitspaket** (€4.95 – €19.90/mo): Often billed per MID or terminal even when SAQ compliance is already handled.
  - **Mindestumsatz & Transaktions-Grundgebühr** (€9 – €29/mo + €0.08–€0.14/tx): Minimum monthly fee floors and per-tap charges heavily impact small-ticket bakeries and retail.
  - **Disagio-Aufschläge auf Firmen-/Non-EEA-Karten** (+0.85% – 1.80%): Commercial and tourist cards carry steep percentage markups above regulated EU interchange.

### Redsys / Bank TPV (`redsys`)
- URL: https://snip.money/processors/redsys
- Category: Bank ISO
- Active locales: en, es
- Advertised rate: 0.25%–0.70% (domestic) / flat bundle
- Typical effective rate: 0.95% – 2.15%
- Average monthly overpay: $160 – $780/mo
- Summary: Spanish bank TPVs running on Redsys (CaixaBank, Santander, BBVA, Sabadell) advertise low domestic percentages—yet frequently add flat-rate monthly minimums, non-EU card markups, and maintenance fees.
- Negotiation tip: Request your bank's annual TPV summary showing domestic vs. non-EU volume and ask your branch manager to eliminate per-transaction minimums and monthly maintenance fees.
- Common hidden fees:
  - **Comisión de Mantenimiento TPV** (€12 – €39/mo): Monthly terminal upkeep or inactive-volume penalties charged automatically.
  - **Tarjetas No-UE / Corporativas** (1.80% – 3.10%): Tourist and corporate cards sit outside the 0.20%/0.30% EU interchange cap.
  - **Mínimo por Operación (0,07 €–0,15 €)** (+0.50% – 1.50% on small tickets): Minimum per-transaction fees crush margins for cafés, bars, and convenience shops.

### Mercado Pago (`mercado-pago`)
- URL: https://snip.money/processors/mercado-pago
- Category: Modern Flat-Rate
- Active locales: en, pt, es
- Advertised rate: 1.99% debit / 3.03%–4.98% credit (BR)
- Typical effective rate: 3.45% – 5.85%
- Average monthly overpay: $260 – $1,250/mo
- Summary: Mercado Pago powers millions of Point card readers and online checkouts across Brazil and Latin America, but instant payout (D+0) fees and installment anticipation charges steeply inflate effective costs.
- Negotiation tip: Compare D+0 vs. D+30 net payouts on your actual ticket volume—switching non-urgent cash flow out of instant settlement often saves 1.5%+ immediately.
- Common hidden fees:
  - **Antecipação de Recebíveis (D+0)** (+1.40% – 2.80%/mo): Immediate settlement embeds steep monthly financing charges compared to D+14 or D+30 payouts.
  - **Parcelado Seller-Paid Markup** (5% – 16% total on 6×–12×): Interest-free installments absorb hidden financing spreads when not audited per parcel.

### Stone (`stone`)
- URL: https://snip.money/processors/stone
- Category: Legacy ISO / POS
- Active locales: en, pt
- Advertised rate: Negotiated MDR (debit/credit/parcelado)
- Typical effective rate: 2.85% – 4.95%
- Average monthly overpay: $280 – $1,400/mo
- Summary: Stone is widely used by Brazilian SMBs for service and POS tools, yet promotional intro rates frequently creep up after 6–12 months via RAV anticipation spreads, terminal rental, and Elo/Amex tiers.
- Negotiation tip: Bring competing Stone/PagBank/Rede proposals to your Stone agent every 6 months—specifically negotiating Visa/Mastercard MDR, RAV anticipation %, and terminal rental waiver.
- Common hidden fees:
  - **Taxa de Antecipação (RAV)** (+1.50% – 2.99%/mo): Receiving installment sales early adds compounding monthly spreads that rarely appear in the headline MDR.
  - **Aluguel de Maquininha** (R$ 59 – R$ 119/mo per POS): Charged if monthly revenue falls below negotiated exemption thresholds.
  - **Bandeiras Secundárias (Elo / Amex / Hiper)** (+0.60% – 1.40%): Non-Visa/Mastercard brands often sit on significantly higher unmonitored MDR tables.

### Cielo (`cielo`)
- URL: https://snip.money/processors/cielo
- Category: Legacy ISO / POS
- Active locales: en, pt
- Advertised rate: 1.99% debit / 2.99%+ credit
- Typical effective rate: 3.10% – 5.25%
- Average monthly overpay: $310 – $1,550/mo
- Summary: As Brazil's largest legacy acquirer, Cielo statements combine base MDR, Receba Rápido instant settlement fees, terminal rentals, and secondary card-brand markups.
- Negotiation tip: Request a written retention table covering debit, credit à vista, 2×–6×, 7×–12×, and Receba Rápido separately—and demand terminal rental exemption.
- Common hidden fees:
  - **Receba Rápido / Antecipação** (+1.70% – 3.20%/mo): Auto-enabled early settlement dramatically raises your real effective rate on credit and installments.
  - **Aluguel POS / LIO & Conectividade** (R$ 69 – R$ 149/mo): Hardware rental and app fees stacked silently alongside processing percentages.

### PagBank / PagSeguro (`pagbank`)
- URL: https://snip.money/processors/pagbank
- Category: Modern Flat-Rate
- Active locales: en, pt
- Advertised rate: 1.99% debit / 3.19%–4.99% credit
- Typical effective rate: 3.30% – 5.60%
- Average monthly overpay: $240 – $1,150/mo
- Summary: PagBank (PagSeguro) dominates Brazilian micro-retail and online checkout with no terminal rent, but instant settlement and parcelado tiers quietly turn low headline rates into expensive effective rates.
- Negotiation tip: Switch from promotional D+0 plans to D+14/D+30 when cash reserves allow, and audit your real all-in MDR against Stone, Rede, and Ton quotes.
- Common hidden fees:
  - **Diferencial D+0 vs. D+30** (+1.20% – 1.80%): Instant payout adds a hefty built-in spread on every credit transaction.
  - **Taxas de Parcelamento & Online Checkout** (4.99% – 15%+ effective): E-commerce links and multi-month installments include high financing margins.

### Rede (Itaú) (`rede`)
- URL: https://snip.money/processors/rede
- Category: Bank ISO
- Active locales: en, pt
- Advertised rate: Negotiated bank MDR (D+2 / Flex)
- Typical effective rate: 2.95% – 4.85%
- Average monthly overpay: $250 – $1,250/mo
- Summary: Rede (backed by Itaú) offers competitive bank-integrated acquiring, but unreviewed accounts frequently accumulate Flex anticipation spreads, terminal fees, and higher Elo/Amex rates.
- Negotiation tip: If your company banks with Itaú, leverage total deposit/credit relationship volume to request zero POS rental and discounted debit/credit MDR.
- Common hidden fees:
  - **Flex / Antecipação Automática** (+1.40% – 2.75%/mo): Automatic early payout charges quietly override low base credit MDR.
  - **Aluguel de Maquininha** (R$ 59 – R$ 129/mo): Legacy POS rentals still billed on accounts that qualify for full waivers.

### AirPAY (Recruit) (`airpay`)
- URL: https://snip.money/processors/airpay
- Category: Modern Flat-Rate
- Active locales: en, ja
- Advertised rate: 2.48%–3.24% (credit / QR / IC)
- Typical effective rate: 2.95% – 3.45%
- Average monthly overpay: $180 – $780/mo
- Summary: AirPAY is one of Japan's leading multi-payment terminals (card, Suica/IC, PayPay). Standard rates are transparent, yet mixing higher-fee QR/e-money tiers, non-discounted plans, and cross-border cards lifts effective rates.
- Negotiation tip: Verify whether your store qualifies for AirPAY's small/medium business discounted Visa/Mastercard credit card tier (2.48% vs. 3.24%) and audit your monthly payout mix.
- Common hidden fees:
  - **Standard 3.24% Rate vs. Small-Merchant Plan** (+0.76% spread): Eligible SMEs failing to enroll in Recruit's discounted Visa/Mastercard rate (2.48%) leave nearly 0.8% on the table.
  - **Amex / Diners / QR Higher Tiers** (3.24% – 3.74%): Premium card brands and wallet mix quietly increase blended settlement costs.

### stera pack (SMBC GMO) (`stera-pack`)
- URL: https://snip.money/processors/stera-pack
- Category: Vertical POS
- Active locales: en, ja
- Advertised rate: 1.98%–3.24% + ¥3,300/mo
- Typical effective rate: 2.85% – 3.95%
- Average monthly overpay: $210 – $920/mo
- Summary: SMBC GMO PAYMENT's stera pack delivers an all-in-one smart terminal, yet the ¥3,300/month service fee, optional app modules, and non-discounted card tiers materially raise effective cost for lower-volume stores.
- Negotiation tip: Check your eligibility for the SME discount plan (1.98% Visa/Mastercard) and calculate monthly terminal fee + per-brand commissions divided by total card sales.
- Common hidden fees:
  - **Monthly Service Fee Overhead** (¥3,300/mo (+tax)): On ¥1M/month card volume, the base fee alone adds 0.36%+ to your real effective processing rate.
  - **Brand Tier Differential (Amex / JCB / QR)** (3.24% – 3.74%): Non-Visa/Mastercard brands often sit above promotional small-business rates.
  - **Early Termination Penalty** (Up to ¥80,000+): 3-year contract clauses penalize merchants who leave early without negotiating rate parity.

## 5. Hidden Merchant Statement Fee Dictionary (12 Fees)

### PCI Non-Compliance Fee (`pci-non-compliance-fee`)
- URL: https://snip.money/fees/pci-non-compliance-fee
- Verdict: Pure Junk Fee
- Actionability: Yes — Remove or Refund
- Typical cost: $29.95 – $99.00/mo
- Summary: A monthly penalty charged by payment processors—not Visa or Mastercard—when your annual PCI self-assessment questionnaire (SAQ) hasn't been filed or renewed.
- What it is: While card networks require small businesses to attest to basic Payment Card Industry (PCI) data security standards each year, they do not collect a $40–$99 monthly non-compliance penalty. Legacy processors and ISOs auto-enroll merchants into this recurring penalty fee after 30–90 days and often bury it on page 3 or 4 of your statement.
- Waiver script: "Please send me the direct SAQ attestation link today so I can complete PCI compliance immediately, confirm the monthly PCI Non-Compliance fee is permanently removed from next cycle, and issue a 90-day retroactive credit for prior penalties."

### Visa FANF Fee (Fixed Acquirer Network Fee) (`fanf-fee`)
- URL: https://snip.money/fees/fanf-fee
- Verdict: Pass-Through (Often Padded)
- Actionability: Check for Markup
- Typical cost: $2.00 – $45.00+/mo per location
- Summary: Visa's mandatory monthly Fixed Acquirer Network Fee based on merchant location count and card-present/card-not-present volume—frequently marked up by processors.
- What it is: Introduced by Visa, FANF is a legitimate pass-through assessment billed monthly to processors based on your business category (MCC), number of physical locations, and gross Visa card volume. Card-present retailers typically owe $2–$15/mo for a single low-volume location, while high-volume or card-not-present merchants pay higher tiers.
- Waiver script: "Please confirm that our Visa FANF fee is being passed through at exact Visa cost with zero processor markup, and verify that we aren't being billed FANF on any inactive MIDs."

### Interchange-Plus Pricing Explained (`interchange-plus-pricing`)
- URL: https://snip.money/fees/interchange-plus-pricing
- Verdict: Pricing Trap
- Actionability: Switch to Interchange-Plus
- Typical cost: Cost + 0.15%–0.25% + $0.10
- Summary: The most transparent merchant pricing model in payments—separating true Visa/Mastercard interchange from your processor's exact profit margin.
- What it is: Under Interchange-Plus (IC+), you pay the exact wholesale interchange rate set by Visa, Mastercard, Discover, and Amex (plus network assessments), plus one fixed, disclosed processor markup (e.g., 0.20% + $0.10 per transaction). Unlike Tiered or Flat-Rate plans, IC+ makes hidden downgrades impossible to disguise.
- Waiver script: "Please convert our existing Merchant ID from tiered/bundled pricing to true pass-through Interchange-Plus at Cost + 0.20% + $0.10 per transaction, with zero non-qualified downgrades or monthly junk fees."

### Mastercard NABU Fee (Network Access & Brand Usage) (`nabu-fee`)
- URL: https://snip.money/fees/nabu-fee
- Verdict: Pass-Through (Often Padded)
- Actionability: Check for Markup
- Typical cost: $0.0195/tx base (often padded to $0.03–$0.10)
- Summary: Mastercard's legitimate per-authorization network fee—commonly inflated by 2× to 5× when legacy processors sneak extra cents onto every swipe.
- What it is: The Network Access and Brand Usage (NABU) fee is a pass-through fee charged by Mastercard on each U.S. authorization/transaction, historically priced around $0.0195 per transaction. Because merchants rarely recognize the acronym, some processors quietly bill $0.04, $0.08, or even $0.12 per item under 'NABU' or 'Access Fee'.
- Waiver script: "Please confirm our Mastercard NABU fee is strictly pass-through at Mastercard's exact published per-item rate with no processor markup, and refund any spread charged above pass-through."

### Batch Settlement / Batch Header Fee (`batch-settlement-fee`)
- URL: https://snip.money/fees/batch-settlement-fee
- Verdict: Pure Junk Fee
- Actionability: Yes — Remove or Refund
- Typical cost: $15.00 – $45.00/mo ($0.25–$1.50/batch)
- Summary: A daily fee charged every time your POS terminal settles credit card transactions at night—pure processor overhead markup that adds up across 30 batches a month.
- What it is: At the end of each business day, your terminal closes out ('batches') sales so funds deposit into your bank account. Modern processors perform settlement automatically at negligible cost, yet legacy contracts still charge $0.25 to $1.50 per batch header—plus extra if you accidentally settle multiple terminals separately.
- Waiver script: "Please waive our daily batch settlement/header fee entirely—or cap it at $0.05–$0.10 per batch—and consolidate our terminals under one daily settlement."

### Non-Qualified Tiered Surcharge (`non-qualified-surcharge`)
- URL: https://snip.money/fees/non-qualified-surcharge
- Verdict: Pricing Trap
- Actionability: Switch to Interchange-Plus
- Typical cost: +1.00% – 1.85% extra per card
- Summary: The single biggest profit driver on legacy merchant statements—downgrading everyday rewards, business, and keyed-in cards into an inflated processor markup bucket.
- What it is: Under tiered pricing, your rep advertises a cheap 'Qualified' rate (like 1.69% or 2.29%), but puts virtually all modern consumer rewards cards, corporate cards, Apple Pay variations, and manually keyed orders into a 'Non-Qualified' bucket carrying an extra +1.00% to +1.85% surcharge.
- Waiver script: "Our statement shows heavy Non-Qualified surcharges on everyday customer rewards cards. Please move our account off tiered pricing onto transparent Interchange-Plus (Cost + 0.20% + $0.10) so downgrades are eliminated."

### Tiered Pricing in Credit Card Processing (`tiered-pricing`)
- URL: https://snip.money/fees/tiered-pricing
- Verdict: Pricing Trap
- Actionability: Switch to Interchange-Plus
- Typical cost: +0.75% – 1.80% over IC+
- Summary: An opaque 3-bucket pricing scheme (Qualified, Mid-Qualified, Non-Qualified) designed to hide high processor markups behind a low teaser rate.
- What it is: Instead of passing through Visa and Mastercard's actual wholesale rates, tiered processors invent three arbitrary buckets. Only basic regulated debit cards usually qualify for the advertised headline rate; nearly every popular rewards, travel, corporate, or online card gets dropped into Mid-Qualified or Non-Qualified tiers.
- Waiver script: "I want to exit our tiered pricing schedule and move to true pass-through Interchange-Plus pricing on our existing MID. Please send an updated written schedule showing your exact basis-point spread over interchange."

### Regulatory Product / Compliance Fee (`regulatory-product-fee`)
- URL: https://snip.money/fees/regulatory-product-fee
- Verdict: Pure Junk Fee
- Actionability: Yes — Remove or Refund
- Typical cost: $19.95 – $55.00/mo
- Summary: Not a government tax—this is a processor-invented monthly profit fee dressed up with official-sounding compliance language.
- What it is: Despite names like 'Regulatory Product Fee', 'Compliance & Access Fee', 'IRS 1099-K Fee', or 'TIN Truncation Fee', no government agency collects this fee from your processor. It is pure discretionary revenue generated by legacy ISOs and frequently added during mid-contract rate hikes.
- Waiver script: "I understand the Regulatory Product / Compliance fee is a processor fee rather than a government tax. Please remove it permanently starting next billing cycle and confirm in writing."

### Visa Kilobyte Access Fee (`visa-kilobyte-fee`)
- URL: https://snip.money/fees/visa-kilobyte-fee
- Verdict: Pass-Through (Often Padded)
- Actionability: Check for Markup
- Typical cost: $0.0047/tx base (watch for padded $0.02–$0.05/tx)
- Summary: A legitimate tiny Visa network fee (less than half a cent per transaction) that some processors inflate into a hidden per-item profit center.
- What it is: Visa charges processors a Kilobyte (KB) Access Fee—historically $0.0047 per settlement transaction—to cover data transmission across VisaNet. While the fee itself is tiny ($4.70 per 1,000 transactions), some resellers quietly add extra cents on top of the line item.
- Waiver script: "Please verify our Visa Kilobyte Access Fee is billed at Visa's exact published pass-through rate ($0.0047/tx) with zero processor markup."

### Visa APF Fee (Acquirer Processing Fee) (`visa-apf-fee`)
- URL: https://snip.money/fees/visa-apf-fee
- Verdict: Pass-Through (Often Padded)
- Actionability: Check for Markup
- Typical cost: $0.0155–$0.0195/tx base
- Summary: Visa's standard per-authorization Acquirer Processing Fee (APF) — legitimate when passed through at cost, negotiable if your processor adds extra cents.
- What it is: Visa's Acquirer Processing Fee (APF) applies to every U.S. Visa authorization routed through VisaNet (roughly $0.0155 for debit and $0.0195 for credit). Because the acronym is confusing, processors sometimes bundle extra markup inside APF or double-charge authorization fees alongside it.
- Waiver script: "Please confirm Visa APF is passed through strictly at cost with zero markup, and remove any duplicate processor authorization fee layered on top."

### Monthly Statement / Paper Statement Fee (`monthly-statement-fee`)
- URL: https://snip.money/fees/monthly-statement-fee
- Verdict: Pure Junk Fee
- Actionability: Yes — Remove or Refund
- Typical cost: $10.00 – $30.00/mo
- Summary: A legacy fee for generating a PDF or mailed monthly statement—almost always zeroed out on the first retention ask.
- What it is: Even after nearly every merchant switched to paperless online portals, legacy ISOs kept billing $10–$30/month for 'Monthly Statement Fee', 'Account File Fee', or 'Paper Statement Delivery'. It costs processors virtually nothing to render a PDF.
- Waiver script: "We use paperless statements—please permanently waive the monthly statement fee starting next billing cycle."

### Voice Authorization Fee (`voice-authorization-fee`)
- URL: https://snip.money/fees/voice-authorization-fee
- Verdict: Pure Junk Fee
- Actionability: Yes — Remove or Refund
- Typical cost: $0.65 – $2.50/call (or padded monthly fee)
- Summary: An outdated phone-in authorization fee—legitimate only when calling a live operator during terminal outages, yet frequently padded or misapplied.
- What it is: Decades ago, merchants called an automated phone line to manually approve high-risk cards. Today, virtually every terminal authorizes electronically in seconds. If a voice authorization line appears routinely on your statement, check whether staff are actually dialing in or if the processor is padding manual/keyed transactions.
- Waiver script: "Our team authorizes transactions electronically—please explain the voice authorization charges on our latest statement, disable any unused add-on, and waive the recurring fee."

## 6. US Credit Card Surcharge Laws (51 Jurisdictions, 2026)
- **Prohibited states (3):** Connecticut (CT), Maine (ME), Massachusetts (MA) — cash discounts remain permitted.
- **Restricted / Capped states (9):** California (CA: All-in upfront pricing (SB 478)), Colorado (CO: 2% max (or actual cost)), Florida (FL: Up to 3% (Visa) / Actual Cost), Kansas (KS: Up to 3% (Visa) / Actual Cost), Minnesota (MN: Actual cost (up to 3% Visa) + all-in disclosure), New Jersey (NJ: Actual processing cost (max 3% Visa)), New York (NY: Actual cost (up to 3% Visa)), Oklahoma (OK: 2% max (or actual cost)), Texas (TX: Up to 3% (Visa) / Actual Cost).
- **Debit & prepaid cards:** 0% allowed nationwide across all 50 states + DC.
- Full index: https://snip.money/surcharge-laws (each state page is at `/surcharge-laws/{state-slug}`).

| State | Abbr | Status | Max Cap | URL |
| :--- | :--- | :--- | :--- | :--- |
| Alabama | AL | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/alabama |
| Alaska | AK | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/alaska |
| Arizona | AZ | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/arizona |
| Arkansas | AR | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/arkansas |
| California | CA | Restricted / Capped | All-in upfront pricing (SB 478) | https://snip.money/surcharge-laws/california |
| Colorado | CO | Restricted / Capped | 2% max (or actual cost) | https://snip.money/surcharge-laws/colorado |
| Connecticut | CT | Prohibited | Banned (0%) | https://snip.money/surcharge-laws/connecticut |
| Delaware | DE | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/delaware |
| District of Columbia | DC | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/district-of-columbia |
| Florida | FL | Restricted / Capped | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/florida |
| Georgia | GA | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/georgia |
| Hawaii | HI | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/hawaii |
| Idaho | ID | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/idaho |
| Illinois | IL | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/illinois |
| Indiana | IN | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/indiana |
| Iowa | IA | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/iowa |
| Kansas | KS | Restricted / Capped | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/kansas |
| Kentucky | KY | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/kentucky |
| Louisiana | LA | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/louisiana |
| Maine | ME | Prohibited | Banned (0%) | https://snip.money/surcharge-laws/maine |
| Maryland | MD | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/maryland |
| Massachusetts | MA | Prohibited | Banned (0%) | https://snip.money/surcharge-laws/massachusetts |
| Michigan | MI | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/michigan |
| Minnesota | MN | Restricted / Capped | Actual cost (up to 3% Visa) + all-in disclosure | https://snip.money/surcharge-laws/minnesota |
| Mississippi | MS | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/mississippi |
| Missouri | MO | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/missouri |
| Montana | MT | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/montana |
| Nebraska | NE | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/nebraska |
| Nevada | NV | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/nevada |
| New Hampshire | NH | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/new-hampshire |
| New Jersey | NJ | Restricted / Capped | Actual processing cost (max 3% Visa) | https://snip.money/surcharge-laws/new-jersey |
| New Mexico | NM | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/new-mexico |
| New York | NY | Restricted / Capped | Actual cost (up to 3% Visa) | https://snip.money/surcharge-laws/new-york |
| North Carolina | NC | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/north-carolina |
| North Dakota | ND | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/north-dakota |
| Ohio | OH | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/ohio |
| Oklahoma | OK | Restricted / Capped | 2% max (or actual cost) | https://snip.money/surcharge-laws/oklahoma |
| Oregon | OR | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/oregon |
| Pennsylvania | PA | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/pennsylvania |
| Rhode Island | RI | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/rhode-island |
| South Carolina | SC | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/south-carolina |
| South Dakota | SD | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/south-dakota |
| Tennessee | TN | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/tennessee |
| Texas | TX | Restricted / Capped | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/texas |
| Utah | UT | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/utah |
| Vermont | VT | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/vermont |
| Virginia | VA | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/virginia |
| Washington | WA | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/washington |
| West Virginia | WV | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/west-virginia |
| Wisconsin | WI | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/wisconsin |
| Wyoming | WY | Allowed | Up to 3% (Visa) / Actual Cost | https://snip.money/surcharge-laws/wyoming |

---

## Contributing & Corrections

Spot a recent state surcharge statute amendment or a 2026/2027 processor rate schedule change? Please open a GitHub Issue or Pull Request with a primary source link (official card network bulletin, state statute, or published fee schedule).

## Disclaimer

This repository is provided for informational and educational benchmarking only and does not constitute legal, tax, or financial advice. Verify state surcharge rules with qualified counsel before assessing customer card surcharges.

## Source & License

- Canonical web reference: [https://snip.money/benchmarks](https://snip.money/benchmarks)
- Machine-readable summary: [https://snip.money/llms.txt](https://snip.money/llms.txt)
- Licensed under the [MIT License](./LICENSE).
