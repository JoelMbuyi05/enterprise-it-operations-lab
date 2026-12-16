# ADR-0001: Windows Deployment Strategy

- **Status:** Accepted — Proposed Architecture for Lab
- **Date:** 2026-12-16
- **Project:** Enterprise Endpoint Management Lab
- **Decision owner:** IT Infrastructure Team

## 1. Business context

The organisation has approximately 100 employees distributed across:

- Human Resources
- Finance
- IT
- Operations
- Management

The company has office-based and remote employees.

The IT department consists of a small team responsible for deploying, configuring, maintaining and troubleshooting company devices.

The organisation needs a standardised Windows deployment strategy that minimises operational costs, reduces manual IT work and supports future business growth.

## 2. Problem statement

The organisation needs to decide how Windows devices should be deployed, configured, upgraded and rebuilt.

Four approaches are being considered:

1. Windows Autopilot
2. Traditional OS imaging
3. Windows provisioning packages
4. In-place upgrades

The organisation needs to select an appropriate primary deployment method while identifying supporting methods for other device lifecycle requirements.

## 3. Business and technical requirements

| Requirement | Business priority |
|---|---|
| Support remote employees | High |
| Minimise manual IT work | High |
| Maintain consistent configurations | High |
| Control deployment costs | High |
| Avoid unnecessary deployment infrastructure | High |
| Support centralised device management | High |
| Scale beyond 100 employees | Medium–High |
| Support existing devices | High |
| Provide recovery and rebuild options | Medium–High |
| Maintain device security | High |

## 4. Assumptions

This decision uses the following assumptions:

- Approximately 100 Windows devices.
- Approximately 30 remote employees.
- Three IT technicians.
- The organisation is moving towards cloud-based IT management.
- The organisation intends to use Microsoft Entra ID and Microsoft Intune.
- New devices will be purchased from supported manufacturers.
- Existing devices may have different hardware specifications and software configurations.
- Appropriate Microsoft licensing will be evaluated before implementation.

These assumptions describe the fictional company and must be revisited if its requirements change.

## 5. Alternatives considered

### Option A — Windows Autopilot

**Description**

Uses the existing Windows installation supplied with a device and cloud services to configure it for organisational use.

**Advantages**
- Supports remote device deployment.
- Reduces dependence on custom Windows images.
- Integrates with Microsoft Intune and Microsoft Entra ID.
- Can automate device configuration and application deployment.
- Reduces manual preparation after initial configuration.

**Disadvantages**
- Requires appropriate Microsoft services and licensing.
- Requires internet connectivity.
- Depends on correct device registration and enrollment configuration.
- Requires technical knowledge to configure and troubleshoot.

**Best application:** New employee laptops and remote employee onboarding.

### Option B — Traditional OS imaging

**Description**

Deploys a prepared Windows image containing the operating system and potentially drivers, applications and configurations.

**Advantages**
- Provides a controlled OS baseline.
- Supports repeatable deployments.
- Useful for specialised hardware and standardised environments.
- Can support wipe-and-rebuild scenarios.

**Disadvantages**
- Images require regular maintenance.
- Drivers and hardware differences create additional complexity.
- Deployment infrastructure and tooling may be required.
- Updating images consumes IT time.
- Remote deployment can require additional infrastructure.

**Best application:** Specialised devices, controlled rebuilds and environments requiring a prepared OS baseline.

### Option C — Windows provisioning packages

**Description**

Uses Windows Configuration Designer to create `.ppkg` packages that apply supported settings to an existing Windows installation.

**Advantages**
- Can apply supported configurations without deploying a complete OS image.
- Useful for targeted device setup.
- Can simplify some provisioning scenarios.
- Does not require maintaining a complete custom Windows image.

**Disadvantages**
- Does not replace a full OS deployment solution.
- Has configuration and feature limitations.
- Does not independently provide comprehensive centralised endpoint management.
- May require additional management tools for ongoing administration.

**Best application:** Specific configuration tasks and supplementary provisioning requirements.

