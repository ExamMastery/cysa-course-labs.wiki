# Host-Based Analysis Fundamentals
## CySA+ System Monitoring

---

## Learning Objectives

By the end of this session, students will be able to
- Understand the fundamentals of host-based security monitoring
- Analyze system logs and artifacts for security incidents
- Implement effective host monitoring strategies
- Identify indicators of compromise (IOCs) on endpoints
- Configure and tune host-based detection systems
- Perform forensic analysis of compromised systems

---

## What is Host-Based Analysis

Host-Based Analysis is the process of examining individual computer systems (endpoints) to detect security incidents, analyze system behavior, and identify potential threats or compromises.

### Key Components
- System logs and event data
- File system analysis
- Process and service monitoring
- Registry analysis (Windows)
- Memory analysis
- Network connections and communications

### Why Host-Based Analysis Matters
- Provides detailed visibility into endpoint activities
- Detects threats that may bypass network security controls
- Enables forensic investigation of security incidents
- Supports compliance and audit requirements
- Facilitates incident response and remediation

---

## Host-Based vs Network-Based Analysis

 Aspect  Host-Based  Network-Based 
-----------------------------------------------
 Scope  Individual systems  Network traffic flows 
 Visibility  Detailed system activities  Communication patterns 
 Detection  Process, file, registry changes  Network anomalies, signatures 
 Response  System-level actions  Network-level blocking 
 Blind Spots  Encrypted network traffic  Internal system activities 
 Scalability  Agent per endpoint  Centralized monitoring points 

---

## Types of Host-Based Monitoring

### 1. Host-Based Intrusion Detection Systems (HIDS)
- Monitor system activities in real-time
- Detect unauthorized changes and suspicious behavior
- Examples OSSEC, Samhain, Tripwire

### 2. Endpoint Detection and Response (EDR)
- Advanced threat detection and response capabilities
- Behavioral analysis and threat hunting features
- Examples CrowdStrike Falcon, Carbon Black, SentinelOne

### 3. Host-Based Intrusion Prevention Systems (HIPS)
- Proactive blocking of malicious activities
- Real-time protection against threats
- Integration with antivirus and anti-malware solutions

### 4. System Activity Monitoring
- Comprehensive logging of system events
- Performance monitoring and baseline establishment
- Custom monitoring solutions and scripts

---

## Key Data Sources for Host Analysis

### System Event Logs
Windows Event Logs
- Security Log (Event ID 4624, 4625, 4648, etc.)
- System Log (Service startsstops, system errors)
- Application Log (Application-specific events)
- Setup Log (Installation and update events)

Linux System Logs
- varlogauth.log (Authentication events)
- varlogsyslog (General system messages)
- varlogsecure (Security-related events)
- varlogmessages (General system information)

### File System Monitoring
- File creation, modification, and deletion
- Permission changes and ownership modifications
- Directory structure changes
- Hash verification and integrity checking

### Process and Service Monitoring
- Process creation and termination
- Command line arguments and execution paths
- Service installations and modifications
- Scheduled task and cron job activities

### Registry Monitoring (Windows)
- Registry key and value modifications
- Autorun location changes
- Software installation artifacts
- System configuration changes

### Network Activity
- Network connections and listening ports
- DNS queries and resolutions
- HTTPHTTPS traffic patterns
- File transfers and data exfiltration indicators

---

## Critical Windows Event IDs for Security Analysis

### Authentication Events
- 4624 Successful logon
- 4625 Failed logon attempt
- 4648 Logon using explicit credentials
- 4672 Special privileges assigned to new logon
- 4634 Account logoff

### Account Management
- 4720 User account created
- 4722 User account enabled
- 4724 Password reset attempt
- 4728 Member added to security-enabled global group
- 4732 Member added to security-enabled local group

### System Events
- 4688 New process created
- 4689 Process terminated
- 4697 Service installed
- 7045 Service installed (System Log)

### Object Access
- 4656 Handle to object requested
- 4658 Handle to object closed
- 4663 Object access attempted
- 4698 Scheduled task created

---

## Linux Log Analysis Fundamentals

### Authentication Logs
```bash
# Failed SSH login attempts
grep Failed password varlogauth.log

# Successful SSH logins
grep Accepted password varlogauth.log

# Sudo command usage
grep sudo varlogauth.log
```

