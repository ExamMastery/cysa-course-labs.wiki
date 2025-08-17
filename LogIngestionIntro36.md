# File System Analysis
## CySA+ Integrity Monitoring

---

## Learning Objectives

By the end of this module, students will be able to
- Understand file system structures and metadata components
- Implement comprehensive file integrity monitoring solutions
- Detect and analyze unauthorized file system modifications
- Correlate file system changes with security incidents
- Apply forensic techniques for file system analysis
- Design effective integrity monitoring strategies
- Document and respond to integrity violations

---

## File System Fundamentals

### What is File System Analysis

File system analysis involves examining the structure, metadata, and content of file systems to
- Detect unauthorized changes - Modifications, deletions, additions
- Verify data integrity - Ensure files haven't been tampered with
- Timeline reconstruction - Understand sequence of file operations
- Evidence preservation - Maintain forensic integrity of digital evidence
- Compliance monitoring - Ensure adherence to security policies

### Key File System Components

#### Metadata Elements
```
File Attributes
├── Timestamps (MAC Times)
│   ├── Modified (M) - Content change time
│   ├── Accessed (A) - Last access time
│   └── Created (C) - File creation time
├── File Size - Current and allocated size
├── Permissions - Access control settings
├── OwnerGroup - File ownership information
├── Hash Values - Cryptographic fingerprints
└── Extended Attributes - Additional metadata
```

#### File System Structures
```
NTFS (Windows)
├── Master File Table (MFT) - File record database
├── Boot Sector - File system parameters
├── File Records - Individual file entries
├── Data Streams - File content and metadata
└── Security Descriptors - Access control information

EXT4 (Linux)
├── Superblock - File system metadata
├── Inode Table - File attribute storage
├── Block Groups - Data organization units
├── Journal - Transaction logging
└── Directory Entries - File name mapping
```

---

## File Integrity Monitoring (FIM) Concepts

### What is File Integrity Monitoring

FIM is a security control that monitors and detects changes to files, directories, and system configurations by
- Establishing baselines - Creating known-good state snapshots
- Continuous monitoring - Real-time change detection
- Alert generation - Notification of unauthorized modifications
- Change validation - Verification of legitimate changes
- Audit trail maintenance - Logging all detected changes

### Core FIM Components

#### Baseline Management
```
Baseline Creation Process
1. System inventory and cataloging
2. Hash calculation for all monitored files
3. Metadata collection and storage
4. Signature verification and validation
5. Baseline database population
6. Initial policy configuration
```

#### Change Detection Methods

Real-time Monitoring
- File system events (inotify, ReadDirectoryChanges)
- Kernel-level hooks and filters
- System call interception
- Network file system monitoring

Periodic Scanning
- Scheduled hash comparisons
- Metadata verification checks
- Directory tree traversal
- Incremental change detection

#### Alert Classification
```
Alert Severity Levels
├── Critical - System file modifications
├── High - Security configuration changes
├── Medium - Application file updates
├── Low - User data modifications
└── Informational - Routine operations
```

---

## Critical Files and Directories for Monitoring

### Windows Systems

#### System Files
```
Critical Windows Locations
├── CWindowsSystem32.exe - Core system executables
├── CWindowsSystem32.dll - System libraries
├── CWindowsSystem32drivers.sys - Device drivers
├── CWindowsSystem32config - Registry hives
├── CWindowsBoot - Boot configuration files
├── CProgram Files - Installed applications
└── CProgramData - Application data
```

#### Configuration Files
```
Windows Configuration Monitoring
├── hosts file - CWindowsSystem32driversetchosts
├── Boot.iniBCD - Boot configuration
├── Group Policy - CWindowsSystem32GroupPolicy
├── Certificates - Certificate stores
├── Services - Registry service keys
└── Startup locations - Run keys and folders
```

### LinuxUnix Systems

#### System Files
```
Critical Linux Locations
├── bin - Essential user binaries
├── sbin - System administration binaries
├── usrbin - User binaries
├── usrsbin - System binaries
├── lib - Essential shared libraries
├── etc - System configuration files
└── boot - Boot loader files
```

#### Configuration Files
```
Linux Configuration Monitoring
├── etcpasswd - User account information
├── etcshadow - Password hashes
├── etcgroup - Group information
├── etcsudoers - Sudo configuration
├── etcsshsshd_config - SSH daemon configuration
├── etchosts - Host name resolution
├── etccrontab - Scheduled tasks
└── etcfstab - File system mount points
```

---

## File System Analysis Tools and Techniques

### Built-in Tools

#### Windows Tools
```
Native Windows Commands
dir tc ta tw - Display timestamps
attrib - Viewmodify file attributes
cipher w - Secure file deletion
sfc scannow - System file checker
fc - File comparison utility
icacls - Access control management

PowerShell Cmdlets
Get-FileHash - Calculate file hashes
Get-ChildItem - Directory enumeration
Get-Acl - Access control retrieval
Compare-Object - Filedirectory comparison
```

