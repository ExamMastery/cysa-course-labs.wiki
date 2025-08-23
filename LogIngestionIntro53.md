# Disk & File System Forensics and Data Recovery Techniques for CompTIA CySA+

Hello, students! Welcome back to our CySA+ prep series! Today, we’re exploring **Disk and File System Forensics** and **Data Recovery Techniques**, essential topics for the CompTIA Cybersecurity Analyst (CySA+) certification. As cybersecurity analysts, you’ll often need to dig into storage devices to recover data or uncover evidence during an investigation. Let’s break this down in a way that’s clear, practical, and tied directly to your CySA+ studies.

## What is Disk & File System Forensics?

Disk and file system forensics involves analyzing storage devices—like hard drives, SSDs, or USBs—to recover, examine, and interpret data for investigations. This could mean finding deleted files, reconstructing user activity, or identifying malicious activity like malware. For CySA+, it’s about understanding how file systems work and using forensic techniques to extract evidence while keeping it legally admissible.

Think of it like being an archaeologist digging through layers of a digital storage device to uncover clues about a cyber incident, all while ensuring the evidence holds up in court or during an internal review.

## Why This Matters for CySA+

The CySA+ exam tests your ability to:
- Understand file system structures and how data is stored.
- Recover data using forensic tools and techniques.
- Maintain evidence integrity for legal admissibility.
- Apply these skills in incident response and threat analysis.

These skills are critical for real-world scenarios, like investigating a data breach or recovering files after a ransomware attack.

## Understanding File Systems

A **file system** is how a storage device organizes and stores data. Different file systems have unique structures, which impact how you recover data. Here are the key file systems you need to know for CySA+:

- **FAT32 (File Allocation Table)**: Common in USB drives and older systems. Simple structure, but limited file size and partition support.
- **NTFS (New Technology File System)**: Used in modern Windows systems. Supports large files, encryption, and metadata like timestamps.
- **ext4 (Extended File System)**: Common in Linux systems. Robust for large storage and includes journaling to track changes.
- **APFS (Apple File System)**: Used in macOS and iOS devices. Optimized for SSDs with features like encryption and snapshots.

Each file system stores data differently, so understanding their structure helps you locate files, recover deleted data, and analyze metadata like creation or modification times.

## Key Concepts in Disk Forensics

Here are the core principles of disk and file system forensics for CySA+:

1. **Data Persistence**: Even “deleted” files often remain on a disk until overwritten. Forensic tools can recover these files by accessing unallocated space.
2. **Metadata Analysis**: File systems store metadata (e.g., timestamps, file ownership) that can reveal user activity or attack timelines.
3. **Partition Structures**: Disks are divided into partitions (e.g., using MBR or GPT). Knowing the partition layout helps you navigate the disk.
4. **Slack Space and Unallocated Space**: These areas can contain remnants of deleted files or hidden data, critical for investigations.

## Data Recovery Techniques

Data recovery in forensics is about retrieving data while preserving its integrity for legal or investigative purposes. Here’s a step-by-step guide to the key techniques for CySA+:

### 1. Secure the Evidence
Before recovery:
- **Isolate the Device**: Disconnect the device from networks to prevent remote tampering, but avoid abrupt shutdowns to preserve volatile data.
- **Use Write Blockers**: Connect the device to a forensic workstation with a hardware or software write blocker to prevent changes to the original data.
- **Document the Scene**: Take photos or notes of the device’s physical condition and setup.

### 2. Create a Forensic Image
A forensic image is a bit-for-bit copy of the disk, preserving all data, including deleted files and slack space. Use tools like:
- **FTK Imager**: Creates images and verifies integrity.
- **dd (Linux)**: A command-line tool for imaging.

Here’s an example `dd` command to create a forensic image:

```bash
sudo dd if=/dev/sdb of=/mnt/evidence/case002_image.dd bs=64K conv=noerror,sync
```

