# Timeline Analysis | CySA+ Event Reconstruction

## Introduction
Hello, students! Welcome to our deep dive into **Timeline Analysis** for the CySA+ certification. In this YouTube video, we’ll explore how to reconstruct security incidents by creating a chronological timeline of events. Timeline analysis is a critical skill for understanding what happened during a cyberattack, and it’s essential for the CySA+ exam and real-world incident response. Let’s dive in!

## What is Timeline Analysis?
Timeline analysis is the process of collecting, organizing, and analyzing time-stamped data to reconstruct the sequence of events in a security incident. It helps investigators understand the who, what, when, where, and how of an attack, from initial compromise to exfiltration or damage.

### Why is Timeline Analysis Important?
- **Incident Reconstruction**: Establishes the order of events to identify the attack’s scope and impact.
- **Evidence Correlation**: Combines data from multiple sources (e.g., logs, memory, network) for a complete picture.
- **Legal and Reporting**: Provides a defensible timeline for investigations or legal proceedings.

## Key Concepts in Timeline Analysis
Let’s cover some foundational concepts:
- **Time-Stamped Artifacts**: Data with associated timestamps, such as logs, file metadata, or network packets.
- **Data Sources**: System logs, network captures, memory dumps, or forensic images.
- **Normalization**: Converting timestamps to a consistent format (e.g., UTC) for analysis.
- **Correlation**: Linking related events across sources to build a cohesive timeline.

## Common Data Sources for Timeline Analysis
Here are key sources to collect time-stamped data:
- **System Logs**:
  - Windows Event Logs (e.g., Security, System, Application).
  - Linux logs (e.g., `/var/log/syslog`, `/var/log/auth.log`).
- **Network Logs**:
  - Firewall logs, IDS/IPS alerts, or NetFlow data.
  - Packet captures (PCAPs) from tools like Wireshark.
- **File System Metadata**:
  - File creation, modification, and access times (MAC times).
- **Cloud Logs**:
  - AWS CloudTrail, Azure Activity Logs, or GCP Audit Logs.
- **Endpoint Data**:
  - Process execution logs, registry changes, or EDR alerts.
- **Memory Artifacts**:
  - Running processes, network connections, or loaded DLLs from memory dumps.

## Tools for Timeline Analysis
Here are popular tools for collecting and analyzing timeline data:

### 1. Plaso (Log2Timeline)
- **Overview**: An open-source tool for generating timelines from multiple data sources.
- **Key Features**:
  - Parses logs, file metadata, and forensic artifacts.
  - Outputs timelines in CSV or other formats for analysis.
- **Example Command**:
  ```bash
  log2timeline.py --log-sources /path/to/logs timeline_output.csv
  ```
- **Why Use It?**: Automates timeline creation from diverse sources.

### 2. Autopsy
- **Overview**: A GUI-based forensic tool with timeline analysis features.
- **Key Features**:
  - Visualizes file system and log events in a chronological view.
  - Supports Windows, Linux, and mobile artifacts.
- **Why Use It?**: User-friendly for beginners and integrates with other forensic tasks.

### 3. Wireshark
- **Overview**: A network protocol analyzer for analyzing PCAP timestamps.
- **Key Features**:
  - Filters and sorts packets by timestamp.
  - Reconstructs network sessions (e.g., TCP streams).
- **Example**: Filter packets by time range:
  ```plaintext
  frame.time >= "2025-08-22 10:00:00" and frame.time <= "2025-08-22 12:00:00"
  ```
- **Why Use It?**: Essential for network-based timeline analysis.

### 4. Splunk
- **Overview**: A SIEM platform for correlating and visualizing log data.
- **Key Features**:
  - Creates timelines using search queries.
  - Correlates events across systems, networks, and cloud.
- **Example Query**:
  ```spl
  index=security | timechart count by sourcetype
  ```
- **Why Use It?**: Powerful for large-scale log analysis.

### 5. Magnet AXIOM
- **Overview**: A commercial forensic tool with timeline visualization.
- **Key Features**:
  - Integrates system, network, and cloud artifacts.
  - Generates interactive timelines for investigations.
- **Why Use It?**: Streamlines analysis with a user-friendly interface.

## Steps for Effective Timeline Analysis
1. **Collect Data**:
   - Gather logs, PCAPs, memory dumps, and file system artifacts.
   - Use tools like FTK Imager or DumpIt for acquisition.
