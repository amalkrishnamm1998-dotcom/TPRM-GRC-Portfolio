# Third-Party Risk Management (TPRM) & GRC Portfolio

End-to-end vendor risk assessments, control gap analyses, and remediation workflows executed in **ServiceNow Vendor Risk Management (VRM)** and aligned with **ISO/IEC 27001**, **SOC 2 Type II**, **HIPAA**, and **UK GDPR**.

---

## Featured Case Studies

### 1. Ridgeline Care — Ambient AI Clinical Documentation Onboarding
* **Workpaper:** [`Ridgeline Care Rapid Onboarding.pdf`](./Ridgeline%20Care%20Rapid%20Onboarding.pdf)
* **Scope & Criticality:** Tier 1 (Very High) SaaS/AI vendor processing ~240,000 patient records with bidirectional FHIR write access into production EHR ($410,000/year | $1.23M 3-Year TCV).
* **Key Risk Findings & Mitigations:**
  * Logged High-priority issue (`VRI0003008`) for missing Multi-Factor Authentication (MFA) on vendor administrator accounts.
  * Enforced pre-go-live remediation gating (`VRT0003002`), restricted Phase 1 rollout to 2 outpatient clinics (40 clinicians), and secured $10M cyber liability indemnification.
  * Executed formal residual risk override (`3 - Moderate`) on assessment `VRA0003005` with CMIO, DPO, and CSO sign-offs, and scheduled 12-month recurring oversight (`VRR0002001`).

### 2. Acme Cloud Inc. — Global Cloud Payroll Migration
* **Workpaper:** [`Acme Cloud Payroll Review.pdf`](./Acme%20Cloud%20Payroll%20Review.pdf)
* **Scope & Criticality:** Tier 1 (Very High) payroll platform handling PII, Tax IDs, and direct deposit banking details for 3,200 US/UK employees ($432,000 TCV).
* **Key Risk Findings & Mitigations:**
  * Remediated Critical finding (`VRI0003002`) for unenforced MFA across 14 privileged admin accounts via conditional access verification (`VRT0003001`) and internal dual-approval controls.
  * Contractually enforced delivery of an updated CREST-accredited penetration test within 30 days post-cutover (`VRI0003004`) and redlined DPA subprocessor notice from 14 to 30 days (`VRI0003005`).
  * Closed master assessment (`VRA0003002`) at `3 - Moderate` residual risk under Conditional Approval.

 ### 3. Continuous Monitoring & Issue Governance (412-Vendor Portfolio)
* **Workpaper & Tracker:** [Case Study PDF](./Continuous_Monitoring_and_Issue_Governance_Case_Study.pdf) | [7-Tab Excel Register](./Continuous_Monitoring_and_Issue_Register_2026-v7.xlsx) | [Jira Remediation Board](./Screenshot%202026-12-14%20142613.png)
* **Scope & Triage:** Executed end-to-end continuous monitoring across a 412-vendor portfolio, triaging overnight alerts to filter out false positives and isolate 2 Critical exposures (payment tokenisation breach and internet-exposed warehouse admin interface).
* **Key Mitigations & Closure:** Logged remediation SLAs in Jira (`KAN-1` to `KAN-3`), verified fixes via independent external scan proof rather than vendor email promises, and compiled the executive Governance Forum pack.
 
---
## Master Vendor Risk Register & Executive KPI Dashboard

* **Workpaper:** [`TPRM_Master_Vendor_Risk_Register_2026.xlsx`](./TPRM_Master_Vendor_Risk_Register_2026.xlsx)
* **Live Interactive View:** [Open Master Risk Register & KPI Dashboard in Google Sheets](https://docs.google.com/spreadsheets/d/1lzng8FKJiTs4ssG-Rz-Tqz_SKseZzZ1DhyUGJMhxpJY/edit?gid=0#gid=0)

* **Overview:** Multi-vendor TPRM issue-tracking register mapping inherent-to-residual risk scoring (`Likelihood × Impact`), framework control references (`ISO/IEC 27001`, `SOC 2`, `HIPAA`, `UK GDPR`, `DPDPA 2023`), compensating controls, and automated `COUNTIFS` executive KPIs across Tier-1 vendor engagements (`Acme Cloud Inc.` and `Ridgeline Care AI`).

## Core Tools & Frameworks Demonstrated
* **GRC Platform:** ServiceNow VRM (`core_company`, `sn_vdr_risk_asmt_engagement`, `sn_vdr_risk_asmt`, `sn_vdr_risk_asmt_issue`, `sn_vdr_risk_asmt_task`, repeating assessment rules)
* **Standards & Regulations:** ISO/IEC 27001:2022, SOC 1 & SOC 2 Type II, HIPAA BAA, UK GDPR Article 9, NIST TPRM Lifecycle
