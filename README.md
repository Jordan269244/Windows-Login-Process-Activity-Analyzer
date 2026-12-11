# Windows-Login-Process-Activity-Analyzer
A hands-on Windows security log investigation using Event Viewer and PowerShell auditing.

## Project Overview

This project involved investigating Windows Security Event Logs to examine user login activity, session events, privileged logons, and process execution.

Using Windows Event Viewer and PowerShell, I examined security events, reviewed their details, and configured additional auditing to capture process-creation activity and command-line arguments.

The investigation was conducted on my personal Windows 10 computer as a controlled cybersecurity practice exercise.

## Tools and Technologies

- **Windows 10:** Operating system used for the investigation.
- **Event Viewer:** Used to examine Windows Security Event Logs.
- **PowerShell:** Used to inspect and configure Windows audit policies.
- **Windows Audit Policy (`auditpol`):** Used to enable process-creation auditing.
- **Windows Registry:** Configured to include command-line information in process-creation events.
- **GitHub:** Used to document and publish the investigation.

- ## Investigation Activities

### 1. Windows Login Activity

Examined Security Event Logs to identify successful logons, failed logons, and session termination events.

Events investigated:
- **4624:** Successful logon.
- **4625:** Failed logon.
- **4634:** Logon session ended.
- **4647:** User-initiated logoff.
- **4672:** Special privileges assigned to a new logon.

### 2. Process Creation Monitoring

Initially discovered that process-creation auditing was disabled.

Used PowerShell and Windows Audit Policy to enable successful process-creation auditing.

Enabled command-line inclusion through the Windows Registry.

Investigated:
- **4688:** New process created.
- New Process Name
- Creator Process Name
- Process Command Line

### 3. Process Execution Testing

Generated test events by launching applications, including Opera GX and Notepad.

Tested command-line logging by opening Notepad with a specific Windows system file as an argument.

Verified that Windows recorded the executable path, creator process, and command-line arguments.

## Findings and Results

- Successfully identified Windows successful logon events (4624).
- No failed logon events (4625) were found in the available Security logs.
- Identified session termination events (4634) and user-initiated logoff events (4647).
- Observed privileged logon activity (4672) associated with the SYSTEM account.
- Discovered that process-creation auditing was initially disabled.
- Enabled process-creation auditing and verified that Event ID 4688 was being generated.
- Enabled command-line logging and confirmed that process command-line arguments appeared in Security Event Logs.
- Verified process creation by launching Notepad and examining its executable path, creator process, and command-line arguments.

## Screenshots and Evidence

The following screenshots document the investigation process and demonstrate the results:

- Windows Security Event Viewer showing successful logon activity.
- Windows Security Event Viewer showing user-initiated logoff activity.
- Event ID 4688 showing process creation.
- Process-creation event showing the executable path and creator process.
- Process-creation event showing command-line arguments.
- PowerShell audit policy configuration and verification.

## Limitations

- The investigation was performed on a personal Windows 10 computer in a controlled environment.
- Findings were limited to events available in the existing Security Event Logs.
- No failed logon events were found, but this does not establish that failed attempts never occurred.
- Process-creation auditing was initially disabled, so historical process activity was not available through Event ID 4688.
- Enabling auditing only captures events going forward; it does not reconstruct past activity.

## Lessons Learned

- How to navigate and investigate Windows Security Event Logs.
- How to interpret common Windows authentication and process-creation event IDs.
- How to configure Windows auditing using PowerShell.
- How to enable command-line logging through the Windows Registry.
- How to correlate events using account names and Logon IDs.
- Why audit configuration and log retention matter in digital forensics.

## Skills Demonstrated

- Windows Event Log Analysis
- Digital Forensics Fundamentals
- PowerShell
- Windows Security Auditing
- Process Execution Analysis
- Event Correlation
- Technical Documentation

### Key Takeaway

This investigation demonstrated how Windows Security Event Logs can help reconstruct user activity and program execution. It also highlighted the importance of audit policies, event correlation, and understanding the limitations of available forensic evidence.
