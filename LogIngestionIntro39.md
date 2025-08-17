# Linux Log Analysis
## CySA+ Auth, System & Application Logs

### Course Overview
This course covers essential concepts and practical skills for analyzing Linux logs in cybersecurity investigations, focusing on authentication, system, and application logs aligned with CySA+ certification objectives.

---

## Learning Objectives
By the end of this course, students will be able to
- Understand Linux logging architecture and mechanisms
- Analyze authentication logs for security incidents
- Investigate system logs for anomalies and threats
- Examine application logs for security-relevant events
- Implement effective log monitoring and alerting strategies
- Apply log analysis skills to incident response scenarios

---

## Module 1 Linux Logging Fundamentals

### Linux Logging Architecture

#### Syslog System
The traditional UnixLinux logging system that handles system messages.

Key Components
- Syslog daemon `rsyslog`, `syslog-ng`, or legacy `syslogd`
- Facilities Categories of programsservices generating messages
- PrioritiesSeverities Importance levels of log messages
- Log files Storage locations for different types of messages

#### SystemD Journal
Modern Linux systems use systemd with journald for centralized logging.

Features
- Binary format Structured, indexed log storage
- Centralized collection Single location for all system logs
- Metadata rich Extended information about each log entry
- Persistent storage Configurable log retention

#### Rsyslog Configuration
```bash
# Main configuration file
etcrsyslog.conf

# Additional configuration directory
etcrsyslog.d

# Common configuration syntax
facility.priority    destination
```

### Log File Locations

#### Standard Log Directories
```bash
varlog              # Primary log directory
varlogmessages      # General system messages
varlogsyslog        # System log (DebianUbuntu)
varlogsecure        # Authentication logs (RHELCentOS)
varlogauth.log      # Authentication logs (DebianUbuntu)
varlogkern.log      # Kernel messages
varlogdmesg         # Devicedriver messages
```

#### Application-Specific Logs
```bash
varlogapache2      # Apache web server
varlognginx        # Nginx web server
varlogmysql        # MySQL database
varlogpostgresql   # PostgreSQL database
varlogmail.log      # Mail server logs
varlogaudit        # Audit daemon logs
```

### Log Formats and Structure

#### Standard Syslog Format
```
Timestamp Hostname Process[PID] Message
```

#### Example Log Entry
```
Oct 15 142345 webserver sshd[1234] Failed password for root from 192.168.1.100 port 22 ssh2
```

#### Systemd Journal Format
```bash
# View journal entries with full details
journalctl -o verbose

# Key fields in journal entries
_HOSTNAME=
_SYSTEMD_UNIT=
MESSAGE=
PRIORITY=
_PID=
```

---

## Module 2 Authentication Log Analysis

### Authentication Mechanisms

#### SSH Authentication
Most common remote access method requiring careful monitoring.

Key Log Indicators
```bash
# Successful logins
Accepted password for
Accepted publickey for

# Failed login attempts
Failed password for
Authentication failure

# Brute force indicators
Invalid user
Connection closed by
```

#### Local Authentication
System console and GUI login attempts.

Log Sources
- `varlogauth.log` (DebianUbuntu)
- `varlogsecure` (RHELCentOS)
- `journalctl _SYSTEMD_UNIT=systemd-logind.service`

#### PAM (Pluggable Authentication Modules)
Framework for authentication services.

Common PAM Messages
```bash
pam_unix(sshdauth) authentication failure
pam_unix(sudosession) session opened
pam_faillock Consecutive login failures
```

### SSH Log Analysis

#### Normal SSH Activity
```bash
# Successful login
Oct 15 103015 server sshd[1234] Accepted password for alice from 10.0.1.50 port 22 ssh2
Oct 15 103015 server sshd[1234] pam_unix(sshdsession) session opened for user alice by (uid=0)

# Normal logout
Oct 15 104522 server sshd[1234] pam_unix(sshdsession) session closed for user alice
```

#### Suspicious SSH Activity
```bash
# Brute force attack
Oct 15 142345 server sshd[5678] Failed password for root from 192.168.1.100 port 22 ssh2
Oct 15 142347 server sshd[5679] Failed password for root from 192.168.1.100 port 22 ssh2
Oct 15 142349 server sshd[5680] Failed password for root from 192.168.1.100 port 22 ssh2

# Invalid user attempts
Oct 15 142515 server sshd[5690] Invalid user admin from 192.168.1.100 port 22
Oct 15 142517 server sshd[5691] Invalid user test from 192.168.1.100 port 22
```

#### SSH Analysis Commands
```bash
# Count failed login attempts by IP
grep Failed password varlogauth.log  awk '{print $11}'  sort  uniq -c  sort -nr

# Find invalid user attempts
grep Invalid user varlogauth.log  awk '{print $8, $10}'  sort  uniq -c

# Successful logins today
grep Accepted varlogauth.log  grep $(date '+%b %d')

# Monitor real-time auth events
tail -f varlogauth.log  grep -i failedinvalidaccepted
```

### Sudo Activity Analysis

#### Sudo Log Entries
```bash
# Successful sudo command
Oct 15 111530 server sudo alice  TTY=pts0 ; PWD=homealice ; USER=root ; COMMAND=binls root

# Failed sudo attempt
Oct 15 112015 server sudo bob  3 incorrect password attempts ; TTY=pts1 ; PWD=homebob ; USER=root ; COMMAND=bincat etcshadow
```

#### Sudo Analysis Techniques
```bash
# Find all sudo usage by user
grep sudo varlogauth.log  grep alice

# Identify privilege escalation attempts
grep sudo varlogauth.log  grep -E (COMMAND=.suCOMMAND=.bashCOMMAND=.sh)

# Failed sudo attempts
grep incorrect password attempts varlogauth.log
```

---

## Module 3 System Log Analysis

### Kernel and System Messages

#### Kernel Logs
Monitor hardware issues, driver problems, and system-level security events.

Log Sources
```bash
varlogkern.log      # Kernel messages
varlogdmesg         # Boot and device messages
dmesg                  # Current kernel ring buffer
journalctl -k          # Kernel messages via systemd
```

