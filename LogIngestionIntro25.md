# Network Traffic Analysis Fundamentals
## CySA+ Packet Inspection

### Course Overview
This course covers the essential skills and knowledge required for analyzing network traffic and performing packet inspection as part of cybersecurity analysis. Students will learn to identify, capture, and analyze network communications to detect potential security threats and anomalies.

---

## Learning Objectives
By the end of this course, students will be able to
- Understand the fundamentals of network protocols and packet structure
- Utilize packet capture tools effectively
- Analyze network traffic for security threats
- Identify common attack patterns in network communications
- Apply packet analysis techniques in real-world scenarios

---

## Module 1 Network Protocol Fundamentals

### OSI Model Review
Layer 1 - Physical Electrical signals, cables, hubs
Layer 2 - Data Link MAC addresses, switches, frames
Layer 3 - Network IP addresses, routing, packets
Layer 4 - Transport TCPUDP, ports, segments
Layer 5 - Session Session management, connections
Layer 6 - Presentation Encryption, compression, formatting
Layer 7 - Application HTTP, SMTP, DNS, applications

### Key Protocols for Analysis
- TCP (Transmission Control Protocol)
  - Connection-oriented
  - Reliable delivery
  - Three-way handshake
  - Sequence and acknowledgment numbers

- UDP (User Datagram Protocol)
  - Connectionless
  - Faster, less overhead
  - No guaranteed delivery

- IP (Internet Protocol)
  - IPv4 vs IPv6
  - Header structure
  - Fragmentation

---

## Module 2 Packet Structure Analysis

### Ethernet Frame Structure
```
 Preamble  Dest MAC  Src MAC  TypeLength  Data  FCS 
```

### IP Header Fields
- Version
- Header Length
- Type of ServiceDSCP
- Total Length
- Identification
- Flags
- Fragment Offset
- Time to Live (TTL)
- Protocol
- Header Checksum
- Source IP Address
- Destination IP Address

### TCP Header Fields
- Source Port
- Destination Port
- Sequence Number
- Acknowledgment Number
- Header Length
- Flags (SYN, ACK, FIN, RST, PSH, URG)
- Window Size
- Checksum
- Urgent Pointer

---

## Module 3 Packet Capture Tools

### Wireshark
- Primary Features
  - Real-time packet capture
  - Extensive protocol support
  - Powerful filtering capabilities
  - Statistical analysis tools

- Key Functions
  - Capture filters vs Display filters
  - Protocol dissection
  - Stream following
  - Export capabilities

### tcpdump
- Command-line packet analyzer
- Common Options
  - `-i` Interface selection
  - `-n` Disable name resolution
  - `-v` Verbose output
  - `-w` Write to file
  - `-r` Read from file

### Other Tools
- TShark Command-line version of Wireshark
- NetworkMiner Network forensics tool
- SolarWinds Network Performance Monitor
- PRTG Network Monitor

---

## Module 4 Traffic Analysis Techniques

### Baseline Establishment
- Normal traffic patterns
- Bandwidth utilization
- Protocol distribution
- Communication flows
- Peak usage times

### Anomaly Detection
- Volume-based anomalies
  - Unusual bandwidth consumption
  - Traffic spikes
  - Protocol distribution changes

- Behavioral anomalies
  - Unexpected communication patterns
  - New service discoveries
  - Abnormal connection durations

### Statistical Analysis
- Traffic metrics
  - Bytes per second
  - Packets per second
  - Connection rates
  - Protocol ratios

---

## Module 5 Common Attack Patterns

### Reconnaissance Attacks
- Port Scanning
  - TCP Connect scans
  - SYN scans
  - UDP scans
  - Detection signatures

- Network Mapping
  - ICMP sweeps
  - ARP scanning
  - OS fingerprinting

### Denial of Service (DoS)
- Volume-based attacks
  - UDP floods
  - ICMP floods
  - Amplification attacks

- Protocol-based attacks
  - SYN floods
  - Connection exhaustion
  - Fragmentation attacks

### Man-in-the-Middle Attacks
- ARP Spoofing
- DNS Poisoning
- SSLTLS Interception

### Data Exfiltration
- Unusual outbound traffic
- Large file transfers
- Covert channels
- DNS tunneling

---

## Module 6 Filtering and Search Techniques

### Wireshark Display Filters
```
ip.addr == 192.168.1.1
tcp.port == 80
http.request.method == GET
dns.qry.name contains malware
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

### Common Filter Examples
- Protocol filtering `tcp`, `udp`, `icmp`, `http`, `dns`
- Address filtering `ip.src == x.x.x.x`, `ip.dst == x.x.x.x`
- Port filtering `tcp.port == 80`, `udp.port == 53`
- Combination filters `tcp.port == 80 && ip.addr == 192.168.1.1`

### tcpdump Filters
```bash
tcpdump -i eth0 host 192.168.1.1
tcpdump -i eth0 port 80
tcpdump -i eth0 src 192.168.1.024
tcpdump -i eth0 'tcp[13] & 2 != 0'  # SYN packets
```

---

## Module 7 Security Event Analysis

### Log Correlation
- Network logs
- System logs
- Application logs
- Security device logs

### Incident Response Integration
- Evidence preservation
- Chain of custody
- Timeline reconstruction
- Impact assessment

### Threat Hunting
- Hypothesis-driven analysis
- IOC (Indicators of Compromise) identification
- Behavioral analysis
- Threat intelligence integration

---

## Module 8 Best Practices

### Capture Strategies
- Strategic placement of sensors
- Full packet capture vs metadata
- Storage considerations
- Legal and privacy requirements

### Analysis Workflow
1. Initial assessment
2. Baseline comparison
3. Anomaly identification
4. Deep dive analysis
5. Correlation with other data sources
6. Documentation and reporting

### Performance Considerations
- Hardware requirements
- Network impact
- Storage management
- Processing optimization

---

## Module 9 Practical Exercises

### Lab 1 Basic Packet Capture
- Set up Wireshark
- Capture HTTP traffic
- Analyze packet structure
- Follow TCP streams

### Lab 2 Attack Pattern Recognition
- Identify port scans
- Analyze DoS attacks
- Detect reconnaissance activities

### Lab 3 Protocol Analysis
- DNS query analysis
- Email traffic examination
- Web traffic inspection

### Lab 4 Incident Investigation
- Malware communication analysis
- Data exfiltration detection
- Timeline reconstruction

---

## Module 10 CySA+ Exam Preparation

### Key Exam Topics
- Packet analysis tools and techniques
- Protocol analysis
- Network baseline development
- Anomaly detection
- Attack pattern recognition
- Incident response procedures

### Exam Tips
- Understand common port numbers
- Know protocol headers and flags
- Practice with filtering syntax
- Study attack signatures
- Review log analysis techniques

---

## Additional Resources

### Reference Materials
- RFC documents for protocols
- Wireshark User Guide
- NIST Cybersecurity Framework
- SANS Network Forensics courses

### Online Tools
- Packet captures for practice
- Online Wireshark tutorials
- Protocol reference guides
- Security blogs and forums

### Certification Paths
- CompTIA CySA+
- GCIH (GIAC Certified Incident Handler)
- GNFA (GIAC Network Forensic Analyst)
- CISSP (Information Systems Security Professional)

---

## Summary
Network traffic analysis is a critical skill for cybersecurity professionals. Through proper understanding of protocols, effective use of analysis tools, and systematic investigation techniques, analysts can identify threats, investigate incidents, and maintain network security. Practice with real-world scenarios and continuous learning are essential for developing expertise in this field.