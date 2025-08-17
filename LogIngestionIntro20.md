# Threat Hunting Basics
## CySA+ Proactive Security Analysis

---

## What is Threat Hunting

Threat Hunting is the proactive and iterative process of searching through networks, endpoints, and datasets to detect and isolate advanced threats that evade existing security solutions. Unlike traditional reactive security approaches, threat hunting assumes that adversaries are already present in the environment and actively seeks them out.

### Key Characteristics
- Proactive approach - Actively searching for threats rather than waiting for alerts
- Human-driven analysis - Skilled analysts using intuition and expertise
- Hypothesis-based - Starting with educated assumptions about potential threats
- Iterative process - Continuous refinement of techniques and understanding
- Intelligence-informed - Leveraging threat intelligence to guide investigations

---

## Why Threat Hunting is Essential

### Limitations of Traditional Security

#### Alert Fatigue
- SOCs receive thousands of alerts daily
- High false positive rates reduce effectiveness
- Important threats may be missed in the noise
- Analysts become desensitized to alerts

#### Dwell Time Problem
- Average dwell time 200+ days before detection
- Advanced threats operate undetected for months
- Traditional tools focus on perimeter defense
- Internal lateral movement often goes unnoticed

#### Sophisticated Threat Evolution
- Living-off-the-land techniques - Using legitimate tools maliciously
- Fileless attacks - Memory-only malware with no file signatures
- Polymorphic malware - Self-modifying code to evade signatures
- Social engineering - Human-based attacks bypassing technical controls

### Benefits of Proactive Hunting

#### Reduced Dwell Time
- Active searching discovers threats faster
- Prevents long-term compromise damage
- Reduces data exfiltration opportunities
- Minimizes lateral movement impact

#### Enhanced Detection Capabilities
- Discovers threats missed by automated tools
- Identifies subtle indicators of compromise
- Uncovers advanced persistent threats (APTs)
- Reveals insider threats and privilege abuse

#### Improved Security Posture
- Better understanding of organizational attack surface
- Identification of security gaps and blind spots
- Enhanced incident response capabilities
- Strengthened threat intelligence program

---

## The Threat Hunting Process

### 1. Hypothesis Development

#### Creating Effective Hypotheses
A good hunting hypothesis should be
- Specific - Clear and focused on particular threats or techniques
- Testable - Can be validated or disproven with available data
- Intelligence-driven - Based on current threat landscape knowledge
- Relevant - Applicable to the organization's environment and risk profile

#### Hypothesis Sources
Threat Intelligence
- Current campaign reports from threat intelligence providers
- MITRE ATT&CK technique analysis
- Industry-specific threat trends
- Government advisories and alerts

Environmental Observations
- Unusual network traffic patterns
- Anomalous user behavior
- System performance irregularities
- Security tool blind spots

Example Hypotheses
- Adversaries are using PowerShell for fileless persistence in our Windows environment
- Attackers may be leveraging WMI for lateral movement between domain controllers
- Threat actors could be exfiltrating data through DNS tunneling

### 2. Data Collection and Preparation

#### Essential Data Sources

Network Data
- NetflowsFlow records - Network traffic metadata
- DNS logs - Domain resolution requests and responses
- Proxy logs - Web traffic and URL filtering data
- Firewall logs - Network connection and blocking information
- DHCP logs - IP address assignment tracking

Endpoint Data
- Process execution logs - Program starts, stops, and command lines
- File system changes - File creation, modification, and deletion
- Registry modifications - Windows registry key changes
- Authentication events - Login attempts and privilege changes
- Network connections - Outbound and inbound connections from hosts

Application Logs
- Web server logs - HTTP requests and application errors
- Database logs - Query execution and access patterns
- Email logs - Message routing and attachment processing
- Cloud service logs - SaaS and IaaS platform activities

#### Data Quality Considerations
- Completeness - Ensure comprehensive coverage of critical assets
- Timeliness - Real-time or near real-time data availability
- Accuracy - Validate data integrity and eliminate corruption
- Retention - Sufficient historical data for trend analysis
- Normalization - Consistent formatting across different sources