#### System Service Logs
```bash
# SystemD service management
journalctl -u servicename

# Service failures
journalctl -p err

# Boot analysis
journalctl -b          # Current boot
journalctl -b -1       # Previous boot
```

### Process and Resource Monitoring

#### Process Execution Logs
```bash
# Process accounting (if enabled)
varlogpacct
varaccountpacct

# Audit logs for process execution
ausearch -m EXECVE

# SystemD service startsstops
journalctl _SYSTEMD_UNIT=.service
```

#### Resource Usage Indicators
```bash
# Memory issues
grep -i out of memoryoomkilled process varlogmessages

# Disk space issues
grep -i no space leftdisk full varlogmessages

# Network interface issues
grep -i link downlink upinterface varlogmessages
```

### Security-Relevant System Events

#### File System Events
```bash
# Mountunmount operations
grep -i mountumount varlogmessages

# File system errors
grep -i ext4xfs.error varlogmessages

# Suspicious file operations (if auditd is configured)
ausearch -f etcpasswd
ausearch -f etcshadow
```

#### Network Security Events
```bash
# Firewall logs (iptablesnetfilter)
grep iptables varlogmessages
grep REJECTDROP varlogmessages

# Network interface changes
grep eth0wlan0.UPDOWN varlogmessages
```

### System Analysis Commands

#### Log Filtering and Analysis
```bash
# Find all error messages today
grep $(date '+%b %d') varlogmessages  grep -i error

# Count log entries by severity
grep -oE kernel.[.] varlogmessages  cut -d'[' -f2  cut -d']' -f1  sort  uniq -c

# System uptime and reboot events
last reboot
journalctl --list-boots
```

#### Performance Monitoring Through Logs
```bash
# High CPU usage indicators
grep -i cpu.highload.high varlogmessages

# Disk IO issues
grep -i io.errordisk.error varlogmessages

# Memory pressure indicators
grep -i memory.pressureswap.thrashing varlogmessages
```

---

## Module 4 Application Log Analysis

### Web Server Logs

#### Apache Access Logs
```bash
# Common Log Format (CLF)
127.0.0.1 - - [25Dec2023100000 +0000] GET index.html HTTP1.1 200 1234

# Combined Log Format
127.0.0.1 - - [25Dec2023100000 +0000] GET index.html HTTP1.1 200 1234 httpexample.com Mozilla5.0
```

#### Apache Error Logs
```bash
# Error log format
[Thu Oct 15 142345.123456 2023] [error] [pid 1234] [client 192.168.1.10054321] File does not exist varwwwhtmltest.php
```

#### Nginx Logs
```bash
# Access log format
192.168.1.100 - - [15Oct2023142345 +0000] GET apiusers HTTP1.1 200 1500 - curl7.68.0

# Error log format  
20231015 142345 [error] 1234#0 1 open() varwwwhtmlmissing.html failed
```

#### Web Server Analysis Techniques
```bash
# Top IP addresses by request count
awk '{print $1}' varlogapache2access.log  sort  uniq -c  sort -nr  head -10

# Most requested URLs
awk '{print $7}' varlogapache2access.log  sort  uniq -c  sort -nr  head -10

# HTTP status code analysis
awk '{print $9}' varlogapache2access.log  sort  uniq -c  sort -nr

# Potential attack indicators
grep -E (SELECTUNIONINSERTDROPscriptjavascript) varlogapache2access.log
```

### Database Logs

#### MySQL Logs
```bash
# Error log
varlogmysqlerror.log

# General query log (if enabled)
varlogmysqlmysql.log

# Slow query log
varlogmysqlmysql-slow.log

# Binary log (replicationpoint-in-time recovery)
varlogmysqlmysql-bin.
```

#### PostgreSQL Logs
```bash
# Main log directory
varlogpostgresql

# Log file naming convention
postgresql-13-main.log

# Configuration for logging
etcpostgresql13mainpostgresql.conf
```

#### Database Security Analysis
```bash
# Failed authentication attempts
grep -i authentication failedaccess denied varlogmysqlerror.log

# Suspicious queries
grep -iE (dropdeletetruncatealter).table varlogmysqlmysql.log

# Connection analysis
grep ConnectQuit varlogmysqlmysql.log  awk '{print $3}'  sort  uniq -c
```

### Mail Server Logs

#### Postfix Logs
```bash
# Main mail log
varlogmail.log
varlogmaillog

# Postfix log format
Oct 15 142345 mailserver postfixsmtp[1234] 5A1B2C3D4E to=user@example.com, relay=mx.example.com[1.2.3.4]25, delay=0.5, delays=0.100.30.1, dsn=2.0.0, status=sent
```

#### Mail Security Analysis
```bash
# Spamrejection analysis
grep rejectblockedspam varlogmail.log

# Relay attempts
grep relay varlogmail.log  grep -v relay=local

# Authentication failures
grep authentication failed varlogmail.log

# Volume analysis by sender
grep from= varlogmail.log  sed 's.from=([^]).1'  sort  uniq -c  sort -nr
```

### FTP Server Logs

#### Vsftpd Logs
```bash
# Main FTP log
varlogvsftpd.log

# Log format
Thu Oct 15 142345 2023 [pid 1234] [alice] OK LOGIN Client 192.168.1.100
Thu Oct 15 142415 2023 [pid 1234] [alice] OK DOWNLOAD Client 192.168.1.100, homealicefile.txt, 1024 bytes
```

#### FTP Security Analysis
```bash
# Failed login attempts
grep FAIL LOGIN varlogvsftpd.log

# Anonymous access
grep anonymous varlogvsftpd.log

# Large file transfers
grep DOWNLOADUPLOAD varlogvsftpd.log  awk '{print $NF}'  grep -E [0-9]+.bytes  sort -nr
```

---

## Module 5 Log Aggregation and Centralization

### Centralized Logging Solutions

