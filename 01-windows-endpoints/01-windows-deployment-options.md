# Windows Deployment Options

## 1. Objective

Understand and compare four Windows deployment methods:

- Windows Autopilot
- Traditional OS imaging
- Windows provisioning packages
- In-place upgrades

## 2. Deployment methods

### Method: Windows Autopilot

### How it works: 
Uses the OEM Windows installation and cloud services to configure the device for organisational use.
### Best use case:
New employee laptops and remote device deployment.
### Advantages:
Less image maintenance; supports cloud-based setup and management.
### Limitations:
Requires supported Windows, network connectivity, tenant configuration and appropriate licensing.

### Method: Traditional OS imaging

### How it works: 
Deploys a prepared Windows image containing the operating system and potentially applications, drivers and settings.
### Best use case:
Large-scale standardised deployments and device rebuilds.
### Advantages:
Consistent starting configuration; useful for controlled environments.
### Limitations:
Requires image maintenance, driver management and deployment infrastructure.

### Method: Provisioning (Provisioning Packages / Dynamic Provisioning)

### How it works: 
Applies configuration settings to an existing Windows installation using a `.ppkg` file.
### Best use case:
Quick configuration changes, BYOD/CYOD scenarios, or setting up devices without full MDM enrollment or custom OS images.
### Advantages:
Portable configuration; can simplify device setup.
### Limitations:
Does not replace a full OS installation or upgrade; supported settings vary.

### Method: In-place Upgrades

### How it works: 
Runs Windows Setup on an existing Windows installation to upgrade the Windows version/build while preserving existing apps, settings, and user files
### Best use case:
Moving existing PCs from an older Windows version or build to a newer supported one without wiping user data or rebuilding from scratch.
### Advantages:
Reduces rebuilding and application reinstallation work.
### Limitations:
Compatibility, storage, driver and application issues can prevent an upgrade.

## 3. Key differences

### Windows Autopolit

- Configures existing OEM OS
- Cloud OOBE + Entra ID / Intune policies & apps
- Easy remote scale vs. cloud dependency & OEM base

### Traditional imaging

- Wipes & replaces OS
- Golden image deployment (e.g., SCCM/MDT)
- Clean/offline control vs. heavy image & driver upkeep

### Provisioning Packages 

- Modifies existing OS in place
- Provisioning packages (ICD) / dynamic config
- Fast, flexible setup vs. lighter ongoing MDM control

### In-place upgrades 

- Upgrades existing OS version
- Windows Setup keeping apps/data + Windows.old
- Keeps user state & rollback vs. inherits existing OS issues

## 4. Enterprise decision Examples

## Business scenario:
50 new laptops are delivered directly to remote employees.
## Suitable method:
Autopilot
## Reason:
Employees can complete setup with organisational configuration delivered through cloud services.

## Business scenario:
IT must rebuild 100 standardised computers using a controlled baseline.
## Suitable method:
Imaging
## Reason:
A prepared image can provide a consistent starting configuration.

## Business scenario:
A small number of existing devices need supported configuration settings applied.
## Suitable method:
Provisioning Package
## Reason:
A package can apply supported settings without reinstalling Windows.

## Business scenario:
An organisation needs to move eligible existing devices to a newer Windows version.
## Suitable method:
In-place upgrade
## Reason:
Existing applications, data and settings can generally be retained.

## 5. Technical requirements and dependencies

For each method, research what is required to use it.

### Windows Autopilot

- Windows edition and device requirements:
- Internet/network requirements:
- Microsoft services required:
- Licensing considerations:
- Device registration requirements:
- Management requirements:

### Traditional imaging

- Windows image requirements:
- Tools used:
- Infrastructure requirements:
- Driver requirements:
- Network requirements:

### Provisioning packages

- Tool used to create packages:
- Package format:
- Windows requirements:
- Distribution methods:
- Configuration limitations:

### In-place upgrades

- Supported upgrade paths:
- Hardware requirements:
- Disk space requirements:
- Application compatibility:
- Rollback and recovery considerations:

## 6. Architecture and workflow

Explain the basic process for each method.

### Autopilot workflow

1. Device is registered with the organisation.
2. User receives the device.
3. Device connects to the internet.
4. Autopilot identifies the organisation's deployment configuration.
5. User completes the setup experience.
6. Device enrolls into management.
7. Policies and applications are applied.

Research and correct this workflow using Microsoft documentation.

### Imaging workflow

1. IT prepares a Windows image.
2. Drivers and required configurations are prepared.
3. The target device boots into the deployment environment.
4. The image is applied.
5. Drivers and applications are configured.
6. The device is tested and handed over.

### Provisioning package workflow

1. IT creates a provisioning package.
2. The package is transferred to the device.
3. Windows applies supported settings.
4. IT verifies the configuration.

### In-place upgrade workflow

1. IT checks device compatibility.
2. Required data is backed up.
3. Windows Setup starts the upgrade.
4. Windows applies the new version.
5. Applications and settings are checked.
6. IT verifies the upgrade and recovery options.

## 7. Security and troubleshooting

For each method, identify:

| Method | Potential problem | What IT should investigate |
|---|---|---|
| Autopilot | Device fails to enroll | Registration, connectivity, enrollment configuration and licensing |
| Imaging | Missing drivers | Image compatibility and driver packages |
| Provisioning | Package fails to apply | Package configuration, compatibility and error logs |
| In-place upgrade | Upgrade fails | Compatibility, disk space, application conflicts and setup logs |

Add other problems you discover during research.
