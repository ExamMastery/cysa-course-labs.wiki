# Wireshark for CySA+
## Essential Network Analysis Tools

### Course Overview
This course provides comprehensive training on Wireshark, the world's most popular network protocol analyzer, with specific focus on skills required for the CompTIA CySA+ certification. Students will master packet capture, analysis techniques, and security investigation methods using Wireshark.

---

## Learning Objectives
By the end of this course, students will be able to
- Navigate the Wireshark interface efficiently
- Configure capture settings for different scenarios
- Apply advanced filtering techniques for targeted analysis
- Identify security threats and attack patterns
- Perform incident response investigations using Wireshark
- Optimize Wireshark performance for enterprise environments

---

## Module 1 Wireshark Fundamentals

### Installation and Setup
- System Requirements
  - Windows, macOS, Linux compatibility
  - Administrative privileges for packet capture
  - Network interface access requirements
  - Memory and storage considerations

- Installation Process
  - Download from official source (wireshark.org)
  - WinPcapNpcap installation (Windows)
  - Permission configuration (LinuxmacOS)
  - Initial configuration verification

### Interface Overview
- Main Window Components
  - Menu bar and toolbar
  - Packet list pane
  - Packet details pane
  - Packet bytes pane
  - Status bar information

- Key Interface Elements
  - Capture interfaces list
  - Display filter toolbar
  - Column customization
  - Time display options
  - Color coding system

---

## Module 2 Capture Configuration

### Interface Selection
- Physical Interfaces
  - Ethernet adapters
  - Wireless interfaces
  - USB network adapters
  - Virtual interfaces

- Capture Options
  - Promiscuous mode
  - Monitor mode (wireless)
  - Buffer size configuration
  - File output settings
  - Ring buffer options

### Capture Filters (BPF Syntax)
- Basic Syntax
  ```
  host 192.168.1.1
  net 192.168.1.024
  port 80
  portrange 1000-2000
  ```

- Protocol Filters
  ```
  tcp
  udp
  icmp
  arp
  ip6
  ```

- Directional Filters
  ```
  src host 192.168.1.1
  dst net 10.0.0.08
  src or dst port 53
  ```

- Complex Filters
  ```
  tcp port 80 and host 192.168.1.1
  udp port 53 or tcp port 53
  not broadcast and not multicast
  ```

### Capture Scenarios
- Live Network Capture
  - Real-time monitoring
  - Continuous capture
  - Scheduled captures

- File-based Analysis
  - Importing packet captures
  - Merging capture files
  - Splitting large captures

---

## Module 3 Display Filters

### Display Filter Syntax
- Field References
  ```
  ip.addr
  tcp.port
  http.host
  dns.qry.name
  ssl.handshake.type
  ```

- Comparison Operators
  ```
  ==  (equals)
  !=  (not equals)
     (greater than)
     (less than)
  =  (greater than or equal)
  =  (less than or equal)
  ```

- Logical Operators
  ```
  and  (&&)
  or   ()
  not  (!)
  xor
  ```

### Common Display Filters

#### Network Layer Filters
```
ip.addr == 192.168.1.1
ip.src == 10.0.0.1
ip.dst == 172.16.1.024
ip.ttl  64
ip.flags.df == 1
```

#### Transport Layer Filters
```
tcp.port == 80
tcp.srcport == 443
tcp.dstport in {80 443 8080}
tcp.flags.syn == 1
tcp.flags.reset == 1
tcp.stream eq 0
udp.port == 53
udp.length  1000
```

#### Application Layer Filters
```
http.request.method == GET
http.response.code == 200
http.host contains example.com
dns.qry.name == malware.com
ssl.handshake.type == 1
smtp.command == RCPT
```

#### Security-Focused Filters
```
tcp.flags.syn == 1 and tcp.flags.ack == 0
icmp.type == 8
arp.opcode == 1
tcp.analysis.retransmission
tcp.analysis.duplicate_ack
http.request.method == POST and http.content_type contains form
```

### Filter Building Techniques
- Right-click filtering
- Apply as Filter options
- Prepare as Filter options
- Filter expression builder
- Filter bookmarks

---

## Module 4 Packet Analysis Techniques

### Protocol Dissection
- Automatic Protocol Detection
  - Port-based identification
  - Heuristic dissectors
  - Protocol hierarchy statistics

- Manual Protocol Assignment
  - Decode As functionality
  - Custom port assignments
  - Protocol preferences

### Stream Analysis
- TCP Stream Following
  - Follow TCP Stream
  - Stream reassembly
  - Conversation analysis
  - Stream filtering