### System Activity Monitoring
```bash
# Recent user logins
last -n 20

# Currently logged in users
w

# Command history analysis
history  grep -E (wgetcurlncnetcat)
```

### Process and Network Monitoring
```bash
# Active network connections
netstat -tulpn

# Running processes
ps aux --forest

# Recent file modifications
find etc -type f -mtime -1
```

---

## Indicators of Compromise (IOCs)

### File System IOCs
- Unusual file locations Executables in temp directories
- Suspicious file names Random character strings, system file impersonation
- File hash matches Known malware signatures
- Timestamp anomalies Files with future dates or inconsistent timestamps
- Permission changes Unexpected file permission modifications

### Process IOCs
- Unknown processes Executables not part of normal operations
- Process hollowing Legitimate processes with suspicious memory content
- Command line anomalies Unusual parameters or encoded commands
- Parent-child relationships Unexpected process spawning patterns
- High resource usage Processes consuming excessive CPU or memory

### Network IOCs
- Unusual outbound connections Connections to suspicious IP addresses
- Beaconing behavior Regular communication patterns to external hosts
- Data exfiltration patterns Large data transfers to external destinations
- DNS anomalies Queries to suspicious or newly registered domains
- Port scanning activity Systematic scanning of network resources

### Registry IOCs (Windows)
- Autorun modifications Changes to startup locations
- Service installations New or modified system services
- Browser hijacking Changes to browser settings and home pages
- System configuration changes Modifications to security settings

---

## Host-Based Analysis Methodology

### Phase 1 Initial Assessment
1. Scope definition Identify systems and timeframes to analyze
2. Data collection Gather relevant logs, artifacts, and system information
3. Timeline creation Establish chronological sequence of events
4. Baseline comparison Compare current state to known good baselines

### Phase 2 Artifact Analysis
1. Log correlation Cross-reference events across multiple log sources
2. IOC identification Search for known indicators of compromise
3. Anomaly detection Identify deviations from normal behavior patterns
4. Evidence preservation Document and preserve critical findings

### Phase 3 Impact Assessment
1. Compromise scope Determine extent of system compromise
2. Data integrity Assess potential data modification or theft
3. System functionality Evaluate impact on system operations
4. Lateral movement Identify potential spread to other systems

### Phase 4 Remediation Planning
1. Threat containment Isolate affected systems
2. Evidence collection Preserve forensic evidence
3. Recovery planning Develop system restoration procedures
4. Lessons learned Document findings and improve defenses

---

## Host-Based Monitoring Tools

### Open Source Solutions

OSSEC
- Host-based intrusion detection system
- Log analysis and file integrity monitoring
- Real-time alerting and automated response
- Multi-platform support (Windows, Linux, macOS)

Wazuh
- Security monitoring and compliance platform
- Built on OSSEC with enhanced features
- SIEM integration and threat intelligence
- Centralized management and reporting

Samhain
- File integrity monitoring system
- Host-based intrusion detection
- Centralized monitoring capabilities
- Strong cryptographic protection

### Commercial Solutions

Endpoint Detection and Response (EDR)
- CrowdStrike Falcon
- Carbon Black (VMware)
- SentinelOne
- Microsoft Defender for Endpoint

Security Information and Event Management (SIEM)
- Splunk Enterprise Security
- IBM QRadar
- ArcSight (Micro Focus)
- LogRhythm

---

## Log Management and Analysis

### Log Collection Strategies
- Centralized logging Forward logs to central collection point
- Real-time streaming Continuous log transmission and analysis
- Batch processing Periodic log collection and analysis
- Selective logging Focus on high-value security events

### Log Parsing and Normalization
```bash
# Example Parsing Windows Security Event Log
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624}  
Select-Object TimeCreated, Id, LevelDisplayName, Message

# Example Parsing Linux auth.log
awk 'sshd && Failed {print $1, $2, $3, $11, $13}' varlogauth.log
```

### Log Analysis Best Practices
- Time synchronization Ensure accurate timestamps across systems
- Log retention Maintain appropriate retention periods
- Data integrity Protect logs from unauthorized modification
- Search optimization Index logs for efficient querying

---

## Memory Analysis Fundamentals