#### Linux Tools
```
Native Linux Commands
ls -la - Detailed file listing
stat - Detailed file information
find - File search and enumeration
md5sumsha256sum - Hash calculation
diff - File comparison
file - File type identification
lsattr - Extended attributes

Advanced Tools
inotifywait - Real-time file monitoring
auditd - System call auditing
tripwire - File integrity checking
aide - Advanced intrusion detection
```

### Commercial FIM Solutions

#### Enterprise Platforms
```
Commercial FIM Tools
├── Tripwire Enterprise - Comprehensive FIM solution
├── IBM Security QRadar FIM - SIEM-integrated monitoring
├── RSA NetWitness - Behavioral file monitoring
├── Symantec Critical System Protection - Real-time FIM
├── McAfee Host Intrusion Prevention - Host-based monitoring
└── Carbon Black - Endpoint detection and response
```

#### Open Source Solutions
```
Open Source FIM Tools
├── OSSEC - Host-based intrusion detection
├── Samhain - File integrity and host monitoring
├── AIDE - Advanced intrusion detection environment
├── Wazuh - Security monitoring platform
├── Syscheck - Real-time file monitoring
└── inotify-tools - Linux kernel notification interface
```

---

## Hash-Based Integrity Verification

### Cryptographic Hash Functions

#### Hash Algorithm Selection
```
Hash Function Comparison
├── MD5 (128-bit) - Fast but cryptographically broken
├── SHA-1 (160-bit) - Deprecated due to collision attacks
├── SHA-256 (256-bit) - Current standard, secure
├── SHA-3 (Variable) - Latest NIST standard
├── BLAKE2 (Variable) - High-performance alternative
└── xxHash (Variable) - Ultra-fast, non-cryptographic
```

#### Hash Database Management
```
Hash Database Components
├── File Path - Full file system path
├── Hash Value - Cryptographic digest
├── Algorithm Used - Hash function identifier
├── Timestamp - When hash was calculated
├── File Size - File size at hash calculation
├── Metadata - Additional file attributes
└── Status - Current verification status
```

### Implementation Strategies

#### Baseline Creation Script (PowerShell)
```powershell
# Create file integrity baseline
$MonitorPaths = @(
    CWindowsSystem32.exe,
    CWindowsSystem32.dll,
    CProgram Files
)

$Baseline = @()
foreach ($Path in $MonitorPaths) {
    Get-ChildItem -Path $Path -Recurse -File  ForEach-Object {
        $Hash = Get-FileHash -Path $_.FullName -Algorithm SHA256
        $Baseline += [PSCustomObject]@{
            Path = $_.FullName
            Hash = $Hash.Hash
            Size = $_.Length
            Modified = $_.LastWriteTime
            Created = $_.CreationTime
        }
    }
}

$Baseline  Export-Csv -Path CBaselinessystem_baseline.csv -NoTypeInformation
```

#### Integrity Verification Script (Bash)
```bash
#!binbash
# File integrity verification script

BASELINE_FILE=etcaideaide.db
REPORT_FILE=varlogaideintegrity_report.log

# Generate baseline if it doesn't exist
if [ ! -f $BASELINE_FILE ]; then
    echo Creating initial baseline...
    aide --init
    mv varlibaideaide.db.new varlibaideaide.db
fi

# Run integrity check
aide --check  $REPORT_FILE 2&1

# Parse results
if [ $ -eq 0 ]; then
    echo No integrity violations detected
else
    echo Integrity violations found - check $REPORT_FILE
    # Send alert or take corrective action
fi
```

---

## Real-Time File System Monitoring

### Windows File System Events

#### ReadDirectoryChanges API
```
Monitored Events
├── FILE_NOTIFY_CHANGE_FILE_NAME - File creationdeletion
├── FILE_NOTIFY_CHANGE_DIR_NAME - Directory changes
├── FILE_NOTIFY_CHANGE_ATTRIBUTES - Attribute modifications
├── FILE_NOTIFY_CHANGE_SIZE - File size changes
├── FILE_NOTIFY_CHANGE_LAST_WRITE - Content modifications
└── FILE_NOTIFY_CHANGE_SECURITY - Permission changes
```

#### PowerShell FileSystemWatcher
```powershell
# Real-time file monitoring
$Watcher = New-Object System.IO.FileSystemWatcher
$Watcher.Path = CWindowsSystem32
$Watcher.Filter = .exe
$Watcher.NotifyFilter = [System.IO.NotifyFilters]All
$Watcher.EnableRaisingEvents = $true

$Action = {
    $Event = $Event.SourceEventArgs
    Write-Host File $($Event.Name) - Event $($Event.ChangeType) -ForegroundColor Yellow
    
    # Log to file or send alert
    $LogEntry = $(Get-Date) $($Event.ChangeType) - $($Event.FullPath)
    Add-Content -Path CLogsfile_changes.log -Value $LogEntry
}

Register-ObjectEvent -InputObject $Watcher -EventName Changed -Action $Action
Register-ObjectEvent -InputObject $Watcher -EventName Created -Action $Action
Register-ObjectEvent -InputObject $Watcher -EventName Deleted -Action $Action
```

### Linux inotify Monitoring

