# Google Cybersecurity Professional Certificate Portfolio

Welcome to my Cybersecurity Portfolio! This repository documents my hands on projects/labs completed and technical skills obtained as part of the Google Cybersecurity Professional Certificate.

---

## Table of Contents
1. [Professional Statement (Lab 1)](#1-professional-statement)
2. [Conducting a Security Audit (Lab 2)](#2-conducting-a-security-audit)
3. [Security Incident Evaluation using NIST Cybersecurity Framework (CSF) (Lab 3)](#3-security-incident-evaluation-using-nist-cybersecurity-framework-csf)
4. [Using Linux Commands to Manage File Permissions (Lab 4)](#4-using-linux-commands-to-manage-file-permissions)
5. [Investigating Security Activities using SQL (Lab 5)](#5-investigating-security-activities-using-sql)
6. [Vulnerability Assessment Report for eCommerce Business (Lab 6)](#6-vulnerability-assessment-report-for-ecommerce-business)
7. [Incident Handler's Journal Report for Small Business Incident (Lab 7)](#7-incident-handlers-journal-report-for-small-business-incident)
8. [Algorithm for Importing and Parsing a Text File in Python (Lab 8)](#8-creating-an-algorithm-for-importing-and-parsing-a-text-file-in-python)
9. [Built AI Cybersecurity Application Project: GridOuros](#9-built-ai-cybersecurity-project-gridouros)
10. [Google Cybersecurity Certification Completion](#10-google-cybersecurity-certification-completion)

---

### 1. Professional Statement

I am passionate for making high impacts through digital innovation and software systems engineering. Completing this Google Cybersecurity Professional Certificate will enable me to bridge the gap between engineering software systems and SecDevOps design. Building on my background in technical program management, R&D engineering, and software development, I am upskilling on core security methodologies including applying the NIST Cybersecurity Framework, building SecOps integrated software architectures, auditing network architectures, managing access controls in Linux, and leveraging SQL and Python for threat investigations. I am also completing this to prepare for the CompTIA Security+ certification exam.

<p align="center">
  <span style="pointer-events: none;">
    <img src="assets/images/Google Cybersecurity Professional Certificate.png" alt="Google Cybersecurity Professional Certificate" width="700"/>
  </span>
</p>

<div align="center" style="line-height: -1.0;">
  <sub>📜 <em><a href="https://www.coursera.org/professional-certificates/google-cybersecurity">Google Cybersecurity Professional Certificate</a></em> 🔒</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</div>

<p align="center"><br /></p>

<p align="center">
  <span style="pointer-events: none;">
    <img src="assets/images/CompTIA Security.webp" alt="CompTIA Security+ Certificate" width="200"/>
  </span>
</p>

<div align="center" style="line-height: -1.0;">
  <sub>📜 <em><a href="https://www.comptia.org/en-us/certifications/security">CompTIA Security+ Certificate</a></em> 🔒</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</div>

---

### 2. Conducting a Security Audit

#### 2.1 Project Title
**Internal Security Audit & Controls Assessment (Botium Toys) - Lab 2**

#### 2.2 Project Introduction
I conducted an internal security audit for Botium Toys, a retail business expanding into international e-commerce. The audit identified critical security gaps such as unrestricted data access, missing data backups, unencrypted payment data, and nominal password policies that expose the company to operational disruptions, asset loss, and regulatory/compliance fines.

#### 2.3 Modeling and Evaluation
I evaluated the company's security posture using the **National Institute of Standards and Technology Cybersecurity Framework (NIST CSF)** and audited operations against key industry compliance standards:

* **NIST CSF & Internal Controls:** * **Access Controls:** Identified significant gaps, including lack of least privilege enforcement, missing Multi-Factor Authentication (MFA), and unbacked nominal password policies.
  * **Technical Controls:** Perimeter firewalls and antivirus software are active, but an Intrusion Detection System (IDS), data encryption, and centralized log management are missing.
  * **Administrative Controls:** Found no formal Disaster Recovery Plan (DRP), data backup schedule, or regular legacy maintenance framework.
  * **Physical Controls:** On-premises facilities are well secured with sufficient physical locks, CCTV surveillance, and fire detection/prevention systems.
* **Compliance Assessment:**
  * **Payment Card Industry Data Security Standard (PCI DSS) [Not Compliant]:** Credit card transactions are processed, transmitted, and stored internally without encryption, access restriction, or secure password policies.
  * **General Data Protection Regulation (GDPR) [Not Compliant]:** While a 72 hour breach notification plan exists, E.U. customer PII/SPII is unencrypted and accessible to all staff without asset classification controls.
  * **System and Organization Controls (SOC 1 / SOC 2) [Not Compliant]:** User access policies, separation of duties, and privacy controls are absent, despite active data availability and integrity mechanisms.

#### 2.4 Business & Legal Risks Identified
1. **Regulatory/Compliance Fines:** Failing to encrypt cardholder and PII/SPII data violates PCI DSS and GDPR mandates, exposing the business to financial penalties and class action lawsuit risks.
2. **Operational Interruption & Downtime:** The absence of a formalized DRP and data backups leaves the company vulnerable to unrecoverable data loss during security incidents.
3. **Insider Threat & Unchecked Data Exposure:** Allowing all employees broad access to sensitive records significantly elevates internal data leakage risks.
4. **Contractual & Audit Vulnerability:** Inadequate access logging and missing SOC 1 / SOC 2 standards limit operational transparency.

#### 2.5 Conclusion & Recommendations
**Key Recommendations:**
  1. **Enforce RBAC & Least Privilege:** Restrict user access based on job roles to protect customer PII/SPII and cardholder data.
  2. **Deploy End-to-End Encryption:** Encrypt cardholder data at rest and in transit to align with PCI DSS requirements.
  3. **Establish Backup & DRP Protocols:** Implement routine data backups and draft a formal Disaster Recovery Plan.
  4. **Enforce Central Password Management & MFA:** Standardize complexity rules and require MFA across all accounts.
  5. **Deploy IDS & SIEM Monitoring:** Install an Intrusion Detection System and centralized log aggregation (e.g., Splunk, Microsoft Sentinel) for continuous monitoring.
  6. **Formalize Legacy & Asset Workflows:** Establish regular patching schedules, middleware integrations, and complete a full asset classification inventory under NIST CSF.

**Next Steps:** 
Initiate immediate remediation on high risk access control and encryption gaps, followed by deploying SIEM logging and routine security audit schedules.

<p align="center">
  <a href="assets/documents/Final%20-%20Lab%202%20Conducting%20a%20Security%20Audit%20-%20Kraus.pdf">
    <img src="assets/images/Lab%202%20-%20Thumbnail.png" alt="Lab 2 - Conducting a Security Audit Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📄 <em><a href="assets/documents/Final - Lab 2 Conducting a Security Audit - Kraus.pdf">Full Audit Report (PDF)</a></em> 📄</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

### 3. Security Incident Evaluation using NIST Cybersecurity Framework (CSF)

#### 3.1 Project Title
Using the NIST Cybersecurity Framework (CSF) to respond to a security incident - Lab 3

#### 3.2 Project Introduction
This project analyzes a two-hour Denial of Service (DoS) attack on the internal network of a multimedia company. An external threat actor sent an incoming flood of ICMP ping packets through an unconfigured firewall, causing network services to stop responding until incoming ICMP traffic was blocked, non-critical services were taken offline, and critical services were restored. Using the NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, and Recover), the incident report documents the root cause, immediate mitigations, and ongoing security improvements.

#### 3.3 Modeling and Evaluation
I evaluated the incident and network security controls across TCP/IP, UDP, and ICMP networking concepts using the National Institute of Standards and Technology Cybersecurity Framework (NIST CSF):
- **Traffic & Protocol Analysis:** Focused on ICMP ping packet traffic flooding the internal network and overwhelming network services, alongside TCP/IP and UDP networking concepts.
- **Service Segmentation & Prioritization:** Advised taking non-critical network services offline while restoring critical network services during the outage, and separating critical services from non-critical workloads as a protection and recovery improvement.
- **Perimeter Filtering & Monitoring Controls:** Blocked incoming ICMP packets, added firewall ICMP rate limiting and source IP address verification for spoofed IP addresses, filtered suspicious ICMP traffic with an IDS/IPS, and used network monitoring software, SIEM alerting, service health tracking, and user account/access monitoring.

#### 3.4 Operational & Security Risks Identified
1. **Service Availability & Outage Impact:** An incoming ICMP ping flood overwhelmed the internal network, causing network services to stop responding for two hours until mitigated.
2. **Firewall Misconfiguration & IP Spoofing:** An unconfigured firewall allowed external ICMP packets to flood the network without rate limiting or source IP address verification.
3. **Lack of Traffic & Account Visibility:** Without continuous network monitoring, IDS/IPS packet filtering, SIEM alerting, and account/access tracking, abnormal ICMP traffic and suspicious activity risk delayed detection.
4. **Recovery & Service Restoration Delays:** Without prioritized service separation, clean configuration backups, and documented response/recovery procedures, restoring critical operations takes longer during availability incidents.

#### 3.5 Conclusion & Recommendations
**Key Recommendations:**
1. **Maintain Hardened Firewall Rules:** Keep properly configured firewall rules active with ICMP rate limiting and source IP address verification to block spoofed or excessive ping traffic.
2. **Prioritize Critical Services & Configurations:** Keep critical services separated and prioritized over non-critical workloads, with clean configurations and backups ready for recovery.
3. **Update Security Procedures & Awareness:** Maintain documented incident response and recovery procedures and conduct ongoing staff security awareness training.
4. **Leverage Continuous Monitoring & Detection:** Use network monitoring software, IDS/IPS filtering, and SIEM alerting to detect abnormal traffic patterns and unauthorized account activity early.

**Next Steps:** Continue using network monitoring software, IDS/IPS filtering, and SIEM alerting to spot abnormal traffic and unauthorized account activity early, while refining response and recovery plans for future incidents.

<p align="center">
  <a href="assets/documents/Lab3_NIST_CSF_Incident_Report_Analysis.pdf">
    <img src="assets/images/Incident%20Report%20Analysis%20using%20NIST%20CSF.png" alt="Incident Report Analysis using NIST CSF Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📄 <em><a href="assets/documents/Lab3_NIST_CSF_Incident_Report_Analysis.pdf">Full Incident Report Analysis (PDF)</a></em> 📄</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

### 4. Using Linux Commands to Manage File Permissions

#### 4.1 Project
I am responsible for managing file system authorization for an organization's research team in the `/home/researcher2/projects` directory. Using Linux commands, I examined existing file and directory permissions including hidden archived files to identify unauthorized access and policy violations. I then used `chmod` to modify permissions and enforce the principle of least privilege so only authorized users and groups have appropriate read, write, or execute access.

#### 4.2 Permissions Audit
To inspect the permissions assigned to all files and subdirectories inside `/home/researcher2/projects`, including hidden files, I navigated to the directory and executed `ls -la`:
- **`ls`**: Lists the contents of the current working directory.
- **`-l`**: Displays output in long listing format, including the 10-character permissions string, link count, owner, group, file size, timestamp, and file or directory name.
- **`-a`**: Displays all files and directories, including hidden entries that start with a period (`.`).

**Initial Permissions in `/home/researcher2/projects`:**

| Item Name | Type | 10-Character String | User / Group / Other Access |
| :--- | :--- | :--- | :--- |
| `drafts` | Directory | `drwx--x---` | User: rwx \| Group: x \| Other: none |
| `project_k.txt` | Regular File | `-rw-rw-rw-` | User: rw \| Group: rw \| Other: rw |
| `project_m.txt` | Regular File | `-rw-r-----` | User: rw \| Group: r \| Other: none |
| `project_r.txt` | Regular File | `-rw-rw-r--` | User: rw \| Group: rw \| Other: r |
| `project_t.txt` | Regular File | `-rw-rw-r--` | User: rw \| Group: rw \| Other: r |
| `.project_x.txt` | Hidden File | `-rw--w----` | User: rw \| Group: w \| Other: none |

The 10-character permissions string identifies whether an item is a file or directory and specifies read (`r`), write (`w`), and execute (`x`) permissions for the user (owner), group, and others. 

Using `-rw-rw-rw-` (from `project_k.txt`) as an example:
- **1st character (`-`)**: Indicates the file type. A hyphen (`-`) represents a regular file, whereas `d` represents a directory. Here, `-` shows `project_k.txt` is a regular file.
- **2nd–4th characters (`rw-`)**: Represents user (owner) permissions. The owner (`researcher2`) has read (`r`) and write (`w`) permissions, and no execute (`-`) permission.
- **5th–7th characters (`rw-`)**: Represents group permissions. Members of the assigned group have read (`r`) and write (`w`) permissions, and no execute (`-`) permission.
- **8th–10th characters (`rw-`)**: Represents other permissions (all other users on the system). Currently, others have read (`r`) and write (`w`) permissions, violating organizational policy.

#### 4.3 Permission Remediations & Least-Privilege Updates
1. **Remove Write Access for Others (`project_k.txt`):** Because the organization does not allow others to have write access to any files, `project_k.txt` (`-rw-rw-rw-`) required modification using `chmod o-w project_k.txt`. `chmod` modifies file mode bits, and `o-w` targets others (`o`) and subtracts (`-`) write (`w`) permission while preserving user and group permissions—updating the string to `-rw-rw-r--` so others can no longer modify the file.
2. **Lock Down Archived Hidden File (`.project_x.txt`):** The research team archived `.project_x.txt` as a hidden file, which initially had `-rw--w----` permissions (user: read/write; group: write; others: none). To ensure nobody has write permissions while allowing only the user and group to read the file, I ran `chmod u-w,g-wx,g+r .project_x.txt` (`u-w` removes user write permission, `g-wx` removes group write and execute permissions, and `g+r` grants group read permission), resulting in `-r--r-----`.
3. **Restrict Directory Access (`drafts`):** All files and directories in `/home/researcher2/projects` belong to `researcher2`, and policy requires that only `researcher2` be allowed to access the `drafts` directory and its contents. Because `drafts` initially had `drwx--x---` permissions (granting the group execute access to enter the directory), I ran `chmod g-x drafts` (`g-x` removes execute permission from the group), updating the string to `drwx------` so only `researcher2` can read, write, or access `drafts`.

#### 4.4 Conclusion & Summary
In this activity, I audited and hardened file system authorization in `/home/researcher2/projects` to protect the research team's data and enforce least-privilege access controls. Using `ls -la` to inspect visible and hidden items alongside their 10-character permission strings, I identified unauthorized permissions and used `chmod` to remove write access for others on `project_k.txt`, restrict the hidden archived file `.project_x.txt` to read-only access for the owner and group, and lock down the `drafts` directory so only `researcher2` can access it. These updates prevent unauthorized users from viewing or modifying sensitive research files.

<p align="center">
  <a href="assets/documents/Lab%204%20-%20Using%20Linux%20Commands%20to%20Manage%20File%20Permissions.pdf">
    <img src="assets/images/Lab%204%20Using%20Linux%20Commands%20to%20Manage%20File%20Permissions.png" alt="Lab 4 - Using Linux Commands to Manage File Permissions Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📄 <em><a href="assets/documents/Lab%204%20-%20Using%20Linux%20Commands%20to%20Manage%20File%20Permissions.pdf">Full Linux File Permissions Report (PDF)</a></em> 📄</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

### 5. Investigating Security Activities using SQL

#### 5.1 Project
I investigated potential security incidents involving unauthorized login attempts and employee workstations requiring security updates. Using SQL filtering clauses (`WHERE`), comparison operators, pattern matching (`LIKE` with `%`), and logical operators (`AND`, `OR`, and `NOT`), I queried the `log_in_attempts` and `employees` tables to isolate suspicious authentication activity by time, date, and geographic origin while identifying specific employee machines needing patches.

#### 5.2 Filtering Logic & Key SQL Constructs
To filter records accurately across both tables without missing edge cases or inconsistent formatting, I applied targeted SQL filtering techniques:
- **`WHERE` & Comparison Operators (`>`)**: Restricts returned rows to records meeting specific criteria, such as `login_time > '18:00'` to isolate login attempts occurring after 6:00 PM (18:00 in 24-hour time).
- **Pattern Matching (`LIKE` with `%`)**: Matches partial text strings where `%` represents zero, one, or multiple characters—useful when values include room numbers (such as `East-170` and `East-320`) or inconsistent naming (such as both `MEX` and `MEXICO`).
- **Logical `AND` Operator**: Requires all connected conditions to evaluate to true simultaneously so records match every filter criterion.
- **Logical `OR` Operator**: Returns records that satisfy at least one of the connected conditions, capturing multiple dates or departments in a single query.
- **Logical `NOT` Operator**: Negates a condition or `LIKE` pattern to exclude specific values, countries, or departments from the results.

#### 5.3 Authentication & Workstation Queries
1. **After-Hours Failed Login Attempts (`log_in_attempts`):** To investigate potential unauthorized access outside business hours, I ran:
   ```sql
   SELECT *
   FROM log_in_attempts
   WHERE login_time > '18:00' AND success = 0;
login_time > '18:00' filters for logins after 18:00, success = 0 (or FALSE) filters for failed login attempts, and AND ensures both conditions hold at the same time.

2. Login Attempts on Specific Dates (log_in_attempts): To examine a suspicious event on 2022-05-09 along with the prior day (2022-05-08), I ran:
   ```sql
   SELECT *
   FROM log_in_attempts
   WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
Each equality condition checks login_date for one of the target dates, and OR returns records matching either date across the two-day window.

3. Login Attempts Outside of Mexico (log_in_attempts): Because the suspicious activity did not originate in Mexico—where country values appear as both MEX and MEXICO, I ran:
   ```sql
    SELECT *
    FROM log_in_attempts
    WHERE NOT country LIKE 'MEX%';
LIKE 'MEX%' matches entries starting with MEX (including MEX and MEXICO), and NOT excludes those rows so only login attempts outside Mexico are returned.

4. Marketing Employees in the East Building (employees): To identify Marketing workstations in East-building offices (such as East-170 and East-320) for security updates, I ran:
   ```sql
    SELECT *
    FROM employees
    WHERE department = 'Marketing' AND office LIKE 'East%';
department = 'Marketing' selects Marketing staff, office LIKE 'East%' matches any office starting with East, and AND returns only employees meeting both criteria.

5. Finance or Sales Employees (employees): To gather machine details for a security update targeting Finance and Sales personnel, I ran:
   ```sql
    SELECT *
    FROM employees
    WHERE department = 'Finance' OR department = 'Sales';
OR combines the two department filters so employees belonging to either Finance or Sales are included.

6. Employees Not in IT (employees): Because the Information Technology department already received the update while other departments still needed it, I ran:
   ```sql
    SELECT *
    FROM employees
    WHERE NOT department = 'Information Technology';
NOT negates department = 'Information Technology', returning employees from every other department who still require the update.

5.4 Conclusion & Summary
I used SQL (WHERE, >, LIKE with %, AND, OR, and NOT) across log_in_attempts and employees to support incident investigation and workstation patch management. I narrowed login records by time, date, and region while isolating specific employee groups for updates to support SecOps.

<p align="center">
  <a href="assets/documents/Lab%205_Investigating_Security_Activities_using_SQL.pdf">
    <img src="assets/images/Lab%205_Investigating_Security_Activities_using_SQL.png" alt="Lab 5_Investigating_Security_Activities_using_SQL Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📄 <em><a href="assets/documents/Lab%205_Investigating_Security_Activities_using_SQL.pdf">Full SQL Security Investigation Report (PDF)</a></em> 📄</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

### 6. Vulnerability Assessment Report for eCommerce Business

#### 6.1 Project
I conducted a qualitative vulnerability assessment for an e-commerce organization whose remote MySQL database server had remained publicly accessible since the company's launch three years prior. I used **NIST SP 800-30 Rev. 1** to evaluate the system's attack surface and access control gaps, scored potential threat sources and events by likelihood and business severity, and outlined an actionable remediation and mitigation strategy to protect customer records and daily e-commerce operations.

#### 6.2 Risk Assessment Methodology & Core Security Principles
To evaluate threats systematically and prioritize controls for leadership, I applied structured risk analysis and access control frameworks:
- **NIST SP 800-30 Rev. 1 Risk Scoring (`Likelihood × Severity = Risk`)**: Evaluates qualitative threat likelihood (`1–3`) and operational impact severity (`1–3`) to produce an overall risk score (`1–9`), where `1 = Low`, `2 = Moderate`, and `3 = High`.
- **Principle of Least Privilege**: Restricts user permissions and network exposure strictly to what is required for legitimate business roles, eliminating unnecessary public access.
- **Defense in Depth**: Layers network, identity, and encryption controls so a single failure does not expose sensitive database assets.
- **Authentication, Authorization, and Accounting (AAA) & Multi-factor Authentication (MFA)**: Verifies user identities with multi-factor authentication, enforces role based access controls (RBAC), and logs database activity for accountability.

#### 6.3 Evaluated Threat Scenarios & Risk Matrix
1. **External Data Exfiltration (`Outsider: Hacker / APT` — Risk Score: 9 / High):**
   - **Threat Event:** Obtain sensitive information via exfiltration.
   - **Scoring Breakdown:** Likelihood = `3` (High), Severity = `3` (High) → **Overall Risk = `9`**. Because the MySQL server has been open to the public internet for three years, external threat actors are highly likely to discover and exfiltrate sensitive customer and prospect records, severely damaging customer trust, company reputation, and compliance.

2. **Unauthorized Data Modification or Deletion (`Standard User: Employee / Customer` — Risk Score: 6 / Moderate-High):**
   - **Threat Event:** Alter or delete critical information.
   - **Scoring Breakdown:** Likelihood = `2` (Moderate), Severity = `3` (High) → **Overall Risk = `6`**. Overly broad access privileges allow internal users or external customers to accidentally or intentionally corrupt core business records, stalling sales outreach and order fulfillment.

3. **Service Disruption (`Group: Competitor` — Risk Score: 4 / Moderate):**
   - **Threat Event:** Conduct Denial of Service (DoS) attacks.
   - **Scoring Breakdown:** Likelihood = `2` (Moderate), Severity = `2` (Moderate) → **Overall Risk = `4`**. Automated traffic floods directed at an exposed database endpoint can overwhelm CPU and network capacity, disrupting access for globally distributed remote staff.

4. **Database Exploitation via SQL Injection (`Outsider: Hacker` — Risk Score: 6 / Moderate-High):**
   - **Threat Event:** Exploit unvalidated or improperly sanitized inputs of identifiable information on a the publicly exposed MySQL database interface to manipulate queries and read, alter, or exfiltrate customer and prospect data.
   - **Scoring Breakdown:** Likelihood = `2` (Moderate), Severity = `3` (High) → **Overall Risk = `6`**. Because the MySQL server has been exposed to the public internet for three years, automated injection scanning against an accessible database endpoint is somewhat likely (`2`), while unauthorized data extraction or modification of customer records would severely impact business operations
and trust (`3`) reinforcing the need to close public access, apply least privilege on database accounts, and enforce parameterized queries alongside defense in depth.

#### 6.4 Conclusion & Summary
Using **NIST SP 800-30 Rev. 1**, I assessed access control vulnerabilities on an internet exposed MySQL server and prioritized remediation steps including IP allow listing/VPN restrictions, RBAC, MFA, AAA auditing, modern TLS encryption, and regular backups to safeguard confidentiality, integrity, and availability for e-Commerce operations.

<p align="center">
  <a href="assets/documents/Lab%206%20-%20Vulnerability%20Assessment%20Report%20for%20eCommerce%20Business.pdf">
    <img src="assets/images/Lab%206%20-%20Vulnerability%20Assessment%20Report%20for%20eCommerce%20Business.png" alt="Lab 6 - Vulnerability Assessment Report for eCommerce Business Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📄 <em><a href="assets/documents/Lab%206%20-%20Vulnerability%20Assessment%20Report%20for%20eCommerce%20Business.pdf">Lab 6 - Vulnerability Assessment Report for eCommerce Business (PDF)</a></em> 📄</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

### 7. Incident Handler's Journal Report for Small Business Incident

#### 7.1 Project
I documented and analyzed a ransomware security incident impacting a small U.S. primary-care health clinic where targeted phishing emails led to encrypted patient medical records and a complete shutdown of business operations. Using an **Incident Handler's Journal** and the **5 W's** investigative framework, I established an accurate baseline of the attack vector, timeline, operational impact, and immediate containment and recovery considerations.

#### 7.2 Incident Documentation Methodology & Core Security Principles
I applied structured incident response documentation and security principles:
- **The 5 W's Investigative Framework (`Who`, `What`, `When`, `Where`, `Why`)**: Captures essential incident facts systematically at the outset of an investigation to establish scope, attribution, attack vectors, and operational impact.
- **Incident Handler's Journal**: Maintains a chronological record of findings, investigative tools used, and analyst reflections to support escalation, post-incident review, and compliance reporting.
- **Defense in Depth & Email Security Controls**: Layers email attachment sandboxing, endpoint detection and response (EDR), and network segmentation to block malicious payloads before execution and limit lateral spread.
- **Availability & Backup Resilience**: Evaluates offline, immutable backups and HIPAA breach notification requirements (assessing potential data exfiltration alongside encryption) to restore operations without paying ransom demands.

#### 7.3 Incident Analysis (The 5 W's)
1. **Who Caused the Incident (`Threat Actor & Initial Vector`):**
   - **Details:** An organized group of unethical hackers known for targeting healthcare and transportation organizations initiated the attack by sending targeted phishing emails to clinic staff. Employees inadvertently triggered the compromise by downloading a malicious attachment from those emails.

2. **What Happened (`Ransomware Deployment & Impact`):**
   - **Details:** Threat actors gained initial network access via the malicious email attachment and deployed ransomware across the clinic's systems. The malware encrypted critical files including patient medical records displayed a ransom note demanding a large payment for the decryption key, and forced the clinic to shut down operations.

3. **When the Incident Occurred (`Timeline`):**
   - **Details:** The security incident occurred on a Tuesday morning at approximately 9:00 a.m., when multiple employees reported losing access to their workstations, software, and critical files.

4. **Where the Incident Happened (`Affected Environment`):**
   - **Details:** The incident took place across the internal computer network and employee workstations of a small U.S. health care clinic specializing in primary-care services.

5. **Why the Incident Happened (`Motivation & Control Gaps`):**
   - **Details:** The attackers executed the attack for financial gain by extorting the clinic for a ransom payment in exchange for restoring access to encrypted patient data. The intrusion succeeded because employees downloaded a malicious phishing attachment without email filtering, sandboxing, or endpoint safeguards blocking the payload.

#### 7.4 Conclusion & Summary
Using an **Incident Handler's Journal** and the **5 W's** framework, I documented a Tuesday 9:00 a.m. phishing driven ransomware attack on a small U.S. primary-care clinic and identified key follow up priorities including verifying whether patient records were exfiltrated for HIPAA breach reporting, confirming offline backup recovery options, and implementing email sandboxing, EDR, network segmentation, and phishing awareness training.

<p align="center">
  <a href="assets/documents/Lab%207%20-%20Incident%20Handler's%20Journal%20Report%20for%20Small%20Business%20Incident.pdf">
    <img src="assets/images/Lab%207%20-%20Incident%20Handler's%20Journal%20Report%20for%20Small%20Business%20Incident.png" alt="Lab 7 - Incident Handler's Journal Report for Small Business Incident Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📄 <em><a href="assets/documents/Lab%207%20-%20Incident%20Handler's%20Journal%20Report%20for%20Small%20Business%20Incident.pdf">Lab 7 - Incident Handler's Journal Report for Small Business Incident (PDF)</a></em> 📄</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

### 8. Creating an Algorithm for Importing and Parsing a Text File in Python
#### 8.1 Project
Automated Security Log Parsing Algorithm in Python

#### 8.2 Summary
Manual allow list reviews in healthcare environments are slow and error prone when revoking unauthorized IP addresses across changing access records. This project parses `allow_list.txt` containing the `ip_address` header and allowed IP entries against a revocation batch to automate updates and verify disk state. The algorithm outputs updated allow list contents, original/removed/updated IP counts, and a post write disk assertion confirming zero revoked addresses remain.

#### 8.3 Methodology & Code Logic:
Uses `with open(..., "r")` and `open(..., "w")` for safe file I/O, `.read()` to load file text, `.split()` and `.splitlines()` for list conversion and header aware line counting, `for` loops with `in` membership checks and `.remove()` for conditional revocation, `"\n".join()` for serialization, and wrapping it into a function `update_and_verify_allow_list()` Evaluation metrics track `original_ip_count`, `removed_ips`, `updated_ip_count`, and remaining revoked matches on disk.

<p align="center">
  <a href="assets/documents/lab-08-importing-and-parsing-a-text-file-in-python_update_allow_list_algorithm.ipynb">
    <img src="assets/documents/code.png" alt="Lab 8 - Importing and Parsing a Text File in Python Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📓 <em><a href="assets/documents/lab-08-importing-and-parsing-a-text-file-in-python_update_allow_list_algorithm.ipynb">Lab 8 - Creating an Algorithm for Importing and Parsing a Text File in Python (Notebook)</a></em> 📓</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

<p align="center">
  <a href="assets/documents/lab-08-importing-and-parsing-a-text-file-in-python_update_allow_list_algorithm.ipynb">
    <img src="assets/documents/allow_list.png" alt="Lab 8 - Allow List Preview" width="300"/>
  </a>
</p>

<p align="center">
  <sub>📓 <em><a href="assets/documents/allow_list.txt">Lab 8 - Allow List of IP Addresses for Algorithm</a></em> 📓</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

## 9. Built AI Cybersecurity Project: GridOuros

**Live App:** https://gridouros-it-operational-technology-ot-volt-var-o-918704496580.us-west2.run.app

GridOuros is an educational cybersecurity triage application (using synthetic telemetry) that helps bridge the gap between Corporate IT and Operational Technology (OT) in electric distribution systems.

- **Log Correlation & Scenarios:** Paste mixed IT and OT/SCADA logs or run 4 built-in synthetic scenarios — Authorized Maintenance (`LOW / BENIGN`), VVO Sensor Spoofing & High-Voltage Attack (`HIGH`), Jump Host Pivot & Undervoltage Attack (`CRITICAL`), and ADMS Lockout & Feeder Hostage (`CRITICAL`).
- **Grid & Cyber Frameworks:** Maps attack paths across the Purdue Model, aligns findings to MITRE ATT&CK for ICS, incorporates ICC/ANSI/IEEE voltage and equipment standards, and renders an interactive one-line GridSys schematic and substation voltage plot.
- **OT-Safe Response & Hardening:** Separates OT-safe containment steps (e.g., physical Local/Manual bypass first during lockouts) from unsafe actions, runs logs through a local PII/Secrets Redaction guardrail over HTTPS/TLS, and writes metadata-only JSON audit logs.

<p align="center">
  <a href="https://gridouros-it-operational-technology-ot-volt-var-o-918704496580.us-west2.run.app">
    <img src="assets/documents/GridOuros1.png" alt="GridOuros App Preview" width="650" />
  </a>
</p>

<p align="center">
  <sub>⚡ <em><a href="https://gridouros-it-operational-technology-ot-volt-var-o-918704496580.us-west2.run.app">GridOuros - Live AI Cybersecurity Triage App</a></em> ⚡</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---

## 10. Google Cybersecurity Certification Completion

- **Certificate:** Google Cybersecurity Professional Certificate (Coursera)
- **Verification Link:** [View Official Certificate](https://coursera.org/share/89c4b0c69753e65c04a57a35d41a0b75)

<p align="center">
  <a href="https://coursera.org/share/89c4b0c69753e65c04a57a35d41a0b75">
    <img src="assets/documents/GoogleCyberSecurityCert.png" alt="Google Cybersecurity Professional Certificate" width="600" />
  </a>
</p>

<p align="center">
  <sub>🎓 <em><a href="https://coursera.org/share/89c4b0c69753e65c04a57a35d41a0b75">Google Cybersecurity Professional Certificate - Official Verification</a></em> 🎓</sub><br />
  <sub><em>(Ctrl + click or scroll-click to open link in a new tab)</em></sub>
</p>

---
