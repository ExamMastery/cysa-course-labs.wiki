# Eradication & Recovery | CySA+ System Restoration

## Introduction
Hello, students! Welcome to our deep dive into **Eradication and Recovery** for the CySA+ certification. In this YouTube video, we’ll explore how to eliminate threats from a compromised environment and restore systems to a secure, operational state. These are critical phases in the NIST incident response framework, and mastering them is essential for the CySA+ exam and real-world cybersecurity. Let’s get started!

## What are Eradication and Recovery?
- **Eradication**: The process of removing threats, such as malware, unauthorized accounts, or malicious configurations, from an affected system.
- **Recovery**: Restoring systems to normal operation while ensuring they are secure and resilient against future attacks.
These phases follow detection, analysis, and containment, ensuring the threat is fully neutralized and systems are back online.

### Why are Eradication and Recovery Important?
- **Eliminate Threats**: Removes all traces of an attacker to prevent re-infection.
- **Restore Operations**: Minimizes downtime and ensures business continuity.
- **Strengthen Defenses**: Implements lessons learned to prevent recurrence.

## Key Steps in Eradication
Eradication focuses on completely removing the threat from the environment. Here are key steps:

### 1. Identify and Remove Malicious Artifacts
- **Description**: Locate and delete malware, backdoors, or malicious scripts.
- **How It Works**:
  - Use endpoint detection and response (EDR) tools to identify malicious files.
  - Remove unauthorized processes, services, or scheduled tasks.
- **Example**:
  ```powershell
  # Remove a malicious scheduled task in Windows
  Unregister-ScheduledTask -TaskName "MaliciousTask" -Confirm:$false
  ```
- **Tools**: CrowdStrike, Malwarebytes, or Microsoft Defender.

### 2. Disable or Delete Compromised Accounts
- **Description**: Remove or reset unauthorized or compromised user accounts.
- **How It Works**:
  - Identify accounts used by attackers (e.g., via SIEM logs).
  - Disable accounts or reset credentials in Active Directory or cloud IAM.
- **Example**:
  ```powershell
  # Reset a compromised AD account password
  Set-ADAccountPassword -Identity "compromised_user" -Reset -NewPassword (ConvertTo-SecureString "NewP@ssw0rd!" -AsPlainText -Force)
  ```
- **Tools**: Azure AD, AWS IAM, Okta.

### 3. Patch Vulnerabilities
- **Description**: Apply software patches or updates to fix exploited vulnerabilities.
- **How It Works**:
  - Identify vulnerabilities using tools like Nessus or Qualys.
  - Update operating systems, applications, or firmware.
- **Example**:
  ```bash
  # Update a Linux system
  sudo apt-get update && sudo apt-get upgrade
  ```
- **Tools**: WSUS (Windows), yum (Linux), or cloud-native patch management.

### 4. Remove Malicious Configurations
- **Description**: Revert unauthorized changes to system or network settings.
- **How It Works**:
  - Check for modified firewall rules, registry entries, or IAM policies.
  - Restore configurations to a known good state.
- **Example**:
  ```bash
  # Remove unauthorized firewall rule
  iptables -D INPUT -s 203.0.113.10 -j ACCEPT
  ```
- **Tools**: Configuration management tools like Ansible or Chef.

## Key Steps in Recovery
Recovery focuses on restoring systems and ensuring they are secure. Here are key steps:

### 1. Restore Systems from Backups
- **Description**: Rebuild affected systems using clean backups.
- **How It Works**:
  - Verify backups are free of malware before restoration.
  - Reimage systems or restore data to a known good state.
- **Example**:
  ```bash
  # Restore a system from a backup in Linux
  rsync -a /backup/system_image /mnt/restore
  ```
- **Tools**: Veeam, Acronis, or cloud-native backup services (e.g., AWS Backup, Azure Backup).

### 2. Validate System Integrity
- **Description**: Ensure restored systems are free of threats and function correctly.
- **How It Works**:
  - Run antivirus scans and vulnerability assessments.
  - Test critical applications and services.