2. **Normalize Timestamps**:
   - Convert all timestamps to UTC to avoid confusion across time zones.
   - Example: Adjust Windows Event Log times to UTC using Plaso.
3. **Parse and Extract Artifacts**:
   - Use Plaso or Autopsy to extract time-stamped events from logs and files.
4. **Correlate Events**:
   - Link related events (e.g., a login followed by a file access) across sources.
   - Example: Match a suspicious login in Azure Activity Logs with a file download in CloudTrail.
5. **Visualize the Timeline**:
   - Use tools like Splunk or Magnet AXIOM to create a visual timeline.
   - Highlight key events like initial compromise or data exfiltration.
6. **Document Findings**:
   - Record the timeline with timestamps, sources, and descriptions for reporting.

## Key Artifacts to Include in a Timeline
Focus on these artifacts to reconstruct an incident:
- **Authentication Events**: Logins, failed attempts, or account changes (e.g., Windows Event ID 4624).
- **File Access**: Creation, modification, or deletion of files (e.g., MAC times).
- **Network Activity**: DNS queries, connections to C2 servers, or data transfers.
- **Process Execution**: Malicious processes or scripts launched (e.g., from EDR logs).
- **System Changes**: Registry modifications, new services, or scheduled tasks.

## Best Practices for Timeline Analysis
1. **Use Multiple Sources**: Combine system, network, and cloud data for a complete picture.
2. **Preserve Original Data**: Work on copies of logs or images to maintain evidence integrity.
3. **Account for Time Skew**: Verify system clocks are synchronized (e.g., via NTP).
4. **Focus on Key Events**: Prioritize artifacts related to the attack (e.g., initial access, lateral movement).
5. **Automate Where Possible**: Use tools like Plaso to handle large datasets efficiently.

## Challenges in Timeline Analysis
- **Data Volume**: Large environments generate massive amounts of logs, requiring filtering.
- **Time Synchronization**: Inconsistent system clocks can skew timelines.
- **Incomplete Data**: Missing logs or deleted artifacts can create gaps.
- **Cloud Environments**: Limited access to low-level data complicates cloud-based timelines.

## Practical Example: Reconstructing a Data Breach
Here’s a workflow for timeline analysis of a suspected data breach:
1. **Collect Data**:
   - Gather Windows Event Logs, AWS CloudTrail logs, and PCAPs.
   - Use Plaso to parse logs:
     ```bash
     log2timeline.py --log-sources /path/to/logs breach_timeline.csv
     ```
2. **Identify Key Events**:
   - Find a suspicious login (Event ID 4624) in Windows Security Logs.
   - Correlate with a CloudTrail event showing S3 bucket access.
3. **Analyze Network Traffic**:
   - Use Wireshark to filter for data exfiltration:
     ```plaintext
     ip.dst == 203.0.113.10 and http
     ```
4. **Build the Timeline**:
   - Example: 
     - 2025-08-22 10:15:32 UTC: Failed login attempt (Event ID 4625).
     - 2025-08-22 10:16:05 UTC: Successful login (Event ID 4624).
     - 2025-08-22 10:17:12 UTC: S3 bucket access (CloudTrail).
     - 2025-08-22 10:18:20 UTC: Data transfer to external IP (PCAP).
5. **Visualize and Report**:
   - Import the timeline into Splunk for visualization.
   - Document findings for the incident report.

## CySA+ Exam Tips
For the CompTIA CySA+ exam:
- Understand the role of timeline analysis in the NIST incident response framework.
- Know tools like Plaso, Wireshark, and Splunk for parsing and visualizing data.
- Be familiar with key artifacts like authentication events and file metadata.
- Explain how to correlate events across multiple sources.
- Practice building timelines from sample logs or PCAPs.

## Conclusion
Timeline analysis is a powerful technique for reconstructing security incidents and understanding attacker behavior. By mastering tools like Plaso, Wireshark, and Splunk, and focusing on key artifacts, you’ll be well-equipped for the CySA+ exam and real-world investigations. Keep practicing to become a confident incident responder.

Thanks for watching, students! Drop your questions in the YouTube comments, and don’t forget to like and subscribe for more CySA+ content. Stay thorough, and stay secure!