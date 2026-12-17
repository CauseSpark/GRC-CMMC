# GRC-CMMC

CMMC, NIST, and GRC work built as small, tested tools. Each project lives in its own folder with its own README, tests, and CI workflow. The folders are grouped by where they fit in a security assessment.

Several projects share one fictional company, Acme Defense Fabrication, so they read as one assessment from start to finish.

## Projects

### scoring-and-mapping

| Project | What it shows | Tests |
|---|---|---|
| [nist-800-171-toolkit](scoring-and-mapping/nist-800-171-toolkit/) | NIST SP 800-171 Rev 2 self-assessment scoring under the DoD Assessment Methodology (-203 to 110), with SSP and POA&M templates. | [![nist-800-171-toolkit](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/nist-800-171-toolkit.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/nist-800-171-toolkit.yml) |
| [nist-800-53-control-mapping](scoring-and-mapping/nist-800-53-control-mapping/) | SP 800-53 Rev 5 baselines and the 800-171 Rev 3 crosswalk built from NIST OSCAL data, plus Splunk detections mapped to the controls they support. | [![nist-800-53-control-mapping](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/nist-800-53-control-mapping.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/nist-800-53-control-mapping.yml) |
| [zero-trust-reference](scoring-and-mapping/zero-trust-reference/) | Zero trust reference kit that crosswalks NIST SP 800-207, CISA ZTMM 2.0, and DoD pillars, with a scored maturity assessment and an 800-53 mapping. | [![zero-trust-reference](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/zero-trust-reference.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/zero-trust-reference.yml) |

### authorization-and-documents

| Project | What it shows | Tests |
|---|---|---|
| [rmf-ato-package-templates](authorization-and-documents/rmf-ato-package-templates/) | RMF authorization package templates, a complete worked example for a fictional system, and a FIPS 199 categorization tool. | [![rmf-ato-package-templates](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/rmf-ato-package-templates.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/rmf-ato-package-templates.yml) |
| [policy-and-poam-program](authorization-and-documents/policy-and-poam-program/) | Eight control-mapped security policies with a linter that catches drift, plus a POA&M tracker in Python and Excel that enforces due dates and writes the monthly report. | [![policy-and-poam-program](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/policy-and-poam-program.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/policy-and-poam-program.yml) |
| [ssp-document-consistency-review](authorization-and-documents/ssp-document-consistency-review/) | A review method and Python checker that flags where an SSP contradicts its supporting policies and procedures. | [![ssp-document-consistency-review](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/ssp-document-consistency-review.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/ssp-document-consistency-review.yml) |

### assessment-and-reporting

| Project | What it shows | Tests |
|---|---|---|
| [risk-assessment-800-30](assessment-and-reporting/risk-assessment-800-30/) | NIST SP 800-30 risk assessment of a fictional HR portal, with a tested scoring model, a formula-driven Excel risk register and heat map, and a written report. | [![risk-assessment-800-30](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/risk-assessment-800-30.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/risk-assessment-800-30.yml) |
| [control-audit-evidence-kit](assessment-and-reporting/control-audit-evidence-kit/) | SP 800-53A control assessment with an evidence request list, hashed evidence, reproducible samples, workpapers, and automated tests that reproduce each finding. | [![control-audit-evidence-kit](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/control-audit-evidence-kit.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/control-audit-evidence-kit.yml) |
| [security-risk-briefings](assessment-and-reporting/security-risk-briefings/) | Executive summary, leadership slide deck, and plain-language explainers that turn the assessment results into decisions, with tests that check every number and reading level. | [![security-risk-briefings](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/security-risk-briefings.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/security-risk-briefings.yml) |

### programs

| Project | What it shows | Tests |
|---|---|---|
| [dod-8140-workforce-tracker](programs/dod-8140-workforce-tracker/) | Tracks a cyber workforce against DoDM 8140.03, flagging expiring certifications and DCWF work-role qualification gaps. | [![dod-8140-workforce-tracker](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/dod-8140-workforce-tracker.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/dod-8140-workforce-tracker.yml) |
| [nisp-security-program-toolkit](programs/nisp-security-program-toolkit/) | NISP program documents and SOP outlines under 32 CFR Part 117, plus a self-inspection checklist and report generator. | [![nisp-security-program-toolkit](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/nisp-security-program-toolkit.yml/badge.svg)](https://github.com/CauseSpark/GRC-CMMC/actions/workflows/nisp-security-program-toolkit.yml) |

## Running a project

Every project is self-contained. Change into its folder and follow its README:

```bash
git clone https://github.com/CauseSpark/GRC-CMMC.git
cd GRC-CMMC/scoring-and-mapping/nist-800-171-toolkit
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
pytest
```

Each project has its own CI workflow in `.github/workflows/`, and it runs only when files in that project change.

## History

These projects started as separate repositories. Their full commit history was kept when they were combined here.

## Note

All projects are personal study material. They are not official products of NIST, the DoD, CMMC, or the Cyber AB. All organizations, systems, people, and data are fictional. No real systems, CUI, or classified information are included.
