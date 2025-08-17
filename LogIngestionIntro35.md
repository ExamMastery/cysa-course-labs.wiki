# Registry Analysis
## CySA+ Windows Threat Detection

---

## Learning Objectives

By the end of this module, students will be able to
- Navigate and understand the Windows Registry structure
- Identify malicious registry modifications and artifacts
- Apply forensic techniques for registry analysis
- Correlate registry evidence with other system artifacts
- Implement detection rules for registry-based threats
- Document registry-based incidents for incident response

---

## Windows Registry Fundamentals

### What is the Windows Registry

The Windows Registry is a hierarchical database that stores low-level settings for the operating system and applications. It serves as a central repository for
- System configuration data - Hardware and software settings
- User preferences - Individual user customizations  
- Application settings - Program configuration data
- Security policies - Access controls and permissions
- System state information - Current operational parameters

### Registry Structure Overview

```
Registry Hives (Root Keys)
├── HKEY_CLASSES_ROOT (HKCR)     - File associations & COM objects
├── HKEY_CURRENT_USER (HKCU)     - Current user profile settings
├── HKEY_LOCAL_MACHINE (HKLM)    - System-wide configuration
├── HKEY_USERS (HKU)             - All user profiles
└── HKEY_CURRENT_CONFIG (HKCC)   - Current hardware profile
```

### Registry Data Types

 Type  Description  Common Usage 
---------------------------------
 REG_SZ  String value  File paths, names 
 REG_MULTI_SZ  Multiple strings  Lists of items 
 REG_EXPAND_SZ  Expandable string  Environment variables 
 REG_DWORD  32-bit number  Flags, settings 
 REG_QWORD  64-bit number  Large numeric values 
 REG_BINARY  Binary data  Raw data, certificates 

---

## Critical Registry Locations for Threat Detection

### Persistence Mechanisms

#### Startup Locations
```
HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun
HKLMSOFTWAREMicrosoftWindowsCurrentVersionRunOnce
HKCUSOFTWAREMicrosoftWindowsCurrentVersionRun
HKCUSOFTWAREMicrosoftWindowsCurrentVersionRunOnce
HKLMSOFTWAREWOW6432NodeMicrosoftWindowsCurrentVersionRun
```

#### Service Registration
```
HKLMSYSTEMCurrentControlSetServices[ServiceName]
- ImagePath Executable location
- Start Service start type (0=Boot, 1=System, 2=Auto, 3=Manual, 4=Disabled)
- Type Service type (1=Kernel Driver, 2=File System Driver, 16=Service)
```

#### Logon Scripts
```
HKLMSOFTWAREMicrosoftWindows NTCurrentVersionWinlogon
- Userinit User initialization program
- Shell Default shell program
- Notify Notification packages
```

#### Scheduled Tasks
```
HKLMSOFTWAREMicrosoftWindows NTCurrentVersionScheduleTaskCacheTree
HKLMSOFTWAREMicrosoftWindows NTCurrentVersionScheduleTaskCacheTasks
```

### System Modification Locations

#### Windows Defender Exclusions
```
HKLMSOFTWAREMicrosoftWindows DefenderExclusionsPaths
HKLMSOFTWAREMicrosoftWindows DefenderExclusionsExtensions
HKLMSOFTWAREMicrosoftWindows DefenderExclusionsProcesses
```

#### Network Configuration
```
HKLMSYSTEMCurrentControlSetServicesTcpipParameters
HKLMSYSTEMCurrentControlSetServicesTcpipParametersInterfaces
```

#### Security Settings
```
HKLMSOFTWAREMicrosoftWindowsCurrentVersionPolicies
HKCUSOFTWAREMicrosoftWindowsCurrentVersionPolicies
HKLMSOFTWAREPoliciesMicrosoftWindows
```

---

## Common Malware Registry Tactics

### Persistence Techniques

#### Run Key Abuse
Legitimate Entry
```
HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun
SecurityCenter = CProgram FilesWindows DefenderMSASCuiL.exe
```

Malicious Entry
```
HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun
WindowsUpdate = CUsersPublicsvchost.exe
```

Detection Indicators
- Executables in unusual locations (temp, public folders)
- Suspicious process names mimicking legitimate services
- Unsigned or untrusted executables
- Base64 encoded command lines

#### Service Installation
Malicious Service Example
```
HKLMSYSTEMCurrentControlSetServicesWindowsUpdateService
├── ImagePath = CWindowsTempupdate.exe
├── Start = 2 (Automatic)
├── Type = 16 (Service)
└── DisplayName = Windows Update Service
```