#### inotify Event Types
```
Linux inotify Events
├── IN_ACCESS - File accessed
├── IN_MODIFY - File content modified
├── IN_ATTRIB - Metadata changed
├── IN_CLOSE_WRITE - File closed after writing
├── IN_CLOSE_NOWRITE - File closed without writing
├── IN_OPEN - File opened
├── IN_MOVED_FROMTO - File moved
├── IN_CREATE - Filedirectory created
├── IN_DELETE - Filedirectory deleted
└── IN_DELETE_SELF - Watched file deleted
```

#### Real-time Monitoring Script
```bash
#!binbash
# Real-time file system monitoring

WATCH_DIRS=etc bin sbin usrbin usrsbin
LOG_FILE=varlogfimfile_changes.log

# Start monitoring
inotifywait -m -r -e modify,create,delete,move,attrib $WATCH_DIRS --format '%T %w%f %e' --timefmt '%Y-%m-%d %H%M%S'  while read timestamp file event; do
    
    # Log the event
    echo $timestamp $event on $file  $LOG_FILE
    
    # Check if it's a critical system file
    case $file in
        etcpasswdetcshadowetcsudoers)
            echo CRITICAL System file modified - $file  logger -p auth.alert
            # Send immediate alert
            ;;
        binsbin)
            echo WARNING System binary modified - $file  logger -p auth.warning
            ;;
    esac
done
```

---

## Timeline Analysis and Forensics

### MAC Time Analysis

#### Understanding Timestamps
```
NTFS Timestamps
├── $STANDARD_INFORMATION (SI)
│   ├── Created - File creation time
│   ├── Modified - Content modification time
│   ├── Accessed - Last access time
│   └── MFT Modified - MFT entry change time
└── $FILE_NAME (FN)
    ├── Created - Directory entry creation
    ├── Modified - Directory entry modification
    ├── Accessed - Directory entry access
    └── MFT Modified - Directory MFT change
```

#### Timeline Creation Tools
```
Forensic Timeline Tools
├── fls (Sleuth Kit) - File system timeline generation
├── mactime (Sleuth Kit) - Timeline analysis and formatting
├── log2timeline - Comprehensive timeline creation
├── plaso - Advanced timeline analysis framework
└── TimeSketch - Collaborative timeline analysis
```

### Deleted File Recovery

#### File Deletion Process
```
Deletion Stages
1. Directory Entry Removal - File no longer visible
2. MFT Entry Marking - Entry marked as available
3. Cluster Deallocation - Data blocks freed
4. Data Overwriting - Physical data replacement
```

#### Recovery Techniques
```bash
# Sleuth Kit file recovery
fls -d devsda1  head -20  # List deleted files
icat devsda1 12345  recovered_file.txt  # Recover file by inode

# PhotoRec data recovery
photorec devsda1  # Recover files by signature

# Foremost file carving
foremost -t all -i devsda1 -o recovery_output
```

---

## Anomaly Detection in File Systems

### Behavioral Analysis

#### File System Patterns
```
Normal Behavior Indicators
├── Regular access patterns to system files
├── Predictable modification times for logs
├── Consistent file sizes for executables
├── Expected directory structures
└── Typical file type distributions

Anomalous Behavior Indicators
├── Unusual file creation in system directories
├── Rapid file modifications or deletions
├── Unexpected file size changes
├── Files with suspicious names or extensions
└── Abnormal access patterns
```

#### Statistical Analysis
```python
# File system anomaly detection
import os
import hashlib
import json
from collections import defaultdict
from datetime import datetime

class FileSystemAnalyzer
    def __init__(self)
        self.baseline = {}
        self.anomalies = []
    
    def create_baseline(self, path)
        Create baseline of normal file system state
        for root, dirs, files in os.walk(path)
            for file in files
                file_path = os.path.join(root, file)
                try
                    stat_info = os.stat(file_path)
                    with open(file_path, 'rb') as f
                        file_hash = hashlib.sha256(f.read()).hexdigest()
                    
                    self.baseline[file_path] = {
                        'size' stat_info.st_size,
                        'mtime' stat_info.st_mtime,
                        'hash' file_hash,
                        'mode' stat_info.st_mode
                    }
                except Exception as e
                    print(fError processing {file_path} {e})
    
    def detect_anomalies(self, path)
        Detect changes from baseline
        current_files = set()
        
        for root, dirs, files in os.walk(path)
            for file in files
                file_path = os.path.join(root, file)
                current_files.add(file_path)
                
                if file_path not in self.baseline
                    self.anomalies.append({
                        'type' 'NEW_FILE',
                        'path' file_path,
                        'timestamp' datetime.now().isoformat()
                    })
                    continue
                
                try
                    stat_info = os.stat(file_path)
                    baseline_info = self.baseline[file_path]
                    
                    # Check for modifications
                    if stat_info.st_mtime  baseline_info['mtime']
                        with open(file_path, 'rb') as f
                            current_hash = hashlib.sha256(f.read()).hexdigest()
                        
                        if current_hash != baseline_info['hash']
                            self.anomalies.append({
                                'type' 'MODIFIED_FILE',
                                'path' file_path,
                                'old_hash' baseline_info['hash'],
                                'new_hash' current_hash,
                                'timestamp' datetime.now().isoformat()
                            })
                
                except Exception as e
                    print(fError analyzing {file_path} {e})
        
        # Detect deleted files
        baseline_files = set(self.baseline.keys())
        deleted_files = baseline_files - current_files
        
        for deleted_file in deleted_files
            self.anomalies.append({
                'type' 'DELETED_FILE',
                'path' deleted_file,
                'timestamp' datetime.now().isoformat()
            })
        
        return self.anomalies
```

