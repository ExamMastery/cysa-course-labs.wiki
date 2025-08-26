# IR Tabletop Exercises | CySA+ Scenario-Based Training

## Introduction
Hello, students! Welcome to our deep dive into **Incident Response Tabletop Exercises** for the CySA+ certification. In this YouTube video, we’ll explore how to conduct scenario-based training to prepare for real-world cybersecurity incidents. Tabletop exercises are a critical tool for testing and refining incident response (IR) plans, and they’re essential for the CySA+ exam and practical incident response. Let’s get started!

## What are IR Tabletop Exercises?
IR tabletop exercises are structured, discussion-based simulations where participants walk through a hypothetical cybersecurity incident. Teams role-play their responses, following the NIST incident response framework (Preparation, Detection & Analysis, Containment, Eradication, Recovery, Post-Incident Activity) to identify gaps, improve coordination, and enhance preparedness.

### Why are Tabletop Exercises Important?
- **Test IR Plans**: Validate the effectiveness of incident response processes.
- **Improve Team Coordination**: Foster collaboration across security, IT, and management.
- **Identify Gaps**: Uncover weaknesses in plans, tools, or communication.
- **Build Confidence**: Prepare teams for real incidents in a low-risk environment.

## Key Components of a Tabletop Exercise
A well-designed tabletop exercise includes the following elements:
- **Scenario**: A realistic incident narrative (e.g., ransomware, data breach).
- **Participants**: Key stakeholders (e.g., security analysts, IT staff, legal, management).
- **Facilitator**: Guides the exercise, presents the scenario, and prompts decisions.
- **Objectives**: Specific goals (e.g., test containment, improve communication).
- **Documentation**: Notes on decisions, gaps, and lessons learned.

## Designing an Effective Tabletop Exercise
Here’s how to create a CySA+-relevant tabletop exercise:

### 1. Define Objectives
- Examples:
  - Test the speed of detecting a phishing attack.
  - Evaluate containment strategies for ransomware.
  - Practice communication with leadership during a breach.

### 2. Develop a Realistic Scenario
- Create a narrative based on common threats (e.g., malware, insider threats).
- Include injects (new developments) to simulate evolving incidents.
- Example Scenario:
  ```markdown
  Scenario: Ransomware Attack
  - Date: 2025-08-22, 09:00 UTC
  - Initial Event: SIEM alert detects file encryption on 10 workstations.
  - Inject 1 (10:00 UTC): Users report locked files with ransom notes.
  - Inject 2 (11:00 UTC): Attacker exfiltrates data to a C2 server.
  - Inject 3 (12:00 UTC): Media reports the breach, escalating pressure.
  ```

### 3. Assign Roles
- **Security Team**: Analyzes logs, identifies indicators, and contains threats.
- **IT Team**: Restores systems, applies patches, and manages backups.
- **Management**: Approves actions, communicates with stakeholders.
- **Legal/PR**: Handles compliance and public messaging.

### 4. Use Tools and Artifacts
- Simulate real-world tools and data:
  - **SIEM Logs**: Splunk or Azure Sentinel alerts for detection.
  - **Network Traffic**: Wireshark PCAPs showing C2 communication.
  - **System Artifacts**: Event logs or file metadata for analysis.
- Example:
  ```bash
  # Simulate a Splunk query for suspicious logins
  index=security sourcetype=win_event_log EventCode=4624 | stats count by src_ip
  ```

### 5. Facilitate the Exercise
- Present the scenario and injects in stages.
- Prompt participants to discuss actions (e.g., “How do you contain the ransomware?”).
- Encourage collaboration and decision-making under time pressure.

### 6. Document and Debrief
- Record decisions, challenges, and outcomes.
- Conduct a lessons learned session to identify improvements.
- Example:
  ```markdown
  Lessons Learned:
  - Strength: Quick detection via SIEM (within 10 minutes).
  - Weakness: Lack of backup testing delayed recovery.
  - Action Item: Schedule monthly backup validation.
  ```

