# Cybersecurity Analysis Frameworks

A comprehensive guide to understanding and applying key cybersecurity analysis frameworks for threat intelligence, incident response, and defensive planning.

## Table of Contents

- [Overview](#overview)
- [Cyber Kill Chain](#cyber-kill-chain)
- [Diamond Model](#diamond-model)
- [Framework Comparison](#framework-comparison)
- [Practical Applications](#practical-applications)
- [Tools and Resources](#tools-and-resources)
- [Case Studies](#case-studies)
- [References](#references)

---

## Overview

Modern cybersecurity requires structured approaches to understand, analyze, and respond to threats. This wiki covers three fundamental frameworks that form the backbone of threat analysis:

- **Cyber Kill Chain**: Sequential stages of an attack
- **Diamond Model**: Relational analysis of intrusion elements
- **MITRE ATT&CK**: Tactical and technique documentation (referenced)

These frameworks complement each other and provide different perspectives on the same security incidents.

---

## Cyber Kill Chain

The Lockheed Martin Cyber Kill Chain describes the seven stages that advanced persistent threats (APTs) typically follow.

### The Seven Stages

#### 1. Reconnaissance 🔍
**Goal**: Intelligence gathering and target research

**Attacker Activities**:
- Social media profiling
- DNS enumeration (`nslookup`, `dig`)
- WHOIS lookups
- Google dorking
- LinkedIn employee harvesting
- Shodan searches

**Defensive Measures**:
- Limit public information exposure
- Employee security awareness training
- Monitor for reconnaissance activities
- Implement honeypots

**Real-World Example**: APT1 spent months researching target organizations, mapping employee hierarchies through social media before launching attacks.

---

#### 2. Weaponization ⚡
**Goal**: Creating malicious payloads and delivery mechanisms

**Attacker Activities**:
- Malware creation/customization
- Exploit kit development
- RAT (Remote Access Trojan) binding
- Document-based exploits
- Supply chain poisoning
- Zero-day weaponization

**Defensive Measures**:
- Threat intelligence feeds
- Malware analysis capabilities
- Code signing verification
- Supply chain security

**Real-World Example**: Stuxnet combined multiple zero-day exploits with sophisticated payload delivery, targeting industrial control systems.

---

#### 3. Delivery 📩
**Goal**: Transmitting the weapon to the target environment

**Attacker Activities**:
- Spear phishing emails
- Malicious attachments
- Watering hole attacks
- USB drops
- Compromised websites
- Supply chain infiltration

**Defensive Measures**:
- Email security gateways
- User awareness training
- Web filtering
- USB port controls
- Network segmentation

**Real-World Example**: The Target breach began with a spear-phishing email sent to an HVAC contractor.

---

#### 4. Exploitation 🔓
**Goal**: Triggering vulnerabilities to gain initial access

**Attacker Activities**:
- Buffer overflow exploits
- SQL injection
- Cross-site scripting (XSS)
- Social engineering
- Password attacks
- Privilege escalation

**Defensive Measures**:
- Patch management
- Application security testing
- Endpoint protection
- Behavioral analysis
- Zero-trust architecture

**Real-World Example**: Equifax was breached through an unpatched Apache Struts vulnerability (CVE-2017-5638).

---

#### 5. Installation 🎯
**Goal**: Installing persistent access mechanisms

**Attacker Activities**:
- Backdoor installation
- Registry modifications
- Scheduled tasks creation
- Service installation
- Boot sector infection
- Living-off-the-land techniques

**Defensive Measures**:
- System integrity monitoring
- Application whitelisting
- Registry monitoring
- Behavioral analytics
- Regular system audits

**Real-World Example**: APT29 (Cozy Bear) used legitimate administrative tools like PowerShell and WMI to maintain persistence.

---

#### 6. Command & Control 👑
**Goal**: Establishing communication channels for remote control

**Attacker Activities**:
- HTTP/HTTPS beaconing
- DNS tunneling
- Social media C2
- Cloud service abuse
- Peer-to-peer networks
- Domain generation algorithms

**Defensive Measures**:
- Network traffic analysis
- DNS monitoring
- Proxy/firewall rules
- Threat hunting
- Behavioral network analysis

**Real-World Example**: Cobalt Strike's Beacon payload uses malleable C2 profiles to mimic legitimate traffic patterns.

---

#### 7. Actions on Objectives 👁️
**Goal**: Achieving the ultimate goal of the attack

**Attacker Activities**:
- Data exfiltration
- Lateral movement
- Privilege escalation
- System destruction
- Ransomware deployment
- Intellectual property theft

**Defensive Measures**:
- Data loss prevention (DLP)
- User behavior analytics
- Network segmentation
- Privileged access management
- Incident response planning

**Real-World Example**: Sony Pictures attackers spent weeks moving laterally before deploying destructive malware and leaking data.

---

### Key Kill Chain Insights

> **💡 Early Detection is Critical**: The earlier you detect and disrupt the kill chain, the less damage attackers can cause.

> **🛡️ Defense in Depth**: No single control can stop determined attackers - layer defenses across all stages.

> **🔍 Threat Hunting**: Proactively look for indicators of each stage rather than waiting for alerts.

> **🎯 Disruption over Attribution**: Focus on breaking the chain rather than identifying the attacker.

---

## Diamond Model

The Diamond Model analyzes cyber intrusions through four core features and their relationships, providing a structured approach to understanding attack elements and their connections.

### Core Features

```
        Adversary
           △
          /|\
         / | \
        /  |  \
Infrastructure ——— Capability
        \  |  /
         \ | /
          \|/
           ▽
         Victim
```

#### 🔴 Adversary
**Definition**: The actor or organization conducting the intrusion activity

**Key Questions**:
- Who is conducting this attack?
- What are their motivations?
- What resources do they have?
- What is their skill level?
- Are they part of a known group?

**Examples**:
- APT groups (APT1, Lazarus, etc.)
- Cybercriminal organizations
- Nation-state actors
- Insider threats
- Hacktivist groups

---

#### 🔵 Capability
**Definition**: The tools and techniques used by the adversary

**Key Questions**:
- What malware was used?
- What vulnerabilities were exploited?
- What techniques were employed?
- How sophisticated are the tools?
- Are these custom or off-the-shelf?

**Examples**:
- Custom malware families
- Living-off-the-land techniques
- Zero-day exploits
- Social engineering tactics
- Command injection tools

---

#### 🟢 Infrastructure
**Definition**: The physical or logical communication structures used

**Key Questions**:
- What C2 servers were used?
- What domains were registered?
- What hosting providers?
- What communication protocols?
- How was traffic routed?

**Examples**:
- Command & control servers
- Compromised websites
- Domain names
- IP addresses
- Cloud services

---

#### 🟣 Victim
**Definition**: The target of the adversary's activity

**Key Questions**:
- Who or what was targeted?
- Why were they chosen?
- What assets were at risk?
- What is their profile?
- Are there patterns in targeting?

**Examples**:
- Specific individuals
- Industry sectors
- Government agencies
- Critical infrastructure
- Geographic regions

### Meta-Features

Meta-features provide additional context to the core diamond:

| Feature | Description | Examples |
|---------|-------------|----------|
| **Timestamp** | When did the activity occur? | Attack duration, time zones, operational hours |
| **Phase** | What stage of the attack lifecycle? | Reconnaissance, Initial Access, Persistence |
| **Result** | What was the outcome or impact? | Data theft, system disruption, intelligence gathering |
| **Direction** | Flow of activity between vertices | Adversary → Victim, Infrastructure ← Capability |
| **Methodology** | General approach or attack class | Spear phishing, watering hole, supply chain |
| **Resources** | What was needed to conduct the activity? | Financial resources, technical skills, time |

### Diamond Model Applications

#### 🧠 Threat Intelligence
- Correlate activities across different incidents
- Identify patterns in adversary behavior
- Predict future targeting and techniques

#### 🚨 Incident Response
- Structure investigation findings
- Identify gaps in understanding
- Guide collection priorities

#### 🔍 Attribution Analysis
- Link related campaigns
- Build adversary profiles
- Track capability evolution

#### 🛡️ Defensive Planning
- Identify defensive gaps
- Prioritize security investments
- Develop detection strategies

---

## Framework Comparison

| Aspect | Cyber Kill Chain | Diamond Model |
|--------|------------------|---------------|
| **Purpose** | Sequential attack analysis | Relational intrusion analysis |
| **Focus** | Temporal progression | Element relationships |
| **Best For** | Understanding attack flow | Understanding attack context |
| **Strength** | Clear defensive checkpoints | Comprehensive threat profiling |
| **Limitation** | Linear assumption | Complex relationship mapping |
| **Use Case** | Incident response, prevention | Threat intelligence, attribution |

### When to Use Each Framework

**Use Kill Chain When**:
- Analyzing an ongoing incident
- Planning defensive controls
- Training security teams
- Developing detection rules

**Use Diamond Model When**:
- Building threat intelligence
- Conducting attribution analysis
- Correlating multiple incidents
- Strategic threat assessment

---

## Practical Applications

### Incident Response Workflow

1. **Initial Triage** (Kill Chain)
   - Identify which stage of the kill chain
   - Determine what defenses failed
   - Prioritize containment actions

2. **Deep Analysis** (Diamond Model)
   - Map out all four vertices
   - Identify relationships and patterns
   - Build comprehensive threat profile

3. **Intelligence Development**
   - Correlate with known campaigns
   - Update threat actor profiles
   - Share indicators with community

### Threat Hunting Process

```mermaid
graph TD
    A[Hypothesis] --> B[Data Collection]
    B --> C[Kill Chain Mapping]
    C --> D[Diamond Analysis]
    D --> E[Pattern Recognition]
    E --> F[IOC Development]
    F --> G[Detection Rules]
    G --> H[Continuous Monitoring]
```

### Detection Strategy

| Kill Chain Stage | Detection Methods | Diamond Vertex |
|-------------------|-------------------|----------------|
| Reconnaissance | DNS monitoring, honeypots | Infrastructure |
| Weaponization | Threat intelligence feeds | Capability |
| Delivery | Email security, web filtering | Infrastructure |
| Exploitation | Behavioral analysis, patches | Capability |
| Installation | Integrity monitoring | Victim |
| C2 | Network analysis, DNS monitoring | Infrastructure |
| Actions | DLP, user behavior analytics | Adversary |

---

## Tools and Resources

### Analysis Tools
- **MISP**: Malware Information Sharing Platform
- **OpenIOC**: Framework for sharing threat intelligence
- **Yara**: Pattern matching for malware research
- **Maltego**: Link analysis and data mining
- **TheHive**: Incident response platform

### Threat Intelligence Platforms
- **MITRE ATT&CK Navigator**: Technique visualization
- **Cyber Threat Alliance**: Industry collaboration
- **STIX/TAXII**: Structured threat information sharing
- **Recorded Future**: Commercial threat intelligence
- **IBM X-Force**: Threat intelligence platform

### Open Source Resources
- **MITRE ATT&CK**: Adversary tactics and techniques
- **Cyber Kill Chain**: Lockheed Martin framework
- **Diamond Model**: Academic research papers
- **NIST Cybersecurity Framework**: Risk management
- **SANS Reading Room**: Research papers and case studies

---

## Case Studies

### Case Study 1: APT1 (Comment Crew)

**Diamond Analysis**:
- **🔴 Adversary**: Chinese PLA Unit 61398
- **🔵 Capability**: Custom malware (BACKDOOR.APT1, WEBC2-*)
- **🟢 Infrastructure**: Command servers in China, compromised websites
- **🟣 Victim**: 141+ organizations across 20+ industries

**Kill Chain Mapping**:
1. **Reconnaissance**: Extensive OSINT on target organizations
2. **Weaponization**: Custom malware development
3. **Delivery**: Spear-phishing emails
4. **Exploitation**: Client-side vulnerabilities
5. **Installation**: Multiple backdoors for persistence
6. **C2**: Consistent infrastructure patterns
7. **Actions**: Long-term data exfiltration

**Key Insights**: Systematic, patient approach with consistent infrastructure patterns enabled comprehensive attribution analysis.

---

### Case Study 2: Stuxnet

**Diamond Analysis**:
- **🔴 Adversary**: Nation-state actors (attributed to US/Israel)
- **🔵 Capability**: Multiple zero-days, PLC rootkit
- **🟢 Infrastructure**: Air-gapped delivery via USB, P2P updates
- **🟣 Victim**: Iranian nuclear facilities (Natanz)

**Kill Chain Mapping**:
1. **Reconnaissance**: Detailed intelligence on target facilities
2. **Weaponization**: Sophisticated multi-stage payload
3. **Delivery**: USB-based delivery to air-gapped systems
4. **Exploitation**: Four zero-day vulnerabilities
5. **Installation**: Rootkit with industrial control focus
6. **C2**: Peer-to-peer update mechanism
7. **Actions**: Physical destruction of centrifuges

**Key Insights**: Demonstrates how infrastructure can be minimal when targeting air-gapped systems through physical delivery mechanisms.

---

### Case Study 3: Target Breach (2013)

**Diamond Analysis**:
- **🔴 Adversary**: Cybercriminal group (potentially Eastern European)
- **🔵 Capability**: RAM scraping malware, credential theft
- **🟢 Infrastructure**: Compromised FTP server in Russia
- **🟣 Victim**: Target customers (40M+ credit cards affected)

**Kill Chain Mapping**:
1. **Reconnaissance**: Third-party vendor research
2. **Weaponization**: Customized POS malware
3. **Delivery**: Spear-phishing to HVAC contractor
4. **Exploitation**: Credential compromise
5. **Installation**: Network propagation to POS systems
6. **C2**: External FTP server for data staging
7. **Actions**: Credit card data exfiltration

**Key Insights**: Shows how third-party relationships can be exploited to reach high-value targets through supply chain compromise.

---

## Best Practices

### Framework Implementation

1. **Start Simple**: Begin with basic kill chain analysis before advancing to complex diamond relationships
2. **Document Everything**: Maintain detailed records of analysis for future correlation
3. **Share Intelligence**: Collaborate with industry peers and threat sharing communities
4. **Continuous Learning**: Stay updated with evolving tactics and techniques
5. **Tool Integration**: Implement platforms that support structured analysis

### Common Pitfalls to Avoid

❌ **Over-attribution**: Don't jump to conclusions without sufficient evidence  
❌ **Linear thinking**: Attacks don't always follow the kill chain sequentially  
❌ **Siloed analysis**: Consider all diamond vertices, not just technical indicators  
❌ **Static models**: Update your understanding as new information emerges  
❌ **Tool dependency**: Frameworks are thinking aids, not automated solutions  

### Success Metrics

- **Detection Time**: How quickly are you identifying each kill chain stage?
- **Attribution Accuracy**: How well are you profiling adversaries over time?
- **Prediction Success**: Can you anticipate adversary next moves?
- **Response Effectiveness**: Are you disrupting attacks at optimal points?
- **Intelligence Quality**: How actionable is your threat intelligence?

---

## References

### Primary Sources
1. [Lockheed Martin Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
2. [Diamond Model of Intrusion Analysis](https://apps.dtic.mil/dtic/tr/fulltext/u2/a586960.pdf) - Caltagirone, Pendergast, Betz
3. [MITRE ATT&CK Framework](https://attack.mitre.org/)
4. [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

### Academic Papers
- "The Diamond Model of Intrusion Analysis" (2013) - Center for Cyber Threat Analysis
- "Intelligence-Driven Computer Network Defense" (2010) - Hutchins, Cloppert, Amin
- "APT1: Exposing One of China's Cyber Espionage Units" (2013) - Mandiant

### Industry Resources
- [SANS Reading Room](https://www.sans.org/reading-room/)
- [FireEye Threat Research](https://www.fireeye.com/current-threats.html)
- [CrowdStrike Intelligence](https://www.crowdstrike.com/cybersecurity-101/)
- [Recorded Future Research](https://www.recordedfuture.com/research/)

---

## Contributing

This wiki is a living document. To contribute:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/new-framework`)
3. **Make your changes** with proper documentation
4. **Submit a pull request** with detailed description
5. **Participate in review process**

### Contribution Guidelines
- Follow existing formatting and structure
- Include real-world examples where possible
- Cite authoritative sources
- Test any code examples
- Update table of contents if needed

---

## License

This documentation is available under the [MIT License](https://github.com/ExamMastery/cysa-course-labs/blob/main/LICENSE). Feel free to use, modify, and distribute with proper attribution.

---

*Last updated: August 2025*  
*Maintainer: ExamMastery*  
*Version: 1.0*