### Option D — In-place upgrades

**Description**

Upgrades an existing Windows installation to a newer supported version while generally retaining applications, user files and settings when the upgrade path permits.

**Advantages**
- Reduces the need to rebuild existing devices.
- Can preserve applications and user data.
- Useful for Windows version upgrades.
- Reduces some device preparation work.

**Disadvantages**
- Compatibility problems can prevent successful upgrades.
- Applications and drivers may cause failures.
- Requires sufficient storage.
- Failed upgrades may require recovery or rollback.
- Does not provide a complete new-device onboarding solution.

**Best application:** Upgrading eligible existing company devices.

## 6. Decision criteria and comparison

| Criterion | Autopilot | Imaging | Provisioning | In-place upgrade |
|---|---|---|---|---|
| Remote deployment | Excellent | Depends on infrastructure | Depends on distribution method | Good with suitable management tools |
| IT effort | Low after setup | Medium–High | Low–Medium | Medium |
| Infrastructure | Cloud services | May require deployment servers and tools | Package creation and distribution | Upgrade management tools |
| Consistency | High with correct policies | High with maintained images | Depends on package configuration | Depends on existing device state |
| Scalability | High | High with sufficient infrastructure | Limited as a primary strategy | High with suitable management |
| Maintenance | Profiles, policies and cloud services | Images, drivers and applications | Packages and configurations | Upgrade compatibility and deployment |
| New devices | Excellent | Excellent | Limited | Not applicable |
| Existing devices | Not its primary purpose | Useful for rebuilds | Useful for configuration | Excellent |
| Security management | Integrates with endpoint management | Depends on deployed baseline and management | Limited to configured settings | Depends on endpoint management |

Note: These are qualitative assessments for the assumed company, not benchmark results. Actual performance depends on the tools, licensing, devices, network and implementation.

## 7. Cost and operational analysis

The organisation must evaluate total cost of ownership, not only licensing.

| Cost factor | Autopilot | Imaging | Provisioning | In-place upgrade |
|---|---|---|---|---|
| Licensing | Appropriate Microsoft service licensing | Depends on deployment tools and licensing | Depends on tools and Windows licensing | Depends on upgrade rights and management tools |
| Infrastructure | Primarily cloud-based | May require servers and deployment infrastructure | Usually limited infrastructure | Depends on deployment method |
| IT labour | Initial setup and ongoing support | Image creation, maintenance and deployment | Package creation and testing | Compatibility testing and troubleshooting |
| Maintenance | Cloud policies and profiles | Image, driver and application updates | Package updates | Upgrade planning and issue resolution |
| Remote support | Strong | Depends on deployment architecture | Depends on package distribution | Depends on deployment tooling |

### Cost conclusion

Autopilot is expected to reduce manual deployment effort for new devices, particularly remote devices.

However, it is not automatically the cheapest option. Licensing, cloud services, device compatibility and implementation costs must be considered.

Imaging can be economical in environments with existing deployment infrastructure, but ongoing image maintenance increases operational effort.

Provisioning packages can be inexpensive for specific configuration tasks but are not a complete endpoint management strategy.

In-place upgrades can reduce the cost of replacing or rebuilding eligible existing devices, provided compatibility and recovery risks are managed.

Actual financial costs must be established through licensing quotations, infrastructure estimates and pilot measurements.

## 8. Weighted decision matrix

Scoring:

- 1 = Very poor
- 2 = Poor
- 3 = Acceptable
- 4 = Good
- 5 = Excellent

The scores below are preliminary engineering judgements for this company's requirements.

| Criterion | Weight | Autopilot | Imaging | Provisioning | In-place upgrade |
|---|---:|---:|---:|---:|---:|
| Cost and operational effort | 15% | 4 | 2 | 4 | 4 |
| Remote deployment | 15% | 5 | 2 | 3 | 4 |
| IT workload | 15% | 5 | 2 | 4 | 3 |
| Infrastructure simplicity | 10% | 5 | 2 | 4 | 4 |
| Configuration consistency | 15% | 5 | 5 | 3 | 3 |
| Scalability | 10% | 5 | 4 | 2 | 4 |
| Security and management | 10% | 5 | 4 | 2 | 3 |
| Maintenance | 10% | 4 | 2 | 3 | 3 |