### Machine Learning Applications

#### Anomaly Detection Models
```
ML Approaches
├── Clustering - Group similar file behaviors
├── Classification - Categorize file operations
├── Time Series Analysis - Detect temporal anomalies
├── Deep Learning - Pattern recognition in file access
└── Ensemble Methods - Combine multiple detection techniques
```

---

## Incident Response and Remediation

### File System Incident Classification

#### Incident Categories
```
File System Incidents
├── Unauthorized Modifications
│   ├── System file tampering
│   ├── Configuration changes
│   ├── Malware installation
│   └── Privilege escalation attempts
├── Data Integrity Violations
│   ├── File corruption
│   ├── Unauthorized access
│   ├── Data exfiltration
│   └── Ransomware encryption
├── System Compromise
│   ├── Backdoor installation
│   ├── Rootkit deployment
│   ├── Log tampering
│   └── Evidence destruction
└── Policy Violations
    ├── Unauthorized software installation
    ├── Configuration drift
    ├── Access control bypass
    └── Compliance violations
```

### Response Procedures

#### Immediate Response Actions
```
Response Workflow
1. Alert Triage
   ├── Validate alert authenticity
   ├── Assess impact severity
   ├── Determine scope of compromise
   └── Activate incident response team

2. Containment
   ├── Isolate affected systems
   ├── Preserve evidence integrity
   ├── Prevent lateral spread
   └── Document all actions

3. Analysis
   ├── Forensic examination
   ├── Timeline reconstruction
   ├── Root cause analysis
   └── IOC extraction

4. Eradication
   ├── Remove malicious files
   ├── Restore from clean backups
   ├── Apply security patches
   └── Update security controls

5. Recovery
   ├── System restoration
   ├── Functionality verification
   ├── Monitoring enhancement
   └── Business resumption
```

#### Evidence Collection Script
```bash
#!binbash
# File system evidence collection

INCIDENT_ID=INC-$(date +%Y%m%d-%H%M%S)
EVIDENCE_DIR=forensicsevidence$INCIDENT_ID
HOSTNAME=$(hostname)

mkdir -p $EVIDENCE_DIR

# System information
echo Collecting system information...
uname -a  $EVIDENCE_DIRsystem_info.txt
date  $EVIDENCE_DIRcollection_time.txt

# File system information
echo Collecting file system data...
df -h  $EVIDENCE_DIRdisk_usage.txt
mount  $EVIDENCE_DIRmount_points.txt

# Timeline data
echo Creating timeline...
find etc bin sbin usrbin usrsbin -type f -exec stat -c %Y %n {} ;  sort -n  $EVIDENCE_DIRfile_timeline.txt

# Hash calculations
echo Calculating file hashes...
find etc bin sbin usrbin usrsbin -type f -exec sha256sum {} ;  $EVIDENCE_DIRfile_hashes.txt

# Recently modified files
echo Finding recently modified files...
find  -mtime -1 -type f 2devnull  $EVIDENCE_DIRrecent_modifications.txt

# Create evidence package
tar -czf $EVIDENCE_DIR.tar.gz -C $EVIDENCE_DIR .
sha256sum $EVIDENCE_DIR.tar.gz  $EVIDENCE_DIR.tar.gz.sha256

echo Evidence collection complete $EVIDENCE_DIR.tar.gz
```

---

## FIM Implementation Best Practices

### Deployment Strategy

#### Phased Implementation
```
Implementation Phases
├── Phase 1 Critical Systems
│   ├── Domain controllers
│   ├── Database servers
│   ├── Security appliances
│   └── Network infrastructure
├── Phase 2 Production Systems
│   ├── Application servers
│   ├── Web servers
│   ├── File servers
│   └── Email systems
├── Phase 3 DevelopmentTest
│   ├── Development environments
│   ├── Test systems
│   ├── Staging environments
│   └── Quality assurance
└── Phase 4 End User Systems
    ├── Workstations
    ├── Laptops
    ├── Mobile devices
    └── BYOD devices
```

#### Performance Considerations
```
Performance Optimization
├── Selective Monitoring - Focus on critical files only
├── Efficient Algorithms - Use optimized hash functions
├── Resource Management - Limit CPUmemory usage
├── Network Bandwidth - Minimize agent traffic
├── Storage Optimization - Compress and archive data
└── Scheduling - Run intensive operations off-hours
```

### Policy Configuration

