# Containment & Eradication
## CySA+ Threat Neutralization Strategies

---

## Learning Objectives

By the end of this module, you will be able to
- Implement effective containment strategies for various threat types
- Execute proper eradication techniques to eliminate threats
- Apply appropriate threat neutralization methodologies
- Balance business continuity with security response requirements
- Coordinate containment and eradication activities across teams
- Validate successful threat removal and system recovery

---

## Containment vs. Eradication Overview

### Containment
Definition Actions taken to limit the scope and magnitude of an incident to prevent further damage.

Primary Goals
- Prevent Spread Stop lateral movement of threats
- Preserve Evidence Maintain forensic artifacts for analysis
- Minimize Impact Reduce business and operational disruption
- Buy Time Create opportunity for detailed analysis and planning

### Eradication
Definition Activities focused on removing threat components from all affected systems.

Primary Goals
- Complete Removal Eliminate all traces of malicious codeactivity
- Vulnerability Remediation Fix security weaknesses that enabled the incident
- System Hardening Strengthen defenses against similar attacks
- Validation Confirm threats have been completely eliminated

### Key Differences
 Containment  Eradication 
--------------------------------
 Immediate response  Deliberate, planned action 
 Limit damage  Remove threats completely 
 Temporary measures  Permanent solutions 
 Speed focused  Thoroughness focused 
 May preserve threats  Eliminates all threat components 

---

## Containment Strategies

### Short-Term Containment
Immediate actions to stop ongoing damage

#### Network-Based Containment
- Network Segmentation Isolate affected network segments using VLANs or ACLs
- Traffic Blocking Block malicious IP addresses, domains, or protocols at firewalls
- DNS Sinkholing Redirect malicious DNS requests to controlled servers
- Port Blocking Close unnecessary ports and services on network devices
- Bandwidth Throttling Limit data transfer rates for suspicious traffic

#### System-Based Containment
- System Isolation Disconnect affected systems from network (maintain power)
- Process Termination Kill malicious processes and services
- Account Disabling Disable compromised user accounts and service accounts
- Service Shutdown Stop vulnerable or compromised services
- File System Protection Set files to read-only or move to secure location

#### Application-Based Containment
- Application Shutdown Stop affected applications or services
- Database Isolation Restrict database access and connections
- API Rate Limiting Throttle API calls to prevent data exfiltration
- Session Termination End active user sessions on compromised systems
- Feature Disabling Turn off vulnerable application features

### Long-Term Containment
Sustained measures while planning comprehensive response

#### Infrastructure Changes
- Firewall Rule Updates Implement more restrictive access controls
- Network Architecture Changes Create additional network segments
- System Rebuilding Replace compromised systems with clean builds
- Backup System Activation Switch to backup systems and services
- Alternative Workflows Implement manual processes to maintain operations

#### Access Control Modifications
- Privilege Reduction Implement principle of least privilege
- Multi-Factor Authentication Require additional authentication factors
- Access Reviews Audit and validate all access permissions
- Remote Access Restrictions Limit or disable remote access capabilities
- Vendor Access Controls Review and restrict third-party access

---

## Containment Decision Matrix

### Factors to Consider
- Threat Severity Impact and scope of the security incident
- Business Criticality Importance of affected systems to operations
- Evidence Preservation Need to maintain forensic evidence
- Regulatory Requirements Compliance and reporting obligations
- Recovery Time Objectives How quickly systems must be restored
- Resource Availability Personnel and technical resources available

### Containment Strategy Selection

#### High Business Impact + High Threat Severity
- Strategy Aggressive containment with parallel business continuity
- Actions Immediate isolation, activate backup systems, implement workarounds
- Timeline Minutes to hours
- Risk Accept evidence loss for business protection

#### High Business Impact + Low Threat Severity
- Strategy Selective containment with minimal disruption
- Actions Targeted blocking, increased monitoring, gradual isolation
- Timeline Hours to days
- Risk Monitor closely for escalation

#### Low Business Impact + High Threat Severity
- Strategy Complete containment with evidence preservation
- Actions Full system isolation, extensive forensic collection
- Timeline Immediate isolation, extended analysis
- Risk Acceptable business disruption for thorough investigation

