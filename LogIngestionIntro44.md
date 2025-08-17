# Digital Forensics Basics
## CySA+ Evidence Collection & Chain of Custody

---

## Learning Objectives

By the end of this module, you will be able to
- Understand the principles and phases of digital forensics
- Apply proper evidence collection techniques and procedures
- Maintain chain of custody for digital evidence
- Identify and preserve various types of digital evidence
- Follow legal and regulatory requirements for evidence handling
- Use appropriate forensic tools and methodologies

---

## What is Digital Forensics

Definition The process of identifying, preserving, analyzing, and presenting digital evidence in a manner that is legally acceptable.

### Key Principles
- Preservation Maintain evidence integrity without alteration
- Identification Locate and document all potential evidence sources
- Analysis Extract meaningful information from digital evidence
- Documentation Record all actions and findings thoroughly
- Presentation Communicate findings clearly and professionally

### Forensics vs. Incident Response
 Digital Forensics  Incident Response 
--------------------------------------------
 Evidence preservation focus  Rapid containment focus 
 Legal admissibility required  Business continuity priority 
 Detailed documentation  Quick resolution 
 Post-incident analysis  Real-time response 
 Court-ready procedures  Operational procedures 

---

## Legal Framework and Standards

### Federal Rules of Evidence (FRE)
- Rule 401 Relevance of evidence
- Rule 403 Exclusion of relevant evidence
- Rule 702 Expert witness testimony
- Rule 901 Authentication requirements
- Rule 1001-1008 Best evidence rule (originals vs. copies)

### Key Legal Concepts
- Admissibility Evidence must be legally acceptable in court
- Authentication Proof that evidence is what it claims to be
- Best Evidence Rule Original documents preferred over copies
- Hearsay Out-of-court statements offered for truth of matter
- Chain of Custody Documented control of evidence from collection to disposal

### Standards and Frameworks
- NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response
- ISOIEC 27037 Guidelines for identification, collection, and preservation
- RFC 3227 Guidelines for Evidence Collection and Archiving
- ACPO Principles Association of Chief Police Officers digital evidence principles

---

## Types of Digital Evidence

### Volatile Evidence (Lost when power removed)
- System Memory (RAM) Running processes, network connections, encryption keys
- CPU Registers Processor state information
- Cache Memory Recently accessed data
- Network State Active connections and routing tables
- SwapPage Files Virtual memory on disk

### Non-Volatile Evidence (Persistent storage)
- Hard Drives Files, deleted data, slack space, unallocated space
- Solid State Drives Flash memory with wear leveling and TRIM commands
- Removable Media USB drives, SD cards, optical disks
- Mobile Devices Smartphones, tablets, wearables
- Network Appliances Routers, switches, firewalls, IDSIPS

### Semi-Volatile Evidence (Survives reboot but may change)
- System Logs Event logs, application logs, security logs
- Registry Data Windows system configuration
- Temporary Files Browser cache, application temporary data
- Print Spooler Recently printed documents
- Hibernation Files System state saved to disk

---

## Order of Volatility

Critical Rule Collect evidence in order of volatility - most volatile first!

### RFC 3227 Order of Volatility
1. CPU Registers and Cache
2. Routing Tables, ARP Cache, Process Tables
3. Memory (RAM)
4. Temporary File Systems
5. Disk Storage
6. Remote Logging Data
7. Physical Configuration and Network Topology
8. Archival Media and Backups

### Practical Collection Sequence
1. Network connections and open ports
2. Running processes and services
3. System memory dump
4. System registry and configuration
5. File system metadata
6. File system content
7. Swap files and hibernation files
8. System and application logs

---

## Digital Forensics Process

### Phase 1 Identification
- Incident Assessment Determine scope and type of investigation
- Evidence Identification Locate potential sources of digital evidence
- Legal Authorization Obtain proper warrants, consents, or authority
- Resource Planning Determine tools, personnel, and timeline needed
- Risk Assessment Evaluate potential evidence loss or contamination

### Phase 2 Preservation
- Scene Securing Control access to evidence sources
- Live System Analysis Collect volatile evidence before shutdown
- Imaging Create bit-for-bit copies of storage devices
- Verification Confirm integrity using cryptographic hashes
- Documentation Record all preservation activities and decisions

### Phase 3 Collection
- Evidence Acquisition Obtain custody of physical devices and data
- Packaging Properly secure and label all evidence items
- Transportation Safely move evidence to analysis location
- Storage Maintain appropriate environmental conditions
- Chain of Custody Document all transfers and access

### Phase 4 Analysis
- Data Recovery Extract files from images and damaged media
- Timeline Construction Establish sequence of events
- Keyword Searching Find relevant terms and phrases
- Pattern Analysis Identify suspicious or malicious activities
- Correlation Connect evidence across multiple sources

### Phase 5 Presentation
- Report Writing Document findings and methodology
- Expert Testimony Present findings in legal proceedings
- Evidence Presentation Prepare exhibits and demonstrations
- Peer Review Validate analysis and conclusions
- Archive Preserve evidence and documentation for appeals

---

## Chain of Custody Fundamentals