### Memory Acquisition
- Live memory capture Acquiring memory from running systems
- Physical memory dumps Complete system memory snapshots
- Virtual memory analysis Examining swap files and page files
- Cloud instance memory Special considerations for virtualized environments

### Memory Analysis Techniques
```bash
# Example using Volatility framework
volatility -f memory.dmp --profile=Win10x64 pslist
volatility -f memory.dmp --profile=Win10x64 netscan
volatility -f memory.dmp --profile=Win10x64 malfind
```

### Key Memory Artifacts
- Process lists Running and terminated processes
- Network connections Active and recent network activity
- Loaded modules DLLs and kernel modules
- Registry data System configuration information

---

## File System Analysis

### File Metadata Analysis
- MAC times Modified, Accessed, Changed timestamps
- File attributes Hidden, system, read-only flags
- Ownership information User and group ownership
- Digital signatures Code signing verification

### File Content Analysis
```bash
# File hash calculation
sha256sum suspicious_file.exe
md5sum suspicious_file.exe

# File type identification
file suspicious_file.exe
hexdump -C suspicious_file.exe  head

# String extraction
strings suspicious_file.exe  grep -E (httpftp.exe.dll)
```

### Deleted File Recovery
- Unallocated space analysis Recovering deleted file remnants
- File carving Extracting files based on headerfooter signatures
- Journal analysis Examining file system journals for deleted entries
- Recycle bin analysis Windows recycle bin examination

---

## Process Analysis and Behavioral Monitoring

### Process Tree Analysis
```bash
# Windows Process tree with parent-child relationships
wmic process get processid,parentprocessid,commandline

# Linux Process tree visualization
pstree -p

# PowerShell Detailed process information
Get-Process  Select-Object Name, Id, ParentProcessId, StartTime, Path
```

### Suspicious Process Indicators
- Unusual parent processes cmd.exe spawned by winword.exe
- Process masquerading svchost.exe running from wrong location
- Injection techniques Legitimate processes with suspicious memory
- Living off the land Abuse of legitimate system tools

### Dynamic Analysis Techniques
- System call monitoring Tracking system API calls
- File system monitoring Real-time file access tracking
- Registry monitoring Live registry modification detection
- Network activity tracking Process-level network connections

---

## Configuration Management and Baselines

### Baseline Establishment
1. System inventory Document installed software and services
2. Configuration capture Record current system settings
3. Service mapping Identify running services and their purposes
4. User account audit Document legitimate user accounts
5. Network configuration Record network settings and connections

### Change Management
- Authorized changes Track planned system modifications
- Configuration drift Monitor unauthorized configuration changes
- Vulnerability management Track patch levels and security updates
- Compliance monitoring Ensure adherence to security policies

### Baseline Monitoring Tools
```bash
# File integrity monitoring
tripwire --check
samhain -t check

# Windows system configuration
systeminfo
wmic product get name,version
net user

# Linux system information
uname -a
dpkg -l
rpm -qa
```

---

## Incident Response Integration

### Evidence Collection
- Volatile data capture Memory, network connections, running processes
- Non-volatile data File systems, logs, registry data
- Chain of custody Proper evidence handling procedures
- Documentation Detailed records of collection activities

### Live Response Procedures
1. System assessment Determine if system should remain online
2. Data preservation Capture volatile information first
3. Evidence collection Systematic gathering of relevant artifacts
4. System isolation Network isolation while preserving evidence
5. Forensic imaging Create bit-for-bit system copies

### Forensic Analysis Workflow
1. Image verification Confirm integrity of forensic images
2. Timeline analysis Create comprehensive event timelines
3. Artifact correlation Link evidence across multiple sources
4. Hypothesis testing Develop and test theories about incidents
5. Report generation Document findings and conclusions

---

## Advanced Analysis Techniques

### Threat Hunting
- Hypothesis-driven hunting Proactive search for specific threats
- IOC-based hunting Searching for known compromise indicators
- Behavioral analysis Identifying anomalous system behaviors
- Attribution analysis Linking activities to threat actors

### Machine Learning Applications
- Anomaly detection Automated identification of unusual patterns
- Classification Categorizing events as benign or malicious
- Predictive analysis Forecasting potential security incidents
- Pattern recognition Identifying complex attack patterns

