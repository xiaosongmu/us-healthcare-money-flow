# U.S. Healthcare Money Flow — Interactive Visualizations

## Live Interactive Apps (GitHub Pages)
1. **Macro — $6.02T U.S. Healthcare 4-Stage Sankey:** https://xiaosongmu.github.io/us-healthcare-money-flow/
2. **Micro — $1,000 Drug Sticker-to-Net Money Flow Funnel:** https://xiaosongmu.github.io/us-healthcare-money-flow/drug-pricing-flow/

---

### 1. Macro: $6.02T U.S. Healthcare Sankey
Interactive, 100% flow-conserved Sankey diagram mapping every dollar of U.S. healthcare spending across:
- **Stage 1: Original Sponsors** (Federal Gov, Households, Private Business, State & Local Gov, Other Private)
- **Stage 2: Final Payers / Coverage Channels** (Private Insurance, Medicare, Medicaid, Out-of-Pocket, Other Payers & Investment)
- **Stage 3: De-Duplicated End-Use Sectors** (Hospital Care, Other Care, Physician & Clinical, Retail Rx Drugs, Public Health & R&D/CapEx, Retained Insurer & Gov Admin/Profit)
- **Stage 4: Inside Hospital, Physician & Rx P&Ls**

Includes year switcher for **2026 CMS Projections ($6.02T)**, **2024 Audited Actuals ($5.28T)**, and **2034 Long-Term Forecasts ($8.97T)** based on CMS Office of the Actuary NHE releases (January & June 2026).

### 2. Micro: $1,000 Drug Money Flow Funnel (`/drug-pricing-flow/`)
Interactive step-by-step funnel, actor-to-actor cash flow loop, and 100% zero-sum ledger tracing a **$1,000 sticker-price drug** across **Patient**, **Employer Plan**, **PBM + Offshore GPO**, **Retail Pharmacy**, **Wholesaler**, and **Pharma**:
- **Scenario 1:** Brand Drug — Legacy Big 3 PBM ($1,000 WAC → $470 rebate/GPO pool → $625 net spend; Pharma keeps $490, PBM/GPO keeps $100)
- **Scenario 2:** Specialty Generic — Legacy Spread Pricing ($1,000 billed for a $60 generic — FTC 2025 $7.3B markup pattern; PBM pockets $915)
- **Scenario 3:** Brand Drug — Transparent Pass-Through PBM ($10 flat fee, 100% pass-through, POS rebates — saves $90/Rx while Pharma nets the exact same $490)
- **Patient Benefit Phase Toggle:** 20% Coinsurance vs. In HDHP Deductible (exposing negative net employer cost) vs. Flat $40 Copay.