### Weighted results

Formula:

Weighted score = (rating ÷ 5) × criterion weight.

| Method | Weighted score |
|---|---:|
| Windows Autopilot | 95/100 |
| Traditional imaging | 58/100 |
| Provisioning packages | 63/100 |
| In-place upgrades | 70/100 |

These scores reflect the stated business priorities, not measured product performance or actual financial quotations.

## 9. Final decision

**Decision: Adopt a hybrid Windows deployment strategy with Windows Autopilot as the primary method for new employee devices.**

Supporting methods:

| Requirement | Selected approach |
|---|---|
| New employee laptops | Windows Autopilot |
| Existing eligible devices requiring a Windows version upgrade | In-place upgrades |
| Specialised devices and controlled rebuilds | Traditional imaging |
| Targeted device configuration | Provisioning packages |

### Why Autopilot was selected as the primary method

The company has remote employees, a relatively small IT team and a requirement for consistent device onboarding.

Autopilot is the strongest fit because it supports remote provisioning, cloud-based configuration and integration with endpoint management services.

It reduces dependence on manually maintained OS images and can reduce the time IT spends preparing individual devices.

### Why imaging was not selected as the primary method

Imaging offers excellent control and consistency, but maintaining images, drivers and deployment infrastructure introduces additional operational effort.

It remains useful for specialised devices and rebuild scenarios.

### Why provisioning packages were not selected as the primary method

Provisioning packages are useful for applying specific configurations but do not provide the complete deployment and lifecycle management capabilities required by the organisation.

They remain useful as a supplementary method.

### Why in-place upgrades were not selected as the primary method

In-place upgrades are intended primarily for existing Windows installations.

They are appropriate for upgrading the current device fleet but do not solve the onboarding requirements of newly purchased laptops.

## 10. Consequences and trade-offs

### Positive consequences

- More efficient onboarding for new employees.
- Better support for remote deployment.
- Reduced reliance on custom OS images.
- More consistent configuration through endpoint management policies.
- Supporting methods cover existing devices and specialised scenarios.

### Negative consequences

- Microsoft licensing and cloud-service costs.
- Dependence on internet connectivity for cloud-based deployment.
- Initial implementation and staff training requirements.
- Continued need for imaging knowledge in specialised scenarios.
- Compatibility and upgrade risks for existing devices.

## 11. Implementation and validation plan

Before production adoption, the IT team should:

1. Confirm Microsoft licensing and service requirements.
2. Confirm hardware compatibility.
3. Configure a test Autopilot deployment.
4. Enroll a pilot device into endpoint management.
5. Verify applications, security policies and configurations.
6. Measure deployment time and IT effort.
7. Test an in-place upgrade on an eligible existing device.
8. Evaluate imaging for a specialised rebuild scenario.
9. Create and test a provisioning package for a specific configuration requirement.
10. Compare actual results against the business requirements.
11. Review and approve the final production strategy.

## 12. Review conditions

This decision should be reviewed if:

- Microsoft licensing costs become unsuitable.
- The organisation moves away from cloud-based endpoint management.
- A large number of specialised devices are introduced.
- Remote deployment is no longer a priority.
- A different deployment technology offers better operational value.
- Pilot testing reveals significant technical limitations.

## 13. Final decision record

- **Primary method:** Windows Autopilot.
- **Supporting methods:** In-place upgrades, traditional imaging and provisioning packages.
- **Decision:** Hybrid deployment strategy.
- **Reason:** Best overall alignment with remote deployment, low IT workload, consistency and scalability.
- **Approval:** Proposed architecture for the enterprise lab.
- **Production validation:** Not yet performed.
- **Review:** After pilot testing.