#### File Selection Criteria
```powershell
# FIM policy configuration example
$FIMPolicy = @{
    CriticalSystemFiles = @{
        Paths = @(
            CWindowsSystem32.exe,
            CWindowsSystem32.dll,
            CWindowsSystem32drivers.sys
        ),
        AlertLevel = Critical,
        RealTimeMonitoring = $true,
        HashAlgorithm = SHA256
    },
    ConfigurationFiles = @{
        Paths = @(
            CWindowsSystem32driversetchosts,
            CProgram Files.config,
            CProgramData.conf
        ),
        AlertLevel = High,
        RealTimeMonitoring = $true,
        HashAlgorithm = SHA256
    },
    ApplicationFiles = @{
        Paths = @(
            CProgram Files.exe,
            CProgram Files (x86).exe
        ),
        AlertLevel = Medium,
        RealTimeMonitoring = $false,
        ScanInterval = 24h,
        HashAlgorithm = SHA256
    }
}
```

### Alert Management

#### Alert Filtering and Correlation
```
Alert Processing Pipeline
├── Collection - Gather alerts from all FIM agents
├── Normalization - Standardize alert formats
├── Filtering - Remove known false positives
├── Correlation - Group related alerts
├── Prioritization - Rank by severity and impact
├── Enrichment - Add context and threat intelligence
├── Distribution - Route to appropriate responders
└── Tracking - Monitor resolution status
```

#### False Positive Reduction
```
False Positive Management
├── Whitelist Management
│   ├── Known good applications
│   ├── Scheduled maintenance windows
│   ├── Legitimate system updates
│   └── Business-approved changes
├── Context Awareness
│   ├── Change management integration
│   ├── Patch management correlation
│   ├── Software deployment tracking
│   └── User activity correlation
├── Behavioral Learning
│   ├── Normal pattern recognition
│   ├── Seasonal variation detection
│   ├── Environment-specific rules
│   └── Historical trend analysis
└── Feedback Loops
    ├── Analyst feedback integration
    ├── False positive tracking
    ├── Rule refinement automation
    └── Accuracy metrics monitoring
```

---

## Advanced File System Analysis

### Steganography Detection

#### Hidden Data Identification
```python
# Steganography detection tools
import os
import struct

def detect_embedded_data(file_path)
    Detect potential steganographic content
    results = []
    
    with open(file_path, 'rb') as f
        data = f.read()
    
    # Check for unusual file size ratios
    file_size = len(data)
    expected_size = calculate_expected_size(file_path)
    
    if file_size  expected_size  1.1  # 10% larger than expected
        results.append(Suspicious file size)
    
    # Look for embedded archives
    zip_signatures = [b'PKx03x04', b'PKx05x06']
    rar_signature = b'Rar!x1ax07x00'
    
    for sig in zip_signatures + [rar_signature]
        if sig in data[100]  # Skip normal headers
            results.append(fEmbedded archive signature found {sig})
    
    # Entropy analysis for encryptedcompressed data
    entropy = calculate_entropy(data)
    if entropy  7.5  # High entropy indicates compressionencryption
        results.append(fHigh entropy detected {entropy})
    
    return results
```

### Alternate Data Streams (ADS)

#### NTFS ADS Analysis
```powershell
# Detect and analyze Alternate Data Streams
function Get-AlternateDataStreams {
    param([string]$Path)
    
    Get-ChildItem -Path $Path -Recurse  ForEach-Object {
        $streams = Get-Item -Path $_.FullName -Stream 
        
        foreach ($stream in $streams) {
            if ($stream.Stream -ne '$DATA') {
                [PSCustomObject]@{
                    FilePath = $_.FullName
                    StreamName = $stream.Stream
                    StreamSize = $stream.Length
                    LastWriteTime = $_.LastWriteTime
                }
            }
        }
    }
}

# Scan for ADS in system directories
$SystemDirs = @(CWindowsSystem32, CProgram Files, CProgramData)
$ADSResults = @()

foreach ($dir in $SystemDirs) {
    $ADSResults += Get-AlternateDataStreams -Path $dir
}

# Report findings
$ADSResults  Where-Object { $_.StreamSize -gt 0 }  Format-Table -AutoSize
```

### File Signature Analysis

#### Magic Number Verification
```python
# File signature verification
MAGIC_NUMBERS = {
    b'x4dx5a' 'PE Executable',
    b'x7fx45x4cx46' 'ELF Binary',
    b'x89x50x4ex47' 'PNG Image',
    b'xffxd8xff' 'JPEG Image',
    b'x50x4bx03x04' 'ZIP Archive',
    b'x52x61x72x21' 'RAR Archive',
    b'x25x50x44x46' 'PDF Document'
}

def verify_file_signature(file_path)
    Verify file signature matches extension
    try
        with open(file_path, 'rb') as f
            header = f.read(8)
        
        detected_type = None
        for signature, file_type in MAGIC_NUMBERS.items()
            if header.startswith(signature)
                detected_type = file_type
                break
        
        file_extension = os.path.splitext(file_path)[1].lower()
        
        # Check for mismatches
        if detected_type and not extension_matches_type(file_extension, detected_type)
            return {
                'file' file_path,
                'mismatch' True,
                'detected_type' detected_type,
                'extension' file_extension
            }
        
        return {'file' file_path, 'mismatch' False}
        
    except Exception as e
        return {'file' file_path, 'error' str(e)}
```

