Welcome to the Comprehensive VCF 9.1 Readiness Report wiki!

# Presidio Comprehensive VCF 9.1 Readiness Report Wiki

## 1. Purpose and Version 26 scope

Version 26 evaluates VMware vSphere estates for VMware Cloud Foundation 9.1 and ESXi 9.1 readiness. It combines RVTools, the unified read-only `Collect-VCF-Evidence.ps1` workflow, optional BMC/Redfish collection, current Broadcom guidance, Broadcom Compatibility Guide evidence, sanitization, restoration, quality gates, and release controls.

The assessment distinguishes direct evidence, inferred evidence, unresolved evidence, and authoritative blockers. Missing, failed, or inaccessible evidence is never converted into an unsupported verdict.

## 2. End-to-end workflow

1. **Capture**: RVTools, unified PowerCLI evidence, and optional BMC/Redfish evidence are collected at the customer site.
2. **Sanitize**: Customer identity is optionally tokenized through the Skill or PowerShell. `KEY.csv` remains at the customer site.
3. **Generate**: Copilot Agent Store or AI Studio validates inputs, reviews Broadcom guidance, resolves BCG evidence, analyzes readiness, and runs quality gates.
4. **Deliver**: The workflow produces HTML, Excel, PNG, verification JSON, evidence mappings, and prioritized actions.
5. **Restore**: Approved deliverables can be restored through the Skill or PowerShell using the retained `KEY.csv`.

## 3. Version 26 distribution

```text
VCF91-Readiness/
├── README.md
├── WIKI.md
├── Workflow-VCF91-Readiness.png
├── collectors/
│   ├── Collect-VCF-Evidence.ps1
│   └── Collect-VCF-BMC-Inventory.ps1
├── sanitization/
│   ├── Invoke-VCF-Sanitize-Rev2.ps1
│   └── Invoke-VCF-Unsanitize-Rev2.ps1
├── sidecar/
│   ├── BCG-Sidecar-Collector/
│   └── cache/
└── skill/
    └── skill.zip
```

Do not distribute customer evidence, credential files, `KEY.csv`, generated reports, obsolete collector revisions, HTML fixtures, temporary outputs, or unvalidated caches inside `skill.zip`.

## 4. Evidence collection

### 4.1 RVTools

Use one complete `.xlsx` export per vCenter and retain every worksheet. RVTools supplies broad inventory and relationships for vCenters, datacenters, clusters, hosts, VMs, datastores, networks, snapshots, VMware Tools, guest operating systems, CPU, memory, virtual disks, and RVTools health findings.

### 4.2 Unified `Collect-VCF-Evidence.ps1`

The Version 26 unified collector replaces the operational need to launch separate readiness, deep-dive, and memory scripts for normal full collection. It gathers:

- vCenter version and build
- Cluster HA, DRS, EVC, lifecycle, vSAN, ESA, and stretched-cluster evidence
- Host BIOS, CPU, ESXi build, image, OEM add-on, TPM, Secure Boot, lockdown, DNS, NTP, SSH, VIB, HSM, and diagnostics
- VMkernel, VDS, uplink, MTU, LACP, network, and datastore evidence
- PCI VID, DID, SVID, SSID, driver, device class, physical-NIC firmware, and vSAN disk evidence
- Exhaustive non-template VM encryption inventory
- Deterministic detailed VM feature sampling
- Host and VM active-memory statistics and local NVMe candidates
- Coverage, checkpoints, stage status, and failure diagnostics

Example:

```powershell
.\Collect-VCF-Evidence.ps1 `
  -VCenterList .\vcenters.txt `
  -PasswordFile .\vcenter-credentials.csv `
  -AllowClearTextCredentials `
  -CollectionProfile Full `
  -OutputRoot .\Evidence