### 3. Investigation and Analysis

#### Analytical Techniques

Statistical Analysis
- Frequency analysis - Identifying rare or unusual occurrences
- Trend analysis - Detecting changes in baseline behavior
- Clustering - Grouping similar activities or entities
- Outlier detection - Finding anomalous data points

Pattern Recognition
- Time-based patterns - Identifying periodic or scheduled activities
- Geolocation analysis - Unusual geographic access patterns
- Communication patterns - Abnormal network communication flows
- Behavioral patterns - Deviations from normal user or system behavior

Correlation Analysis
- Cross-dataset correlation - Linking events across multiple data sources
- Timeline analysis - Sequencing events to understand attack progression
- Entity relationship mapping - Understanding connections between users, systems, and activities
- IOC pivoting - Using one indicator to discover related threats

#### Hunting Methodologies

IOC-Based Hunting
1. Start with known indicators of compromise
2. Search for presence of IOCs in environment
3. Pivot from discovered IOCs to find related activities
4. Expand investigation based on new findings

TTP-Based Hunting
1. Focus on adversary tactics, techniques, and procedures
2. Look for behavioral evidence of specific techniques
3. Use MITRE ATT&CK framework as guidance
4. Search for technique variations and adaptations

Anomaly-Based Hunting
1. Establish baseline of normal activities
2. Identify deviations from baseline behavior
3. Investigate anomalies for potential threats
4. Refine understanding of normal vs. suspicious

### 4. Documentation and Reporting

#### Investigation Documentation
- Hypothesis statement - Original theory being tested
- Data sources used - Specific logs and datasets analyzed
- Analysis methodology - Techniques and tools employed
- Findings summary - Key discoveries and evidence
- Recommendations - Suggested actions and improvements

#### Threat Intelligence Development
- New IOCs identified - Previously unknown indicators discovered
- TTP documentation - Observed adversary techniques and procedures
- Attribution insights - Potential threat actor identification
- Campaign analysis - Broader attack context and objectives

---

## Threat Hunting Frameworks and Models

### The Hunting Maturity Model

#### Level 0 Initial (Ad Hoc)
- Characteristics Sporadic, unstructured hunting activities
- Capabilities Basic log analysis and manual investigation
- Tools Standard SIEM queries and basic search tools
- Outcomes Limited threat discovery, inconsistent methodology

#### Level 1 Minimal (Procedure-Driven)
- Characteristics Basic procedures and defined processes
- Capabilities Routine hunting based on IOCs and signatures
- Tools Enhanced SIEM capabilities and threat intelligence feeds
- Outcomes Improved consistency in hunting activities

#### Level 2 Procedural (Data-Driven)
- Characteristics Data analytics and statistical analysis
- Capabilities Behavior-based hunting and anomaly detection
- Tools Advanced analytics platforms and custom queries
- Outcomes Better detection of unknown threats

#### Level 3 Innovative (Intelligence-Driven)
- Characteristics Hypothesis-driven hunting based on threat intelligence
- Capabilities Advanced correlation and machine learning assistance
- Tools Threat hunting platforms and automation tools
- Outcomes Proactive threat discovery and improved dwell time

#### Level 4 Leading (Automated)
- Characteristics Automated hunting workflows with human oversight
- Capabilities Machine learning-driven hypothesis generation
- Tools AI-powered hunting platforms and orchestration
- Outcomes Continuous threat discovery with minimal manual effort

### SANS Threat Hunting Framework

#### 1. Hypothesis Generation
- Develop testable theories about potential threats
- Base hypotheses on threat intelligence and environmental factors
- Prioritize hypotheses based on organizational risk

#### 2. Investigation via Tools and Techniques
- Use appropriate analytical tools and methodologies
- Combine multiple data sources for comprehensive analysis
- Apply statistical and behavioral analysis techniques

