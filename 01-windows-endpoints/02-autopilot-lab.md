## 02-autopilot-lab

## Autopilot lab: hardware hash to enrolled device

### Objective

Register a Windows 11 VM with Autopilot, assign a user-driven Entra join profile, and complete the first-run experience.

### Business scenario

A new Finance employee receives a laptop and should reach a working desktop with company policies after signing in once.

### Prerequisites

- Test tenant with Intune licences
- Sample user in a Finance group with a licence
- Windows 11 VM at the first-run screen (OOBE) with a clean-install snapshot
- VM can reach the internet

## Concept summary 

The hardware hash is a fingerprint of the device. Importing it tells the tenant the device belongs to the company. A deployment profile assigned to a group containing the device defines the first-run experience. At OOBE the device asks the Autopilot service for its profile.

## Lab steps

1. Create a group for Autopilot devices,
Entra admin center > Groups > New group (dynamic device or assigned)
Profiles are assigned to groups.

2. Capture the hardware hash in the VM,
At OOBE press Shift+F10, open PowerShell, run the commands below,
Produces the CSV Intune needs.

3. Copy the CSV out of the VM,
Shared folder or USB redirect; do not email it,
The hash identifies your device; keep it private.

4. Import the CSV and add a group tag Finance,
Intune admin center > Devices > Enrollment > Windows Autopilot devices > Import (names vary),
Registers the device; the tag drives group membership.

5. Create a dynamic device group from the group tag,
Rule: (device.devicePhysicalIds -any (_ -eq "[OrderID]:Finance")),
Auto-assigns the profile.

6. Create a deployment profile (user-driven, Entra joined),
Intune admin center > Devices > Enrollment > Deployment profiles,
Defines the first-run experience.

7. Assign the profile to the group and wait for the device to show the profile as Assigned,
Autopilot devices list,
Assignment can take a few minutes.

8. Reset the VM to OOBE (restore the clean-install snapshot) and sign in as the Finance user,
VM,
Tests the full flow.

9. Verify the result,
dsregcmd /status and Intune device list,
Proves it joined and enrolled. 


## Commands used

# At OOBE (Shift+F10, then run powershell)
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
Install-Script -Name Get-WindowsAutopilotInfo -Force
Get-WindowsAutopilotInfo -OutputFile C:\HWID.csv

# Simpler alternative that uploads straight to your tenant (sign in as admin when asked)
Get-WindowsAutopilotInfo -Online -GroupTag Finance

# After sign-in, on the device
dsregcmd /status
Get-ComputerInfo | Select-Object CsName, OsName, OsVersion


## Expected result

The device shows the company sign-in screen, the Enrolment Status Page runs, and you reach the desktop. In Intune the device appears as Entra joined and managed.

## Verification

dsregcmd /status shows AzureAdJoined : YES and DomainJoined : NO. Intune lists the device with the correct primary user. Take a screenshot of each (hide tenant details).

## Troubleshooting

### Symptom
No company sign-in screen at OOBE
### Diagnostic
Autopilot devices list: is a profile assigned?
### Likely root cause
Device not in the group, or the profile not assigned or not yet synced
### Fix
Check group membership rule, wait and retry; reset again

### Symptom
Hash import fails or device shows duplicate
### Diagnostic
Import status message
### Likely root cause
Hash already imported, bad CSV format
### Fix
Delete the old record and re-import a correct CSV

### Symptom
Enrolment Status Page hangs
### Diagnostic
Event Viewer: DeviceManagement-Enterprise-Diagnostics-Provider
### Likely root cause
A required app or policy failed or no licence
### Fix
Check licences and the failing app in Intune; remove blocking requirements for the lab

### Symptom
Join fails with an error code
### Diagnostic
Note the code and search it in the official docs
### Likely root cause
Licence missing, MDM scope off, time or network issue
### Fix
Fix the specific cause; do not guess

## Must be able to explain without notes

- The Autopilot flow from hash to desktop
- Why a group tag and dynamic group is useful
- What the Enrolment Status Page does

## Interview questions

1. Walk me through what happens when a new Autopilot laptop is turned on.
2. How would you handle a device that skips the company sign-in screen?
3. What is a hardware hash?

## References

- Windows Autopilot documentation: https://learn.microsoft.com/autopilot/
- Microsoft Intune documentation: https://learn.microsoft.com/intune/