Detection Indicators
- Services with suspicious names or descriptions
- Services pointing to non-standard locations
- Services with unusual start types
- Missing or invalid digital signatures

### Evasion Techniques

#### Registry Key Hiding
- Null byte injection - Keys with null characters
- Unicode manipulation - Non-printable characters
- Key name spoofing - Similar to legitimate keys
- Subkey nesting - Deep hierarchical hiding

#### Value Manipulation
- Data type confusion - Storing strings as binary
- Value name spoofing - Mimicking system values
- Timestamp manipulation - Altering last write times
- Binary encoding - Obfuscating string data

### Data Exfiltration Artifacts

#### Browser Hijacking
```
HKLMSOFTWAREClasseshttpshellopencommand
HKLMSOFTWAREClasseshttpsshellopencommand
HKCUSOFTWAREMicrosoftInternet ExplorerMainStart Page
```

#### Proxy Configuration
```
HKCUSOFTWAREMicrosoftWindowsCurrentVersionInternet Settings
- ProxyEnable Proxy activation flag
- ProxyServer Proxy server address
- ProxyOverride Proxy bypass list
```

---

## Registry Analysis Tools & Techniques

### Built-in Windows Tools

#### Registry Editor (regedit.exe)
```
Features
- Manual registry browsing and editing
- Search functionality across keys and values
- Exportimport capability
- Permissions viewing and modification
```

#### Registry Command Line (reg.exe)
```
Common Commands
reg query HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun
reg add HKLMSOFTWARETest v TestValue t REG_SZ d TestData
reg delete HKLMSOFTWARETest v TestValue f
reg export HKLMSOFTWARETest Cbackup.reg
```

### Third-Party Analysis Tools

#### Registry Explorer (Eric Zimmerman)
```
Capabilities
- Registry hive parsing and analysis
- Timeline reconstruction
- Deleted key recovery
- Hex viewing and data interpretation
- Plugin architecture for specialized analysis
```

#### RegRipper
```
Features
- Automated registry parsing
- Plugin-based analysis framework
- Timeline generation
- Malware-specific detection rules
- Batch processing capabilities
```

#### Volatility Framework
```
Registry Plugins
- hivelist Enumerate registry hives
- printkey Display registry keys and values
- hivedump Extract registry hive data
- hashdump Extract password hashes
- lsadump Extract LSA secrets
```

### PowerShell Registry Analysis

#### Basic Registry Operations
```powershell
# Query registry key
Get-ItemProperty -Path HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun

# Search for specific values
Get-ChildItem -Path HKLMSOFTWARE -Recurse  
    Get-ItemProperty  Where-Object {$_.PSChildName -like suspicious}

# Monitor registry changes
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4657}  
    Where-Object {$_.Message -like registry}
```

#### Advanced Analysis Scripts
```powershell
# Detect suspicious run keys
$RunKeys = @(
    HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun,
    HKLMSOFTWAREMicrosoftWindowsCurrentVersionRunOnce,
    HKCUSOFTWAREMicrosoftWindowsCurrentVersionRun
)

foreach ($key in $RunKeys) {
    $entries = Get-ItemProperty -Path $key -ErrorAction SilentlyContinue
    foreach ($entry in $entries.PSObject.Properties) {
        if ($entry.Value -match temppublicappdata) {
            Write-Warning Suspicious startup entry $($entry.Name) - $($entry.Value)
        }
    }
}
```

---

## Forensic Registry Analysis Methodology

### Step 1 Hive Identification and Extraction

#### Live System Analysis
```
Registry Hive Locations
├── NTUSER.DAT (User hive)          - CUsers[Username]NTUSER.DAT
├── SYSTEM (System hive)            - CWindowsSystem32configSYSTEM
├── SOFTWARE (Software hive)        - CWindowsSystem32configSOFTWARE
├── SECURITY (Security hive)        - CWindowsSystem32configSECURITY
└── SAM (User accounts)             - CWindowsSystem32configSAM
```

#### Backup and Transaction Logs
```
Supporting Files
├── .LOG1.LOG2 files              - Transaction logs
├── .blf.regtrans-ms files        - Vista+ transaction logs
└── RegBack folder                  - System registry backups
```

### Step 2 Timeline Analysis

#### Registry Timestamps
- Last Write Time - When key was last modified
- Key Creation - Original key creation time
- Value Modification - When specific values changed
- Access Patterns - Frequency of modifications