### What is Chain of Custody
A documented chronological record that shows the custody, control, transfer, analysis, and disposition of evidence.

### Why Chain of Custody Matters
- Legal Requirement Necessary for evidence admissibility in court
- Integrity Assurance Proves evidence hasn't been tampered with
- Accountability Tracks who had access and when
- Process Validation Demonstrates proper procedures were followed
- Defense Against Challenges Protects against evidence contamination claims

### Chain of Custody Documentation Requirements
- Who Person collecting, transferring, or analyzing evidence
- What Detailed description of evidence items
- When Date and time of each custody transfer
- Where Location where evidence was collected or stored
- Why Purpose of collection or transfer
- How Method used to collect or transfer evidence

---

## Evidence Collection Procedures

### Pre-Collection Preparation
- Legal Authority Verify proper authorization exists
- Team Assembly Assign roles and responsibilities
- Tool Preparation Ensure all equipment is ready and tested
- Documentation Setup Prepare forms, cameras, and notebooks
- Communication Plan Establish contact procedures and updates

### On-Scene Procedures

#### Initial Assessment
1. Scene Survey Document overall environment and layout
2. Photography Take wide, medium, and close-up photos
3. Sketch Creation Draw scene layout with measurements
4. Evidence Identification Locate all potential evidence sources
5. Priority Determination Assess volatility and importance

#### Live System Collection
```
VOLATILE DATA COLLECTION CHECKLIST
□ Current system date and time
□ Logged-on users and sessions
□ Running processes and services
□ Open network connections and ports
□ Network configuration and routing
□ Loaded modules and drivers
□ Open files and handles
□ System memory dump
□ Registry critical areas
□ Command history and recent activity
```

#### System Imaging
1. Hardware Write Blocking Prevent accidental modification
2. Source Verification Document original media characteristics
3. Imaging Process Create bit-for-bit forensic copy
4. Hash Verification Calculate and verify cryptographic hashes
5. Documentation Record imaging tools, settings, and results

### Mobile Device Collection
- Isolation Place in Faraday bag to prevent remote access
- Power State Document current state and maintain power if on
- SIM Removal Preserve SIM card separately if legally authorized
- Documentation Record device details, settings, and condition
- Specialized Tools Use mobile forensic tools for extraction

---

## Evidence Handling and Storage

### Physical Evidence Handling
- Anti-Static Precautions Use anti-static bags and wrist straps
- Environmental Protection Control temperature, humidity, and magnetic fields
- Contamination Prevention Use clean tools and work surfaces
- Secure Packaging Tamper-evident seals and protective containers
- Clear Labeling Unique identifiers and descriptive information

### Digital Evidence Storage
- Multiple Copies Working copy, master copy, and backup copy
- Hash Verification Regular integrity checks using MD5, SHA-1, SHA-256
- Access Control Limited access with authentication and authorization
- Audit Logging Track all access and modifications
- Retention Policies Define storage duration and disposal procedures

### Chain of Custody Form Elements
```
CHAIN OF CUSTODY RECORD
Case Number ___________  Date ___________
Evidence Description _________________________________
Collected From ______________________________________
Collection Method ___________________________________
Hash Values MD5 ____________________________________
           SHA-1 ____________________________________
          SHA-256 ____________________________________

CUSTODY TRANSFERS
DateTime  From  To  Purpose  Signature
_______________________________________
_______________________________________
_______________________________________
```

---

## Forensic Tools and Techniques

### Hardware Tools
- Write Blockers Hardware and software write protection
- Forensic Workstations Dedicated systems for analysis
- Imaging Devices Standalone forensic duplicators
- Mobile Device Tools Specialized extraction hardware
- Network Taps Live network traffic capture devices

### Software Tools

#### Open Source Tools
- Autopsy GUI-based digital forensics platform
- SIFT Workstation SANS Investigative Forensics Toolkit
- Volatility Memory analysis framework
- Wireshark Network protocol analyzer
- Sleuth Kit Command-line forensic analysis tools

#### Commercial Tools
- EnCase Comprehensive forensic suite
- FTK (Forensic Toolkit) AccessData forensic platform
- X-Ways Forensics Integrated computer forensics environment
- Cellebrite UFED Mobile device forensic extraction
- Magnet AXIOM Digital investigation platform

### Analysis Techniques
- File Signature Analysis Identify files by content, not extension
- Slack Space Analysis Examine unused portions of disk clusters
- Unallocated Space Analysis Search areas not assigned to files
- Registry Analysis Examine Windows system configuration
- Timeline Analysis Reconstruct sequence of events
- Keyword Searching Find relevant terms and phrases
- Hash Analysis Compare known goodbad file signatures

---

## Common Evidence Types and Locations

### Windows Systems
- Registry `HKEY_LOCAL_MACHINE`, `HKEY_CURRENT_USER`
- Event Logs `%SystemRoot%System32winevtLogs`
- Prefetch Files `%SystemRoot%Prefetch`
- Browser Data `%UserProfile%AppDataLocal[Browser]`
- Recent Documents `%UserProfile%AppDataRoamingMicrosoftWindowsRecent`
- Recycle Bin `%SystemDrive%$Recycle.Bin`