#### 3. Uncover New Patterns and TTPs
- Identify previously unknown threat indicators
- Document new adversary techniques and procedures
- Develop understanding of attack progression

#### 4. Inform and Enrich Analytics
- Feed discoveries back into detection systems
- Improve existing security controls and monitoring
- Share intelligence with broader security community

---

## Threat Hunting Tools and Technologies

### SIEM and Log Analysis Platforms

#### Splunk
Capabilities
- Powerful search and correlation engine
- Advanced visualization and dashboards
- Machine learning and statistical analysis
- Custom app development for specific hunting needs

Example Hunt Query
```spl
index=windows EventCode=4688 
 eval cmdline=lower(CommandLine) 
 search cmdline=powershell AND cmdline=-enc 
 stats count by Computer, User, CommandLine 
 where count  5
```

#### Elastic Security (ELK Stack)
Components
- Elasticsearch - Search and analytics engine
- Logstash - Data processing pipeline
- Kibana - Visualization and dashboard interface
- Beats - Lightweight data shippers

Example Hunt Query
```json
{
  query {
    bool {
      must [
        {match {event.category process}},
        {wildcard {process.command_line powershell -enc}}
      ]
    }
  }
}
```

### Endpoint Detection and Response (EDR)

#### CrowdStrike Falcon
- Real-time endpoint visibility and response
- Behavioral analytics and machine learning
- Threat intelligence integration
- Automated hunting and response capabilities

#### Carbon Black (VMware)
- Continuous endpoint monitoring and recording
- Process behavior analysis and tracking
- Binary analysis and reputation scoring
- Custom hunting queries and investigations

#### Microsoft Defender ATP
- Windows-native endpoint protection and response
- Advanced hunting with KQL (Kusto Query Language)
- Threat intelligence and attack surface reduction
- Integration with Microsoft security ecosystem

### Network Analysis Tools

#### Wireshark
- Deep packet inspection and protocol analysis
- Network traffic reconstruction and analysis
- Custom filters and analysis plugins
- Forensic analysis capabilities

#### Zeek (formerly Bro)
- Network security monitoring framework
- Protocol analysis and metadata extraction
- Custom script development for specific hunting needs
- Integration with threat intelligence feeds

#### NetworkMiner
- Network forensics and packet analysis
- File extraction and reconstruction
- Host and service discovery
- Timeline analysis and reporting

### Threat Intelligence Platforms

#### MISP (Malware Information Sharing Platform)
- Open-source threat intelligence sharing
- IOC management and correlation
- Event tracking and analysis
- Community-driven intelligence feeds

#### ThreatConnect
- Commercial threat intelligence platform
- IOC management and orchestration
- Custom data source integration
- Analytical workflow automation

---

## Hunting Techniques and Methodologies

### Stack Counting
A technique for identifying anomalous activities by analyzing the frequency of similar events.

#### Process
1. Group similar events - Collect events with common characteristics
2. Count occurrences - Tally frequency of each unique event
3. Identify outliers - Find events with unusually low or high counts
4. Investigate anomalies - Examine outliers for potential threats

#### Example DNS Stack Counting
```sql
SELECT domain, COUNT() as request_count
FROM dns_logs 
WHERE timestamp  NOW() - INTERVAL 24 HOUR
GROUP BY domain
ORDER BY request_count ASC
LIMIT 100;
```

Analysis Domains with very few requests might indicate
- Domain generation algorithm (DGA) domains
- Command and control infrastructure
- Data exfiltration staging domains

### Behavioral Analysis

#### User Behavior Analysis
Normal Baseline Establishment
- Login times and patterns
- File access patterns
- Application usage
- Network resource utilization

Anomaly Detection
- Off-hours access
- Unusual file access volumes
- Geographic anomalies
- Privilege escalation activities

#### System Behavior Analysis
Process Analysis
- Parent-child process relationships
- Process execution timing
- Resource consumption patterns
- Network communication behaviors

