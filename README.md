# Cyber-Security-Internship-Dec2026
Cyber Security Internship Task (11 Dec 2026 - 15jan 2027)



### Week 3 — Security Policy Framework & Revision Plan
- **Deliverable:** [`Week3_Security_Policy_and_Revision_Plan.docx`](https://github.com/prajwaljain97/Cyber-Security-Internship-Dec2026/blob/main/Week3_Security_Policy_and_Revision_Plan.docx)
- **Case Study:** PaySafe Digital Services (~180 employees), aligned with Week 2 AiTM phishing & unauthorized forwarding remediation (`POL-IAM-01`, `POL-MSG-02`, `POL-IR-03`, RACI, 30-day rollout, and KPIs).
- **Real-World Implementation & Challenges:**
  - **MFA Rollout Friction:** Phishing-resistant MFA (FIDO2 / number-matching) and session timeouts can face user pushback or legacy app compatibility gaps, requiring a phased pilot before full enforcement.
  - **Email & Forwarding Controls:** Enforcing DMARC (`p=reject`) and blocking external auto-forwarding can disrupt legitimate third-party billing/vendor workflows without pre-approved exceptions.
  - **IR & Payout Freeze Coordination:** Executing 15-minute payout freezes and token revocations in live operations requires clear RACI ownership and out-of-band verification to avoid false-positive downtime.