This copies the entire `/dev/sdb` drive to a file called `case002_image.dd`, ensuring no data is skipped even if errors occur.

### 3. Verify Image Integrity
Generate and compare cryptographic hashes (e.g., SHA-256) to confirm the image matches the original. Here’s a Python script to generate a hash:

```python
import hashlib

def generate_hash(file_path):
    sha256 = hashlib.sha256()
    with open(file_path, 'rb') as f:
        while chunk := f.read(4096):
            sha256.update(chunk)
    return sha256.hexdigest()

print(f"Disk Image Hash: {generate_hash('case002_image.dd')}")
```

Run this on both the original disk and the image. Matching hashes prove the image is identical to the original.

### 4. Recover Data
Use forensic tools to analyze the image and recover data:
- **Deleted File Recovery**: Tools like Autopsy or Recuva can recover files from unallocated space if they haven’t been overwritten.
- **Carving**: Extract files without relying on file system metadata using tools like Scalpel or PhotoRec. For example, Scalpel can recover deleted PDFs or images based on file signatures.
- **Metadata Analysis**: Examine file timestamps, ownership, or access logs to reconstruct events. For instance, NTFS stores $MFT (Master File Table) data, which tracks file metadata.

### 5. Maintain Chain of Custody
Document every step to ensure evidence admissibility:
- Who accessed the disk or image?
- When and how was the image created?
- Where is the evidence stored?

Here’s an example chain of custody log:

| Evidence ID | Handler | Action Time | Action | Storage Location |
|-------------|---------|-------------|--------|------------------|
| CASE-2023-0457-DISK2 | J. Doe (Badge ID: 789) | 2023-11-20 09:15 UTC | Forensic image created | Secure Server #3, Data Center B |

## Common Tools for Disk Forensics

Here are key tools CySA+ candidates should know:
- **Autopsy**: Analyzes disk images, recovers deleted files, and extracts metadata.
- **FTK Imager**: Creates and verifies forensic images.
- **Scalpel/PhotoRec**: Carves files from unallocated space.
- **The Sleuth Kit**: Command-line tools for file system analysis.
- **EnCase**: Enterprise-grade forensic suite for disk and file system analysis.

## Legal and Regulatory Considerations

For CySA+, you need to align disk forensics with legal requirements:
- **Evidence Admissibility**: Use write blockers and hashes to prove data hasn’t been altered.
- **Compliance**: Follow standards like:
  - **NIST SP 800-86**: Guidelines for forensic analysis.
  - **ISO 27037**: Best practices for digital evidence handling.
  - Regulations like GDPR or HIPAA may apply if recovered data includes personal information.
- **Chain of Custody**: Proper documentation ensures evidence is defensible in court.

## Common Challenges and How to Avoid Them

- **Overwritten Data**: Deleted files may be unrecoverable if overwritten. Act quickly and avoid writing to the disk.
- **Encryption**: Encrypted files or drives (e.g., BitLocker) may require keys or passwords. Document attempts to access them.
- **Complex File Systems**: APFS or ext4 may require specialized tools. Use tools like The Sleuth Kit for compatibility.
- **Poor Documentation**: Always log actions to maintain chain of custody.

## Why This Matters for CySA+

The CySA+ exam tests your ability to:
- Analyze file systems to recover evidence.
- Use forensic tools to create images and extract data.
- Ensure evidence integrity for legal proceedings.
- Apply data recovery in incident response scenarios.

These skills are vital for investigating incidents like malware infections or insider threats, where disk forensics can uncover critical evidence.

## Wrapping Up

Disk and file system forensics is about carefully extracting and analyzing data to tell the story of a cyber incident. By mastering forensic imaging, data recovery, and chain of custody, you’ll be ready to handle real-world investigations and ace CySA+ questions on this topic. Practice with tools like Autopsy or FTK Imager, and always prioritize evidence integrity.

That’s it for today’s lesson, students! Drop your questions in the comments, and let’s keep the conversation going. Happy studying, and see you in the next video!