Example Hunt Unusual Parent-Child Relationships
```spl
index=windows EventCode=4688
 eval process_path=lower(New_Process_Name)
 eval parent_path=lower(Creator_Process_Name)
 where match(parent_path, .winword.exe.) AND match(process_path, .powershell.exe.)
 table _time, Computer_Name, Account_Name, process_path, parent_path, Process_Command_Line
```

### Timeline Analysis
Reconstructing attack sequences by analyzing events in chronological order.

#### Steps
1. Event collection - Gather relevant events from multiple sources
2. Time normalization - Ensure consistent timestamp formats
3. Chronological ordering - Sort events by occurrence time
4. Pattern identification - Look for suspicious event sequences
5. Gap analysis - Identify missing events or time periods

#### Example Timeline Investigation
```
101532 - User login from external IP
101645 - Unusual PowerShell execution
101712 - Network connection to external domain
101833 - File creation in temp directory
101941 - Registry modification for persistence
102115 - Data access in sensitive directory
```

### Clustering and Grouping

#### Entity Clustering
Group similar entities (users, hosts, processes) based on behavioral characteristics.

K-means Clustering Example
- Cluster users based on login patterns, file access, and application usage
- Identify users that don't fit typical clusters
- Investigate outlier users for potential compromise

#### Activity Clustering
Group similar activities to identify patterns and anomalies.

Process Clustering
- Cluster processes by resource usage patterns
- Identify processes with unusual resource consumption
- Investigate resource-intensive processes for potential malware

---

## Practical Hunting Scenarios

### Scenario 1 Living-off-the-Land Attack Detection

#### Hypothesis
Adversaries are using legitimate Windows utilities like PowerShell and WMI for malicious activities

#### Investigation Approach
1. Baseline establishment - Understand normal PowerShell usage patterns
2. Anomaly identification - Look for unusual PowerShell executions
3. Context analysis - Examine parent processes and command lines
4. Lateral movement detection - Track WMI usage across systems

#### Hunt Query Example
```spl
index=windows (EventCode=4688 OR EventCode=4103)
 eval process=lower(coalesce(New_Process_Name, ContextInfo))
 where match(process, .powershell.)
 eval encoded=if(match(Process_Command_Line, .-enc.), true, false)
 where encoded=true
 stats count by Computer_Name, Account_Name, Process_Command_Line
 where count  5
```

#### Expected Findings
- PowerShell executions with base64-encoded commands
- Unusual parent processes spawning PowerShell
- PowerShell network connections to external domains
- WMI queries for system reconnaissance

### Scenario 2 Data Exfiltration Hunt

#### Hypothesis  
Sensitive data is being exfiltrated through DNS tunneling or unusual network protocols

#### Investigation Approach
1. Traffic volume analysis - Identify hosts with unusual outbound traffic
2. Protocol analysis - Look for non-standard protocol usage
3. DNS analysis - Examine DNS queries for tunneling indicators
4. File access correlation - Correlate file access with network activity

#### Hunt Query Example
```spl
index=network dest_port!=80 AND dest_port!=443 AND dest_port!=53
 stats sum(bytes_out) as total_bytes by src_ip, dest_ip, dest_port
 where total_bytes  10000000
 sort -total_bytes
```

#### Expected Findings
- Large data transfers over unusual ports
- DNS queries with unusual query lengths or patterns
- File access followed by immediate network activity
- Encrypted traffic to suspicious destinations

### Scenario 3 Credential Harvesting Detection

#### Hypothesis
Attackers are harvesting credentials using techniques like LSASS dumping or Kerberoasting

#### Investigation Approach
1. LSASS access monitoring - Look for unusual LSASS process access
2. Kerberos ticket analysis - Examine Kerberos ticket requests
3. Credential dumping tool detection - Search for known credential theft tools
4. Account usage analysis - Track unusual account authentication patterns

#### Hunt Query Example
```spl
index=windows EventCode=4656
 where Object_Name=lsass.exe AND Access_Mask=0x1010
 eval process_name=lower(Process_Name)
 where NOT match(process_name, .(systemwinlogoncsrsswininit).)
 table _time, Computer_Name, Subject_Account_Name, Process_Name, Object_Name
```