### Threat Intelligence Integration
- IOC feeds Automated threat indicator consumption
- Attribution data Linking activities to known threat groups
- TTPs mapping Matching observed tactics to known adversaries
- Contextual analysis Understanding threat landscape relevance

---

## Performance and Scalability Considerations

### System Impact Management
- Resource monitoring Track CPU, memory, and disk usage
- Performance baselines Establish normal system performance levels
- Agent optimization Configure monitoring tools efficiently
- Data filtering Focus collection on high-value events

### Scalability Strategies
- Distributed monitoring Deploy monitoring across multiple systems
- Load balancing Distribute analysis workload
- Data prioritization Focus resources on critical systems
- Automated analysis Implement automated triage and analysis

### Storage and Retention
- Log compression Reduce storage requirements
- Tiered storage Move older data to cheaper storage
- Retention policies Define appropriate data retention periods
- Archive management Long-term storage of historical data

---

## Compliance and Legal Considerations

### Regulatory Requirements
- PCI DSS File integrity monitoring and log analysis
- HIPAA Audit controls and information access management
- SOX IT controls and change management
- GDPR Data protection and breach notification

### Legal Preservation
- Evidence admissibility Ensure forensic procedures meet legal standards
- Chain of custody Maintain detailed evidence handling records
- Data privacy Respect privacy laws during analysis
- Disclosure requirements Understand breach notification obligations

---

## Hands-On Lab Exercises

### Lab 1 Windows Event Log Analysis
Objective Analyze Windows Security Event Log for authentication anomalies
Tasks
- Extract and analyze logon events (Event ID 4624, 4625)
- Identify failed authentication patterns
- Correlate events across multiple log sources
- Create timeline of suspicious activities

### Lab 2 Linux System Monitoring
Objective Implement comprehensive Linux system monitoring
Tasks
- Configure rsyslog for centralized logging
- Analyze authentication logs for security events
- Monitor file system changes using auditd
- Create custom monitoring scripts

### Lab 3 Process and Memory Analysis
Objective Analyze system processes and memory for indicators of compromise
Tasks
- Capture and analyze process information
- Identify suspicious process behaviors
- Perform basic memory analysis
- Document findings and recommendations

### Lab 4 File System Forensics
Objective Conduct file system analysis for incident response
Tasks
- Analyze file metadata and timestamps
- Recover deleted files and artifacts
- Identify file system anomalies
- Create forensic timeline of file system events

---

## Common Analysis Scenarios

### Malware Infection Analysis
1. Initial detection Unusual process or network activity
2. Scope assessment Identify affected systems and data
3. Artifact collection Gather malware samples and logs
4. Behavioral analysis Understand malware functionality
5. Remediation Remove infection and prevent reoccurrence

### Insider Threat Investigation
1. Suspicious activity identification Unusual user behavior patterns
2. Data access analysis Review file and system access logs
3. Communication monitoring Analyze email and messaging logs
4. Timeline construction Map user activities over time
5. Risk assessment Evaluate potential damage and exposure

### Advanced Persistent Threat (APT) Analysis
1. Initial compromise detection Identify entry vector
2. Lateral movement tracking Map threat actor progression
3. Persistence mechanism identification Find maintaining access methods
4. Data exfiltration analysis Identify compromised information
5. Attribution assessment Link activities to known threat groups

---

## Best Practices and Recommendations

### Monitoring Strategy
- Risk-based approach Focus monitoring on high-value assets
- Layered defense Implement multiple monitoring techniques
- Continuous improvement Regularly update detection capabilities
- Threat intelligence integration Incorporate external threat data

### Analysis Methodology
- Systematic approach Follow consistent analysis procedures
- Documentation standards Maintain detailed investigation records
- Quality assurance Validate findings and conclusions
- Knowledge sharing Share lessons learned across teams

### Tool Selection and Implementation
- Requirements assessment Define monitoring requirements clearly
- Solution evaluation Compare tools based on specific needs
- Pilot testing Test solutions before full deployment
- Training and support Ensure adequate staff training

---

## Troubleshooting Common Issues

### High False Positive Rates
Symptoms Excessive alerts from monitoring systems
Solutions
- Refine detection rules and thresholds
- Implement baseline-aware monitoring
- Add context to alert generation
- Improve analyst training and procedures