#### ELK Stack (Elasticsearch, Logstash, Kibana)
Components
- Elasticsearch Search and analytics engine
- Logstash Log processing pipeline
- Kibana Visualization and dashboard interface
- Beats Lightweight log shippers

#### Graylog
Features
- Web-based log management
- Real-time analysis
- Alerting capabilities
- Role-based access control

#### Splunk
Capabilities
- Universal log ingestion
- Machine learning analytics
- Custom dashboards
- Advanced search capabilities

### Rsyslog Centralization

#### Central Log Server Configuration
```bash
# etcrsyslog.conf on log server
# Enable UDP reception
$ModLoad imudp
$UDPServerRun 514
$UDPServerAddress 0.0.0.0

# Enable TCP reception
$ModLoad imtcp
$InputTCPServerRun 514

# Template for remote logs
$template RemoteLogs,varlogremote%HOSTNAME%%PROGRAMNAME%.log
. RemoteLogs
```

#### Client Configuration
```bash
# etcrsyslog.conf on clients
# Forward all logs to central server
. @@logserver.example.com514

# Forward specific facility
auth. @@logserver.example.com514
```

### Systemd Journal Forwarding

#### Journal Remote Configuration
```bash
# Enable journal-remote service
systemctl enable systemd-journal-remote.service

# Configuration file
etcsystemdjournal-remote.conf

# Forward to remote journal
[Remote]
URL=httpslogserver.example.com19532
```

---

## Module 6 Log Analysis Tools and Techniques

### Command-Line Tools

#### Essential Log Analysis Commands
```bash
# Real-time log monitoring
tail -f varlogmessages
multitail varlogmessages varlogauth.log

# Pattern searching
grep -r pattern varlog
grep -i -E errorfailwarning varlogmessages

# Date-based filtering
sed -n 'Oct 15 1400,Oct 15 1500p' varlogmessages

# Statistical analysis
awk '{print $1}' access.log  sort  uniq -c  sort -nr
```

#### Advanced Text Processing
```bash
# Extract specific fields
awk '{print $1, $4, $7}' varlogapache2access.log

# Time-based analysis
awk '$4  [15Oct2023140000 && $4  [15Oct2023150000' access.log

# Calculate response time statistics
awk '{sum+=$10; count++} END {print Avg, sumcount}' access.log
```

#### LogRotate Management
```bash
# LogRotate configuration
etclogrotate.conf
etclogrotate.d

# Manual log rotation
logrotate -f etclogrotate.conf

# Check rotation status
cat varliblogrotatestatus
```

### Systemd Journal Tools

#### Journalctl Commands
```bash
# Basic journal viewing
journalctl

# Filter by time
journalctl --since 2023-10-15 140000 --until 2023-10-15 150000

# Filter by service
journalctl -u ssh.service

# Filter by priority
journalctl -p err

# Follow logs in real-time
journalctl -f

# Show kernel messages only
journalctl -k

# Show logs from specific boot
journalctl -b -1

# Export in different formats
journalctl -o json
journalctl -o json-pretty
```

#### Journal Analysis Examples
```bash
# Find authentication failures
journalctl  grep -i authentication failure

# Service restart analysis
journalctl -u apache2.service --since today

# System error analysis
journalctl -p err --since 1 hour ago

# Disk space usage
journalctl --disk-usage
```

### Automated Log Analysis

#### Logwatch
```bash
# Install and configure Logwatch
apt install logwatch

# Configuration
etclogwatchconflogwatch.conf

# Manual report generation
logwatch --detail High --range yesterday
```

#### Log Analysis Scripts
```bash
#!binbash
# Simple failed login detector
FAILED_LOGINS=$(grep Failed password varlogauth.log  wc -l)
if [ $FAILED_LOGINS -gt 10 ]; then
    echo Warning $FAILED_LOGINS failed login attempts detected
    # Send alert
fi
```

---

## Module 7 Security Event Detection

### Intrusion Detection Patterns

#### Brute Force Attack Detection
```bash
# SSH brute force indicators
grep Failed password varlogauth.log  awk '{print $11}'  sort  uniq -c  awk '$1  5 {print $2, $1}'

# HTTP brute force detection
awk '$9 == 401 {print $1}' varlogapache2access.log  sort  uniq -c  sort -nr  head -10
```

#### Directory Traversal Detection
```bash
# Web server directory traversal attempts
grep -E ..%2e%2e%2f..%2f varlogapache2access.log

# File inclusion attempts
grep -E (etcpasswdetcshadowboot.ini) varlogapache2access.log
```

#### SQL Injection Detection
```bash
# Common SQL injection patterns
grep -iE (union.selectinsert.intodrop.table'.or.') varlogapache2access.log

# Encoded SQL injection attempts
grep -E (%27%22%3B%3D) varlogapache2access.log
```

### Anomaly Detection

#### Statistical Analysis
```bash
# Request volume analysis by hour
awk '{print substr($4,2,14)}' varlogapache2access.log  sort  uniq -c

# Response size analysis
awk '{print $10}' varlogapache2access.log  sort -n  awk 'BEGIN{c=0; sum=0} {a[c++]=$1; sum+=$1} END{print Average, sumc; print Median, a[int(c2)]}'

# User agent analysis
awk -F'' '{print $6}' varlogapache2access.log  sort  uniq -c  sort -nr
```

#### Behavioral Analysis
```bash
# Login time pattern analysis
grep Accepted varlogauth.log  awk '{print $3}'  cut -d -f1  sort  uniq -c

# Command execution patterns
grep sudo varlogauth.log  awk '{print $NF}'  sort  uniq -c  sort -nr

# Network connection patterns  
ss -tuln  awk '$1==LISTEN {print $5}'  cut -d -f2  sort  uniq -c
```

### Threat Intelligence Integration

#### IOC Matching
```bash
# IP reputation checking
#!binbash
for ip in $(awk '{print $1}' varlogapache2access.log  sort  uniq); do
    # Check against threat intelligence feeds
    curl -s httpsapi.threatintel.comcheck$ip  grep -q malicious && echo Malicious IP $ip
done
```