#### Low Business Impact + Low Threat Severity
- Strategy Monitoring with minimal containment
- Actions Enhanced logging, behavioral analysis, baseline containment
- Timeline Days to weeks
- Risk Controlled observation for intelligence gathering

---

## Threat-Specific Containment Approaches

### Malware Containment

#### Worms and Viruses
- Network Isolation Disconnect infected systems to prevent spread
- Email Security Block malicious attachments and sender addresses
- USBRemovable Media Disable autorun and scan all removable media
- Patch Management Emergency patching of exploited vulnerabilities
- Antivirus Updates Deploy updated signatures and scanning engines

#### Ransomware
- Immediate Isolation Disconnect all potentially affected systems
- Backup Verification Check backup integrity and isolation from network
- Payment Systems Disable access to financial systems and accounts
- Communication Channels Block C&C server communications
- Shadow Copy Protection Prevent further shadow copy deletion

#### Advanced Persistent Threats (APT)
- Careful Monitoring Avoid alerting attackers to detection
- Intelligence Gathering Collect information about tools, tactics, procedures
- Gradual Containment Slowly restrict access without triggering response
- Decoy Systems Deploy honeypots to redirect attacker attention
- Coordinated Response Simultaneous containment across all affected systems

### Network-Based Threats

#### DDoS Attacks
- Traffic Filtering Block attack traffic at ISP or CDN level
- Rate Limiting Implement connection and request rate limits
- Failover Activation Switch to backup servers and services
- Geographic Blocking Block traffic from attack source countries
- Scrubbing Services Route traffic through DDoS mitigation services

#### Man-in-the-Middle Attacks
- Certificate Validation Verify SSLTLS certificate authenticity
- Network Path Changes Route traffic through different network paths
- VPN Deployment Force encrypted tunnel communications
- DNS Security Use secure DNS servers and DNS-over-HTTPS
- Network Monitoring Deploy additional network traffic analysis

### Insider Threats

#### Malicious Insiders
- Account Suspension Immediately disable user accounts and access
- Physical Access Revoke building and area access badges
- Asset Recovery Collect company devices and equipment
- Data Loss Prevention Monitor and block data transfer attempts
- Legal Coordination Work with HR and legal teams on next steps

#### Compromised Insiders
- Account Monitoring Track account activity without alerting user
- Privilege Reduction Gradually reduce account permissions
- Session Recording Monitor and record system interactions
- Communication Analysis Review email and messaging for indicators
- Behavioral Analysis Compare current activity to baseline behavior

---

## Eradication Methodologies

### Eradication Planning
- Threat Analysis Complete understanding of attack methods and scope
- System Inventory Comprehensive list of all affected systems and data
- Vulnerability Assessment Identify all security weaknesses exploited
- Impact Analysis Understand full scope of compromise and damage
- Recovery Requirements Define clean state and validation criteria

### Eradication Techniques

#### File System Eradication
- Malware Removal Delete all malicious files and payloads
- Registry Cleanup Remove malicious registry entries and modifications
- Service Removal Uninstall malicious services and scheduled tasks
- Driver Removal Remove malicious kernel-level components
- Secure Deletion Use secure deletion tools to overwrite data

#### Network-Based Eradication
- IOC Blocking Block all indicators of compromise at network level
- DNS Cleanup Remove malicious DNS entries and configurations
- Certificate Revocation Revoke compromised digital certificates
- Firewall Rules Remove temporary rules and implement permanent blocks
- Network Configuration Reset network devices to known good configurations

#### System-Level Eradication
- Operating System Rebuild Complete OS reinstallation from clean media
- Application Reinstallation Reinstall all applications from trusted sources
- Configuration Restoration Restore system configurations from backups
- Patch Application Install all current security patches and updates
- Security Tool Deployment Install and configure security agents

### Eradication Validation
- Multiple Scan Types Use different antivirus engines and scanning tools
- Behavioral Analysis Monitor system behavior for anomalies
- Network Traffic Analysis Examine network communications for IOCs
- File Integrity Monitoring Verify system files haven't been modified
- Forensic Analysis Deep analysis to confirm complete removal

---

## Recovery and Restoration

### Recovery Planning
- Recovery Priority Order of system restoration based on business criticality
- Clean Backup Verification Ensure backups are free from contamination
- Testing Procedures Validate systems before returning to production
- Monitoring Enhancement Implement additional monitoring for early detection
- Communication Plans Keep stakeholders informed of recovery progress