#### Expected Findings
- Non-system processes accessing LSASS memory
- Unusual Kerberos ticket requests (potential Kerberoasting)
- Execution of known credential dumping tools
- Accounts used from multiple geographic locations

---

## Hunting Metrics and Measurement

### Effectiveness Metrics

#### Threat Detection Metrics
- Threats discovered - Number of genuine threats identified through hunting
- Dwell time reduction - Decrease in average time threats remain undetected
- False positive rate - Percentage of investigations that don't yield threats
- Coverage metrics - Percentage of environment monitored and analyzed

#### Operational Metrics
- Hunt frequency - Number of hunting activities conducted per period
- Investigation time - Average time spent on each hunting investigation
- Hypothesis validation rate - Percentage of hypotheses that lead to discoveries
- Tool utilization - Effectiveness of different hunting tools and techniques

### Maturity Assessment

#### Capability Metrics
- Data source coverage - Percentage of critical systems providing hunting data
- Analyst skill level - Proficiency ratings of hunting team members
- Automation level - Percentage of hunting activities automated
- Intelligence integration - Effectiveness of threat intelligence utilization

#### Organizational Impact
- Security posture improvement - Measurable enhancement in security controls
- Incident response enhancement - Improved incident detection and response
- Cost avoidance - Financial impact of prevented security incidents
- Stakeholder satisfaction - Feedback from security leadership and business units

---

## Building a Threat Hunting Program

### Program Foundation

#### Organizational Prerequisites
- Executive support - Leadership commitment to hunting program
- Budget allocation - Sufficient funding for tools, training, and personnel
- Cultural readiness - Organization comfortable with proactive security measures
- Data availability - Adequate logging and data collection capabilities

#### Team Structure
Hunt Team Lead
- Program management and strategic direction
- Stakeholder communication and reporting
- Resource allocation and priority setting
- Performance measurement and optimization

Senior Threat Hunters
- Advanced analysis and complex investigations
- Methodology development and refinement
- Tool evaluation and implementation
- Junior hunter mentoring and training

Junior Threat Hunters
- Basic hunting activities and routine investigations
- Data collection and preparation
- Report generation and documentation
- Skill development and training participation

#### Skills and Competencies
Technical Skills
- Log analysis and SIEM proficiency
- Network traffic analysis
- Scripting and automation (Python, PowerShell)
- Operating system internals knowledge
- Malware analysis fundamentals

Analytical Skills
- Critical thinking and problem-solving
- Pattern recognition and statistical analysis
- Hypothesis development and testing
- Research and intelligence analysis
- Communication and documentation

### Implementation Roadmap

#### Phase 1 Foundation (Months 1-3)
- Data source identification - Catalog available logs and data
- Tool selection and deployment - Choose and implement hunting tools
- Team recruitment and training - Build hunting team capabilities
- Initial process development - Create basic hunting procedures

#### Phase 2 Operational (Months 4-9)
- Regular hunting activities - Establish routine hunting operations
- Hypothesis library development - Build collection of testable theories
- Integration with SOC - Coordinate with existing security operations
- Metrics and measurement - Implement performance tracking

#### Phase 3 Optimization (Months 10-12)
- Process refinement - Improve hunting methodologies and efficiency
- Automation implementation - Automate routine hunting tasks
- Advanced technique adoption - Implement sophisticated analysis methods
- Program expansion - Scale hunting activities and coverage

#### Phase 4 Maturation (Year 2+)
- Continuous improvement - Regular program assessment and enhancement
- Innovation and research - Develop new hunting techniques and approaches
- Knowledge sharing - Contribute to industry hunting community
- Strategic integration - Full integration with organizational security strategy

---

## Common Challenges and Solutions

### Technical Challenges

#### Data Quality Issues
Challenge Incomplete, inconsistent, or unreliable data sources
Solutions
- Implement data validation and quality checks
- Establish data normalization procedures
- Invest in improved logging infrastructure
- Create data quality metrics and monitoring