#### Domain Analysis
```bash
# Extract domains from logs
grep -oE 'https[^]+' varlogproxy.log  cut -d -f3  sort  uniq  domains.txt

# Check domain reputation
while read domain; do
    dig +short $domain  grep -E '^[0-9]+.[0-9]+.[0-9]+.[0-9]+$'  while read ip; do
        echo Domain $domain resolves to IP $ip
    done
done  domains.txt
```

---

## Module 8 Incident Response with Log Analysis

### Incident Investigation Workflow

#### Initial Response
1. Preserve current logs and prevent rotation
2. Identify the timeframe of the incident
3. Collect relevant log files from all systems
4. Create working copies for analysis

#### Timeline Construction
```bash
# Merge logs from multiple sources with timestamps
sort -k1,3 varlogauth.log varlogapache2access.log varlogmessages  incident_timeline.log

# Create detailed timeline
awk '{print $1 $2 $3 - $0}' incident_timeline.log  detailed_timeline.log
```

### Evidence Collection

#### Log Preservation
```bash
# Create forensic copies
cp varlogauth.log auth.log.$(date +%Y%m%d_%H%M%S)
gzip auth.log.$(date +%Y%m%d_%H%M%S)

# Calculate checksums
sha256sum .gz  checksums.txt

# Stop log rotation temporarily
systemctl stop logrotate.timer
```

#### Chain of Custody
- Document who collected the logs
- Record when collection occurred
- Maintain integrity through checksums
- Secure storage of evidence

### Attack Reconstruction

#### Lateral Movement Analysis
```bash
# Track user session across systems
grep alice varlogauth.log  grep -E (session openedsession closed)

# Network connection correlation
grep alice varlogauth.log  while read line; do
    timestamp=$(echo $line  awk '{print $1 $2 $3}')
    grep $timestamp varlogmessages  grep -i network
done
```

#### Data Exfiltration Investigation  
```bash
# Large file transfers
grep -E (GETPOST).[0-9]{6,} varlogapache2access.log

# Database query analysis
grep -iE (selectdumpbackup) varlogmysqlmysql.log

# FTPSCP activity
grep -E (ftpscpsftp) varlogauth.log
```

### Automated Investigation Scripts

#### Incident Analysis Script
```bash
#!binbash
# Automated incident analysis

INCIDENT_TIME=$1
OUTPUT_DIR=incident_analysis_$(date +%Y%m%d_%H%M%S)

mkdir -p $OUTPUT_DIR

# Collect relevant logs around incident time
echo Collecting logs around $INCIDENT_TIME
grep $INCIDENT_TIME varlogauth.log  $OUTPUT_DIRauth_events.log
grep $INCIDENT_TIME varlogapache2access.log  $OUTPUT_DIRweb_events.log

# Analyze authentication events
echo Analyzing authentication events...
grep -i failedinvalidaccepted $OUTPUT_DIRauth_events.log  sort  $OUTPUT_DIRauth_summary.log

# Analyze web activity
echo Analyzing web activity...
awk '{print $1, $7, $9}' $OUTPUT_DIRweb_events.log  sort  uniq -c  $OUTPUT_DIRweb_summary.log

echo Analysis complete. Results in $OUTPUT_DIR
```

---

## Module 9 Log Monitoring and Alerting

### Real-Time Monitoring

#### Log File Monitoring with Tail
```bash
# Monitor multiple log files
multitail varlogauth.log varlogapache2access.log varlogmessages

# Color-coded monitoring
multitail -c varlogauth.log -c varlogapache2access.log

# Filter and highlight patterns
tail -f varlogauth.log  grep --color=always -E (FailedInvalidAccepted)
```

#### Systemd Journal Monitoring
```bash
# Real-time journal monitoring
journalctl -f

# Monitor specific services
journalctl -f -u ssh.service

# Monitor with priority filtering
journalctl -f -p warning
```

### Alerting Systems

#### Simple Email Alerting
```bash
#!binbash
# Simple SSH brute force alerter
THRESHOLD=5
FAILED_COUNT=$(grep Failed password varlogauth.log  grep $(date '+%b %d')  wc -l)

if [ $FAILED_COUNT -gt $THRESHOLD ]; then
    echo ALERT $FAILED_COUNT failed SSH attempts detected today  mail -s SSH Brute Force Alert admin@example.com
fi
```

#### Log Analysis with Logcheck
```bash
# Install logcheck
apt install logcheck

# Configuration
etclogchecklogcheck.conf

# Custom rules
etclogcheckignore.d.paranoidlocal
etclogcheckviolations.dlocal

# Manual run
sudo -u logcheck logcheck -o
```

### SIEM Integration

#### Syslog to SIEM
```bash
# Configure rsyslog to forward to SIEM
# etcrsyslog.conf
. @@siem-server514

# Structured logging for better SIEM parsing
$template SiemFormat,%pri%%timestampdate-rfc3339% %hostname% %syslogtag%%msg%
. @@siem-server514;SiemFormat
```

#### Log Format Standardization
```bash
# Apache log format for SIEM
LogFormat %h %l %u %t %r %s %b %{Referer}i %{User-agent}i %T combined_with_time

# Rsyslog template for structured logging
template(name=json-template type=list) {
    constant(value={)
    constant(value=timestamp)
    property(name=timestamp dateFormat=rfc3339)
    constant(value=,host)
    property(name=hostname)
    constant(value=,message)
    property(name=msg)
    constant(value=})
}
```

---

## Module 10 Performance and Optimization

### Log Management Best Practices

#### Log Rotation Configuration
```bash
# etclogrotate.dapache2
varlogapache2.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    postrotate
        if etcinit.dapache2 status  devnull ; then 
            etcinit.dapache2 reload  devnull; 
        fi;
    endscript
}
```

#### Storage Optimization
```bash
# Monitor log disk usage
du -sh varlog

# Find large log files
find varlog -type f -size +100M -exec ls -lh {} ;

# Compress old logs manually
gzip varlogmessages.1 varlogmessages.2

# Clean up old logs
find varlog -name .gz -mtime +30 -delete
```