### System Restoration Process

#### Phase 1 Clean Foundation
1. Hardware Verification Ensure hardware integrity and proper function
2. Operating System Installation Install OS from clean, trusted media
3. Security Baseline Apply security configurations and hardening
4. Patch Management Install all current security updates
5. Security Tool Installation Deploy endpoint protection and monitoring

#### Phase 2 Application and Data Restoration
1. Application Installation Install applications from trusted sources
2. Configuration Restoration Apply known-good configuration settings
3. Data Restoration Restore data from verified clean backups
4. User Account Recreation Recreate user accounts with new passwords
5. Permission Assignment Apply appropriate access controls

#### Phase 3 Testing and Validation
1. Functionality Testing Verify all applications work correctly
2. Security Testing Perform vulnerability scans and penetration tests
3. Performance Testing Ensure systems meet performance requirements
4. Integration Testing Verify systems work together properly
5. User Acceptance Testing Confirm business processes work correctly

### Return to Production
- Phased Rollout Gradually return systems to production use
- Enhanced Monitoring Implement additional monitoring and alerting
- User Communication Inform users of any changes or new procedures
- Documentation Updates Update system documentation and procedures
- Lessons Learned Capture knowledge for future improvements

---

## Coordination and Communication

### Team Coordination
- Incident Commander Single point of authority for containment decisions
- Technical Teams Network, system, and application specialists
- Security Operations SOC analysts and incident responders
- Business Units Operations teams affected by containment actions
- External Partners Vendors, consultants, and service providers

### Communication During Containment
- Status Updates Regular updates on containment progress
- Impact Assessment Business impact of containment actions
- Timeline Communication Expected duration of containment measures
- Escalation Notifications When to involve higher management
- Coordination Meetings Regular briefings with all stakeholders

### Documentation Requirements
- Action Log All containment and eradication actions taken
- Timeline Chronological sequence of events and responses
- System Changes All configuration and system modifications
- Evidence Preservation Location and handling of forensic evidence
- Decision Rationale Reasoning behind containment strategy choices

---

## Tools and Technologies

### Containment Tools

#### Network Security Tools
- Firewalls Cisco ASA, Palo Alto, Check Point for traffic blocking
- Network Access Control Cisco ISE, Aruba ClearPass for device isolation
- DNS Security Cisco Umbrella, Infoblox for DNS-based blocking
- SIEM Platforms Splunk, IBM QRadar for centralized monitoring
- Network Segmentation Software-defined networking for micro-segmentation

#### Endpoint Security Tools
- EDR Solutions CrowdStrike, Carbon Black for endpoint isolation
- AntivirusAnti-malware Enterprise solutions for threat detection
- System Isolation Tools Network isolation capabilities in security agents
- Remote Management Tools for remote system administration
- Backup and Recovery Enterprise backup solutions for system restoration

### Eradication Tools

#### Malware Removal Tools
- Specialized Scanners Malwarebytes, ESET Online Scanner
- Rootkit Removers RootkitRevealer, GMER for deep system cleaning
- Registry Cleaners CCleaner, RegCleaner for registry cleanup
- File Recovery Tools PhotoRec, Recuva for data recovery
- Secure Deletion DBAN, sdelete for secure data wiping

#### System Restoration Tools
- Imaging Tools Ghost, Acronis for system imaging and restoration
- Configuration Management Puppet, Chef for automated system setup
- Patch Management WSUS, SCCM for automated patching
- Vulnerability Scanners Nessus, OpenVAS for security validation
- System Monitoring OSSEC, Tripwire for integrity monitoring

---

## Common Challenges and Solutions

### Business Continuity Challenges
- Challenge Containment disrupts critical business operations
- Solutions 
  - Pre-planned workarounds and manual processes
  - Backup systems and failover capabilities
  - Clear business impact assessment procedures
  - Executive decision-making authority for trade-offs

### Evidence Preservation Challenges
- Challenge Containment actions may destroy forensic evidence
- Solutions
  - Evidence collection before containment actions
  - Memory dumps and system snapshots
  - Network packet captures during incident
  - Detailed logging of all response actions

