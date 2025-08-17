# DNS Analysis & Threat Detection
## CySA+ Malicious Domain Identification

---

## Course Overview

This course covers DNS analysis techniques and threat detection methodologies essential for cybersecurity analysts. Students will learn to identify malicious domains, analyze DNS traffic patterns, and implement detection strategies aligned with CySA+ objectives.

---

## Learning Objectives

By the end of this course, students will be able to
- Understand DNS fundamentals and security implications
- Identify indicators of malicious domain activity
- Analyze DNS logs and traffic patterns
- Implement DNS-based threat detection strategies
- Apply industry-standard tools for DNS security analysis

---

## Module 1 DNS Fundamentals Review

### What is DNS
- Domain Name System translates human-readable domain names to IP addresses
- Hierarchical distributed naming system
- Critical infrastructure component vulnerable to various attacks

### DNS Record Types
- A Record Maps domain to IPv4 address
- AAAA Record Maps domain to IPv6 address
- CNAME Canonical name (alias) record
- MX Mail exchange record
- TXT Text record (often used for verification)
- NS Name server record
- PTR Pointer record (reverse DNS)

### DNS Query Process
1. Client queries local DNS resolver
2. Resolver checks cache
3. If not cached, queries root servers
4. Recursive queries through TLD and authoritative servers
5. Response returned to client

---

## Module 2 DNS Security Threats

### Common DNS-Based Attacks

#### DNS SpoofingCache Poisoning
- Attacker provides false DNS responses
- Redirects legitimate traffic to malicious servers
- Can affect entire DNS resolver cache

#### DNS Tunneling
- Uses DNS queries to exfiltrate data or establish C2 channels
- Encodes data in DNS query names or TXT records
- Often bypasses traditional network security controls

#### Domain Generation Algorithms (DGA)
- Malware generates pseudo-random domain names
- Creates multiple potential C2 domains
- Makes blocking and detection more difficult

#### Fast Flux Networks
- Rapidly changing IP addresses for malicious domains
- Short TTL values to avoid detection
- Distributed network of compromised hosts

#### Typosquatting
- Registration of domains similar to legitimate ones
- Exploits user typing errors
- Used for phishing and credential harvesting

---

## Module 3 Indicators of Malicious Domains

### Suspicious Domain Characteristics

#### Newly Registered Domains (NRDs)
- Domains registered within last 30-90 days
- High percentage of malicious activity in new domains
- Attackers often use disposable domains

#### Domain Name Patterns
- Random character strings
- Excessive length or unusual TLD usage
- Homograph attacks using similar-looking characters
- Dictionary word combinations that seem unnatural

#### DNS Query Patterns
- High frequency of NXDOMAIN responses
- Unusual query types or excessive TXT record queries
- Queries to suspicious TLDs or non-standard ports

#### Geographic and Network Indicators
- Domains resolving to suspicious IP ranges
- Hosting in countries with lax regulations
- Shared hosting with known malicious domains

---

## Module 4 DNS Analysis Techniques

### Log Analysis Methods

#### DNS Query Log Examination
- Monitor query frequency and patterns
- Identify unusual subdomain structures
- Analyze query timing and source patterns

#### Baseline Establishment
- Normal DNS traffic patterns for your network
- Typical query volumes and types
- Standard resolution times and patterns

#### Anomaly Detection
- Statistical analysis of query patterns
- Machine learning approaches for pattern recognition
- Behavioral analysis of DNS clients

### Tools and Techniques

#### Command Line Tools
- `nslookup` Basic DNS queries and reverse lookups
- `dig` Detailed DNS information gathering
- `host` Simple DNS lookup utility

#### Specialized DNS Analysis Tools
- PassiveDNS databases
- DNS monitoring platforms
- Threat intelligence feeds

---

## Module 5 Threat Detection Strategies

### Real-Time Monitoring

#### DNS Sinkholing
- Redirect malicious domains to controlled servers
- Monitor attempted connections to known bad domains
- Gather intelligence on infected systems

#### DNS Filtering
- Block access to known malicious domains
- Category-based filtering (malware, phishing, etc.)
- Whitelistblacklist management

#### Response Policy Zones (RPZ)
- DNS firewall technology
- Allows custom responses to specific queries
- Enables automated threat response

### Intelligence Integration

#### Threat Intelligence Feeds
- Commercial and open-source domain reputation data
- Real-time updates on newly identified threats
- Integration with SIEM and security orchestration platforms

#### Reputation Scoring
- Weighted scoring based on multiple indicators
- Age, registration patterns, hosting characteristics
- Dynamic scoring based on observed behavior

---

## Module 6 Practical Analysis Scenarios

### Case Study 1 DGA Detection
- Identifying algorithmically generated domains
- Pattern analysis techniques
- Distinguishing from legitimate dynamic domains

### Case Study 2 DNS Tunneling Investigation
- Recognizing data exfiltration patterns
- Analyzing unusual query structures
- Correlation with network traffic analysis

### Case Study 3 Phishing Domain Analysis
- Typosquatting detection methods
- Visual similarity analysis
- Registration timing correlation

---

## Module 7 Tools and Implementation

### Open Source Tools
- Passive DNS Historical DNS data analysis
- BIND RPZ Response Policy Zone implementation
- Pi-hole Network-wide DNS filtering
- Suricata Network security monitoring with DNS rules

### Commercial Solutions
- DNS security platforms
- Threat intelligence integration
- Enterprise DNS filtering solutions

### Implementation Best Practices
- Layered security approach
- Regular threat intelligence updates
- Continuous monitoring and tuning
- Integration with incident response procedures

---

## Module 8 CySA+ Exam Focus Areas

### Key Concepts for Certification
- DNS security fundamentals
- Threat detection methodologies
- Log analysis techniques
- Incident response procedures

### Common Exam Scenarios
- Identifying malicious domain indicators
- Analyzing DNS logs for threats
- Implementing detection controls
- Correlating DNS data with other security events

---

## Hands-On Lab Exercises

### Lab 1 DNS Query Analysis
Students will analyze DNS logs to identify suspicious patterns and potential threats.

### Lab 2 Malicious Domain Detection
Practice using tools to identify and categorize potentially malicious domains.

### Lab 3 DNS Filtering Implementation
Configure DNS filtering solutions and test their effectiveness.

### Lab 4 Threat Intelligence Integration
Integrate threat feeds with DNS monitoring tools for automated detection.

---

## Assessment and Review

### Key Takeaways
- DNS is a critical attack vector requiring continuous monitoring
- Multiple indicators should be considered when evaluating domain reputation
- Automated tools and threat intelligence are essential for scale
- DNS security should be integrated into broader security architecture

### Review Questions
1. What are the primary indicators of a DGA-generated domain
2. How can DNS tunneling be detected in network traffic
3. What role does threat intelligence play in DNS security
4. How do you distinguish between legitimate and malicious newly registered domains

---

## Additional Resources

### Further Reading
- SANS DNS Security Guide
- NIST Cybersecurity Framework DNS Guidelines
- CySA+ Official Study Materials

### Tools and References
- VirusTotal DNS analysis
- Cisco Umbrella Investigate
- DomainTools research platform
- CIRCL Passive DNS database

---

This course material supports CySA+ certification preparation and practical cybersecurity analyst skills development.