- UDP Stream Analysis
  - Follow UDP Stream
  - Datagram reconstruction
  - Session identification

### Time Analysis
- Time Display Formats
  - Absolute time
  - Relative time
  - Delta time
  - Epoch time

- Time-based Filtering
  ```
  frame.time = 2024-01-01 000000
  frame.time_delta  1.0
  frame.time_relative  30
  ```

---

## Module 5 Security Analysis with Wireshark

### Attack Pattern Recognition

#### Port Scanning Detection
```
# SYN Scan Detection
tcp.flags.syn == 1 and tcp.flags.ack == 0

# Port Scan Identification
tcp.connection.rst or tcp.flags.reset == 1

# Multiple Destination Ports from Same Source
tcp.srcport and tcp.dstport
```

#### DoS Attack Analysis
```
# SYN Flood Detection
tcp.flags.syn == 1 and tcp.flags.ack == 0

# ICMP Flood
icmp and frame.len  1000

# UDP Flood
udp and frame.len  500
```

#### Suspicious Traffic Patterns
```
# Large Data Transfers
tcp.len  1460

# DNS Tunneling
dns.qry.name matches ......

# Beaconing Activity
frame.time_delta  60 and frame.time_delta  65
```

### Malware Communication Analysis
- Command and Control (C2) Traffic
  - Regular beaconing patterns
  - Unusual ports and protocols
  - Encrypted communications
  - Domain generation algorithms (DGA)

- Data Exfiltration Detection
  - Large outbound transfers
  - Unusual protocols for data transfer
  - Base64 encoded data streams
  - Off-hours communication

### Network Forensics
- Evidence Collection
  - Packet capture integrity
  - Chain of custody considerations
  - Export capabilities
  - Report generation

- Timeline Reconstruction
  - Chronological analysis
  - Event correlation
  - Communication mapping
  - Attack progression tracking

---

## Module 6 Advanced Analysis Features

### Statistics and Analytics
- Protocol Hierarchy
  - Traffic distribution by protocol
  - Bandwidth utilization analysis
  - Protocol anomaly detection

- Conversations
  - Endpoint communication analysis
  - Traffic volume assessment
  - Connection duration analysis

- Endpoints
  - Host activity analysis
  - Geographic distribution
  - Traffic pattern identification

### Graphical Analysis Tools
- IO Graphs
  - Traffic patterns over time
  - Protocol-specific graphs
  - Custom metric visualization
  - Anomaly identification

- Flow Graph
  - Communication sequence analysis
  - Protocol interaction visualization
  - Attack progression tracking

### Expert System
- Automatic Problem Detection
  - TCP analysis warnings
  - Performance issues
  - Security concerns
  - Protocol violations

- Expert Info Levels
  - Chat (informational)
  - Note (noteworthy)
  - Warn (unusual)
  - Error (problems)

---

## Module 7 Specialized Analysis Scenarios

### Web Traffic Analysis
```
# HTTP Methods Analysis
http.request.method

# Status Code Filtering
http.response.code = 400

# Cookie Analysis
http.cookie or http.set_cookie

# User Agent Strings
http.user_agent

# Suspicious Web Traffic
http.request.uri contains php
http.response.code == 200 and http.content_length  100
```

### DNS Analysis
```
# DNS Queries and Responses
dns.flags.response == 0  # Queries
dns.flags.response == 1  # Responses

# DNS Record Types
dns.qry.type == 1   # A records
dns.qry.type == 28  # AAAA records
dns.qry.type == 5   # CNAME records

# Suspicious DNS Activity
dns.qry.name contains dga
dns.response.code == 3  # NXDOMAIN
```

### Email Traffic Analysis
```
# SMTP Commands
smtp.command

# Email Content Analysis
smtp.data.fragments

# Authentication Analysis
smtp.auth

# Suspicious Email Patterns
smtp.command == RCPT and smtp.parameter contains @
```

### Encrypted Traffic Analysis
```
# TLSSSL Analysis
ssl.handshake.type
ssl.record.content_type
tls.handshake.certificate

# Certificate Analysis
x509sat.uTF8String
x509ce.dNSName

# Cipher Suite Analysis
ssl.handshake.ciphersuite
```

---

## Module 8 Performance Optimization

### Memory Management
- Buffer Configuration
  - Ring buffer settings
  - Memory usage optimization
  - Large capture handling

### Display Optimization
- Column Configuration
  - Custom column creation
  - Column ordering
  - Display optimization

- Color Rules
  - Traffic classification
  - Priority highlighting
  - Custom color schemes

### Large File Handling
- File Splitting
  - Time-based splitting
  - Size-based splitting
  - Packet-based splitting

