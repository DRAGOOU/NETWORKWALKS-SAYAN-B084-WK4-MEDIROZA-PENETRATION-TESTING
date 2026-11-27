# Mediroza General Hospital – Penetration Testing and Vulnerability Assessment

## Internship Details

- **Name:** Sayan Dalal
- **Cohort:** B084
- **Organization:** Networkwalks
- **Week:** 04
- **Domain:** Cybersecurity
- **Project:** Black-Box Penetration Testing
- **Mentor:** Waqas Karim (CCIE)

---

## 1. Project Overview

This project was conducted as part of the Week 4 Networkwalks
Cybersecurity Internship.

The primary objective was to perform a black-box penetration
testing and vulnerability assessment of the Mediroza General
Hospital training application.

The assessment focused on reconnaissance, authentication
security, password-protected documents, confidential data
exposure and professional security reporting.

The assessment was conducted within the assigned educational
testing scope.

---

## 2. Project Objectives

- Perform reconnaissance and information gathering.
- Identify network services and configurations.
- Assess patient portal authentication security.
- Evaluate password-protected PDF documents.
- Identify confidential information exposure.
- Assess vulnerability severity and potential impact.
- Recommend appropriate security countermeasures.
- Prepare a professional penetration testing report.

---

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| Nmap | Port scanning and service detection |
| WHOIS | Domain registration information |
| DNSChecker | DNS information gathering |
| Mozilla Firefox | Web application assessment |
| PDFCrack | PDF password security assessment |
| Networkwalks Security Tools | Password security assessment |
| Microsoft Word | Report preparation |
| GitHub | Project documentation |

---

## 4. Reconnaissance and Information Gathering

Reconnaissance was performed to understand the application's
publicly visible infrastructure, network services and
security posture.

### 4.1 Website Observation

The hospital website was examined to understand its
structure, available functionality and patient portal.

![Website Observation](Screenshots/W4_WEBSITE%20OBSERVATION.png)

### 4.2 Domain Registration Details

WHOIS information was examined to identify the domain
registrar, registration date, expiration date, domain
status and name server information.

![Domain Registration Details](Screenshots/W4_DOMAIN%20REGISTRATION%20DETAILS.png)

### 4.3 Registry Details

Additional domain registry information was examined
to understand the domain's administrative details.

![Registry Details](Screenshots/W4_REGISTRY%20DETAILS.png)

### 4.4 IP Address and DNS Information

DNS information was examined to understand domain
resolution and associated network infrastructure.

![IP Address](Screenshots/W4_IP%20ADDRESS%20.png)

### 4.5 Port Scanning

Port scanning was performed to assess the availability
of network services.

Open ports were documented as network observations
rather than automatically classified as vulnerabilities.

![Port Scanning](Screenshots/W4_PORT%20SCANNING.png)

### 4.6 Service and Version Detection

Service and version detection was performed to examine
the network services and reported software versions.

Variations between individual scan results were
documented as assessment limitations.

![Service and Version Detection](Screenshots/W4_SERVICES%20AND%20VERSION%20DETECTION.png)

### 4.7 Directory Information Disclosure

Publicly available crawler configuration information
was examined to identify potential information disclosure.

Crawler restrictions should not be considered a
substitute for proper access control mechanisms.

![Directory Information Disclosure](Screenshots/W4_HIDDEN%20LINKS%20.png)

---

## 5. Milestone 1 – Patient Portal Authentication Assessment

### Objective

To assess the security of the patient portal
authentication mechanism and identify potential
weaknesses in application access controls.

### 5.1 Login Page Assessment

The patient login interface was assessed for potential
authentication and input-handling weaknesses.

![Login Page Assessment](Screenshots/W4_LOGIN%20PAGE%20VULNERABILITY.png)

### 5.2 Patient Portal Access

The patient reports dashboard was observed during
the assessment.

The collected evidence indicated a potential
authentication weakness. However, the underlying
technical cause requires further verification.

