# Retisol-A (Tretinoin 0.025%/0.05%/0.1% Cream) Acne Vulgaris — SPC Analytics
**Employer:** Dormer Laboratories Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Retisol-A (Tretinoin 0.025%, 0.05%, 0.1% Cream) — topical retinoid for acne vulgaris and photoaged skin

## Business Context
Retisol-A is a Canadian dermatology staple, providing retinoid therapy for acne vulgaris and fine-line reduction across three concentration strengths. Dormer Laboratories is a Toronto-based specialty pharmaceutical company focused on dermatology. Tracking active patient volumes and IGA (Investigator's Global Assessment) Clear/Almost Clear response rates enables Dormer's commercial team to monitor product performance and identify prescribing pattern shifts among dermatologists and family physicians.

## Analytic Approach
Applied SPC using an XmR chart for active patient counts and a p-chart for acne IGA Clear/Almost Clear response rates across 24 monthly periods.

**XmR Chart — Active Patients:**
- Centre line (mean): 84.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21

**p-Chart — Acne IGA Clear/Almost Clear Rate:**
- Baseline proportion: p̄ = 0.724 (72.4% IGA success rate), n = 100 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22

## Key Findings
- IGA Clear/Almost Clear response rate is generally stable within control limits, consistent with well-characterized tretinoin efficacy
- OOC patient volume surges (months 4, 21) may correlate with seasonal acne incidence peaks or dermatologist office promotional activities
- Volume drop below LCL (month 13) may reflect summer prescribing slowdown due to tretinoin photosensitivity concerns
- SPC monitoring allows Dormer's field team to target educational efforts at HCPs during periods of declining patient uptake

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 268