---

## Compliance and Regulatory Requirements

### Regulatory Frameworks

#### Common Compliance Standards
```
File Integrity Requirements
├── SOX (Sarbanes-Oxley)
│   ├── Financial system integrity
│   ├── Change control documentation
│   ├── Access logging requirements
│   └── Audit trail maintenance
├── HIPAA (Healthcare)
│   ├── PHI protection mechanisms
│   ├── Access control validation
│   ├── Audit log integrity
│   └── Breach detection capabilities
├── PCI DSS (Payment Cards)
│   ├── Cardholder data protection
│   ├── System file monitoring
│   ├── Change detection requirements
│   └── Security testing validation
├── GDPR (Privacy)
│   ├── Personal data protection
│   ├── Data processing monitoring
│   ├── Breach notification
│   └── Consent management
└── FISMA (Federal)
    ├── Information system security
    ├── Continuous monitoring
    ├── Risk assessment
    └── Security control validation
```

### Audit and Documentation

#### Evidence Requirements
```
Audit Documentation
├── Baseline Documentation
│   ├── Initial system state
│   ├── Approved configurations
│   ├── Change approval records
│   └── Validation procedures
├── Monitoring Logs
│   ├── All detected changes
│   ├── Alert generation records
│   ├── Investigation findings
│   └── Resolution actions
├── Incident Records
│   ├── Breach notifications
│   ├── Impact assessments
│   ├── Remediation steps
│   └── Lessons learned
└── Compliance Reports
    ├── Periodic assessments
    ├── Control effectiveness
    ├── Gap analysis results
    └── Improvement plans
```

---

## Summary & Key Takeaways

### Critical Success Factors

1. Comprehensive Coverage - Monitor all critical system files and configurations
2. Real-time Detection - Implement continuous monitoring for immediate threat detection
3. Baseline Management - Maintain accurate baselines and update them regularly
4. Alert Quality - Minimize false positives while ensuring complete coverage
5. Integration - Correlate FIM data with other security tools and processes
6. Rapid Response - Have procedures ready for quick incident response and remediation

### Essential Monitoring Areas

High-Priority Files
- System executables and libraries
- Configuration files and registry
- Security-related files and certificates
- Database files and logs
- Web application files

Medium-Priority Files
- Application executables
- User data directories
- Log files
- Temporary directories
- Backup files

Key Behaviors to Monitor
- Unauthorized system file modifications
- New executable creation in system directories
- Configuration changes outside maintenance windows
- Mass file modifications (ransomware indicators)
- Suspicious file access patterns

### Implementation Checklist

```
FIM Deployment Checklist
├── Planning Phase
│   ├── ☐ Asset inventory and classification
│   ├── ☐ Risk assessment and prioritization
│   ├── ☐ Tool selection and architecture design
│   ├── ☐ Policy development and approval
│   └── ☐ Resource allocation and scheduling
├── Implementation Phase
│   ├── ☐ Baseline creation and validation
│   ├── ☐ Agent deployment and configuration
│   ├── ☐ Alert tuning and testing
│   ├── ☐ Integration with SIEMSOC
│   └── ☐ Staff training and documentation
├── Operations Phase
│   ├── ☐ Daily alert monitoring and triage
│   ├── ☐ Weekly baseline updates
│   ├── ☐ Monthly policy reviews
│   ├── ☐ Quarterly effectiveness assessments
│   └── ☐ Annual compliance audits
└── Continuous Improvement
    ├── ☐ Performance optimization
    ├── ☐ Rule refinement
    ├── ☐ Technology updates
    ├── ☐ Process improvements
    └── ☐ Training updates
```

---

## Case Studies

### Case Study 1 Advanced Persistent Threat (APT) Detection

#### Scenario
A financial services organization detected unusual file system activities across multiple servers during routine FIM monitoring.

#### Initial Indicators
- Multiple DLL files modified in system32 directory
- New service executable created in Windows directory
- Registry modifications for service persistence
- Unusual network configuration changes

#### Investigation Process
```
Timeline of Events
├── Day 0 Initial compromise via spear-phishing email
├── Day 2 Lateral movement to file server
├── Day 5 Privilege escalation to domain admin
├── Day 7 FIM alerts triggered on critical systems
├── Day 7 Incident response team activated
├── Day 8 Threat contained and eradicated
└── Day 10 Systems restored and monitoring enhanced
```

#### FIM Detection Points
```
Critical Detections
├── Modified System Files
│   ├── CWindowsSystem32kernel32.dll - Hash mismatch
│   ├── CWindowsSystem32advapi32.dll - Timestamp anomaly
│   └── CWindowsSystem32ntdll.dll - Size change
├── New Malicious Files
│   ├── CWindowsTempsvchost.exe - Suspicious location
│   ├── CProgramDataupdate.dll - Unknown binary
│   └── CUsersPublicconfig.dat - Encrypted config
├── Configuration Changes
│   ├── Registry service keys modified
│   ├── Network proxy settings changed
│   └── Windows Defender exclusions added
└── Evidence Artifacts
    ├── Command history files
    ├── PowerShell execution logs
    └── Network connection records
```

