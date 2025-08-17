# Incident Classification & Prioritization
## CySA+ Severity Assessment

---

## Learning Objectives

By the end of this module, you will be able to
- Define and classify security incidents according to industry standards
- Assess incident severity using multiple criteria
- Apply proper prioritization frameworks
- Understand escalation procedures and communication protocols

---

## What is a Security Incident

Definition Any event that actually or potentially jeopardizes the confidentiality, integrity, or availability of an information system or the information the system processes, stores, or transmits.

### Key Characteristics
- Confirmed Impact Actual damage or compromise has occurred
- Violation of Policy Breach of security policies or procedures  
- Threat Materialization A potential threat has become an actual event
- Business Impact Affects normal business operations

---

## Incident vs. Event

 Security Event  Security Incident 
-----------------------------------------
 Any observable occurrence  Confirmed security compromise 
 May be routinebenign  Requires response action 
 Triggers monitoring  Triggers incident response 
 Example Failed login  Example Confirmed data breach 

---

## NIST Incident Classification Framework

### Category 1 Unauthorized Access
- Account compromise
- Privilege escalation  
- Insider threat activities
- Remote access violations

### Category 2 Denial of Service
- Network flooding attacks
- Resource exhaustion
- Service disruption
- Application-layer attacks

### Category 3 Malicious Code
- Virusworm infections
- Trojan horse deployment
- Ransomware attacks
- Rootkit installations

### Category 4 Improper Usage
- Policy violations
- Unauthorized software
- Data mishandling
- Personal use violations

### Category 5 ScansProbesAttempts
- Port scanning
- Vulnerability scanning
- Brute force attempts
- Reconnaissance activities

### Category 6 Investigation
- Forensic analysis required
- Evidence collection
- Legal holds
- Regulatory compliance

---

## Severity Assessment Criteria

### Impact Assessment
- Confidentiality Impact Information disclosure level
- Integrity Impact Data modification or corruption
- Availability Impact Systemservice disruption duration
- Business Impact Financial and operational consequences

### Scope Assessment
- Number of Systems How many assets affected
- User Impact How many users cannot work
- Geographic Spread Local, regional, or global impact
- Data Sensitivity Classification level of affected data

### Recoverability Assessment
- Time to Restore How long to return to normal operations
- Resource Requirements Personnel and tools needed
- Complexity Technical difficulty of recovery
- Dependencies External factors affecting recovery

---

## Priority Classification Matrix

### Priority 1 (Critical)
- Timeframe 1-4 hours
- Impact Business-critical systems down
- Examples 
  - Active data breach with PII exposure
  - Ransomware on critical infrastructure
  - Complete email system failure
  - Payment processing down

### Priority 2 (High)  
- Timeframe 4-24 hours
- Impact Significant business disruption
- Examples
  - Malware on multiple workstations
  - Suspected data exfiltration
  - VPN service disruption
  - Database performance degradation

### Priority 3 (Medium)
- Timeframe 1-3 days  
- Impact Limited business impact
- Examples
  - Single workstation compromise
  - Non-critical system vulnerability
  - Policy violation incident
  - Suspicious network activity

### Priority 4 (Low)
- Timeframe 3-7 days
- Impact Minimal to no business impact
- Examples
  - Failed login attempts
  - Outdated software detection
  - Minor configuration issues
  - Informational security alerts

---

## Functional Impact Categories

### None
- No effect on organizational ability to provide services
- Informational events only

### Low  
- Minimal effect on ability to provide services
- Services may be degraded but functional

### Medium
- Organization has lost ability to provide critical service to subset of users
- Primary services remain available but impacted

### High
- Organization is no longer able to provide some critical services
- Primary services may be unavailable

---

## Information Impact Categories

### None
- No information compromised

### Privacy Breach
- Personally identifiable information (PII) accessed
- May require legal notification

### Proprietary Breach  
- Unclassified proprietary information accessed
- Trade secrets or competitive advantage

### Integrity Loss
- Information modified or corrupted
- Questions about data reliability

---

## Escalation Thresholds

### Automatic Escalation Triggers
- LegalRegulatory Requirements Data breach notification laws
- Executive Impact C-level systems affected  
- Public Safety Lifesafety systems compromised
- Media Attention Public relations implications
- Financial Threshold Losses exceed predetermined amount

### Escalation Hierarchy
1. Level 1 SOC Analyst → Senior Analyst
2. Level 2 SOC Manager → CISO  
3. Level 3 CISO → Executive Leadership
4. Level 4 Executive → BoardExternal Authorities

---

## Communication Protocols

### Internal Communications
- Immediate Verbal notification to direct supervisor
- 15 Minutes Initial incident ticket creation
- 30 Minutes Stakeholder notification (if P1P2)
- 1 Hour Detailed status update
- Regular Ongoing updates per priority schedule

### External Communications  
- Legal Counsel When legal implications exist
- Law Enforcement For criminal activity
- Regulators When compliance requirements triggered
- CustomersPublic Per communication plan
- Insurance When covered incidents occur

---

## Documentation Requirements

### Initial Documentation
- Incident discovery timemethod
- Systems and data affected
- Initial assessment and classification
- Containment actions taken
- Personnel assigned

### Ongoing Documentation
- Actions taken and results
- Timeline of events
- Evidence collected
- Communications sent
- Resource utilization

### Final Documentation
- Root cause analysis
- Lessons learned
- Process improvements
- Final costs and impacts
- Regulatory reporting

---

## Key Takeaways

1. Classification drives response - Proper categorization ensures appropriate resource allocation
2. Multiple factors matter - Consider impact, scope, and recoverability together
3. Time is critical - Priority determines response timeframes
4. Documentation is essential - Thorough records support analysis and compliance
5. Communication is key - Right information to right people at right time
6. Practice makes perfect - Regular exercises improve classification accuracy

---

## Practice Questions

1. What priority would you assign to a confirmed ransomware attack on the primary file server
2. How would you classify suspicious port scanning from an external IP address
3. What escalation actions are required for a suspected PII breach affecting 10,000 customers
4. Calculate the functional impact of a phishing email that compromised 5 user accounts.

---

Remember Incident classification is both an art and a science. When in doubt, err on the side of caution and escalate appropriately.