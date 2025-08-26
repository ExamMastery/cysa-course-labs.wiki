# CVSS Scoring Deep Dive | CySA+ Risk Calculation Methods

## Introduction
Hello, students! Welcome to our deep dive into **CVSS Scoring** for the CySA+ certification. In this YouTube video, we’ll explore the **Common Vulnerability Scoring System (CVSS)**, a critical framework for assessing the severity of security vulnerabilities. Understanding CVSS and its risk calculation methods is essential for prioritizing remediation efforts, both for the CySA+ exam and real-world cybersecurity. Let’s dive in!

## What is CVSS?
The Common Vulnerability Scoring System (CVSS) is an open standard for assessing the severity of vulnerabilities. Developed by FIRST (Forum of Incident Response and Security Teams), it provides a numerical score (0.0–10.0) to represent the risk posed by a vulnerability, helping analysts prioritize mitigation.

### Why is CVSS Important?
- **Standardized Scoring**: Enables consistent risk assessment across organizations.
- **Prioritization**: Helps focus remediation on the most critical vulnerabilities.
- **Communication**: Provides a common language for security teams, vendors, and stakeholders.
- **CySA+ Relevance**: Essential for vulnerability management and incident response.

## CVSS Versions
- **CVSS v2**: Older version, simpler but less granular (used until ~2015).
- **CVSS v3.1**: Current standard, more detailed and widely adopted (focus for CySA+).
- **CVSS v4.0**: Emerging version with enhanced metrics (not yet on CySA+ exam as of August 2025).

This video focuses on **CVSS v3.1**, as it’s the primary version for the CySA+.

## CVSS v3.1 Scoring Components
CVSS v3.1 scores are calculated using three metric groups: **Base**, **Temporal**, and **Environmental**. Let’s break them down.

### 1. Base Metrics
- **Purpose**: Reflect the intrinsic characteristics of a vulnerability.
- **Subscores**:
  - **Exploitability Metrics**: How easily the vulnerability can be exploited.
    - **Attack Vector (AV)**: Physical, Local, Adjacent Network, or Network (remote).
    - **Attack Complexity (AC)**: Low (easy) or High (difficult).
    - **Privileges Required (PR)**: None, Low, or High.
    - **User Interaction (UI)**: None or Required.
  - **Impact Metrics**: Potential damage if exploited.
    - **Confidentiality (C)**: None, Low, or High.
    - **Integrity (I)**: None, Low, or High.
    - **Availability (A)**: None, Low, or High.
- **Base Score**: 0.0–10.0, derived from Exploitability and Impact subscores.
- **Example**:
  - A remotely exploitable vulnerability (AV: Network, AC: Low, PR: None, UI: None) with high impact (C: High, I: High, A: High) may score 9.8 (Critical).

### 2. Temporal Metrics
- **Purpose**: Reflect the current state of the vulnerability.
- **Metrics**:
  - **Exploit Code Maturity (E)**: Unproven, Proof-of-Concept, Functional, or High.
  - **Remediation Level (RL)**: Not Defined, Unavailable, Workaround, Temporary Fix, or Official Fix.
  - **Report Confidence (RC)**: Not Defined, Unknown, Reasonable, or Confirmed.
- **Temporal Score**: Adjusts the Base Score based on exploit availability and fixes (typically lowers the score if mitigations exist).
- **Example**:
  - A vulnerability with a functional exploit (E: Functional) but an official patch (RL: Official Fix) may reduce the score slightly.

### 3. Environmental Metrics
- **Purpose**: Customize the score based on the organization’s environment.
- **Metrics**:
  - **Security Requirements**: Confidentiality, Integrity, Availability (Low, Medium, High).
  - **Modified Base Metrics**: Adjust Base Metrics based on specific mitigations (e.g., network controls).
- **Environmental Score**: Tailors the score to reflect the organization’s asset criticality and existing controls.
- **Example**:
  - A vulnerability on a non-critical system (Security Requirements: Low) may have a lower Environmental Score than on a critical server.

## CVSS Scoring Ranges
The CVSS v3.1 score (0.0–10.0) maps to severity levels:
- **0.0**: None
- **0.1–3.9**: Low
- **4.0–6.9**: Medium
- **7.0–8.9**: High
- **9.0–10.0**: Critical

## Calculating a CVSS Score
The CVSS score is calculated using a formula defined by FIRST, but for CySA+, you don’t need to memorize it. Instead, focus on understanding how metrics influence the score. Tools like the **CVSS Calculator** (available on FIRST.org) automate this process.

### Example Calculation
- **Vulnerability**: CVE-2025-1234 (Remote Code Execution in a web server).
- **Base Metrics**:
  - AV: Network (remote exploit)
  - AC: Low (easy to exploit)
  - PR: None (no privileges needed)
  - UI: None (no user interaction)
  - C: High (full data access)
  - I: High (data tampering possible)
  - A: High (service disruption)
  - **Base Score**: ~9.8 (Critical)
