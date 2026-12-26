# US Hospital RN (ICU, ER, OR) & Allied-Health Q1 2027 Pay, GSA Stipend & Interstate Compact Dataset

Open, machine-readable CC BY 4.0 datasets compiled by [CareJobs.Now](https://carejobs.now) for Q1 2027 US hospital hiring budgets across registered nurses (ICU, ER, OR, L&D, Telemetry, PICU, PACU, Oncology), advanced practice clinicians (NP, PA-C), and allied-health professionals (PT, OT, SLP, Radiologic/CT/MRI Tech, Ultrasound Sonographer, Surgical Tech, and Respiratory Therapist).

Every wage, stipend cap, and compact status is extracted directly from verified US federal and licensure commission datasets (BLS OEWS May 2025, GSA FY2027 per diem tables, NLC, PT Compact, OT Compact, and ASLP-IC), paired with nightly hospital job boards at [CareJobs.Now/2027](https://carejobs.now/2027).

## National Clinical Wage Benchmarks (BLS OEWS May 2025)

| Occupation (SOC) | US Employment | 25th Pct / hr | Median / hr | 75th Pct / hr | Annual Median | Live 2027 Jobs & Pay |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Registered Nurse (RN) (29-1141) | 3,379,720 | $38.62 | **$46.90** | $54.02 | $97,550 | [2027 Pay Hub](https://carejobs.now/2027/icu-travel-rn-pay-2027) |
| Nurse Practitioner (NP) (29-1171) | 323,040 | $56.73 | **$63.61** | $75.34 | $132,300 | [2027 Pay Hub](https://carejobs.now/2027/family-np-fnp-pay-2027) |
| Physician Assistant (PA-C) (29-1071) | 162,150 | $58.02 | **$65.33** | $78.84 | $135,880 | [2027 Pay Hub](https://carejobs.now/2027/physician-assistant-locum-pay-2027) |
| Physical Therapist (PT) (29-1123) | 267,330 | $41.42 | **$49.40** | $58.25 | $102,760 | [2027 Pay Hub](https://carejobs.now/2027/highest-paying-travel-therapy-contracts) |
| Occupational Therapist (OT) (29-1122) | 162,450 | $39.67 | **$48.24** | $56.09 | $100,330 | [2027 Pay Hub](https://carejobs.now/2027/highest-paying-travel-ot-contracts) |
| Speech-Language Pathologist (SLP) (29-1127) | 183,390 | $37.37 | **$47.05** | $55.08 | $97,870 | [2027 Pay Hub](https://carejobs.now/2027/new-grad-speech-language-pathologist-jobs) |
| Radiologic Technologist (RT/CT) (29-2034) | 230,490 | $31.16 | **$38.52** | $47.47 | $80,110 | [2027 Pay Hub](https://carejobs.now/2027/imaging-tech-weekly-pay-sign-on-bonuses) |
| MRI Technologist (29-2035) | 43,390 | $38.96 | **$45.91** | $51.12 | $95,480 | [2027 Pay Hub](https://carejobs.now/2027/mri-tech-weekly-pay-sign-on-bonuses) |
| Diagnostic Medical Sonographer (Ultrasound) (29-2032) | 90,160 | $38.67 | **$46.44** | $51.41 | $96,590 | [2027 Pay Hub](https://carejobs.now/2027/ultrasound-sonographer-weekly-pay-sign-on-bonuses) |
| Surgical Technologist (29-2055) | 117,460 | $26.29 | **$31.08** | $38.34 | $64,650 | [2027 Pay Hub](https://carejobs.now/2027/surgical-tech-travel-pay-bonuses-2027) |
| Respiratory Therapist (RRT) (29-1126) | 139,790 | $35.83 | **$39.56** | $47.47 | $82,280 | [2027 Pay Hub](https://carejobs.now/2027/respiratory-therapist-travel-pay-2027) |

Full 51-jurisdiction breakdown: [`data/us-clinical-wages-bls-may2025.csv`](./data/us-clinical-wages-bls-may2025.csv)

## Top Q1 2027 Weekly Tax-Free Travel Stipend Ceilings (GSA FY2027)

Standard US floor: **$1,267/week** ($113/day lodging + $68/day M&IE). Highest January 2027 hospital metro caps:

| Metro / Destination | Jan 2027 Lodging | M&IE | Jan 2027 Weekly Cap | Mar 2027 Weekly Cap |
| --- | ---: | ---: | ---: | ---: |
| Park City, UT | $499/day | $92/day | **$4,137/wk** | $4,137/wk |
| Aspen, CO | $419/day | $92/day | **$3,577/wk** | $3,577/wk |
| Vail, CO | $417/day | $92/day | **$3,563/wk** | $3,563/wk |
| Key West, FL | $383/day | $86/day | **$3,283/wk** | $3,766/wk |
| Telluride, CO | $367/day | $92/day | **$3,213/wk** | $3,213/wk |
| San Francisco, CA | $325/day | $92/day | **$2,919/wk** | $2,919/wk |
| Sun Valley / Ketchum, ID | $316/day | $80/day | **$2,772/wk** | $2,772/wk |
| Steamboat Springs, CO | $299/day | $92/day | **$2,737/wk** | $2,737/wk |
| Silverthorne / Breckenridge, CO | $296/day | $92/day | **$2,716/wk** | $2,716/wk |
| Santa Monica, CA | $283/day | $92/day | **$2,625/wk** | $2,625/wk |
| Boca Raton / Delray Beach / Jupiter, FL | $265/day | $86/day | **$2,457/wk** | $2,457/wk |
| South Lake Tahoe, CA | $262/day | $86/day | **$2,436/wk** | $2,436/wk |
| Naples, FL | $267/day | $80/day | **$2,429/wk** | $2,842/wk |
| Vero Beach, FL | $259/day | $74/day | **$2,331/wk** | $2,331/wk |
| Fort Lauderdale, FL | $232/day | $86/day | **$2,226/wk** | $2,226/wk |

Full 295-destination JSON: [`data/q1-2027-gsa-travel-stipends.json`](./data/q1-2027-gsa-travel-stipends.json)
Interactive 36hr vs 48hr blended-rate calculator: [CareJobs.Now Travel Nurse Stipend Calculator](https://carejobs.now/calculators/travel-nurse-stipend-calculator) and [GSA Blended-Rate Tool](https://carejobs.now/tools/gsa-stipend-blended-rate-calculator).

## Q1 2027 US RN, ICU, ER & Allied-Health Live Pay Hubs

- **Nursing Specialties:** [ICU Travel RN](https://carejobs.now/2027/icu-travel-rn-pay-2027) | [ER Travel RN](https://carejobs.now/2027/er-travel-rn-pay-2027) | [OR Travel RN](https://carejobs.now/2027/or-travel-rn-pay-2027) | [PICU](https://carejobs.now/2027/picu-travel-rn-pay-2027) | [PACU](https://carejobs.now/2027/pacu-travel-rn-pay-2027) | [Oncology](https://carejobs.now/2027/oncology-travel-rn-pay-2027) | [LPN & RN Sign-On Bonuses](https://carejobs.now/2027/lpn-rn-sign-on-bonus-jobs)
- **Allied Health & Imaging:** [Imaging Tech Weekly Pay & Bonuses](https://carejobs.now/2027/imaging-tech-weekly-pay-sign-on-bonuses) | [MRI Tech](https://carejobs.now/2027/mri-tech-weekly-pay-sign-on-bonuses) | [CT Tech](https://carejobs.now/2027/ct-tech-weekly-pay-sign-on-bonuses) | [Ultrasound Sonographer](https://carejobs.now/2027/ultrasound-sonographer-weekly-pay-sign-on-bonuses) | [Cath Lab Tech](https://carejobs.now/2027/cath-lab-tech-weekly-pay-sign-on-bonuses) | [Surgical Tech](https://carejobs.now/2027/surgical-tech-travel-pay-bonuses-2027) | [Respiratory Therapist](https://carejobs.now/2027/respiratory-therapist-travel-pay-2027)
- **Travel Therapy & New Grads:** [Travel PT/OT/SLP Contracts](https://carejobs.now/2027/highest-paying-travel-therapy-contracts) | [Travel OT](https://carejobs.now/2027/highest-paying-travel-ot-contracts) | [New-Grad Therapy & Imaging 2027](https://carejobs.now/2027/new-grad-therapy-and-imaging-jobs) | [Q1 2027 New-Grad Hospital Residencies](https://carejobs.now/new-grad-2027)
- **Top-6 US Metro Allied-Health Q1 2027:** [Seattle](https://carejobs.now/2027/seattle-allied-health-surgical-tech-pay-q1-2027) | [Dallas](https://carejobs.now/2027/dallas-allied-health-therapy-imaging-pay-q1-2027) | [Houston](https://carejobs.now/2027/houston-allied-health-therapy-imaging-pay-q1-2027) | [Los Angeles](https://carejobs.now/2027/los-angeles-allied-health-imaging-pay-q1-2027) | [New York](https://carejobs.now/2027/new-york-allied-health-therapy-pay-q1-2027) | [Phoenix](https://carejobs.now/2027/phoenix-allied-health-travel-therapy-pay-q1-2027)
- **Free Clinician Tools & Printables:** [ICU/ER Skills Checklists, Brain Sheets & Resumes](https://carejobs.now/printables) | [Travel vs Staff Comparison](https://carejobs.now/travel-or-staff) | [Extra PRN & Weekend Shifts](https://carejobs.now/extra-shifts) | [Remote Clinical AI Roles ($60-$150/hr)](https://carejobs.now/remote-clinical-ai-jobs)
- **Interstate Compacts (51 Jurisdictions):** [`data/interstate-compacts-2027.csv`](./data/interstate-compacts-2027.csv) | [NLC States](https://carejobs.now/nurse-compact-states) | [PT Compact](https://carejobs.now/pt-compact-states) | [OT Compact](https://carejobs.now/ot-compact-states) | [SLP Compact](https://carejobs.now/slp-compact-states)
- **Programmatic & AI Agent Access:** Read-only MCP endpoint at `https://carejobs.now/api/mcp` (14 tools) and full markdown index at [`https://carejobs.now/llms-full.txt`](https://carejobs.now/llms-full.txt).

## License & Citation

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Please cite **CareJobs.Now** (`https://carejobs.now/2027`) along with the underlying federal sources (US Bureau of Labor Statistics OEWS May 2025; US General Services Administration FY2027 Per Diem Rates).