### Performance Impact
Symptoms System slowdown due to monitoring overhead
Solutions
- Optimize monitoring agent configurations
- Implement selective monitoring strategies
- Upgrade system resources if necessary
- Use efficient data collection methods

### Data Volume Management
Symptoms Overwhelming amounts of log data
Solutions
- Implement data filtering and prioritization
- Use automated analysis and triage tools
- Establish clear data retention policies
- Consider cloud-based analysis platforms

---

## Career Development and Certification

### Relevant Certifications
- CompTIA CySA+ Cybersecurity Analyst certification
- GCIH GIAC Certified Incident Handler
- GCFA GIAC Certified Forensic Analyst
- GNFA GIAC Network Forensic Analyst

### Skill Development Areas
- Digital forensics Advanced forensic analysis techniques
- Threat hunting Proactive threat detection methodologies
- Malware analysis Reverse engineering and dynamic analysis
- Programming Scripting and automation for analysis tasks

### Professional Resources
- SANS training courses Specialized security training
- Professional organizations (ISC)², ISACA, ISSA
- Industry conferences RSA, Black Hat, DEF CON
- Online communities Reddit, Stack Overflow, security blogs

---

## Review Questions

1. What are the key differences between host-based and network-based analysis approaches
2. Which Windows Event IDs are most critical for security analysis and why
3. How should you establish and maintain system baselines for effective monitoring
4. What are the primary indicators of compromise you should look for during host analysis
5. Describe the proper methodology for conducting host-based incident response.
6. How do EDR solutions differ from traditional HIDS implementations
7. What are the key considerations for implementing scalable host monitoring
8. How should you integrate threat intelligence into host-based analysis workflows

---

## Additional Resources

### Documentation and Standards
- NIST Special Publication 800-61 Computer Security Incident Handling Guide
- NIST Special Publication 800-86 Guide to Integrating Forensic Techniques
- ISOIEC 27035 Information Security Incident Management

### Tools and Software
- Volatility Framework Open-source memory analysis toolkit
- Autopsy Digital forensics platform
- YARA Pattern matching engine for malware research
- Sysinternals Suite Windows system analysis utilities

### Training and Education
- SANS FOR500 Windows Forensic Analysis
- SANS FOR508 Advanced Digital Forensics and Incident Response
- Cybrary Free cybersecurity training courses
- Pluralsight Technology skills development platform

---

## Conclusion

Host-based analysis forms the foundation of effective cybersecurity operations, providing the detailed visibility needed to detect, investigate, and respond to security incidents. Through this course, you've gained comprehensive knowledge of host monitoring techniques, analysis methodologies, and practical skills for implementing effective endpoint security programs.

### Key Takeaways

Essential host analysis capabilities include
- Systematic log analysis and event correlation across multiple data sources
- Recognition and investigation of compromise indicators on endpoints
- Implementation of effective monitoring strategies that balance security and performance
- Integration of host-based data with broader security operations and incident response
- Understanding of forensic techniques for detailed incident investigation

Critical success factors
- Comprehensive monitoring across all critical system components and activities
- Baseline establishment to enable effective anomaly detection and change management
- Efficient analysis workflows that prioritize high-impact security events
- Continuous improvement of detection capabilities based on emerging threats
- Integration with threat intelligence and broader security ecosystem tools

### Moving Forward

The skills developed in this course provide the foundation for advanced cybersecurity roles including incident response, digital forensics, and threat hunting. As cyber threats continue to evolve in complexity and sophistication, the ability to perform detailed host-based analysis becomes increasingly valuable.

Next steps in your professional development should include
- Hands-on experience with multiple host monitoring and analysis platforms
- Advanced training in digital forensics and malware analysis techniques
- Development of custom analysis scripts and automation capabilities
- Specialization in specific areas such as threat hunting or incident response
- Staying current with emerging attack techniques and defense methodologies

The combination of technical skills, analytical thinking, and practical experience gained through host-based analysis will serve as a strong foundation for a successful cybersecurity career. Remember that effective analysis requires both technical proficiency and the ability to think like an attacker, understanding how systems can be compromised and how evidence of those compromises manifests in host-based artifacts.