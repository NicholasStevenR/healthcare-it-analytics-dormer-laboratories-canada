# Betaderm (Betamethasone Valerate 0.1%) Inflammatory Dermatoses — SPC Analytics
**Employer:** Dormer Laboratories Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Betaderm (Betamethasone Valerate 0.1% Cream/Lotion) — potent topical corticosteroid for inflammatory dermatoses including eczema, psoriasis, and contact dermatitis

## Business Context
Betaderm is a widely prescribed topical corticosteroid in Canada, indicated for inflammatory and pruritic dermatoses including atopic eczema, psoriasis, seborrhoeic dermatitis, and contact dermatitis. Dormer Laboratories markets Betaderm as part of its Canadian dermatology portfolio. Tracking active patient volumes and eczema clearance response rates enables the commercial team to assess product performance and support HCP engagement strategies.

## Analytic Approach
Applied SPC using an XmR chart for active patient volumes and a p-chart for eczema clearance response rates across 24 months.

**XmR Chart — Active Patients:**
- Centre line (mean): 84.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21

**p-Chart — Eczema Clearance Response Rate:**
- Baseline proportion: p̄ = 0.684 (68.4% eczema clearance rate), n = 100 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22 (values: 0.574, 0.784, 0.594)

## Key Findings
- Eczema clearance response OOC signals below LCL (months 5, 22) may reflect patient non-adherence, inappropriate duration of therapy, or enrollment of more severe atopic cases
- Response rate surge above UCL (month 14) may indicate optimized patient selection or a high-responding cohort during winter months when indoor allergen exposure peaks
- Volume OOC signals provide Dormer field teams with territory-level performance benchmarks for quarterly business reviews
- The SPC approach transforms routine pharmacovigilance and outcomes data into actionable commercial intelligence

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 269