### Linux Systems
- Log Files `varlog` directory
- Command History `~.bash_history`, `~.zsh_history`
- Configuration Files `etc` directory
- User Data `home[username]` directories
- System Information `proc` and `sys` filesystems
- Installed Packages Package manager databases

### Network Evidence
- RouterSwitch Logs Configuration and access logs
- Firewall Logs Allowdeny traffic records
- IDSIPS Alerts Intrusion detection signatures
- DNS Logs Domain name resolution records
- DHCP Logs IP address assignments
- Network Flows NetFlow, sFlow, IPFIX data

---

## Legal and Ethical Considerations

### Legal Requirements
- Authorization Proper warrants, subpoenas, or consent required
- Scope Limitations Stay within authorized search parameters
- Privacy Rights Respect individual privacy expectations
- Privilege Protections Attorney-client, medical, etc.
- International Laws Cross-border evidence collection rules

### Ethical Guidelines
- Professional Standards Follow industry codes of conduct
- Objectivity Report findings without bias or agenda
- Competence Only perform work within skill and knowledge level
- Confidentiality Protect sensitive information appropriately
- Integrity Maintain honesty in all aspects of investigation

### Common Legal Challenges
- Authentication Proving evidence is what it claims to be
- Chain of Custody Gaps or errors in documentation
- Search Authority Exceeding scope of authorization
- Expert Qualifications Demonstrating expertise and reliability
- Tool Validation Proving forensic tools are scientifically reliable

---

## Best Practices and Common Mistakes

### Best Practices
- Document Everything Contemporaneous notes and photographs
- Use Validated Tools Scientifically tested and peer-reviewed software
- Maintain Multiple Copies Never work on original evidence
- Regular Training Stay current with technology and legal changes
- Peer Review Have colleagues verify critical findings
- Standard Procedures Follow documented, repeatable processes

### Common Mistakes
- Working on Originals Modifying or damaging original evidence
- Poor Documentation Incomplete or illegible records
- Chain of Custody Gaps Missing signatures or transfer records
- Exceeding Authority Searching beyond authorized scope
- Tool Misuse Using forensic software incorrectly
- Contamination Mixing evidence from different cases
- Incomplete Analysis Missing relevant evidence sources

---

## Quality Assurance and Validation

### Tool Testing and Validation
- Accuracy Testing Verify tools produce correct results
- Known Data Sets Test with standardized forensic images
- Version Control Track software versions and updates
- Documentation Maintain tool validation records
- Error Rate Assessment Understand tool limitations

### Process Validation
- Standard Operating Procedures Written, approved procedures
- Training Documentation Evidence of analyst competency
- Quality Control Checks Regular review of work products
- External Audits Independent validation of processes
- Continuous Improvement Regular procedure updates

### Competency Requirements
- Technical Skills Understanding of computer systems and networks
- Legal Knowledge Familiarity with relevant laws and procedures
- Tool Proficiency Demonstrated ability with forensic software
- Documentation Skills Clear, accurate report writing
- Testimony Experience Ability to explain findings in court

---

## Incident Response Integration

### Forensics-Friendly IR Practices
- Evidence Preservation Minimize system changes during response
- Documentation Requirements Record all IR actions taken
- Coordination Work with forensic analysts from beginning
- Tool Selection Use forensically sound response tools
- Legal Consultation Involve legal counsel early in process

### When to Call Forensic Experts
- Legal Proceedings Expected Criminal or civil litigation likely
- Regulatory Requirements Compliance mandates forensic analysis
- Complex Technical Issues Advanced persistent threats or sophisticated attacks
- Resource Limitations Lack of internal forensic capabilities
- Chain of Custody Needs Legal admissibility required

---

## Key Takeaways

1. Order of Volatility - Always collect most volatile evidence first
2. Chain of Custody - Document every transfer and access to evidence
3. Integrity Preservation - Never modify original evidence
4. Legal Compliance - Follow all applicable laws and regulations
5. Tool Validation - Use scientifically tested and reliable tools
6. Documentation - Record everything with contemporaneous notes
7. Professional Standards - Maintain objectivity and ethical conduct
8. Continuous Learning - Technology and legal landscape constantly evolving

---

## Practical Exercise

Scenario A Windows workstation has been compromised with suspected data exfiltration. The system is currently powered on with a user logged in. You have been tasked with collecting digital evidence.

Your Tasks
1. Plan Evidence Collection
   - List evidence sources in order of volatility
   - Identify required tools and equipment
   - Outline collection sequence and timeline

2. Document Chain of Custody
   - Create chain of custody form
   - Plan custody transfer procedures
   - Identify required hash algorithms

3. Legal Considerations
   - Determine authorization requirements
   - Identify potential legal challenges
   - Plan for expert testimony needs

4. Risk Assessment
   - Evaluate evidence contamination risks
   - Plan for system stability issues
   - Consider alternative collection methods

---

Remember In digital forensics, there are no second chances. Proper evidence handling from the very beginning is essential for successful investigations and legal proceedings.