- Selective Loading
  - Range specification
  - Filter-based loading
  - Incremental analysis

---

## Module 9 Automation and Scripting

### Command Line Tools
- TShark Usage
  ```bash
  # Basic capture
  tshark -i eth0 -w capture.pcap

  # Filtered capture
  tshark -i eth0 -f port 80 -w web_traffic.pcap

  # Analysis with output
  tshark -r capture.pcap -Y http -T fields -e ip.src -e ip.dst
  ```

- Batch Processing
  - Multiple file analysis
  - Automated report generation
  - Statistical extraction

### Export Options
- Packet Data Export
  - CSV format
  - JSON format
  - XML format
  - Plain text

- Statistical Exports
  - Summary reports
  - Conversation data
  - Protocol statistics

---

## Module 10 CySA+ Exam Focus Areas

### Key Exam Topics
- Packet Analysis Skills
  - Protocol identification
  - Traffic flow analysis
  - Anomaly detection
  - Security event correlation

- Tool Proficiency
  - Interface navigation
  - Filter application
  - Statistical analysis
  - Report generation

### Common Exam Scenarios
1. Identifying Port Scans
   - Recognizing scan patterns
   - Distinguishing scan types
   - Analyzing source behavior

2. Detecting Data Exfiltration
   - Unusual traffic patterns
   - Large data transfers
   - Covert channels

3. Malware Communication
   - C2 traffic identification
   - Beaconing patterns
   - Protocol anomalies

4. Network Reconnaissance
   - Information gathering attempts
   - Service enumeration
   - OS fingerprinting

### Exam Tips
- Practice with sample captures
- Memorize common filter syntax
- Understand protocol behaviors
- Know attack signatures
- Be familiar with statistical analysis

---

## Module 11 Hands-On Labs

### Lab 1 Basic Interface and Capture
- Objectives Master basic operations
- Activities 
  - Interface setup and capture
  - Basic filtering
  - Packet examination

### Lab 2 Web Traffic Analysis
- Objectives Analyze HTTPHTTPS traffic
- Activities
  - HTTP requestresponse analysis
  - Cookie tracking
  - Authentication examination

### Lab 3 Attack Detection
- Objectives Identify security threats
- Activities
  - Port scan detection
  - DoS attack analysis
  - Malware communication

### Lab 4 Network Forensics
- Objectives Investigate security incidents
- Activities
  - Timeline reconstruction
  - Evidence collection
  - Report generation

### Lab 5 Advanced Analysis
- Objectives Master complex scenarios
- Activities
  - Multi-protocol analysis
  - Encrypted traffic examination
  - Statistical correlation

---

## Module 12 Best Practices and Tips

### Capture Best Practices
- Strategic Placement
  - Network tap locations
  - Mirror port configuration
  - Traffic flow considerations

- Legal and Ethical Considerations
  - Privacy requirements
  - Data retention policies
  - Compliance obligations

### Analysis Workflow
1. Initial Assessment
   - Quick overview of capture
   - Protocol distribution check
   - Time range verification

2. Focused Analysis
   - Apply relevant filters
   - Examine suspicious patterns
   - Follow communication flows

3. Correlation and Validation
   - Cross-reference with other data
   - Validate findings
   - Document evidence

### Performance Tips
- Use capture filters when possible
- Limit display columns for large files
- Save filtered results as new files
- Use profiles for different scenarios
- Regular cleanup of temporary files

---

## Troubleshooting Common Issues

### Capture Problems
- Permission Issues
  - Administratorroot access
  - Interface access rights
  - Firewall configurations

- Performance Issues
  - Buffer overflows
  - Dropped packets
  - System resource constraints

### Analysis Challenges
- Large File Handling
  - Memory limitations
  - Processing time
  - Display responsiveness

- Protocol Issues
  - Unknown protocols
  - Malformed packets
  - Encryption barriers

---

## Additional Resources

### Reference Materials
- Wireshark User Guide
- Protocol RFCs
- Security analysis guides
- CySA+ study materials

### Online Resources
- Wireshark Wiki
- Sample capture files
- Video tutorials
- Community forums

### Certification Preparation
- Practice examinations
- Lab environments
- Study groups
- Professional training

---

## Summary
Wireshark is an indispensable tool for cybersecurity analysts, providing deep visibility into network communications and enabling effective threat detection and incident response. Mastery of Wireshark's capabilities, from basic packet capture to advanced analysis techniques, is essential for success in the CySA+ examination and professional cybersecurity practice. Regular practice with diverse network scenarios and continuous learning of new features will ensure proficiency in this critical security tool.