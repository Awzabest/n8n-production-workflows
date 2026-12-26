# Production n8n 3.0 B2B Workflows & AI Agents — Stripe Dunning, Shopify Refund Shield & QuickBooks AP 3-Way Match

Production-hardened **n8n 3.0** workflow templates engineered with **100% deterministic integer-cent financial JavaScript**, **LangChain AI Agents (`v3.1`)**, **Human-in-the-Loop approval gates (`Gmail sendAndWait` + Slack)**, **anti-spam daily SLA radars**, and **XSS-safe executive HTML digests**.

Compatible out of the box with **Self-Hosted n8n Community Edition** (zero paid `$vars` required) and **n8n Cloud**.

---

## Quick Download & Upgrade Links

- **Free 3-in-1 Starter Pack (24 Functional Nodes — JSONs + CSVs):** Download the `.json` and `.csv` files directly from this repository below, or [Download the 1-Click Starter ZIP on Gumroad ($0+)](https://ateliergrid.gumroad.com/l/n8n-free-starter-pack)
- **Full 3-System Enterprise Automation Bundle (168 Functional Nodes — Save $28):** [Get All 3 Pro Systems ($99)](https://ateliergrid.gumroad.com/l/n8n-enterprise-automation-bundle)
- **Individual Full 5-Lane Pro Systems & Done-For-You Live Setup:**
  1. [Stripe Failed Payment Recovery & AI Smart Dunning Pro (56 Nodes — $39)](https://ateliergrid.gumroad.com/l/n8n-stripe-payment-recovery)
  2. [Shopify Refund Abuse & WISMO Return Triage Shield Pro (55 Nodes — $39)](https://ateliergrid.gumroad.com/l/n8n-shopify-refund-abuse-shield)
  3. [QuickBooks AP Vendor Bill Audit & 3-Way Match Shield Pro (57 Nodes — $49)](https://ateliergrid.gumroad.com/l/n8n-quickbooks-ap-invoice-audit)

---

## Why Most AI Financial & E-Commerce Workflows Fail in Production

Letting an LLM compute invoice totals, refund windows, or PO variances causes hallucinated dollar figures, duplicate webhook loops, and HTTP 400 crashes on malformed customer emails. Every **AtelierGrid Automation** system enforces six strict production invariants:

1. **Zero LLM Math:** All currency totals, variance tolerances, return-window deadlines, and duplicate hashes run in **100% deterministic integer-cent JavaScript**. LLMs only draft human-facing prose from pre-verified facts.
2. **30-Second Built-In Demo Form Trigger:** Every workflow ships with a parallel `n8n Form Trigger` alongside its native trigger (`Stripe`, `Shopify`, `Gmail`) so engineers can verify end-to-end execution in 30 seconds before connecting live production webhooks.
3. **O(1) Historical Deduplication & Anti-Loop Locks:** Blocks duplicate webhook retries, `$0.00` trial noise, and self-triggered update loops before touching OpenAI tokens.
4. **Human-in-the-Loop Financial Gates:** High-value invoices (`>= $500`), serial-refunder claims (`>= $150`), and overcharged supplier bills (`>= $1,000` or `> 2%` PO variance) pause automatically at `Gmail sendAndWait` + Slack approval gates.
5. **Anti-Spam State-Machine Radars:** Daily scheduled checks track `last_alert_stage` in Google Sheets so finance and CX teams are alerted **strictly once** per escalation threshold.
6. **Zero-Waste Weekly Executive Digests:** XSS-escaped (`esc()`) HTML summaries skip LLM commentary calls automatically when weekly activity is zero.

---

## System 01: Stripe Failed Payment Recovery & AI Smart Dunning (`56 Nodes`)

Recover `4%–9%` of involuntary SaaS MRR churn without spamming VIP customers or colliding with recovered payments.

![Stripe 5-Lane Architecture](./01_stripe_dunning_5lane_architecture.png)

- **Free Starter Lite (`8 Nodes`):** [`stripe_failed_payment_recovery_lite_free.json`](./stripe_failed_payment_recovery_lite_free.json) + [`dunning_ledger_template.csv`](./dunning_ledger_template.csv)
- **Full 56-Node Pro System (`0 Audit Errors` / `14/14 Runtime Tests`):** [ateliergrid.gumroad.com/l/n8n-stripe-payment-recovery](https://ateliergrid.gumroad.com/l/n8n-stripe-payment-recovery)

---

## System 02: Shopify Refund Abuse & WISMO Return Triage Shield (`55 Nodes`)

Protect `8%–15%` of e-commerce net margin by auto-deflecting in-transit *"Where Is My Order?"* refund demands, flagging serial refunders (`>= 35%` refund ratio), and calculating `+10%` bonus store-credit incentives.

![Shopify 5-Lane Architecture](./02_shopify_refund_shield_5lane_architecture.png)

- **Free Starter Lite (`8 Nodes`):** [`shopify_refund_abuse_wismo_shield_lite_free.json`](./shopify_refund_abuse_wismo_shield_lite_free.json) + [`return_claims_ledger_template.csv`](./return_claims_ledger_template.csv)
- **Full 55-Node Pro System (`0 Audit Errors` / `14/14 Runtime Tests`):** [ateliergrid.gumroad.com/l/n8n-shopify-refund-abuse-shield](https://ateliergrid.gumroad.com/l/n8n-shopify-refund-abuse-shield)

---

## System 03: QuickBooks AP Vendor Bill Audit & Duplicate Overcharge Shield (`57 Nodes`)

Stop duplicate supplier payments and silent PO price creep with deterministic 3-way PO matching, exact + fuzzy duplicate invoice detection, automatic QuickBooks Online Bill creation for clean bills, and CFO discrepancy gates.

![QuickBooks AP 5-Lane Architecture](./03_quickbooks_ap_audit_5lane_architecture.png)

- **Free Starter Lite (`8 Nodes`):** [`quickbooks_ap_vendor_bill_audit_lite_free.json`](./quickbooks_ap_vendor_bill_audit_lite_free.json) + [`ap_bills_ledger_template.csv`](./ap_bills_ledger_template.csv)
- **Full 57-Node Pro System (`0 Audit Errors` / `14/14 Runtime Tests`):** [ateliergrid.gumroad.com/l/n8n-quickbooks-ap-invoice-audit](https://ateliergrid.gumroad.com/l/n8n-quickbooks-ap-invoice-audit)

---

## Free Starter Lite vs. Full 5-Lane Pro Comparison

| Feature | Free Starter Lite (`8 Nodes`) | Full Pro Production System (`55–57 Nodes`) |
| :--- | :---: | :---: |
| Native Platform Trigger + 30s Demo Form Trigger | Yes | Yes |
| Multi-Item `.map()` Integer-Cent JS Normalization | Yes | Yes |
| Google Sheets Ledger Append/Upsert + Slack Alert | Yes | Yes |
| **O(1) Historical Deduplication & Velocity / 3-Way PO Engine** | No | **Yes (Lane 1)** |
| **LangChain AI Agent v3.1 + Think Tool + Structured JSON** | No | **Yes (Lane 2)** |
| **VIP / CX Manager / CFO `Gmail sendAndWait` Approval Gate** | No | **Yes (Lane 2)** |
| **HTTP-400-Safe Validated Gmail Drafts & Native CRM/ERP Sync** | No | **Yes (Lane 2)** |
| **Anti-Spam Daily SLA & Escalation Radar** | No | **Yes (Lane 3)** |
| **Weekly Executive XSS-Safe HTML Digest** | No | **Yes (Lane 4)** |
| **Dedicated Production Incident Error Handler** | No | **Yes (Lane 5)** |

---

## Need Custom Cost-Saving Migration to n8n 3.0 or Done-For-You Deployment?

Migrating high-volume automation tasks to self-hosted `n8n 3.0` typically cuts monthly bills by **70%–90%** while adding human-in-the-loop guardrails. Choose the **3-System Bundle + Done-For-You Live Setup** tier on [AtelierGrid Automation (Gumroad)](https://ateliergrid.gumroad.com/l/n8n-enterprise-automation-bundle) to book direct deployment on your n8n Cloud or VPS instance.