### Performance Tuning

#### Rsyslog Performance
```bash
# etcrsyslog.conf optimizations
# Increase main message queue size
$MainMsgQueueSize 100000

# Use disk-assisted queues for high volume
$MainMsgQueueType LinkedList
$MainMsgQueueFileName mainq
$MainMsgQueueSaveOnShutdown on

# Batch processing
$MainMsgQueueDequeueBatchSize 1000
```

#### Journal Performance
```bash
# etcsystemdjournald.conf
[Journal]
SystemMaxUse=1G
SystemKeepFree=500M
SystemMaxFileSize=100M
SystemMaxFiles=100
```

### Efficient Analysis Techniques

#### Parallel Processing
```bash
# Parallel grep across multiple files
find varlog -name .log  xargs -P 4 -I {} grep pattern {}

# Split large files for parallel processing
split -l 10000 large.log chunk_
for chunk in chunk_; do
    grep pattern $chunk &
done
wait
```

#### Indexing for Fast Searches
```bash
# Create index files for common searches
awk '{print NR$0}' varlogmessages  grep ERROR  tmperror_index.txt

# Use databases for complex queries
sqlite3 logs.db CREATE TABLE access_logs (ip TEXT, timestamp TEXT, method TEXT, url TEXT, status INTEGER);
```

---

## Module 11 Advanced Analysis Techniques

### Statistical Analysis

#### Log Pattern Mining
```bash
# Frequency analysis of error messages
grep ERROR varlogmessages  awk '{$1=; $2=; $3=; print}'  sort  uniq -c  sort -nr

# Time series analysis
grep connection varlogmessages  awk '{print $3}'  cut -d -f1  sort  uniq -c

# Correlation analysis between different log sources
join (grep user alice varlogauth.log  awk '{print $3}'  sort) (grep alice varlogapache2access.log  awk '{print substr($4,2,8)}'  sort)
```

#### Machine Learning Approaches
```bash
# Anomaly detection using statistical methods
#!binbash
# Calculate baseline for normal request patterns
awk '{print $7}' varlogapache2access.log  sort  uniq -c  awk '{print $1}'  request_counts.txt
MEAN=$(awk '{sum+=$1} END {print sumNR}' request_counts.txt)
STD=$(awk -v mean=$MEAN '{sum+=($1-mean)^2} END {print sqrt(sumNR)}' request_counts.txt)

# Identify anomalies (requests beyond 2 standard deviations)
awk -v mean=$MEAN -v std=$STD '$1  (mean + 2std)  $1  (mean - 2std) {print}' request_counts.txt
```

### Log Correlation Techniques

#### Multi-Source Timeline Analysis
```bash
#!binbash
# Create unified timeline from multiple sources
(
    awk '{print $1 $2 $3 [AUTH] $0}' varlogauth.log
    awk '{print substr($4,2,15) [WEB] $0}' varlogapache2access.log
    awk '{print $1 $2 $3 [SYS] $0}' varlogmessages
)  sort -k1,3  unified_timeline.log
```

#### Event Correlation Scripts
```bash
#!binbash
# Correlate login events with subsequent activities
TEMP_FILE=$(mktemp)
grep Accepted password varlogauth.log  while read line; do
    USER=$(echo $line  awk '{print $9}')
    TIME=$(echo $line  awk '{print $1 $2 $3}')
    
    echo === User $USER login at $TIME ===
    # Find subsequent sudo usage
    grep $USER varlogauth.log  grep sudo  head -5
    # Find web activity in same timeframe
    grep $TIME varlogapache2access.log  head -3
    echo 
done  $TEMP_FILE

cat $TEMP_FILE
rm $TEMP_FILE
```

### Advanced Parsing Techniques

#### Custom Log Parsers
```python
#!usrbinenv python3

Advanced log parser for custom application logs

import re
import json
from datetime import datetime

class LogParser
    def __init__(self)
        self.patterns = {
            'apache' r'(PipS+) S+ S+ [(Ptimestamp[^]]+)] (PmethodS+) (PurlS+) (PprotocolS+) (Pstatusd+) (PbytesS+)',
            'ssh' r'(Pmonthw+) +(Pdayd+) (PtimeS+) (PhostS+) sshd[(Ppidd+)] (Pmessage.)',
            'generic' r'(PtimestampS+ S+ S+) (PhostS+) (PprocessS+) (Pmessage.)'
        }
    
    def parse_line(self, line, log_type='generic')
        pattern = self.patterns.get(log_type)
        if pattern
            match = re.match(pattern, line)
            if match
                return match.groupdict()
        return None
    
    def analyze_file(self, filename, log_type='generic')
        results = []
        with open(filename, 'r') as f
            for line_num, line in enumerate(f, 1)
                parsed = self.parse_line(line.strip(), log_type)
                if parsed
                    parsed['line_number'] = line_num
                    results.append(parsed)
        return results

# Usage example
if __name__ == __main__
    parser = LogParser()
    apache_logs = parser.analyze_file('varlogapache2access.log', 'apache')
    
    # Find all 404 errors
    not_found = [log for log in apache_logs if log.get('status') == '404']
    print(fFound {len(not_found)} 404 errors)
```

#### Regular Expression Patterns for Security Events
```bash
# Create comprehensive security pattern library
cat  security_patterns.txt  'EOF'
# Authentication patterns
FAILED_LOGIN=Failed password for.from
INVALID_USER=Invalid user.from
ROOT_LOGIN=Accepted.for root

# Web attack patterns
SQL_INJECTION=(union.selectinsert.intodrop.table)
XSS_ATTEMPT=(scriptjavascriptonw+s=)
DIRECTORY_TRAVERSAL=(..%2e%2e%2f..%2f)
SHELL_INJECTION=(;.ls;.cat;.wget;.curl)

# Network patterns
PORT_SCAN=connection.refused.from
BRUTE_FORCE=repeated.failed.attempts
SUSPICIOUS_AGENT=(niktosqlmapnmapmasscan)
EOF

# Use patterns for automated scanning
while IFS='=' read -r name pattern; do
    [[ $name =~ ^# ]] && continue
    echo Checking for $name...
    grep -i -E $pattern varlogauth.log varlogapache2access.log 2devnull  head -5
done  security_patterns.txt
```

