# Malware Analysis Basics | CySA+ Static vs Dynamic Analysis

## Introduction
Hello, students! Welcome to our deep dive into **Malware Analysis Basics** for the CySA+ certification. In this YouTube video, we’ll explore the fundamentals of analyzing malware, focusing on the two primary approaches: **static analysis** and **dynamic analysis**. Understanding these techniques is crucial for identifying and mitigating malicious software, both for the CySA+ exam and real-world cybersecurity. Let’s get started!

## What is Malware Analysis?
Malware analysis is the process of examining malicious software to understand its behavior, purpose, and impact. It helps cybersecurity analysts identify threats, determine their capabilities, and develop effective countermeasures.

### Why is Malware Analysis Important?
- **Threat Identification**: Reveals what malware does (e.g., data theft, ransomware, or espionage).
- **Incident Response**: Guides containment, eradication, and recovery efforts.
- **Defense Improvement**: Informs signature creation and security hardening.

## Types of Malware Analysis
There are two main approaches to malware analysis: **static** and **dynamic**. Each has distinct methods, tools, and use cases.

### 1. Static Analysis
- **Definition**: Examining malware without executing it, typically by analyzing its code or structure.
- **Key Features**:
  - Reviews file properties, code, and strings without running the malware.
  - Identifies indicators like hashes, embedded URLs, or suspicious functions.
  - Safe, as it avoids executing malicious code.
- **Techniques**:
  - **File Inspection**: Check file metadata, headers, or hashes (e.g., MD5, SHA256).
  - **Disassembly**: Use tools to view assembly code or decompiled instructions.
  - **String Extraction**: Identify hardcoded strings like IP addresses or commands.
- **Example**:
  ```bash
  # Extract strings from a file using strings
  strings suspicious.exe
  ```
- **Tools**:
  - **PEiD**: Analyzes Windows PE files for packer or compiler signatures.
  - **Ghidra**: Open-source tool for reverse engineering and decompilation.
  - **Strings**: Extracts readable text from binaries.
  - **VirusTotal**: Scans files for known malicious signatures.
- **When to Use**: Early-stage analysis, when you need a quick understanding without execution risks.
- **Advantages**:
  - Safe, as no execution occurs.
  - Reveals code structure and potential indicators.
- **Challenges**:
  - Obfuscated or packed malware can be hard to analyze.
  - May miss runtime behaviors.

### 2. Dynamic Analysis
- **Definition**: Executing malware in a controlled environment to observe its behavior.
- **Key Features**:
  - Runs malware in a sandbox or virtual machine (VM) to monitor actions.
  - Captures runtime behaviors like network traffic, file changes, or registry modifications.
  - Requires a secure, isolated environment to prevent harm.
- **Techniques**:
  - **Sandboxing**: Run malware in a controlled environment to observe actions.
  - **Network Monitoring**: Capture traffic to identify C2 servers or data exfiltration.
  - **System Monitoring**: Track process creation, file access, or registry changes.
- **Example**:
  ```bash
  # Monitor network traffic with Wireshark during execution
  wireshark -i eth0 -k
  ```
- **Tools**:
  - **Cuckoo Sandbox**: Automated sandbox for malware execution and analysis.
  - **Wireshark**: Captures and analyzes network traffic.
  - **Process Monitor**: Tracks system changes on Windows (e.g., registry, file system).
  - **REMnux**: A Linux distribution for malware analysis.
- **When to Use**: When you need to understand runtime behavior or confirm static analysis findings.
- **Advantages**:
  - Reveals actual behavior, including runtime unpacking or network activity.
  - Captures dynamic interactions missed by static analysis.
- **Challenges**:
  - Requires a secure, isolated environment.
  - Malware may detect sandboxes and alter behavior.

## Comparing Static vs. Dynamic Analysis
| **Aspect**            | **Static Analysis**                     | **Dynamic Analysis**                    |
|-----------------------|-----------------------------------------|-----------------------------------------|
| **Execution**         | No execution                           | Executes malware in a sandbox           |
| **Safety**            | Safer, no risk of infection            | Riskier, requires isolation             |
| **Focus**             | Code, structure, and metadata          | Runtime behavior and system impact      |
| **Tools**             | Ghidra, Strings, VirusTotal            | Cuckoo Sandbox, Wireshark, Process Monitor |
| **Use Case**          | Initial assessment, signature creation  | Behavioral analysis, C2 detection       |
| **Challenges**        | Obfuscation, limited runtime insight    | Sandbox evasion, setup complexity       |

## Best Practices for Malware Analysis
1. **Use a Safe Environment**:
   - Perform analysis in an isolated VM or sandbox with no network access unless monitoring traffic.
   - Example: Use VirtualBox with a snapshot to revert changes.
2. **Start with Static Analysis**:
   - Check file hashes on VirusTotal or extract strings to identify indicators.
   - Example:
     ```bash
     sha256sum suspicious.exe
     ```
3. **Combine Both Approaches**:
   - Use static analysis to guide dynamic analysis (e.g., identify URLs to monitor).
   - Correlate findings for a complete picture.
4. **Preserve Evidence**:
   - Create forensic copies of malware samples to avoid altering originals.
5. **Document Findings**:
   - Record indicators (e.g., hashes, IPs) and behaviors for incident reports.

## Practical Example: Analyzing a Suspicious File
Here’s a workflow combining static and dynamic analysis:
1. **Static Analysis**:
   - Check the file’s hash on VirusTotal:
     ```bash
     sha256sum malware.exe
     ```
   - Extract strings to identify suspicious URLs or commands:
     ```bash
     strings malware.exe | grep http
     ```
   - Use Ghidra to inspect the code for malicious functions (e.g., `CreateRemoteThread`).
2. **Dynamic Analysis**:
   - Run the file in Cuckoo Sandbox to observe behavior.
   - Monitor network traffic with Wireshark:
     ```plaintext
     ip.dst == 203.0.113.10
     ```
   - Use Process Monitor to track file or registry changes.
3. **Correlate Findings**:
   - Match a URL from static analysis with C2 traffic in Wireshark.
   - Confirm malicious process creation in Cuckoo reports.
4. **Document**:
   - Record hash, IPs, and behaviors for the incident report.

## Challenges in Malware Analysis
- **Obfuscation**: Malware may use packers or encryption to hide code.
- **Anti-Analysis Techniques**: Malware may detect VMs or sandboxes and alter behavior.
- **Resource Constraints**: Dynamic analysis requires significant setup and compute resources.
- **Evolving Threats**: Polymorphic malware changes signatures, complicating detection.

## CySA+ Exam Tips
For the CompTIA CySA+ exam:
- Understand the differences between static and dynamic analysis.
- Know key tools like Ghidra, Wireshark, and Cuckoo Sandbox.
- Be familiar with artifacts like hashes, strings, and network traffic.
- Explain how malware analysis supports incident response.
- Practice analyzing sample files in a lab environment.

## Conclusion
Malware analysis, through static and dynamic approaches, is a cornerstone of cybersecurity. By mastering tools and techniques like Ghidra, Cuckoo Sandbox, and Wireshark, you can uncover the secrets of malicious software and strengthen your defenses. For the CySA+, focus on understanding both methods and their applications in incident response.

Thanks for watching, students! Drop your questions in the YouTube comments, and don’t forget to like and subscribe for more CySA+ content. Stay curious, and stay secure!