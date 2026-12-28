# Cyber Security Winter Internship — Portfolio & Reports

**Intern:** Sai Charan Bhuthkuri  
**Program:** [Cyber Security Winter Internship — YuvaIntern](https://yuvaintern.com/internship/cyber-security-winter-internship)  
**Period:** 28 Dec 2026 – 25 Jan 2027 (4 weeks)  
**Scope:** 4 Weekly Assignments (Common Cyber Threats, Account Security, Passive Website Checks, Breach Study & Office Policy)

This repository organizes my completed reports, screenshots, policies, and summaries from the **Cyber Security Winter Internship**.

---

## Folder Structure

```text
Cyber Security Winter Internship/
├── README.md                                   # Main overview (this file)
└── Dec 2026 - Jan 2027/
    └── Cyber Security Winter Internship/
        ├── README.md                           # Detailed 200+ word descriptions for all 4 weeks
        ├── Week_1_Common_Cyber_Threats.docx
        ├── Week_2_Passwords_and_Accounts.docx
        ├── Week_3_Check_a_Websites_Security.docx
        └── Week_4_Study_a_Breach_and_Write_a_Policy.docx
```

---

## Weekly Reports Summary

| Week | Topic | Report | Key Deliverable / Result |
| --- | --- | --- | --- |
| **Week 1** | Common Cyber Threats | [Week_1_Common_Cyber_Threats.docx](./Dec%202026%20-%20Jan%202027/Cyber%20Security%20Winter%20Internship/Week_1_Common_Cyber_Threats.docx) | Explained 5 threats with real examples, annotated 3 phishing messages, scored **9/10 (90%)** on Google Phishing Quiz |
| **Week 2** | Passwords and Accounts | [Week_2_Passwords_and_Accounts.docx](./Dec%202026%20-%20Jan%202027/Cyber%20Security%20Winter%20Internship/Week_2_Passwords_and_Accounts.docx) | 100-word password/2FA guide, HIBP check on 3 emails (**0 breaches found**), 6-step Gmail 2FA guide with screenshots (phone hidden) |
| **Week 3** | Check a Website's Security | [Week_3_Check_a_Websites_Security.docx](./Dec%202026%20-%20Jan%202027/Cyber%20Security%20Winter%20Internship/Week_3_Check_a_Websites_Security.docx) | Passive SSL Labs & Security Headers audit for HDFC Bank (**A / A**), Amazon India (**B / A**), and TCEK (**A- / F**) + 2 improvements |
| **Week 4** | Study a Breach and Write a Policy | [Week_4_Study_a_Breach_and_Write_a_Policy.docx](./Dec%202026%20-%20Jan%202027/Cyber%20Security%20Winter%20Internship/Week_4_Study_a_Breach_and_Write_a_Policy.docx) | Case study on the **December 2026 Nestlé data breach**, 20-person office cyber security policy, and 10-question staff quiz with answers |

> For the full 200+ word description of every week ready to copy and paste, see **[Dec 2026 - Jan 2027/Cyber Security Winter Internship/README.md](./Dec%202026%20-%20Jan%202027/Cyber%20Security%20Winter%20Internship/README.md)**.

---

## Detailed Highlights

### Week 1 — Common Cyber Threats (3 Pages)
- Reviewed guidance from **CERT-In**, **Cyber Swachhta Kendra**, **FTC**, and **CISA**.
- Explained **phishing**, **malware**, **ransomware**, **password attacks**, and **social engineering** in simple language with real-world incidents (*electricity KYC scams*, *ILOVEYOU*, *WannaCry*, *Yahoo / Colonial Pipeline*, and the *2020 Twitter hack*).
- Annotated 3 phishing SMS/email examples with highlighted red flags.
- Completed the **[Google Phishing Quiz](https://phishingquiz.withgoogle.com/)** — **9/10 (90%)** with embedded screenshot.

### Week 2 — Passwords and Accounts (3 Pages)
- Wrote a **100-word** summary covering strong passwords, password managers, and two-factor authentication (2FA).
- Checked 3 email accounts (mine, my sister's, and my dad's with permission) on **[Have I Been Pwned](https://haveibeenpwned.com)** — all returned **0 Data Breaches** — with full-size screenshots.
- Documented a **step-by-step Gmail 2-Step Verification guide** with 3 embedded screenshots (personal phone number redacted for privacy).

### Week 3 — Check a Website's Security (3 Pages)
- Explained **HTTPS**, **SSL/TLS certificates**, and **HTTP security headers**.
- Used **only free, passive public checks** ([SSL Labs](https://www.ssllabs.com/ssltest/) and [Security Headers](https://securityheaders.com/)):
  - **HDFC Bank** (`www.hdfcbank.com` → `hdfc.bank.in`): SSL Labs **A**, Security Headers **A** (6/6 headers).
  - **Amazon India** (`www.amazon.in`): SSL Labs **B**, Security Headers **A** (missing `Referrer-Policy`).
  - **College Website** (`www.tcek.ac.in`): SSL Labs **A-** (no TLS 1.3), Security Headers **F** (0/5 headers; scanned over HTTP).
- Proposed 2 concrete improvements for `www.tcek.ac.in`: add the 5 missing HTTP security headers and enable TLS 1.3 with an automatic HTTP-to-HTTPS redirect.

### Week 4 — Study a Breach and Write a Policy (4 Pages)
- Analyzed the **December 2026 Nestlé data breach** (claimed by *Emperador* and *The Cabal*; over 1 million email addresses exposed from Microsoft Entra ID) with news links from **BleepingComputer** and **SecurityWeek**.
- Drafted a simple, practical **cyber security policy for a 20-person office** covering passwords, emails, Wi-Fi, software updates, 3-2-1 backups, and incident reporting.
- Created a printable **10-question staff awareness quiz** with a full answer key and explanations.

---

## Tools & Primary Sources Used

- **Advisories & Guides:** [CERT-In](https://www.cert-in.org.in) • [Cyber Swachhta Kendra](https://www.csk.gov.in) • [Sanchar Saathi / Chakshu](https://sancharsaathi.gov.in) • [National Cyber Crime Portal (1930)](https://www.cybercrime.gov.in) • [CISA](https://www.cisa.gov/stopransomware) • [FTC Phishing Guide](https://consumer.ftc.gov/articles/how-recognize-and-avoid-phishing-scams)
- **Passive Security Tools:** [Google Phishing Quiz](https://phishingquiz.withgoogle.com/) • [Have I Been Pwned](https://haveibeenpwned.com) • [Qualys SSL Labs](https://www.ssllabs.com/ssltest/) • [Security Headers](https://securityheaders.com/)
- **Breach News Sources:** [BleepingComputer](https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/) • [SecurityWeek](https://www.securityweek.com/nestle-confirms-hackers-accessed-employee-and-consumer-data/)

---

## Safety & Ethics Note

All checks in this internship used **free, passive public tools only** (with permission for family email checks). No website, server, or account was scanned, attacked, or tested beyond publicly available tools.
