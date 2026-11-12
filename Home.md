Welcome to the presidio-comprehensive-vcf-9-1-readiness-report wiki!

# Presidio Comprehensive VCF 9.1 Readiness Report Wiki

## 1. Purpose

The Presidio Comprehensive VCF 9.1 Readiness Report evaluates a VMware vSphere 8 estate for VMware Cloud Foundation 9.1 and ESXi 9.1 readiness.

The workflow combines:

- RVTools inventory
- Read-only VMware PowerCLI collection
- BMC and Redfish hardware collection
- Current Broadcom KB and TechDocs guidance
- Broadcom Compatibility Guide server and component evidence
- Optional customer-site sanitization and restoration

The result is a comprehensive HTML report, Excel evidence workbook, PNG chart set, verification record, and prioritized remediation register.

The workflow is designed for vSphere 8 environments without NSX, SDDC Manager, or VCF Operations. Those products are not treated as missing prerequisites or limitations.

---

## 2. End-to-end workflow

The implemented workflow follows five stages:

```text
1. CAPTURE
   Customer site
   RVTools + PowerCLI + BMC/Redfish
        |
        v
2. SANITIZE
   Optional, customer site
   Tokenize environment identity and retain technical evidence
        |
        v
3. GENERATE
   Presidio readiness skill
   Review Broadcom guidance, validate BCG, analyze and report
        |
        v
4. DELIVER
   HTML + Excel + PNG + evidence JSON
        |
        v
5. RESTORE
   Optional, customer site
   Restore original identifiers with KEY.csv
```

### Minimum input

One complete RVTools export is the minimum supported input.

### Recommended input

For the most comprehensive report, collect:

- RVTools from every vCenter
- Core PowerCLI readiness evidence
- Host deep-dive evidence
- Historical memory and NVMe evidence
- BMC/Redfish evidence
- Live BCG results or sidecar results

---

## 3. Distribution package

Recommended cleaned distribution structure:

```text
VCF91-Readiness/
├── README.md
├── WIKI.md
├── RunCollection.md
├── Workflow-VCF91-Readiness.png
├── collectors/
│   ├── Collect-VCF-Readiness-Rev2.ps1
│   ├── Collect-VCF-Host-DeepDive-Rev2.ps1
│   ├── Collect-VCF-Memory-Active-Rev2.ps1
│   └── Collect-VCF-BMC-Inventory.ps1
├── sanitization/
│   ├── Invoke-VCF-Sanitize-Rev2.ps1
│   └── Invoke-VCF-Unsanitize-Rev2.ps1
├── sidecar/
│   └── BCG-Sidecar-Collector/
└── skill/
    └── presidio-comprehensive-vcf-9-1-readiness-report.zip
```

Do not include obsolete collector revisions, intermediate skill packages, test reports, temporary caches, customer-retained `KEY.csv`, or development artifacts in the distribution package.

---

## 4. Collection architecture

## 4.1 RVTools

RVTools provides the broad point-in-time estate inventory.

Primary uses:

- vCenter, datacenter, cluster, host, and VM relationships
- ESXi versions and builds
- Physical server and CPU descriptions
- VM guest operating system and hardware version
- vCPU and memory configuration
- Virtual disks and networks
- Snapshots and VMware Tools state
- Mounted media
- Datastore inventory and capacity
- RVTools health findings

Create one complete `.xlsx` export per vCenter and retain all worksheets.

## 4.2 Core readiness collector

Script:

```text
Collect-VCF-Readiness-Rev2.ps1
```

Primary uses:

- Exact vCenter version and build
- Cluster HA, DRS, EVC, lifecycle, vSAN, ESA, and stretched evidence
- Host BIOS, CPU family/model/stepping, TPM, connection state, ESXi build, and lockdown mode
- VMkernel interfaces, services, IP mode, and MTU
- Distributed-switch version, uplinks, MTU, and LACP
- Datastore type and capacity
- PCI VID, DID, SVID, SSID, driver, and device class
- Complete VM encryption inventory
- Encrypted-disk and key-provider details
- Deterministic detailed feature sample of no more than 50 VMs per vCenter
- VM coverage reporting

When `-Credential` is omitted, the script prompts separately for each vCenter.

A failed connection to one vCenter should not prevent later vCenters from being processed.

## 4.3 Host deep-dive collector

Script:

```text
Collect-VCF-Host-DeepDive-Rev2.ps1
```

Primary uses:

- DNS and NTP configuration
- Secure Boot and TPM
- Lockdown mode and SSH service state
- ESXi image profile and OEM add-on
- VIB inventory and acceptance levels
- Physical NIC driver and firmware
- Host security settings
- HSM and TPM evidence
- vSAN disk and disk-group evidence
- Stage-level diagnostic status

The revised script handles scalar `HostScsiDisk` objects by converting SSD and non-SSD properties into arrays before combining them.

Supported diagnostic states:

```text
Collected
NoRows
HostInaccessible
PermissionDenied
UnsupportedQuery
QueryFailed
```

An empty evidence file is not proof that a feature or device is absent. Review `pcli_deepdive_diagnostics.csv`.

## 4.4 Historical memory and NVMe collector

Script:

```text
Collect-VCF-Memory-Active-Rev2.ps1
```

Primary uses:

- Host active-memory average, P95, and maximum
- VM active-memory average, P95, and maximum
- Sample count and interval
- Installed DRAM
- Memory-tiering settings
- Local NVMe candidates
- Boot-device identification
- Collection coverage and diagnostics

The collector attempts multiple supported statistics intervals:

- Historical automatic selection
- 30-minute interval
- 2-hour interval
- Daily interval

Supported result states:

```text
Collected
NoSamples
MetricUnavailable
PermissionDenied
QueryFailed
HostInaccessible
```

Only records with `CollectionStatus=Collected` and `SamplesUsed>0` are valid historical utilization evidence. Blank values remain data gaps and must never be treated as zero.

The VM sample is limited to 50 powered-on VMs per vCenter by default and selected deterministically by name and ID.

## 4.5 BMC and Redfish collector

Script:

```text
Collect-VCF-BMC-Inventory.ps1
```

Supported targets include Dell iDRAC, HPE iLO, Cisco CIMC, and standards-compliant Redfish implementations.

Primary uses:

- Physical server manufacturer and model
- BIOS and BMC firmware
- CPU model and topology
- DIMM inventory and health
- Secure Boot and TPM
- PCIe device and function inventory
- VID, DID, SVID, and SSID
- Adapter firmware
- Storage-controller inventory
- Physical drive model, firmware, protocol, media type, capacity, health, and remaining life

Outputs:

```text
bmc_systems.csv
bmc_firmware.csv
bmc_pcie.csv
bmc_storage.csv
bmc_diagnostics.csv
```

An empty PCIe or storage file is not proof that the system has no devices. Review `bmc_diagnostics.csv` for unsupported resources, authentication failures, zero-row responses, or endpoint errors.

---

## 5. Command reference

The authoritative command-by-command procedure is in `RunCollection.md`.

### Core readiness

```powershell
.\Collect-VCF-Readiness-Rev2.ps1 `
    -VCenter $VCenter `
    -OutDir "$Root\Readiness" `
    -IncludePci
```

### Host deep dive

```powershell
.\Collect-VCF-Host-DeepDive-Rev2.ps1 `
    -VCenter $VCenter `
    -OutDir "$Root\DeepDive"
```

### Historical memory and NVMe

```powershell
.\Collect-VCF-Memory-Active-Rev2.ps1 `
    -VCenter $VCenter `
    -Days 30 `
    -MaxVMsPerVCenter 50 `
    -OutDir "$Root\Memory"
```

### BMC and Redfish

```powershell
.\Collect-VCF-BMC-Inventory.ps1 `
    -BmcList .\bmc.txt `
    -OutDir "$Root\BMC"
```

### Sanitize

```powershell
.\Invoke-VCF-Sanitize-Rev2.ps1 `
    -Path $InputPaths `
    -KeyFile "$Root\KEY.csv" `
    -OutDir "$Root\Sanitized" `
    -Verify
```

### Restore

```powershell
.\Invoke-VCF-Unsanitize-Rev2.ps1 `
    -Path .\Sanitized_Estate_VCF_9.1_Readiness_Report.html, `
          .\Sanitized_Estate_VCF_9.1_Readiness_Data.xlsx `
    -KeyFile "$Root\KEY.csv" `
    -OutDir "$Root\Restored"
