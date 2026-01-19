# FRNSIC_IoT-Forensics-BruteForce-Backdoor-Investigation
A Case-Based Digital Forensic Investigation on a Raspberry Pi IoT Gateway. Analyzes SSH Brute Force attacks, backdoor (ELF) identification, and data manipulation using Static Forensic methods. (Academic Project for Digital Forensics Course)



> **Project Overview:** Digital forensic investigation on a Raspberry Pi-based IoT Gateway involving SSH Brute Force attacks, backdoor identification, and data manipulation using Static Forensic methods.

---

## ⚠️ Disclaimer
**This project is a Case-Based Analysis prepared for a Digital Forensics course assignment.** The scenarios, data, and artifacts analyzed were created in a simulated laboratory environment for educational purposes and to demonstrate technical competency in handling cyber incidents.

---

## TABLE OF CONTENTS
1. [Form Checklist](#form-checklist)
2. [Introduction](#1-introduction)
3. [Methodology](#2-methodology-nist-sp-800-86)
4. [Software & Tools](#software--tools)
5. [Acquisition Procedure](#3-acquisition-procedure-collection)
6. [Examination and Analysis](#4-examination-and-analysis)
7. [Conclusion and Recommendations](#5-conclusion-and-recommendations)

---

## Form Checklist

### Case Information
| No | Field | Description |
|---|---|---|
| 1 | Case Number | CASE-IoT/2026/01/001 |
| 2 | Date & Time | January 11, 2026, 18.50 WITA |
| 3 | Incident Location | Smart Warehouse |
| 4 | Investigator | Agung Dagna |
| 5 | Forensic Team | Forensic Team 1 |
| 6 | Reporting Party | IoT Administrator |
| 7 | Incident Type | SSH Brute Force, Data Manipulation, & Backdoor Installation |

![Evidence File](Screenshoot/Picture5.png)  
<br>
*Figure 1: Evidence ID: 001 (IoT_Gateway_Research-disk001.vmdk).*

### Phase 1: Collection (Acquisition)
| No | Activity | Checklist | Remarks |
|---|---|---|---|
| 1 | Chain of Custody | ✓ TRUE | Recorded the transfer of digital evidence. |
| 2 | Media Security | ✓ TRUE | Image stored in a protected directory. |
| 3 | Evidence Labeling | ✓ TRUE | Evidence ID: 001. |
| 4 | Anti-Modification | ✓ TRUE | Using a working copy for analysis. |
| 10 | Hash Integrity | ✓ TRUE | SHA-256: 2ED873AEF035731CBEC3A19CA6B79EE54E09054A5254F2DCDC22EFE2644C127D |

---

## 1. INTRODUCTION
### 1.1 Case Background
The system administrator detected an anomaly in the `temperature_data.csv` file showing static **"SYSTEM_CRITICAL_OVERHEAT"** messages. Further inspection of `auth.log` revealed numerous **"Invalid user"** entries, indicating an SSH Brute Force attack. An unauthorized binary file named `update_system` was also discovered in the `/home/admin` directory.

![Initial Findings](Screenshoot/Picture2.png)  
<br>
*Figure 2: Discovery of the suspicious 'update_system' file in the /home/admin directory.*

A massive attack originating from **IP 192.168.1.64** was identified.

![Brute Force Log](Screenshoot/Picture3.png)  
<br>
*Figure 3: Executing grep to identify failed login attempts.*

### 1.2 Investigation Objectives
Identify the attack source, analyze the intrusion method, and prove data manipulation as well as anti-forensic measures.

---

## 2. METHODOLOGY (NIST SP 800-86)
The investigation was conducted through the four NIST standard phases: **Collection**, **Examination**, **Analysis**, and **Reporting**.

---

## Software & Tools
List of software used in the investigation process:

| No | Tool | Purpose |
|---|---|---|
| 1 | **Oracle VM VirtualBox** | Virtualization environment for isolating and running the target. |
| 2 | **PowerShell (Get-FileHash)** | Integrity verification using SHA-256. |
| 3 | **Autopsy 4.22.1** | Primary digital forensics platform for disk image analysis. |
| 4 | **Linux Terminal (grep, cat)** | Manual log file analysis on the target system. |
| 5 | **Hex Viewer (Autopsy)** | Binary content analysis of the malware/backdoor. |

---

## 3. ACQUISITION PROCEDURE (Collection)
1. **Isolation:** Disconnected the attacker's IP access by setting the Network Adapter to "Not Attached".

![Network Isolation](Screenshoot/Picture4.png)  
<br>
*Figure 4: Network isolation steps on the IoT Gateway.*

2. **Imaging:** Bit-to-bit cloning from `.vdi` to `.vmdk` format.
3. **Hashing:** Integrity verification using SHA-256.  
   - **Hash:** `2ED873AEF035731CBEC3A19CA6B79EE54E09054A5254F2DCDC22EFE2644C127D`

![Hash Verification](Screenshoot/Picture6.png)  
<br>
*Figure 5: Proof of the valid SHA-256 hash value.*

---

## 4. EXAMINATION AND ANALYSIS

### 4.1 Intrusion Analysis (Auth Log)

![Grep Detail](Screenshoot/Picture7.png)  
<br>
*Figure 6: Detailed login attempt logs from attacker IP 192.168.1.64.*

The attacker successfully logged into the **admin** account on January 8 at 17:27:26 UTC and gained **root** privileges.

![Successful Access](Screenshoot/Picture8.png)  
<br>
*Figure 7: Evidence of the attacker successfully gaining password access.*

### 4.2 Malware Analysis (Backdoor)
The file `update_system` was analyzed using Autopsy's Hex Viewer:
- **Format:** ELF (Executable and Linkable Format).
- **Hardcoded IP:** Found Hex value `C0 A8 01 40` at offset `0x00000060`, which translates to **192.168.1.64**.

![Autopsy Metadata](Screenshoot/Picture9.png)  
<br>
*Figure 8: Metadata of 'update_system' showing application/x-executable type.*

![Hex Analysis](Screenshoot/Picture10.png)  
<br>
*Figure 9: Attacker IP string discovered within the malware binary.*

### 4.3 Data Sabotage & Anti-Forensics Analysis
- **Manipulation:** Original data in `temperature_data.csv` was replaced with fake text using `sed` command fragments.
- **Anti-Forensics:** The attacker cleared the `.bash_history` file (0 bytes) to remove terminal command history.

![Data Sabotage](Screenshoot/Picture11.png)  
<br>
*Figure 10: Evidence of manipulated data in temperature_data.csv.*

---

## 5. CONCLUSION AND RECOMMENDATIONS
### 5.1 Conclusion
1. **Incident Validity:** Confirmed an SSH Brute Force attack by IP 192.168.1.64 on January 08, 2026.
2. **Malware:** Attacker installed the `update_system` backdoor.
3. **Sabotage:** Data manipulation and anti-forensic attempts were identified.

### 5.2 Integrity Verification
The SHA-256 hash value at the initial and final stages remained **IDENTICAL / VALID**.

### 5.3 Recommendations
1. Implement **SSH Key-Based Authentication** and disable password-based login.
2. Deploy **Fail2Ban** for automatic IP blocking of suspicious activity.
3. Perform regular log audits and implement **File Integrity Monitoring (FIM)**.