```

For large vCenters, long runtime is acceptable while progress and checkpoints continue. Host-level failures must be recorded without stopping later hosts or vCenters. Credential files are operational inputs, not evidence, and must be removed before upload.

### 4.3 BMC and Redfish

`Collect-VCF-BMC-Inventory.ps1` supports Dell iDRAC, HPE iLO, Cisco CIMC, and standards-compliant Redfish endpoints. It collects server identity, BIOS and BMC firmware, CPU topology, DIMMs, TPM, Secure Boot, PCIe functions, VID/DID/SVID/SSID, adapter firmware, storage controllers, drives, media, protocol, capacity, health, and remaining life.

Expected outputs include:

- `bmc_systems.csv`
- `bmc_firmware.csv`
- `bmc_pcie.csv`
- `bmc_storage.csv`
- `bmc_diagnostics.csv`

An empty component file is not proof that no component exists. Use `bmc_diagnostics.csv` to distinguish a valid zero-row response from authentication failure, insufficient privilege, unsupported Redfish resources, endpoint errors, or collection failure.

## 5. Sanitization and restoration

### 5.1 Skill-managed sanitization

The Skill can apply the sanitization model before analysis when runtime file access permits. The workflow produces sanitized evidence and a mapping key. `KEY.csv` must be retained in the approved customer environment and excluded from every uploaded evidence package and Copilot Skill package.

### 5.2 PowerShell sanitization

```powershell
.\Invoke-VCF-Sanitize-Rev2.ps1 `
  -Path .\Evidence `
  -KeyFile .\KEY.csv `
  -OutDir .\Sanitized `
  -Verify
```

Tokenized or removed values include customer infrastructure names, hostnames, VM names, clusters, datacenters, networks, datastores, folders, domains, IP addresses, MAC addresses, UUIDs, serial numbers, service tags, email addresses, credentials, license values, and identifying free text.

Preserved technical evidence includes hardware manufacturer/model, CPU model, BIOS, firmware, drivers, PCI identifiers, storage and network protocols, media type, operating-system versions, ESXi image information, TPM, and Secure Boot.

### 5.3 Skill-managed restoration

The Skill restoration workflow uses the retained key to restore approved deliverables. Restoration changes only tokenized identity values. Technical conclusions, evidence values, checksums, and readiness logic remain unchanged.

### 5.4 PowerShell restoration

```powershell
.\Invoke-VCF-Unsanitize-Rev2.ps1 `
  -Path .\Sanitized\VCF_Readiness_Report.html, .\Sanitized\VCF_Readiness_Data.xlsx `
  -KeyFile .\KEY.csv `
  -OutDir .\Restored
```

Values deliberately replaced with non-reversible removal tokens cannot be restored. Run leak scanning after sanitization and validate identifier restoration on a controlled copy before release.

## 6. BCG validation architecture

### 6.1 Live BCG

When permitted, the workflow attempts current Broadcom Compatibility Guide lookups using exact normalized server and component identifiers. Exact PCI matching uses VID, DID, SVID, and SSID when available. Server eligibility does not certify adapters, controllers, drives, firmware, or drivers.

### 6.2 Copilot built-in sidecar

Copilot Agent Store uses the Skill's built-in sidecar path when direct BCG access is blocked or incomplete. The Skill creates or consumes a portable query plan, validates plan and result checksums, imports machine-readable results, and applies the same matching and evidence gates used by live BCG access.

The Copilot upload package should contain runtime scripts and required data resources, but not generated HTML reports, HTML fixtures, customer evidence, or `KEY.csv`.

### 6.3 AI Studio sidecar

AI Studio can call a local or externally hosted sidecar through approved tools/actions. The sidecar runs in a network context authorized to reach Broadcom resources, processes the query plan, and returns result JSON plus provenance and checksum data. Python, PowerShell, or a custom action can orchestrate the exchange.

### 6.4 Pre-built BCG cache

A pre-built BCG cache supports disconnected, repeatable, or high-volume assessments. Build the cache before customer processing when the expected server and component population is known.

Each cache release should include:

- Cache schema/version
- Creation timestamp and freshness window
- Target VCF and ESXi release
- Normalized vendor/model keys
- Exact PCI keys where applicable
- Complete pagination evidence
- Query-plan checksum
- Result checksum
- Broadcom source references
- Collection status and error state

Cache precedence is exact-match and release-specific. A stale, partial, ambiguous, or failed cache entry remains `Verify`. A cache miss is not evidence of `Unsupported`.

## 7. Evidence and verdict rules

- Exact current Broadcom evidence supersedes static screening rules.
- Active Broadcom KB restrictions remain in force even when a BCG listing exists.
- Exact hardware identifiers are stronger than model-family or driver-name inference.
- Missing evidence remains `Verify`.
- Confirmed unsupported status requires exact authoritative evidence.
- Diagnostic failures must remain visible and must not be translated into zero or absent.
- Adapter replacement belongs in the remediation BOM only when it changes the final host pathway to eligible.

## 8. Deployment comparison

| Capability | Copilot Agent Store | AI Studio |
|---|---|---|
| Primary interaction | Chat-based Skill | Agent, workflow, or custom application |
| BCG fallback | Built-in sidecar workflow | Local/external sidecar through tools/actions |
| Cache use | Bundled validated runtime cache or imported sidecar results | Local, hosted, or pipeline-managed cache |
| Custom automation | Skill scripts and packaged resources | Python, PowerShell, APIs, and custom actions |
| Packaging | `skill.zip` with `SKILL.md` | Project assets and configured tools/actions |
| HTML in package | Generated output only; exclude `.html` fixtures | Keep generated output outside deployment assets unless the environment explicitly supports it |

## 9. Outputs and quality gates

Version 26 produces the readiness HTML report, Excel evidence workbook, high-resolution PNG charts, verification JSON, BCG query/result records, evidence mappings, and prioritized remediation actions.

Release requires input-manifest validation, evidence freshness checks, same-run verification-plan validation, BCG checksum validation, count-integrity gates, HTML-to-analysis consistency, sanitization verification when applicable, leak scanning, required-section checks, and final release gating.

## 10. Troubleshooting

### Collector continues for many hours

Large estates can require long collection windows. Confirm that log timestamps, stage progress, or host checkpoints continue to advance. Investigate only when the watchdog reports a stalled stage or the same host remains inactive beyond the configured threshold.

### Empty BMC PCIe or storage output

Review `bmc_diagnostics.csv`. Common causes include unavailable Redfish resources, old firmware, insufficient privileges, vendor-specific endpoints, authentication failure, or a valid zero-row response.

### BCG returns no match

Confirm request success, complete pagination, model normalization, exact PCI identifiers, release filtering, and cache freshness. A transport, schema, or cache failure is not an unsupported result.

### Copilot rejects the ZIP

Confirm `SKILL.md` is present, remove generated `.html`/`.htm` files and fixtures such as `WI18_visual_fixture.html`, exclude customer data and `KEY.csv`, and retain only runtime JSON resources that are referenced by the Skill or scripts.

## 11. Security and operating controls

- Use read-only vCenter and BMC accounts.
- Keep credentials out of evidence outputs.
- Remove credential files before evidence packaging.
- Keep `KEY.csv` under customer control.
- Do not mix stale and current evidence.
- Review diagnostics and reconcile vCenter, cluster, host, and VM counts before upload.
- Handle sanitized reports as customer technical information.
- Handle unsanitized or restored reports under customer-approved controls.

## 12. Related files

- `README.md`: Version 26 overview and quick start
- `Workflow-VCF91-Readiness.png`: updated five-stage workflow
- `Collect-VCF-Evidence.ps1`: unified PowerCLI evidence collector
- `Collect-VCF-BMC-Inventory.ps1`: BMC/Redfish collector
- `Invoke-VCF-Sanitize-Rev2.ps1`: customer-site sanitization
- `Invoke-VCF-Unsanitize-Rev2.ps1`: customer-site restoration
- `skill.zip`: Copilot Agent Store package