```

---

## 6. Sanitization model

Sanitization protects customer identity without destroying Broadcom compatibility evidence.

## 6.1 Tokenized data

- vCenter names
- Hostnames
- VM names
- Cluster and datacenter names
- Network and datastore names
- Folder and domain names
- IP and MAC addresses
- UUIDs
- Serial numbers and service tags
- Email addresses
- Credentials and license values
- General notes and annotations

## 6.2 Preserved technical evidence

- Manufacturer and vendor
- Server, adapter, controller, and disk model
- CPU model and series
- Guest operating system and version
- ESXi image and OEM add-on
- BIOS and firmware
- Driver name and version
- PCI VID, DID, SVID, and SSID
- Protocol, media, and transport
- TPM and Secure Boot state
- Technical descriptions from `pcli_*` and `bmc_*` evidence

## 6.3 KEY.csv

`KEY.csv` contains the token-to-original mapping.

Rules:

- Remains at the customer site
- Is never uploaded with sanitized evidence
- Is required to restore original identifiers
- Supports both Python and PowerShell sanitation workflows
- Cannot restore values replaced with `TEXT-REMOVED`

## 6.4 Sanitization validation

The verification step checks that original infrastructure names and IP addresses are not present in the sanitized output.

Generic non-identifying vocabulary such as `security`, `deprecated`, `vMotion A`, and `vMotion B` is excluded from leak matching, while unique infrastructure identifiers remain detectable.

---

## 7. Broadcom validation model

The report performs two related but different types of validation.

## 7.1 Broadcom KB and TechDocs screening

Current Broadcom documentation establishes:

- VCF 9.1 platform requirements
- CPU and server restrictions
- Lifecycle and version requirements
- Adapter considerations
- HCX conditions
- Known support boundaries

KB and TechDocs screening does not independently certify an installed server, adapter, controller, firmware, or driver configuration.

## 7.2 Broadcom Compatibility Guide validation

BCG provides product and component listing evidence.

The implemented server workflow uses:

- Current public BCG server-search request structure
- Exact normalized model matching
- Canonical HPE, Cisco, and Dell partner normalization
- Complete pagination
- ESXi 9.1 release validation
- Server detail retrieval
- CPU-series correlation

The component workflow supports:

- PCI VID, DID, SVID, and SSID
- ESXi driver association
- BMC firmware association
- Storage and NVMe evidence

Storage model-only evidence remains `Verify` until an exact BCG device record or validated identifier exists.

## 7.3 Live versus sidecar

The skill attempts live BCG first.

If live access is blocked or incomplete:

1. The skill exports a portable query plan.
2. The sidecar runs in an authorized environment with BCG access.
3. The sidecar validates the plan and result checksums.
4. The returned JSON is imported into the skill.
5. The same evidence gates are applied.

Live and sidecar workflows use the same matching logic. The execution location is the only intended difference.

## 7.4 BCG result semantics

| Status | Meaning |
|---|---|
| Matched | An exact record was found and reviewed |
| Ambiguous | More than one candidate remains |
| Not found | A completed search returned no exact listing |
| Unresolved | Evidence is insufficient for an exact search or conclusion |
| Failed | Transport, schema, pagination, or request processing failed |

A failed or missing search is not evidence that hardware is unsupported.

---

## 8. Analysis and readiness logic

## 8.1 Evidence precedence

The report uses the following principles:

1. Exact current Broadcom evidence supersedes static screening rules.
2. KB restrictions remain in force even when a BCG listing exists.
3. A server listing does not certify adapters, firmware, drivers, or storage.
4. A driver name alone does not certify a physical device.
5. Missing evidence remains `Verify`.
6. Confirmed unsupported status requires exact authoritative evidence.

## 8.2 Host verdicts

Host verdicts include:

```text
Compatible
Eligible with KB-restricted/deprecated parts
Verify unresolved exact parts
Eligible after KB-identified adapter replacement
Blocked by current KB/server evidence
```

Adapter replacement is recommended only when replacing the identified adapter changes the final host outcome to eligible. Hosts blocked by server-platform or CPU evidence are excluded from the replacement shopping list.

## 8.3 Cluster pathways

Cluster pathways can include:

- Convert or import in place
- Convert with conditions
- Upgrade lifecycle components
- Replace adapters
- Replace hosts
- Rebuild the cluster
- Migrate workloads with HCX
- Decommission or retain outside the VCF 9.1 target

## 8.4 Domain scoring

Each vCenter receives deterministic domain scores for:

- Hardware compatibility
- Lifecycle and version
- Network readiness
- Storage and vSAN
- Security posture
- Workload mobility
- Capacity and resilience
- Evidence completeness

Overall readiness is gate-based, not a simple average.

Confirmed critical hardware, lifecycle, or capacity blockers cap the overall result. Missing evidence cannot generate a passing score.

## 8.5 CPU-generation analysis

CPU generation is derived from the collected CPU model, not explanatory rule text.

`Other / verify` is displayed as gray and excluded from confirmed discontinued or deprecated counts.

The CPU-generation chart includes a count-integrity gate requiring every analyzed host to appear exactly once.

## 8.6 VM encryption and feature analysis

The core readiness collector produces:

- Exhaustive encryption inventory for every non-template VM
- VM configuration encryption
- Encrypted disk count
- Key-provider information
- Power state

The more expensive detailed feature scan is limited to 50 VMs per vCenter and includes:

- vTPM
- VBS
- IOMMU
- Secure Boot
- PCI passthrough
- SR-IOV
- Fault Tolerance
- Nested virtualization
- VM hardware version
- Guest information

`pcli_vm_coverage.csv` distinguishes exhaustive encryption coverage from sampled feature coverage.

## 8.7 cTPM readiness

The cTPM readiness section evaluates the collected readiness chain:

- Physical TPM 2.0 evidence
- Secure Boot evidence
- Host prerequisite intersection
- VM vTPM observations
- VM encryption observations
- Key-provider evidence

Physical TPM presence alone does not produce a Ready conclusion.

---

## 9. Report structure

The HTML report includes:

1. Executive decision dashboard
2. Migration strategy
3. Per-vCenter architecture and readiness views
4. Cluster pathways and Brownfield findings
5. Hardware compatibility
6. HCX migration readiness
7. Guest operating system readiness
8. Utilization, capacity, and licensing
9. vSphere 8 health and conversion prechecks
10. Memory tiering
11. VCF 9.1 readiness enhancements
12. Platform readiness
13. VCF 9.1 planning and prerequisite matrix
14. Evidence completeness and action register
15. Data gaps and collection checklist
16. Optional input recommendations
17. cTPM readiness
18. Cluster and evidence appendices
19. Current-source verification appendix

## 9.1 Executive dashboard

The executive dashboard includes:

- Overall readiness rating
- vCenter, cluster, host, and VM counts
- Convertible clusters
- Blocked or Verify clusters
- Primary decision
- Evidence priority
- Migration impact

## 9.2 Per-vCenter architecture cards

Each vCenter card includes:

- Version and build
- Cluster, host, VM, core, memory, and VDS counts
- Overall readiness
- Domain scores
- Cluster child cards
- Hardware models
- ESXi versions
- Storage type
- Lifecycle mode
- Recommended pathway
- Key findings and next action

The report does not infer site, fault domain, availability zone, workload domain, or stretched placement unless collected evidence supports the relationship.

## 9.3 Health and conversion prechecks

The report evaluates:

- Host configuration state
- NTP
- Certificate visibility
- TPM
- Secure Boot
- DNS
- Image and VIB state
- vSAN device health
- Physical firmware
- VM encryption inventory

States include:

```text
Observed Healthy
Attention
Blocking
Not Collected
```

## 9.4 Evidence completeness and action register

The report shows which evidence domains were collected and creates prioritized actions with:

- Priority
- Scope
- Finding
- Validation method

---

## 10. Readiness terminology

| Status | Meaning |
|---|---|
| Verified eligible | Exact evidence supports VCF 9.1 or ESXi 9.1 readiness |
| Ready with conditions | Supported with a restriction, deprecated component, or configuration requirement |
| Verify | Exact BCG, driver, firmware, configuration, or collection evidence remains incomplete |
| Remediation available | A specific change can make the object eligible |
| Blocked | Authoritative evidence identifies a current incompatibility or critical gate |
| Not collected | The specific evidence needed for the check was not supplied |
| Conflict | Available authoritative sources or evidence disagree |

---

## 11. Quality and release gates

The generated report must pass:

- Input manifest validation
- Same-run verification-plan validation
- Evidence freshness and source validation
- BCG plan and result checksum validation
- Chart count-integrity checks
- Summary-length and spelling checks
- Required-section checks
- HTML-to-analysis consistency checks
- Sanitization verification
- Leak scanning
- Release gating

The validated skill currently passes 34 report QA checks.

A report is not considered released until the final release gate succeeds.

---

## 12. Troubleshooting

## 12.1 A collector stops on a disconnected host

Use the revised Rev2 collectors. The scripts preserve inaccessible hosts in diagnostic output but skip host-dependent calls unless the host is `Connected` or in `Maintenance` mode.

## 12.2 PCIe or storage CSV is empty

Review:

```text
bmc_diagnostics.csv
```

Possible causes:

- Redfish endpoint not exposed
- Older BMC firmware
- Insufficient account privileges
- Vendor-specific implementation
- Authentication failure
- Valid zero-row response

## 12.3 Memory statistics are blank

Review:

```text
pcli_mem_diagnostics.csv
pcli_mem_coverage.csv
```

Common states:

- `NoSamples`
- `MetricUnavailable`
- `PermissionDenied`
- `QueryFailed`
- `HostInaccessible`

Blank metrics must not be converted to zero.

## 12.4 HSM, vSAN disk, or VIB file is empty

Review:

```text
pcli_deepdive_diagnostics.csv
```

The diagnostic record distinguishes no applicable records from unsupported queries, permissions, inaccessible hosts, and collection failures.

## 12.5 BCG returns zero matches

Check:

- The query completed successfully
- Pagination was complete
- The partner normalization is correct
- The exact model was preserved during sanitization
- ESXi 9.1 appears in the returned release list
- The result is not a transport or schema failure

Never translate a failed BCG request into an unsupported verdict.

## 12.6 vCenter version displays as unknown

The analyzer uses this order:

1. Matching PowerCLI `pcli_vcenter.csv`
2. RVTools `vSource` API version
3. RVTools Product version
4. Unknown only when none of those sources contains usable data

If a version still displays as unknown, verify that the matching sanitized vCenter token is consistent across the collector and RVTools sources.

## 12.7 A chart shows all zeros

Every readiness chart includes category and count-integrity guards. An all-zero chart with a nonzero source population is a generation failure and should stop release.

## 12.8 Leak scanning reports a generic term

The leak scanner ignores only approved generic non-identifying vocabulary. Unique infrastructure names and IP addresses continue to block release.

---

## 13. Operating procedures

## 13.1 Before collection

- Confirm target vCenters and BMC endpoints.
- Create separate output directories.
- Confirm PowerShell 7 and VMware PowerCLI.
- Confirm read-only credentials.
- Pilot against one vCenter and a small BMC list.
- Confirm adequate disk space for RVTools and CSV evidence.

## 13.2 After collection

- Review every diagnostic file.
- Confirm expected row counts.
- Reconcile vCenter, cluster, host, and VM counts with RVTools.
- Confirm encryption coverage.
- Confirm the 50-VM detailed sample limit and coverage file.
- Confirm memory samples or explicit diagnostic outcomes.
- Confirm BMC PCIe and storage results or corresponding diagnostics.

## 13.3 Before upload

- Decide sanitized or unsanitized workflow.
- Never upload `KEY.csv`.
- Do not mix stale and current evidence.
- Remove unrestricted logs and credential artifacts.
- Create one evidence ZIP.

## 13.4 Before report release

- Review the overall score and critical gates.
- Review exact BCG and unresolved evidence.
- Confirm adapter replacement recommendations do not include CPU- or server-blocked hosts.
- Confirm per-vCenter versions and builds.
- Review cTPM readiness.
- Run QA, consistency, leak scan, and release gate.

---

## 14. Security model

- All collectors are read-only.
- Credentials remain in process memory and are not included in output files.
- Separate credentials can be entered for each vCenter.
- BMC collection should use a read-only Redfish account.
- Sanitization runs at the customer site when required.
- `KEY.csv` remains under customer control.
- Sanitized reports must still be handled as customer technical information.
- Unsanitized and restored reports require the customer’s approved data-handling controls.

---

## 15. Validation status

The current readiness skill has completed:

- Active Python regression tests
- Full HTML generation
- Full Excel generation
- Forty high-resolution charts
- Thirty-four report QA checks
- Chart count-integrity gates
- HTML-to-analysis consistency checks
- Sanitization verification
- Leak scanning
- Release gating
- ZIP integrity validation

The remaining operational validation is live execution of the revised external collectors against representative vCenter and BMC environments.

---

## 16. Related files

- `README.md`: project overview and quick start
- `RunCollection.md`: authoritative collection commands
- `Workflow-VCF91-Readiness.png`: five-stage workflow graphic
- `Collect-VCF-Readiness-Rev2.ps1`: core readiness collector
- `Collect-VCF-Host-DeepDive-Rev2.ps1`: host deep-dive collector
- `Collect-VCF-Memory-Active-Rev2.ps1`: memory and NVMe collector
- `Collect-VCF-BMC-Inventory.ps1`: BMC and Redfish collector
- `Invoke-VCF-Sanitize-Rev2.ps1`: optional customer-site sanitizer
- `Invoke-VCF-Unsanitize-Rev2.ps1`: optional customer-site restoration