- **Temporal Metrics**:
  - E: Functional (public exploit available)
  - RL: Workaround (temporary mitigation)
  - RC: Confirmed (verified vulnerability)
  - **Temporal Score**: ~9.3 (slightly reduced due to workaround)
- **Environmental Metrics**:
  - Security Requirements: High (critical web server)
  - Modified Metrics: No network controls in place
  - **Environmental Score**: ~9.5 (remains critical due to asset importance)

### Tool Example
Use the FIRST CVSS Calculator or a tool like Nessus to generate scores:
```bash
# Nessus scan output includes CVSS scores
nessuscli scan run --policy "Web Server Scan" --targets webserver.local
```

## Applying CVSS in Vulnerability Management
1. **Prioritization**:
   - Focus on vulnerabilities with **High** or **Critical** scores (7.0–10.0).
   - Prioritize based on Environmental Scores for critical assets.
2. **Remediation Planning**:
   - Apply patches for vulnerabilities with official fixes (RL: Official Fix).
   - Deploy workarounds for unpatched issues (e.g., firewall rules).
   ```bash
   # Block a vulnerable port
   iptables -A INPUT -p tcp --dport 445 -j DROP
   ```
3. **Reporting**:
   - Use CVSS scores in reports to communicate risk to stakeholders.
   ```spl
   # Splunk query to report critical vulnerabilities
   index=vuln_data cvss_score>=9.0 | stats count by cve
   ```

## Tools for CVSS Scoring
- **Nessus**: Automatically calculates CVSS scores for scanned vulnerabilities.
- **Qualys**: Provides CVSS scores with prioritization recommendations.
- **Tenable.io**: Integrates CVSS with threat intelligence for risk assessment.
- **Splunk**: Visualizes CVSS scores in dashboards for reporting.
- **FIRST CVSS Calculator**: Free online tool for manual scoring.

## Best Practices for CVSS Scoring
1. **Understand Metrics**:
   - Know how Attack Vector, Impact, and Exploitability affect scores.
2. **Customize Environmental Scores**:
   - Adjust scores based on asset criticality and existing controls.
3. **Integrate Threat Intelligence**:
   - Use feeds (e.g., CISA, MITRE) to assess Exploit Code Maturity.
4. **Regularly Rescan**:
   - Verify remediation with follow-up scans to update CVSS scores.
5. **Communicate Clearly**:
   - Translate CVSS scores into business impact for non-technical stakeholders.

## Challenges in CVSS Scoring
- **Subjectivity**: Environmental Metrics depend on organizational context.
- **Dynamic Threats**: Scores may change as exploits become available.
- **False Positives**: Scanners may misjudge severity, requiring manual validation.
- **Limited Scope**: CVSS doesn’t account for chained vulnerabilities or business impact.

## Practical Example: Prioritizing a Vulnerability
Here’s a workflow for handling a vulnerability using CVSS:
1. **Scan and Identify**:
   - Run a Qualys scan to detect CVE-2025-1234 (CVSS Base Score: 9.8).
2. **Assess Context**:
   - Confirm the vulnerability affects a critical database server (Environmental Score: 9.5).
3. **Prioritize**:
   - Mark as Critical due to high score and asset importance.
4. **Remediate**:
   - Apply a patch:
     ```bash
     sudo yum update --security
     ```
   - Add a compensating control:
     ```bash
     iptables -A INPUT -p tcp --dport 3306 -j DROP
     ```
5. **Verify and Report**:
   - Rescan with Qualys to confirm remediation.
   - Report to management using a Splunk dashboard:
     ```spl
     index=vuln_data cve="CVE-2025-1234" status=remediated
     ```

## CySA+ Exam Tips
For the CompTIA CySA+ exam:
- Understand the CVSS v3.1 Base, Temporal, and Environmental Metrics.
- Know how to interpret severity levels (Low, Medium, High, Critical).
- Be familiar with tools like Nessus and Qualys for CVSS scoring.
- Explain how CVSS supports vulnerability prioritization and remediation.
- Practice analyzing CVSS scores in sample scan reports.

## Conclusion
CVSS scoring is a vital tool for assessing and prioritizing vulnerabilities, enabling cybersecurity analysts to focus on the most critical risks. By mastering Base, Temporal, and Environmental Metrics, and using tools like Nessus or Qualys, you’ll be well-prepared for the CySA+ exam and real-world vulnerability management. Keep practicing to become a confident cybersecurity professional.

Thanks for watching, students! Drop your questions in the YouTube comments, and don’t forget to like and subscribe for more CySA+ content. Stay analytical, and stay secure!