---

## Module 12 Compliance and Reporting

### Regulatory Requirements

#### Common Compliance Standards
- PCI DSS Payment card industry security requirements
- HIPAA Healthcare information privacy and security
- SOX Financial reporting and internal controls
- GDPR European data protection regulation
- ISO 27001 Information security management systems

#### Log Retention Requirements
```bash
# Configure retention policies
# PCI DSS Minimum 1 year, recommend 3 years
# HIPAA 6 years for healthcare records
# SOX 7 years for financial records

# Automated retention management
#!binbash
RETENTION_DAYS=2555  # 7 years for SOX compliance

find varlogarchive -name .gz -mtime +$RETENTION_DAYS -exec rm -f {} ;
find varlogarchive -name .gz -mtime +$RETENTION_DAYS -print  deleted_logs_$(date +%Y%m%d).txt
```

### Audit Trail Generation

#### Comprehensive Audit Reports
```bash
#!binbash
# Generate compliance audit report
REPORT_DATE=$(date +%Y%m%d)
REPORT_FILE=audit_report_$REPORT_DATE.txt

cat  $REPORT_FILE  EOF
=====================================
SECURITY AUDIT REPORT
Date $(date)
Period $(date -d '30 days ago' +%Y-%m-%d) to $(date +%Y-%m-%d)
=====================================

1. AUTHENTICATION EVENTS
EOF

# Authentication summary
echo Failed login attempts in last 30 days  $REPORT_FILE
grep Failed password varlogauth.log  wc -l  $REPORT_FILE

echo -e nTop 10 source IPs for failed logins  $REPORT_FILE
zgrep Failed password varlogauth.log 2devnull  awk '{print $11}'  sort  uniq -c  sort -nr  head -10  $REPORT_FILE

echo -e nSuccessful root logins  $REPORT_FILE
zgrep Accepted.root varlogauth.log 2devnull  wc -l  $REPORT_FILE

# System changes
echo -e n2. SYSTEM CHANGES  $REPORT_FILE
echo Package installationsupdates  $REPORT_FILE
zgrep -i installupgraderemove varlogdpkg.log 2devnull  wc -l  $REPORT_FILE

# Web security events
echo -e n3. WEB SECURITY EVENTS  $REPORT_FILE
echo Total web requests  $REPORT_FILE
zcat varlogapache2access.log 2devnull  wc -l  $REPORT_FILE

echo -e n4xx5xx HTTP errors  $REPORT_FILE
zcat varlogapache2access.log 2devnull  awk '$9 = 400 {print $9}'  sort  uniq -c  $REPORT_FILE

echo Report generated $REPORT_FILE
```

#### Evidence Collection for Legal Purposes
```bash
#!binbash
# Legal evidence collection script
CASE_ID=$1
EVIDENCE_DIR=secureevidence$CASE_ID
DATE_START=$2
DATE_END=$3

mkdir -p $EVIDENCE_DIR
cd $EVIDENCE_DIR

# Create chain of custody log
cat  chain_of_custody.txt  EOF
Case ID $CASE_ID
Evidence Collection Start $(date)
Collector $(whoami)
System $(hostname)
Date Range $DATE_START to $DATE_END
EOF

# Collect relevant logs with integrity verification
for log_file in varlogauth.log varlogmessages varlogapache2access.log; do
    if [[ -f $log_file ]]; then
        # Filter by date range
        sed -n $DATE_START,$DATE_ENDp $log_file  $(basename $log_file).evidence
        # Calculate checksum
        sha256sum $(basename $log_file).evidence  checksums.txt
        # Compress and sign
        gzip $(basename $log_file).evidence
    fi
done

echo Evidence collection completed $EVIDENCE_DIR
```

### Automated Reporting Systems

#### Daily Security Report
```bash
#!binbash
# Daily automated security report
REPORT_DATE=$(date +%Y-%m-%d)
YESTERDAY=$(date -d 'yesterday' +%b %d)

# Email configuration
RECIPIENTS=security-team@company.com
SUBJECT=Daily Security Report - $REPORT_DATE
TEMP_REPORT=$(mktemp)

cat  $TEMP_REPORT  EOF
Daily Security Summary for $REPORT_DATE
========================================

AUTHENTICATION EVENTS
- Failed SSH attempts $(grep $YESTERDAY varlogauth.log  grep Failed password  wc -l)
- Invalid user attempts $(grep $YESTERDAY varlogauth.log  grep Invalid user  wc -l)
- Successful logins $(grep $YESTERDAY varlogauth.log  grep Accepted  wc -l)
- Root logins $(grep $YESTERDAY varlogauth.log  grep Accepted.root  wc -l)

WEB SECURITY
- Total requests $(grep $YESTERDAY varlogapache2access.log 2devnull  wc -l)
- 4xx errors $(grep $YESTERDAY varlogapache2access.log 2devnull  awk '$9 = 400 && $9  500'  wc -l)
- 5xx errors $(grep $YESTERDAY varlogapache2access.log 2devnull  awk '$9 = 500'  wc -l)

SYSTEM EVENTS
- System errors $(grep $YESTERDAY varlogmessages  grep -i error  wc -l)
- Service restarts $(grep $YESTERDAY varlogmessages  grep -i restart  wc -l)

TOP RISK INDICATORS
EOF

# Add top attacking IPs
echo Top 5 attacking IPs  $TEMP_REPORT
grep $YESTERDAY varlogauth.log  grep Failed password  awk '{print $11}'  sort  uniq -c  sort -nr  head -5  $TEMP_REPORT

# Send report
mail -s $SUBJECT $RECIPIENTS  $TEMP_REPORT
rm $TEMP_REPORT
```

---

## Module 13 Hands-On Lab Exercises

### Lab Environment Setup