#### Tool Limitations
Challenge Hunting tools lack necessary capabilities or integration
Solutions
- Evaluate and select appropriate hunting platforms
- Develop custom scripts and automation
- Integrate multiple tools for comprehensive coverage
- Build relationships with tool vendors for enhancement requests

#### Scale and Volume
Challenge Overwhelming amounts of data to analyze
Solutions
- Implement data sampling and filtering strategies
- Use statistical analysis to focus on anomalies
- Automate routine analysis tasks
- Prioritize hunting activities based on risk

### Organizational Challenges

#### Resource Constraints
Challenge Limited budget, personnel, or time for hunting activities
Solutions
- Start small with focused hunting activities
- Leverage existing tools and capabilities
- Partner with other teams for resource sharing
- Demonstrate value to justify additional investment

#### Skill Gaps
Challenge Lack of experienced threat hunters or analytical skills
Solutions
- Invest in training and skill development programs
- Hire experienced hunters or consultants
- Participate in industry training and certification programs
- Create mentorship and knowledge sharing programs

#### Cultural Resistance
Challenge Organization resistant to proactive security measures
Solutions
- Demonstrate value through successful threat discoveries
- Educate stakeholders on hunting benefits and necessity
- Start with non-disruptive hunting activities
- Build relationships and trust with other teams

---

## Future of Threat Hunting

### Emerging Technologies

#### Artificial Intelligence and Machine Learning
- Automated hypothesis generation - AI suggests hunting theories
- Anomaly detection enhancement - ML improves abnormal behavior identification
- Pattern recognition advancement - Deep learning identifies complex patterns
- Natural language processing - AI analyzes unstructured threat intelligence

#### Cloud and Container Security
- Multi-cloud hunting - Hunting across diverse cloud environments
- Container behavior analysis - Specialized hunting for containerized applications
- Serverless security - Hunting in function-as-a-service environments
- Infrastructure as code analysis - Security analysis of automated deployments

#### Internet of Things (IoT) and Operational Technology (OT)
- IoT device behavior analysis - Hunting in connected device environments
- OT network monitoring - Industrial system threat hunting
- Edge computing security - Distributed hunting capabilities
- Legacy system integration - Hunting in hybrid traditionalmodern environments

### Industry Evolution

#### Threat Landscape Changes
- Nation-state sophistication - Advanced persistent threats requiring enhanced hunting
- Supply chain attacks - Complex multi-vector attack hunting
- Living-off-the-land evolution - More sophisticated legitimate tool abuse
- Insider threat complexity - Enhanced behavioral analysis requirements

#### Regulatory and Compliance
- Compliance requirements - Regulatory mandates for proactive threat detection
- Incident reporting standards - Enhanced documentation and reporting requirements
- Privacy considerations - Balancing hunting effectiveness with privacy protection
- International cooperation - Cross-border threat intelligence and hunting collaboration

---

## Conclusion

Threat hunting represents a critical evolution in cybersecurity from reactive to proactive defense. By actively searching for threats that evade traditional security controls, organizations can significantly reduce dwell time, improve their security posture, and better understand their threat landscape.

Key Success Factors

1. Start with solid foundations - Ensure adequate data collection and analysis capabilities
2. Invest in people - Skilled analysts are the cornerstone of effective hunting programs
3. Develop systematic approaches - Consistent methodologies improve effectiveness and efficiency
4. Measure and improve continuously - Regular assessment and optimization drive program success
5. Integrate with existing security operations - Hunting should complement, not compete with other security functions
6. Stay current with threat landscape - Continuous learning and adaptation to emerging threats
7. Share knowledge and collaborate - Participate in industry hunting community for mutual benefit

Threat hunting is not just a technical discipline but a mindset shift toward proactive, intelligence-driven security. Organizations that successfully implement threat hunting programs will be better positioned to defend against sophisticated adversaries and protect their critical assets in an increasingly complex threat environment.