#### Lessons Learned
- Real-time monitoring crucial for early detection
- Correlation with network monitoring enhanced investigation
- Baseline accuracy critical for reducing false positives
- Automated response procedures reduced containment time

### Case Study 2 Ransomware Attack Prevention

#### Scenario
A healthcare organization's FIM system detected mass file modifications indicative of ransomware encryption activity.

#### Detection Pattern
```
Ransomware Indicators
├── File Extension Changes
│   ├── .docx → .docx.locked
│   ├── .xlsx → .xlsx.encrypted  
│   └── .pdf → .pdf.crypto
├── Rapid Modification Rate
│   ├── 1000+ filesminute across network shares
│   ├── Sequential directory processing
│   └── Consistent encryption patterns
├── New Files Created
│   ├── Ransom notes (README_DECRYPT.txt)
│   ├── Encryption keys (.key files)
│   └── Backup deletion evidence
└── System Changes
    ├── Shadow copy deletion
    ├── System restore disabled
    └── Windows Defender disabled
```

#### Automated Response
```bash
#!binbash
# Automated ransomware response script

THRESHOLD=100  # Files modified per minute
ALERT_FILE=varlogfimransomware_alert.flag

# Monitor file modification rate
while true; do
    CURRENT_RATE=$(tail -60 varlogfimmodifications.log  wc -l)
    
    if [ $CURRENT_RATE -gt $THRESHOLD ]; then
        echo RANSOMWARE ALERT $CURRENT_RATE modifications detected  logger -p auth.crit
        
        # Create alert flag
        touch $ALERT_FILE
        
        # Isolate system from network
        iptables -A INPUT -j DROP
        iptables -A OUTPUT -j DROP
        
        # Stop file sharing services
        systemctl stop smbd nmbd
        
        # Preserve evidence
        cp varlogfimmodifications.log forensicsransomware_$(date +%s).log
        
        # Send alert to SOC
        curl -X POST -H Content-Type applicationjson 
             -d '{alertRANSOMWARE_DETECTED,system'$(hostname)',timestamp'$(date -I)'}' 
             httpssoc.company.comapialerts
        
        break
    fi
    
    sleep 60
done
```

#### Recovery Process
1. Immediate Isolation - Network segmentation activated
2. Evidence Preservation - FIM logs and system snapshots captured
3. Impact Assessment - Affected files and systems catalogued
4. Clean Restoration - Systems restored from verified clean backups
5. Security Enhancement - Additional monitoring and controls implemented

---

## Future Trends and Technologies

### Emerging Technologies

#### Artificial Intelligence Integration
```
AIML Applications in FIM
├── Behavioral Analysis
│   ├── Normal pattern learning
│   ├── Anomaly detection algorithms
│   ├── Predictive threat modeling
│   └── Automated response decisions
├── Natural Language Processing
│   ├── Log analysis and correlation
│   ├── Threat intelligence integration
│   ├── Automated report generation
│   └── Context-aware alerting
├── Deep Learning
│   ├── Advanced pattern recognition
│   ├── Zero-day threat detection
│   ├── Malware family classification
│   └── Attack campaign correlation
└── Computer Vision
    ├── Visual file analysis
    ├── User interface monitoring
    ├── Screen capture analysis
    └── Multimedia content inspection
```

#### Cloud-Native Solutions
```
Cloud FIM Capabilities
├── Scalable Architecture
│   ├── Containerized monitoring agents
│   ├── Serverless analysis functions
│   ├── Auto-scaling based on load
│   └── Multi-cloud support
├── Advanced Analytics
│   ├── Real-time stream processing
│   ├── Machine learning pipelines
│   ├── Threat intelligence feeds
│   └── Predictive analytics
├── Integration Capabilities
│   ├── Cloud-native SIEM integration
│   ├── DevOps pipeline monitoring
│   ├── Container security platforms
│   └── Cloud security posture management
└── Compliance Automation
    ├── Automated compliance reporting
    ├── Policy enforcement
    ├── Audit trail generation
    └── Regulatory requirement mapping
```

### Next-Generation Monitoring

#### Extended Detection and Response (XDR)
```
XDR Integration Points
├── Endpoint Detection - File system changes
├── Network Detection - Data exfiltration attempts
├── Email Security - Initial compromise vectors
├── Identity Management - Privilege escalation
├── Cloud Security - Multi-environment visibility
└── Threat Intelligence - IOC correlation
```

#### Zero Trust Architecture
```
Zero Trust FIM Components
├── Identity Verification - User and process authentication
├── Device Compliance - Endpoint integrity validation
├── Network Micro-segmentation - Traffic flow control
├── Application Security - Code integrity verification
├── Data Protection - Content-aware monitoring
└── Analytics Platform - Behavioral analysis engine
```

---

## Tools Reference Guide

### Commercial FIM Solutions

