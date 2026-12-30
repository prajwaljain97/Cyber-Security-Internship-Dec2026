# Cyber-Security-Internship-Dec2026
Cyber Security Internship Task (11 Dec 2026 - 15jan 2027)

### Week 1: Cybersecurity Foundations & Internship Kickoff
- **Deliverable:** `[Week1_Deliverable.docx](https://github.com/prajwaljain97/Cyber-Security-Internship-Dec2026/blob/main/Week1_Deliverable.docx)` 
- **Program:** YuvaIntern Cyber Security Internship (affiliated with Henry Harvin, Dec 2026 – Jan 2027).
- **Highlights:** Initial environment setup, baseline security concepts, and foundational documentation for the internship track.



### Week 2: Incident Response Simulation & Reporting
- **Deliverable:** `[Week2_Incident_Response_Report.docx](https://github.com/prajwaljain97/Cyber-Security-Internship-Dec2026/blob/main/Week2_Incident_Response_Report.docx)` 
- **Case Study:** PaySafe Digital Services (~180 employees) — AiTM phishing, stolen session tokens, and unauthorized email forwarding simulation.
- **Highlights:** Detection timeline, containment steps, evidence notes, and lessons learned feeding into Week 3 policies (`POL-IAM-01`, `POL-MSG-02`, `POL-IR-03`).

### Week 3 — Security Policy Framework & Revision Plan
- **Deliverable:** [`Week3_Security_Policy_and_Revision_Plan.docx`](https://github.com/prajwaljain97/Cyber-Security-Internship-Dec2026/blob/main/Week3_Security_Policy_and_Revision_Plan.docx)
- **Case Study:** PaySafe Digital Services (~180 employees), aligned with Week 2 AiTM phishing & unauthorized forwarding remediation (`POL-IAM-01`, `POL-MSG-02`, `POL-IR-03`, RACI, 30-day rollout, and KPIs).
- **Real-World Implementation & Challenges:**
  - **MFA Rollout Friction:** Phishing-resistant MFA (FIDO2 / number-matching) and session timeouts can face user pushback or legacy app compatibility gaps, requiring a phased pilot before full enforcement.
  - **Email & Forwarding Controls:** Enforcing DMARC (`p=reject`) and blocking external auto-forwarding can disrupt legitimate third-party billing/vendor workflows without pre-approved exceptions.
  - **IR & Payout Freeze Coordination:** Executing 15-minute payout freezes and token revocations in live operations requires clear RACI ownership and out-of-band verification to avoid false-positive downtime.


### Week 4: Security Tool Analysis and Integration Proposal
- **Deliverable:** [`Week4_Security_Tool_Analysis_and_Integration_Proposal.docx`](https://github.com/prajwaljain97/Cyber-Security-Internship-Dec2026/blob/main/Week4_Security_Tool_Analysis_and_Integration_Proposal.docx)
- **Case Study:** PaySafe Digital Services (~180 employees), aligned with Week 2 (AiTM phishing & unauthorized forwarding) and Week 3 (`POL-IAM-01`, `POL-MSG-02`, `POL-IR-03`).
- **Proposed Stack:** Wazuh (SIEM/XDR), OpenVAS + selective Tenable Nessus (vulnerability scanning), TheHive (incident/case management), and Jira Service Management (ITSM & payout-freeze/patch tracking).
- **Highlights:** Tool comparison matrix, 4-layer integration flow, 30-day phased rollout, alert-fatigue & scanner-noise mitigation, NIST CSF 2.0 / ISO 27001 / CIS v8 alignment, and 90-day KPIs.