### Coordination Challenges
- Challenge Multiple teams working simultaneously can interfere
- Solutions
  - Clear incident command structure
  - Defined roles and responsibilities
  - Regular coordination meetings
  - Centralized communication and logging

### Technical Complexity Challenges
- Challenge Modern threats use sophisticated evasion techniques
- Solutions
  - Multiple detection and analysis tools
  - Behavioral analysis and AI-assisted detection
  - Threat intelligence integration
  - Expert consultation and external assistance

---

## Metrics and Success Criteria

### Containment Metrics
- Time to Containment Time from detection to initial containment
- Scope Limitation Percentage of systems protected from spread
- Business Impact Minimization Reduced operational disruption
- Evidence Preservation Forensic artifacts successfully maintained
- False Positive Rate Incorrectly contained legitimate activities

### Eradication Metrics
- Time to Eradication Time from containment to complete threat removal
- Eradication Completeness Percentage of threats successfully removed
- System Recovery Time Time to restore full operational capability
- Reinfection Rate Incidents recurring due to incomplete eradication
- Vulnerability Remediation Security weaknesses successfully addressed

### Overall Success Criteria
- No Threat Persistence Confirmed elimination of all threat components
- System Functionality All systems operating normally
- Security Improvement Enhanced security posture post-incident
- Knowledge Capture Lessons learned documented and applied
- Stakeholder Satisfaction Business units confident in recovery

---

## Best Practices and Lessons Learned

### Containment Best Practices
- Speed vs. Precision Balance quick action with careful analysis
- Evidence First Collect evidence before taking containment actions
- Business Alignment Consider business impact in all decisions
- Documentation Record all actions and decision rationale
- Flexibility Be prepared to adjust strategy based on new information

### Eradication Best Practices
- Complete Analysis Understand full scope before beginning eradication
- Multiple Validation Methods Use various tools and techniques to verify removal
- System Hardening Improve security posture during rebuild process
- Testing Thoroughly test systems before returning to production
- Monitoring Enhanced monitoring post-recovery for early detection

### Common Pitfalls to Avoid
- Incomplete Containment Failing to identify all affected systems
- Premature Eradication Starting removal before understanding full scope
- Business Impact Ignorance Not considering operational consequences
- Single Point of Failure Relying on one tool or technique
- Documentation Gaps Poor record keeping affecting later analysis
- Communication Failures Not keeping stakeholders informed

---

## Key Takeaways

1. Containment First - Stop the bleeding before performing surgery
2. Business Balance - Consider operational impact in all containment decisions
3. Evidence Preservation - Collect forensic data before containment actions
4. Threat-Specific Approaches - Different threats require different strategies
5. Validation is Critical - Confirm complete eradication before restoration
6. Coordination Essential - Multiple teams must work together effectively
7. Documentation Everything - Record all actions for analysis and compliance
8. Continuous Improvement - Learn from each incident to improve processes

---

## Practical Scenario Exercise

Scenario A sophisticated phishing campaign has compromised 15 user accounts across multiple departments. The attackers have established persistence through scheduled tasks and are actively exfiltrating data through encrypted channels. The compromised accounts include two system administrators with elevated privileges.

Your Response Plan

### Phase 1 Immediate Containment (0-2 hours)
1. Account Actions
   - List immediate actions for compromised accounts
   - Consider administrative account risks
   - Plan for user notification and alternatives

2. Network Containment
   - Identify network-based containment options
   - Plan for data exfiltration blocking
   - Consider system isolation requirements

3. Evidence Preservation
   - Identify critical evidence sources
   - Plan collection before containment actions
   - Document decision rationale

### Phase 2 Extended Containment (2-24 hours)
1. Threat Analysis
   - Analyze attack methods and persistence
   - Identify additional compromise indicators
   - Assess full scope of impact

2. System Assessment
   - Check all systems for indicators of compromise
   - Verify backup system integrity
   - Plan for business continuity needs

### Phase 3 Eradication Planning (24-72 hours)
1. Eradication Strategy
   - Plan complete threat removal approach
   - Identify vulnerability remediation needs
   - Design system restoration process

2. Validation Planning
   - Define success criteria for eradication
   - Plan multi-layered validation approach
   - Prepare enhanced monitoring

---

Remember Effective containment and eradication require balancing speed with thoroughness, business needs with security requirements, and immediate response with long-term protection.