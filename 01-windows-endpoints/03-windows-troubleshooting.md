# 03-Windows-troubleshooting

# Objective

Use built-in Windows tools to diagnose slow performance, errors and corrupt system files.

# Business scenario

L1/L2 support: users report slowness, crashes and updates failing; you must find the cause, not guess.

# Concept summary 

Troubleshoot in order: define, gather evidence, hypothesise, test one thing at a time, fix, verify, document. Event Viewer shows what failed and when. sfc checks protected system files and DISM repairs the component store.

# Lab Steps

1. Open Event Viewer and list errors from the last 24 hours,
   Get-WinEvent command below,
   Find what changed or failed.
2. Check resource usage,
   Task Manager > Performance and Startup apps,
   Identify CPU, memory, disk or startup causes.
3. Run system file checks,
   sfc /scannow then DISM,
   Repairs corrupt Windows files.
4. Check disk and volume health,
   Get-Volume, chkdsk (read-only first),
   Rule out disk issues.
5. Review Reliability Monitor,
   Search Reliability Monitor,
   Timeline of crashes and installs.

# Commands Used

Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddHours(-24)} | Select-Object -First 20 TimeCreated, Id, ProviderName, Message
Get-Service | Where-Object Status -eq 'Stopped' | Sort-Object DisplayName
Get-Volume
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
systeminfo | Select-String 'OS Name','Boot Time','Total Physical Memory'

# Troubleshooting 

1. sfc reports it couldn't fix files
   C:\Windows\Logs\CBS\CBS.log
   Corrupt component store
   Run DISM RestoreHealth, then sfc again

2. Event Viewer has too many errors
   Filter by time window and source
   Noise from unrelated warnings
   Correlate with the time the problem started

# Interview questions

1. A PC is slow: what do you check?
2. A user's PC blue screens. What do you do?
3. What does sfc /scannow do?

# References 

- Windows client documentation: https://learn.microsoft.com/windows/
- PowerShell documentation: https://learn.microsoft.com/powershell/