#### Virtual Lab Configuration
```bash
# Create isolated lab environment
# VM1 Web server with Apache and SSH
# VM2 Database server with MySQL
# VM3 Central log server
# VM4 Attacker machine for generating events
```

#### Log Generation Scripts
```bash
#!binbash
# Generate realistic log events for practice

# Simulate normal user activity
simulate_normal_activity() {
    for i in {1..10}; do
        ssh -o ConnectTimeout=1 testuser@localhost ls home 2devnull
        curl -s httplocalhostindex.html  devnull
        sleep $((RANDOM % 10))
    done
}

# Simulate attack scenarios
simulate_brute_force() {
    for i in {1..20}; do
        sshpass -p wrongpass ssh -o ConnectTimeout=1 -o StrictHostKeyChecking=no baduser@localhost 2devnull
        sleep 1
    done
}

simulate_web_attacks() {
    curl httplocalhostadmin.phpid=1' OR '1'='1 2devnull
    curl httplocalhostsearch.phpq=scriptalert('xss')script 2devnull
    curl httplocalhostfile.phppage=......etcpasswd 2devnull
}

echo Generating normal activity...
simulate_normal_activity &

echo Generating attack patterns...
simulate_brute_force &
simulate_web_attacks &

wait
echo Log generation complete
```

### Exercise 1 SSH Brute Force Investigation

#### Scenario
Your monitoring system has alerted you to suspicious SSH activity. Investigate and document the attack.

#### Tasks
1. Identify the attack timeframe
```bash
# Find first and last failed attempts
grep Failed password varlogauth.log  head -1
grep Failed password varlogauth.log  tail -1
```

2. Analyze attack patterns
```bash
# Count attempts by source IP
grep Failed password varlogauth.log  awk '{print $11}'  sort  uniq -c  sort -nr

# Identify targeted usernames
grep Failed password varlogauth.log  awk '{print $9}'  sort  uniq -c  sort -nr

# Check for any successful logins from attacking IPs
ATTACK_IP=192.168.1.100
grep $ATTACK_IP varlogauth.log  grep Accepted
```

3. Create investigation report
```bash
#!binbash
# Investigation report generator
ATTACK_IP=$1
REPORT_FILE=ssh_investigation_$(date +%Y%m%d_%H%M%S).txt

echo SSH Brute Force Investigation Report  $REPORT_FILE
echo ====================================  $REPORT_FILE
echo Date $(date)  $REPORT_FILE
echo Investigating IP $ATTACK_IP  $REPORT_FILE
echo   $REPORT_FILE

echo Timeline Analysis  $REPORT_FILE
grep $ATTACK_IP varlogauth.log  head -1  $REPORT_FILE
grep $ATTACK_IP varlogauth.log  tail -1  $REPORT_FILE
echo   $REPORT_FILE

echo Attack Statistics  $REPORT_FILE
echo Total attempts $(grep $ATTACK_IP varlogauth.log  grep Failed password  wc -l)  $REPORT_FILE
echo Unique usernames tried $(grep $ATTACK_IP varlogauth.log  grep Failed password  awk '{print $9}'  sort  uniq  wc -l)  $REPORT_FILE
echo   $REPORT_FILE

echo Targeted Usernames  $REPORT_FILE
grep $ATTACK_IP varlogauth.log  grep Failed password  awk '{print $9}'  sort  uniq -c  sort -nr  $REPORT_FILE

echo Report saved to $REPORT_FILE
```

### Exercise 2 Web Application Attack Analysis

#### Scenario
Web server logs show suspicious HTTP requests that may indicate an attack.

#### Tasks
1. Identify attack vectors
```bash
# SQL injection attempts
grep -i unionselectinsertdropdelete varlogapache2access.log

# XSS attempts
grep -i scriptjavascriptalertonload varlogapache2access.log

# Directory traversal attempts
grep -E ..%2e%2e%2f..%2f varlogapache2access.log

# Command injection attempts
grep -E ;s(lscatwgetcurlncshbash) varlogapache2access.log
```

2. Analyze attack timeline and source
```bash
# Create timeline of suspicious requests
grep -E (unionscript..;.ls) varlogapache2access.log  awk '{print $4, $1, $7}'  sort

# Identify attacking IP addresses
grep -E (unionscript..;.ls) varlogapache2access.log  awk '{print $1}'  sort  uniq -c  sort -nr
```

3. Response code analysis
```bash
# Check if attacks were successful
grep -E (unionscript..;.ls) varlogapache2access.log  awk '{print $9}'  sort  uniq -c

# Look for successful attacks (200 responses)
grep -E (unionscript..;.ls) varlogapache2access.log  awk '$9 == 200 {print}'
```

### Exercise 3 System Compromise Investigation

#### Scenario
System administrators report unusual system behavior. Conduct a comprehensive log analysis.

#### Investigation Steps
1. Check for privilege escalation
```bash
# Unusual sudo usage
grep sudo varlogauth.log  grep -v regular_admin_user

# Su command usage
grep su varlogauth.log

# New user creation
grep useraddadduser varlogauth.log
```

2. Analyze system changes
```bash
# Package installations
grep -i installupgraderemove varlogdpkg.log

# Service modifications
grep -i startstoprestartenabledisable varlogmessages

# Cron job modifications
grep cron varlogsyslog
```

3. Check for persistence mechanisms
```bash
# Check startup scripts
ls -la etcinit.d etcsystemdsystem

# Check cron jobs
crontab -l
cat etccrontab
ls -la varspoolcroncrontabs

# Check SSH keys
find home -name authorized_keys -exec ls -la {} ;
```

### Exercise 4 Centralized Log Analysis

#### Scenario
Set up centralized logging and analyze logs from multiple systems.

#### Configuration Tasks
1. Configure central log server
```bash
# Enable rsyslog to receive logs
sed -i 's#$ModLoad imudp$ModLoad imudp' etcrsyslog.conf
sed -i 's#$UDPServerRun 514$UDPServerRun 514' etcrsyslog.conf

# Create template for remote logs
echo '$template RemoteLogs,varlogremote%HOSTNAME%%PROGRAMNAME%.log'  etcrsyslog.conf
echo '. RemoteLogs'  etcrsyslog.conf

systemctl restart rsyslog
```