#### Correlation with Other Artifacts
- File system timestamps - Executable creationmodification
- Event logs - System and security events
- Process execution - Application startup correlation
- Network activity - Communication timing

### Step 3 Malware Artifact Detection

#### Persistence Analysis
```
Detection Checklist
□ RunRunOnce key modifications
□ Service installations
□ Scheduled task registrations
□ Browser hijacking attempts
□ System policy modifications
□ Security software disabling
□ Network configuration changes
```

#### Configuration Changes
```
Security Impact Assessment
□ Windows Defender exclusions
□ Firewall rule modifications
□ UAC bypass attempts
□ Proxy configuration changes
□ Certificate store modifications
□ Trust relationship changes
```

### Step 4 Attribution and IOC Extraction

#### Unique Identifiers
- Mutex names - Application synchronization objects
- Service names - Installed service identifiers
- Registry key patterns - Specific key naming conventions
- Configuration values - Unique configuration strings

#### Campaign Indicators
- Installation paths - Common malware locations
- Naming patterns - Consistent naming schemes
- Configuration data - C2 server information
- Version information - Malware family versioning

---

## Detection Rules and Signatures

### YARA Rules for Registry Artifacts

#### Suspicious Run Key Detection
```yara
rule Suspicious_RunKey_Location {
    meta
        description = Detects executables in suspicious locations via run keys
        author = Security Analyst
        
    strings
        $run_temp = HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun.[Tt]emp
        $run_public = HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun.[Pp]ublic
        $run_appdata = HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun.[Aa]ppdata
        
    condition
        any of them
}
```

### Splunk Queries for Registry Monitoring

#### New Service Installation
```
index=windows EventCode=7045 
 eval ServiceName=Service_Name, ImagePath=Service_File_Name
 search ImagePath=temp OR ImagePath=public OR ImagePath=appdata
 table _time, ComputerName, ServiceName, ImagePath, Account_Name
```

#### Registry Modification Monitoring
```
index=windows EventCode=4657 Object_Name=Run 
 eval RegistryKey=Object_Name, ProcessName=Process_Name
 search NOT ProcessName=explorer.exe AND NOT ProcessName=regedit.exe
 table _time, ComputerName, RegistryKey, ProcessName, Account_Name
```

---

## Case Studies

### Case Study 1 Persistent Backdoor Installation

#### Initial Indicators
- New service WindowsHelperService discovered
- Service pointing to CProgramDatahelper.exe
- Unsigned executable with suspicious network behavior

#### Registry Analysis Findings
```
HKLMSYSTEMCurrentControlSetServicesWindowsHelperService
├── ImagePath = CProgramDatahelper.exe
├── Start = 2 (Automatic start)
├── Type = 16 (Service)
├── DisplayName = Windows Helper Service
└── Description = Provides system optimization services
```

#### Timeline Correlation
- Service created 2024-03-15 143215 UTC
- Helper.exe created 2024-03-15 143210 UTC
- First network connection 2024-03-15 143522 UTC
- Initial compromise email 2024-03-15 143045 UTC

#### Additional Artifacts
```
HKLMSOFTWAREMicrosoftWindows DefenderExclusionsPaths
└── CProgramDatahelper.exe = 0

HKLMSOFTWAREMicrosoftWindowsCurrentVersionRun
└── SystemOptimizer = CProgramDatahelper.exe -silent
```

### Case Study 2 Browser Hijacking Campaign

#### Initial Symptoms
- Users reporting redirected search results
- Unexpected homepage changes
- Pop-up advertisements appearing

#### Registry Modifications Discovered
```
HKCUSOFTWAREMicrosoftInternet ExplorerMain
├── Start Page = httpmalicious-search.com
├── Search Page = httpmalicious-search.comsearch
└── Default_Page_URL = httpmalicious-search.com

HKCUSOFTWAREMicrosoftInternet ExplorerSearchScopes{GUID}
├── DisplayName = Enhanced Search
├── URL = httpmalicious-search.comsearchq={searchTerms}
└── FaviconURL = httpmalicious-search.comfavicon.ico
```

#### Persistence Mechanism
```
HKCUSOFTWAREMicrosoftWindowsCurrentVersionRun
└── BrowserEnhancer = rundll32.exe CUsersPublicenhance.dll,StartEnhancer
```

---

## Best Practices for Registry Security

### Monitoring and Detection