![Patient Portal Dashboard](Screenshots/W4_PAGE%20AFTER%20LOGIN%20PAGE.png)

### Security Impact

- Potential unauthorized access to patient accounts.
- Exposure of confidential patient information.
- Compromise of application confidentiality.
- Potential privacy violations.

### Recommended Mitigations

- Implement secure authentication mechanisms.
- Use parameterized database queries.
- Implement server-side input validation.
- Enforce proper authorization checks.
- Monitor suspicious authentication activities.

**Milestone 1 Status: Completed**

---

## 6. Milestone 2 – PDF Password Security Assessment

### Objective

To evaluate the effectiveness of password protection
applied to three encrypted patient pathology reports.

### 6.1 Patient Report 1 – Password Security Assessment

The first encrypted PDF was assessed to evaluate
the strength of its password protection.

The assessment demonstrated that weak passwords
can reduce the effectiveness of document encryption.

![PDF 1 Security Assessment](Screenshots/W4_PASSWORD%20FOR%20PDF1.png)

### Patient Report 1 – Access Verification

The document was subsequently accessed during
the assessment.

![Patient Report 1](Screenshots/W4_PATIENT_REPORT_1.png)

### 6.2 Patient Report 2 – Password Security Assessment

The second encrypted PDF was assessed for password
security weaknesses.

![PDF 2 Security Assessment](Screenshots/W4_PASSWORD%20FOR%20PDF2.png)

### Patient Report 2 – Access Verification

The second document was successfully accessed
during the assessment.

![Patient Report 2](Screenshots/W4_PATIENT_REPORT_2.png)

### 6.3 Patient Report 3 – Password Security Assessment

The third encrypted PDF was assessed using a
document password security tool.

![PDF 3 Security Assessment](Screenshots/W4_PASSWORD%20CRACK%20PDF3.png)

### Patient Report 3 – Access Verification

The third document was subsequently accessed,
demonstrating the importance of strong document
password protection.

![Patient Report 3](Screenshots/W4_PATIENT_REPORT_3.png)

### Security Impact

- Unauthorized access to medical documents.
- Exposure of confidential healthcare information.
- Reduced effectiveness of document encryption.
- Potential patient privacy violations.

### Recommended Mitigations

- Use strong and unique document passwords.
- Implement modern encryption standards.
- Avoid predictable password patterns.
- Implement secure document distribution.
- Restrict document access to authorized users.

**Milestone 2 Status: Completed**

---

## 7. Milestone 3 – Confidential Data Exposure Assessment

### Objective

To identify potential exposure of confidential
organizational information and evaluate the
associated security risks.

### 7.1 Database Backup Exposure

The assessment identified evidence of an exposed
database backup containing confidential organizational
information.

Public exposure of database backups represents a
significant security risk because these files may
contain sensitive personal, financial and business
information.

### 7.2 Hospital Staff Information Exposure

The assessment identified exposure of hospital staff
information.

The affected information categories included:

- Employee information.
- Department and designation information.
- Contact information.
- Employment records.
- Salary information.
- Personal identification information.

Approximately 30 staff records were visible in
the collected evidence.

![Hospital Staff Information Exposure](Screenshots/W4_SALARIES%20OF%20HOSPITAL%20STAFF.png)

### 7.3 Shareholder Information Exposure

Shareholder-related information was also identified
during the assessment.

The affected information categories included:

- Shareholder information.
- Ownership percentages.
- Number of shares.
- Share classifications.

Approximately 10 shareholder records were visible
in the collected evidence.

![Shareholder Information Exposure](Screenshots/W4_SHAREHOLDER%20DETAILS.png)

### Security Impact

- Exposure of personally identifiable information.
- Loss of organizational confidentiality.
- Potential financial and reputational damage.
- Increased risk of identity misuse.
- Potential privacy and compliance violations.

### Recommended Mitigations

- Remove database backups from public directories.
- Implement strict file access controls.
- Encrypt sensitive database backups.
- Restrict access to confidential records.
- Implement regular security audits.
- Monitor unauthorized file access.
- Apply the principle of least privilege.