#### Enterprise Platforms
```
Vendor Solutions
├── Tripwire Enterprise
│   ├── Strengths Mature platform, extensive reporting
│   ├── Use Cases Compliance-heavy environments
│   └── Integration Major SIEM platforms
├── IBM Security QRadar FIM
│   ├── Strengths Native SIEM integration
│   ├── Use Cases Large enterprise deployments
│   └── Integration QRadar ecosystem
├── Rapid7 InsightIDR
│   ├── Strengths User behavior analytics
│   ├── Use Cases Advanced threat detection
│   └── Integration Cloud-native architecture
├── CrowdStrike Falcon
│   ├── Strengths Real-time protection
│   ├── Use Cases Endpoint security focus
│   └── Integration EDR platform
└── Carbon Black Cloud
    ├── Strengths Behavioral monitoring
    ├── Use Cases Advanced persistent threats
    └── Integration VMware ecosystem
```

### Open Source Solutions

#### Community Tools
```
Open Source Options
├── OSSEC
│   ├── Features Host-based intrusion detection
│   ├── Deployment Agent-based architecture
│   └── Management Central server management
├── Wazuh
│   ├── Features SIEM integration, compliance
│   ├── Deployment Elastic Stack integration
│   └── Management Web-based interface
├── AIDE
│   ├── Features Advanced intrusion detection
│   ├── Deployment Standalone or centralized
│   └── Management Configuration file based
├── Samhain
│   ├── Features Stealth monitoring capabilities
│   ├── Deployment Client-server architecture
│   └── Management Central policy distribution
└── Syscheck (Part of OSSECWazuh)
    ├── Features Real-time file monitoring
    ├── Deployment Lightweight agent
    └── Management XML configuration
```

### Custom Implementation Resources

#### Development Frameworks
```python
# Python FIM framework example
import os
import hashlib
import sqlite3
import time
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

class FIMHandler(FileSystemEventHandler)
    def __init__(self, database_path)
        self.db_path = database_path
        self.init_database()
    
    def init_database(self)
        conn = sqlite3.connect(self.db_path)
        conn.execute('''
            CREATE TABLE IF NOT EXISTS file_integrity (
                path TEXT PRIMARY KEY,
                hash TEXT,
                size INTEGER,
                mtime REAL,
                last_checked REAL
            )
        ''')
        conn.commit()
        conn.close()
    
    def calculate_hash(self, file_path)
        hasher = hashlib.sha256()
        try
            with open(file_path, 'rb') as f
                for chunk in iter(lambda f.read(4096), b)
                    hasher.update(chunk)
            return hasher.hexdigest()
        except Exception
            return None
    
    def on_modified(self, event)
        if event.is_directory
            return
        
        file_path = event.src_path
        current_hash = self.calculate_hash(file_path)
        
        if current_hash
            # Check against baseline
            conn = sqlite3.connect(self.db_path)
            cursor = conn.execute(
                'SELECT hash FROM file_integrity WHERE path = ',
                (file_path,)
            )
            result = cursor.fetchone()
            conn.close()
            
            if result and result[0] != current_hash
                self.alert_modification(file_path, result[0], current_hash)
    
    def alert_modification(self, file_path, old_hash, new_hash)
        alert = {
            'timestamp' time.time(),
            'file' file_path,
            'old_hash' old_hash,
            'new_hash' new_hash,
            'alert_type' 'FILE_MODIFIED'
        }
        print(fALERT {alert})
        # Send to SIEM, log to file, etc.

# Usage example
if __name__ == __main__
    monitor_path = etc
    database_path = varlibfimintegrity.db
    
    event_handler = FIMHandler(database_path)
    observer = Observer()
    observer.schedule(event_handler, monitor_path, recursive=True)
    observer.start()
    
    try
        while True
            time.sleep(1)
    except KeyboardInterrupt
        observer.stop()
    observer.join()
```

---

## Additional Resources

### Standards and Guidelines
- NIST Cybersecurity Framework - Risk management and monitoring guidelines
- ISO 2700127002 - Information security management standards
- CIS Controls - Critical security controls implementation
- SANS Critical Controls - Essential cybersecurity practices
- OWASP Guidelines - Web application security monitoring

### Training and Certification
- CySA+ Certification - CompTIA Cybersecurity Analyst certification
- GCIH (GIAC Certified Incident Handler) - Incident response expertise
- GCFA (GIAC Certified Forensic Analyst) - Digital forensics skills
- CISSP - Information security management
- CISM - Information security management

### Threat Intelligence Sources
- MITRE ATT&CK Framework - Adversary tactics and techniques
- STIXTAXII - Structured threat information exchange
- VirusTotal - Malware analysis and detection
- AlienVault OTX - Open threat exchange platform
- IBM X-Force - Threat intelligence research

### Community Resources
- SANS Reading Room - Technical whitepapers and research
- NIST Computer Security Resource Center - Standards and guidelines
- Carnegie Mellon CERT - Security research and coordination
- Verizon Data Breach Investigations Report - Annual threat landscape analysis
- Ponemon Institute - Privacy and data protection research

---

Remember File integrity monitoring is not just about detecting changes—it's about understanding the context and implications of those changes. Effective FIM requires a combination of technology, processes, and people working together to protect critical assets and maintain system integrity. The key to success lies in comprehensive coverage, accurate baselines, intelligent alerting, and rapid response capabilities.