## Sample Tabletop Exercise: Phishing Attack
Here’s a CySA+-aligned exercise to practice incident response.

### Scenario
- **Date/Time**: 2025-08-22, 08:30 UTC
- **Initial Event**: A user reports a suspicious email that led to a credential theft.
- **Details**:
  - SIEM alert: Failed login attempts (Event ID 4625) from an unknown IP.
  - Inject 1 (09:00 UTC): Compromised account accesses an S3 bucket (AWS CloudTrail).
  - Inject 2 (10:00 UTC): Data exfiltration detected via VPC Flow Logs.
  - Inject 3 (11:00 UTC): Legal team raises concerns about GDPR compliance.

### Objectives
- Test detection and containment of a phishing-based breach.
- Practice coordination between security, IT, and legal teams.
- Evaluate communication with external stakeholders.

### Workflow
1. **Detection and Analysis**:
   - Security team queries SIEM for suspicious logins:
     ```kql
     SigninLogs | where ResultType != 0 | summarize count() by SourceIP
     ```
   - Identify compromised account and malicious IP.
2. **Containment**:
   - Disable the compromised account:
     ```powershell
     Disable-ADAccount -Identity "compromised_user"
     ```
   - Block the malicious IP:
     ```bash
     iptables -A INPUT -s 203.0.113.10 -j DROP
     ```
3. **Eradication**:
   - Remove malicious email from Exchange:
     ```powershell
     Search-Mailbox -Identity "user@domain.com" -SearchQuery "from:attacker.com" -DeleteContent
     ```
4. **Recovery**:
   - Reset credentials and restore access.
   - Verify backups are clean before restoration.
5. **Post-Incident**:
   - Document timeline and actions.
   - Conduct lessons learned to improve email filtering.

### Debrief
- **Strengths**: Quick user reporting and SIEM detection.
- **Weaknesses**: Delayed containment due to unclear escalation procedures.
- **Improvements**:
  - Update phishing filters in Defender for Office 365.
  - Train staff on recognizing phishing emails.

## Best Practices for Tabletop Exercises
1. **Keep Scenarios Realistic**:
   - Base scenarios on common threats like ransomware, phishing, or insider attacks.
2. **Engage All Stakeholders**:
   - Include IT, security, legal, and management for diverse perspectives.
3. **Use Real Tools**:
   - Simulate SIEM queries, firewall rules, or EDR actions to mirror real workflows.
4. **Incorporate Injects**:
   - Add unexpected developments to test adaptability.
5. **Document Everything**:
   - Record decisions and gaps for post-exercise analysis.
6. **Follow Up**:
   - Implement improvements identified during the debrief.

## Challenges in Tabletop Exercises
- **Lack of Engagement**: Participants may not take the exercise seriously.
- **Time Constraints**: Balancing thoroughness with time limits.
- **Complexity**: Overly complex scenarios can overwhelm participants.
- **Resource Limitations**: Small teams may lack staff or tools for realistic simulations.

## CySA+ Exam Tips
For the CompTIA CySA+ exam:
- Understand the NIST incident response framework and how tabletop exercises test each phase.
- Know how to design scenarios with realistic threats and injects.
- Be familiar with tools like Splunk, Wireshark, or EDR solutions used in exercises.
- Explain how tabletop exercises identify gaps and improve IR plans.
- Practice facilitating or participating in a sample exercise.

## Conclusion
IR tabletop exercises are a powerful way to prepare for cybersecurity incidents, test response plans, and build team confidence. By designing realistic scenarios and using tools like SIEMs or firewalls, you’ll be ready for the CySA+ exam and real-world challenges. Keep practicing these skills to become a skilled incident responder.

Thanks for watching, students! Drop your questions in the YouTube comments, and don’t forget to like and subscribe for more CySA+ content. Stay prepared, and stay secure!