#### Key Areas to Monitor
```
High-Priority Registry Locations
├── All RunRunOnce keys
├── Service installation keys  
├── Scheduled task keys
├── Security policy keys
├── Network configuration keys
├── Browser configuration keys
└── System file association keys
```

#### Automated Monitoring Setup
```
Windows Event Log Configuration
- Enable registry auditing (Event ID 4657)
- Monitor service installation (Event ID 7045)
- Track policy changes (Event ID 4719)
- Log authentication events (Event ID 46244625)
```

### Preventive Measures

#### Registry Permissions Hardening
- Restrict write access to critical registry keys
- Implement least privilege access controls
- Monitor administrative privilege usage
- Regular permission auditing

#### Application Control
- Implement application whitelisting
- Code signing enforcement
- Restrict execution from temporary directories
- Monitor unsigned executable execution

### Response Procedures

#### Incident Response Workflow
```
Registry Incident Response
1. Isolate affected systems
2. Create registry snapshots
3. Analyze suspicious modifications
4. Correlate with other artifacts
5. Remove malicious entries
6. Verify system integrity
7. Monitor for reinfection
8. Document lessons learned
```

#### Recovery Actions
```
Registry Restoration Process
1. Export current state
2. Remove malicious entries
3. Restore legitimate configurations
4. Verify system functionality
5. Monitor for anomalies
6. Update detection rules
7. Strengthen preventive controls
```

---

## Advanced Analysis Techniques

### Memory Analysis for Registry Data

#### Live Registry Analysis
```
Volatility Commands
volatility -f memory.dmp --profile=Win10x64 hivelist
volatility -f memory.dmp --profile=Win10x64 printkey -K MicrosoftWindowsCurrentVersionRun
volatility -f memory.dmp --profile=Win10x64 hashdump -y [SYSTEM_OFFSET] -s [SAM_OFFSET]
```

### Network-Based Registry Monitoring

#### Remote Registry Access Detection
- Monitor network connections to port 445
- Detect unusual administrative share access
- Track remote registry service usage
- Analyze authentication patterns

### Machine Learning Applications

#### Anomaly Detection Models
- Registry key naming pattern analysis
- Unusual modification timing detection
- Behavioral baseline deviation alerts
- Threat intelligence integration

---

## Compliance and Documentation

### Evidence Handling

#### Chain of Custody Requirements
- Timestamp all registry modifications
- Document analysis procedures
- Maintain integrity hashes
- Preserve original evidence
- Create detailed analysis reports

#### Legal Considerations
- Privacy protection requirements
- Data retention policies  
- Disclosure obligations
- Cross-jurisdictional issues
- Expert testimony preparation

### Reporting Standards

#### Technical Report Structure
```
Registry Analysis Report
1. Executive Summary
2. Analysis Methodology
3. Key Findings
4. Timeline of Events
5. IOC Summary
6. Recommendations
7. Appendices (Raw Data)
```

---

## Summary & Key Takeaways

### Critical Success Factors

1. Comprehensive Monitoring - Monitor all critical registry locations continuously
2. Baseline Knowledge - Understand normal registry configurations and changes
3. Rapid Detection - Implement automated detection for suspicious modifications
4. Thorough Analysis - Correlate registry evidence with other system artifacts
5. Effective Response - Have procedures ready for registry-based incidents

### Key Reminders

- Registry changes often indicate persistence - Focus on startup and service locations
- Timestamps are crucial - Always consider timing in your analysis
- Context matters - Correlate with other evidence sources
- Backup before modification - Always preserve original evidence
- Document everything - Maintain detailed analysis records

### Emerging Trends

- Living-off-the-land techniques - Abuse of legitimate registry features
- Fileless malware persistence - Registry-only persistence mechanisms  
- PowerShell-based modifications - Scripted registry manipulation
- Cloud-aware threats - Registry modifications for cloud service abuse

---

## Additional Resources

### Tools and Utilities
- Registry Explorer - httpsericzimmerman.github.io
- RegRipper - httpsgithub.comkeydet89RegRipper3.0
- Volatility Framework - httpswww.volatilityfoundation.org
- PowerShell Empire - Registry persistence modules
- Sysinternals Suite - Microsoft registry tools

### References and Standards
- NIST SP 800-61 - Computer Security Incident Handling Guide
- SANS Digital Forensics - Registry analysis methodologies  
- MITRE ATT&CK - Registry persistence techniques
- CySA+ Objectives - Registry analysis requirements
- Microsoft Documentation - Registry structure and security