2. Configure clients to send logs
```bash
# Add to client rsyslog configuration
echo '. @@logserver.example.com514'  etcrsyslog.conf
systemctl restart rsyslog
```

3. Analyze centralized logs
```bash
# Create unified view across all systems
find varlogremote -name .log -exec tail -100 {} ;  sort -k1,3

# Cross-system correlation analysis
#!binbash
# Find users active across multiple systems
for user in $(grep Accepted varlogremoteauth.log  awk '{print $9}'  sort  uniq); do
    echo User $user
    grep Accepted.$user varlogremoteauth.log  awk -F '{print $1}'  sort  uniq
    echo 
done
```

---

## Module 14 Assessment and Certification Preparation

### CySA+ Exam Objectives Covered

#### Domain 1 Threat and Vulnerability Management (22%)
- 1.3 Explain threat intelligence concepts
  - IOC extraction from logs
  - TTPs identification in log data
  - Threat hunting methodologies

#### Domain 2 Software and Systems Security (18%)
- 2.1 Explain software assurance best practices
  - Application log analysis
  - Secure coding indicators in logs
  - Vulnerability assessment through logs

#### Domain 3 Security Operations and Monitoring (25%)
- 3.1 Explain the importance of data sources for incident response
  - Authentication logs analysis
  - System logs examination  
  - Application logs investigation
- 3.2 Given a scenario, use appropriate tools for incident response
  - Log analysis tools (grep, awk, journalctl)
  - SIEM integration techniques
  - Automated analysis scripts

#### Domain 4 Incident Response (35%)
- 4.1 Explain the importance of forensic concepts
  - Evidence preservation in logs
  - Chain of custody for log files
  - Timeline reconstruction
- 4.2 Given a scenario, use appropriate forensic tools
  - Linux command-line tools
  - Log correlation techniques
  - Automated investigation scripts

### Key Exam Topics

#### Authentication Log Analysis
- SSH brute force detection
- Failed login pattern recognition
- Privilege escalation identification
- Account compromise indicators

#### System Log Investigation
- Service failures and restarts
- System resource issues
- Kernel messages interpretation
- Hardware problem identification

#### Application Log Security
- Web server attack detection
- Database security events
- Email server compromise
- FTP security incidents

### Practice Questions and Scenarios

#### Sample CySA+ Style Questions

1. Which Linux log file would be MOST useful for investigating failed SSH login attempts
   - A. varlogmessages
   - B. varlogkern.log
   - C. varlogauth.log
   - D. varlogapache2access.log

2. An analyst needs to find all failed password attempts from a specific IP address. Which command would be MOST effective
   - A. `grep Failed password varlogauth.log  grep 192.168.1.100`
   - B. `journalctl  grep Failed password`  
   - C. `tail -f varlogmessages`
   - D. `awk '{print $1}' varlogauth.log`

3. During an incident investigation, an analyst discovers multiple systems showing the same suspicious activity at the same time. What type of analysis would be MOST beneficial
   - A. Timeline analysis
   - B. Statistical analysis
   - C. Correlation analysis
   - D. Behavioral analysis

### Exam Preparation Tips

#### Study Strategies
- Hands-on Practice Set up lab environments and practice with real logs
- Command Memorization Know key grep, awk, and journalctl commands
- Log Format Recognition Understand different log formats and structures
- Timeline Skills Practice reconstructing events from log data
- Tool Integration Understand how logs fit into broader security tools

#### Common Exam Topics
- Log locations and purposes on different Linux distributions
- Command-line analysis tools and their appropriate usage
- Incident response procedures using log analysis
- Centralized logging concepts and implementation
- Compliance requirements for log retention and analysis

---

## Conclusion

Linux log analysis is a fundamental skill for cybersecurity professionals, providing critical visibility into authentication, system, and application security events. Mastering these techniques enables effective threat detection, incident response, and compliance management.

### Key Takeaways
- Comprehensive logging is essential for security monitoring and incident response
- Command-line tools provide powerful analysis capabilities when used effectively
- Centralized logging improves visibility and correlation across multiple systems
- Automated analysis and alerting enhance security operations efficiency
- Proper log management supports both security and compliance objectives

### Professional Development Path
- Practice with diverse log sources and attack scenarios
- Develop custom analysis scripts for your environment
- Integrate log analysis with broader security operations
- Stay current with emerging threats and detection techniques
- Pursue advanced certifications and specialized training

### Next Steps for Students
- Complete hands-on lab exercises to reinforce learning
- Set up personal lab environment for continued practice  
- Practice CySA+ exam questions related to log analysis
- Join security communities to share knowledge and experiences
- Apply skills in real-world scenarios through internships or projects

---

## Additional Resources

### Essential Reference Materials
- Linux man pages `man grep`, `man awk`, `man journalctl`
- CySA+ Official Study Guide CompTIA certification materials
- SANS Linux Forensics Specialized training materials
- Red Hat System Administration Comprehensive Linux documentation

### Recommended Tools and Software
- Virtual Lab Platforms VirtualBox, VMware, cloud platforms
- Log Analysis Tools Splunk Free, ELK Stack, Graylog Community
- Text Editors vim, nano, Visual Studio Code
- Version Control Git for managing analysis scripts

### Online Learning Resources
- Linux AcademyA Cloud Guru Linux administration courses
- Cybrary Free cybersecurity training including log analysis
- SANS Reading Room White papers on log analysis techniques
- GitHub Open source log analysis tools and scripts

### Professional Communities
- SANS DFIR Community Digital forensics and incident response
- Reddit rsysadmin, rcybersecurity, rlinux
- Stack Overflow Technical questions and solutions
- Local Security Meetups Network with other professionals

### Certification Pathways
- CySA+ CompTIA Cybersecurity Analyst certification
- GCIH SANS Certified Incident Handler
- GCFA SANS Certified Forensic Analyst  
- Linux Professional Institute Linux system administration certifications