**Milestone 3 Status: Completed**

---

## 8. Milestone 4 – Professional Penetration Testing Report

A comprehensive penetration testing report was
prepared based on the assessment observations
and collected evidence.

The report includes:

- Executive summary.
- Assessment scope and objectives.
- Testing methodology.
- Reconnaissance findings.
- Network security observations.
- Authentication security assessment.
- PDF password security assessment.
- Confidential data exposure assessment.
- Vulnerability severity classification.
- Risk and impact analysis.
- Supporting screenshot evidence.
- Remediation recommendations.
- Assessment limitations.
- Conclusion.

### Final Penetration Testing Report

[Download Complete Penetration Testing Report](Networkwalks_Week4_Penetration%20Testing%20Report.pdf)

**Milestone 4 Status: Completed**

---

## 9. Vulnerability Summary

| ID | Vulnerability | Severity |
|---|---|---|
| MED-01 | Suspected Authentication Vulnerability | High (Provisional) |
| MED-02 | Weak PDF Password Protection | High |
| MED-03 | Directory Information Disclosure | Low |
| MED-04 | Exposed Database Backup | Critical (Provisional) |
| MED-05 | Staff Information Exposure | High |
| MED-06 | Shareholder Information Exposure | High |

The severity ratings are qualitative assessments
based on the available evidence.

Staff and shareholder information exposure are
associated consequences of the database backup
exposure.

---

## 10. Recommended Security Improvements

| Security Area | Recommended Mitigation |
|---|---|
| Authentication | Strengthen authentication mechanisms |
| Database Security | Implement parameterized queries |
| Input Validation | Implement server-side validation |
| Backup Security | Restrict public access to backups |
| Document Security | Enforce strong passwords and encryption |
| Access Control | Implement least privilege |
| Data Privacy | Protect confidential information |
| Network Security | Restrict unnecessary network services |
| Monitoring | Implement security logging and monitoring |
| Security Testing | Conduct regular vulnerability assessments |

---

## 11. Assessment Limitations

- The assessment followed a black-box approach.
- Internal application source code was unavailable.
- Server-side logs were unavailable for verification.
- Network scan results showed variations.
- The suspected authentication vulnerability requires
  further technical confirmation.
- Severity ratings were not calculated using formal CVSS.

---

## 12. Learning Outcomes

Through this practical cybersecurity assignment,
I gained experience in:

- Black-box penetration testing methodology.
- Reconnaissance and information gathering.
- Network port scanning.
- Service and version detection.
- Web application security assessment.
- Authentication and authorization security.
- Password and document encryption security.
- Confidential information exposure assessment.
- Vulnerability severity classification.
- Risk assessment and mitigation.
- Professional penetration testing reporting.

---

## 13. Repository Structure

    NETWORKWALKS-SAYAN-B084-WK4-MEDIROZA-PENETRATION-TESTING/
    |
    |-- README.md
    |-- Penetration_Testing_Report.pdf
    |
    |-- Screenshots/

---

## 14. Conclusion

The Week 4 Mediroza General Hospital penetration
testing assignment provided practical experience
in identifying, assessing and documenting cybersecurity
weaknesses within an assigned training environment.

The assessment highlighted the importance of secure
authentication, strong password protection, proper
database backup management and effective access
control mechanisms.

Appropriate remediation strategies were recommended
to improve the application's overall security posture
and protect confidential information.

---

---

## 15. Acknowledgement

I would like to express my gratitude to Networkwalks
and my mentor, Waqas Karim (CCIE), for their guidance
and support throughout this practical cybersecurity
assignment.

---

## Project Completion Status

| Milestone | Status |
|---|---|
| M1 – Authentication Assessment | Completed |
| M2 – PDF Security Assessment | Completed |
| M3 – Confidential Data Exposure | Completed |
| M4 – Professional Reporting | Completed |

**Week 4 – Successfully Completed**