- **Example**:
  ```bash
  # Run a ClamAV scan on a restored system
  clamscan -r / --bell -i
  ```
- **Tools**: ClamAV, Nessus, or OpenVAS.

### 3. Strengthen Security Controls
- **Description**: Implement measures to prevent future incidents.
- **How It Works**:
  - Enable multi-factor authentication (MFA).
  - Harden systems by disabling unnecessary services or ports.
  - Update firewall and IDS/IPS rules.
- **Example**:
  ```bash
  # Enable MFA for an Azure AD user
  az ad user update --id user@domain.com --force-change-password-next-sign-in true
  ```
- **Tools**: Azure Security Center, AWS GuardDuty.

### 4. Monitor for Recurrence
- **Description**: Continuously monitor systems to detect any signs of re-infection.
- **How It Works**:
  - Deploy SIEM alerts for suspicious activity.
  - Monitor logs for anomalies post-recovery.
- **Example**:
  ```kql
  # Azure Sentinel query for suspicious logins
  SigninLogs | where ResultType != 0
  ```
- **Tools**: Splunk, Azure Sentinel, Elastic Stack.

## Tools for Eradication and Recovery
Here are tools commonly used for these phases:
- **EDR Solutions**: CrowdStrike, SentinelOne, or Microsoft Defender for threat removal.
- **Backup Tools**: Veeam, AWS Backup, or Azure Backup for system restoration.
- **SIEM Systems**: Splunk or Azure Sentinel for monitoring and validation.
- **Vulnerability Scanners**: Nessus or Qualys for identifying weaknesses.
- **Configuration Management**: Ansible, Puppet, or SCCM for system hardening.

## Best Practices for Eradication and Recovery
1. **Verify Threat Removal**: Confirm all malicious artifacts are gone before recovery.
2. **Use Trusted Backups**: Ensure backups are clean and tested regularly.
3. **Minimize Downtime**: Prioritize critical systems to restore business operations quickly.
4. **Document Everything**: Log all eradication and recovery actions for post-incident analysis.
5. **Conduct Post-Recovery Testing**: Validate functionality and security before returning systems to production.

## Challenges in Eradication and Recovery
- **Hidden Threats**: Persistent malware or backdoors may remain undetected.
- **Backup Integrity**: Compromised or outdated backups can reintroduce threats.
- **Cloud Environments**: Shared responsibility models limit control over cloud infrastructure.
- **Business Impact**: Recovery efforts may disrupt operations if not planned carefully.

## Practical Example: Eradicating Ransomware and Recovering Systems
Here’s a workflow for handling a ransomware incident:
1. **Identify Malicious Artifacts**:
   - Use CrowdStrike to locate ransomware executables and processes.
2. **Remove Threats**:
   ```powershell
   # Terminate a malicious process
   Stop-Process -Name "ransomware.exe" -Force
   ```
3. **Patch Vulnerabilities**:
   - Apply patches for exploited vulnerabilities (e.g., CVE-2021-34527 for PrintNightmare).
4. **Restore from Backup**:
   - Use Veeam to restore affected servers from a clean backup.
5. **Validate and Monitor**:
   - Run a Nessus scan to confirm no vulnerabilities remain.
   - Monitor with Azure Sentinel for signs of re-infection.
6. **Document Actions**: Record all steps, including timestamps and tools used, for reporting.

## CySA+ Exam Tips
For the CompTIA CySA+ exam:
- Understand the NIST incident response framework and where eradication and recovery fit.
- Know tools and techniques for removing threats and restoring systems.
- Be familiar with challenges like hidden threats and backup integrity.
- Explain how to validate recovery and prevent recurrence.
- Practice scenarios like ransomware eradication or system restoration.

## Conclusion
Eradication and recovery are critical for neutralizing threats and restoring secure operations. By mastering techniques like threat removal, system restoration, and security hardening, you’ll be well-prepared for the CySA+ exam and real-world incident response. Keep practicing these skills to become a confident cybersecurity analyst.

Thanks for watching, students! Drop your questions in the YouTube comments, and don’t forget to like and subscribe for more CySA+ content. Stay proactive, and stay secure!