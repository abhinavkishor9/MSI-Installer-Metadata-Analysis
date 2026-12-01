# Lab 38 – MSI Installer Metadata Analysis

## Overview

This lab focuses on the static forensic examination of a Windows Installer (`.msi`) package. MSI files are structured installer databases containing installation properties, file mappings, directory structures, components, features, embedded streams, and installation sequences.

A malicious MSI may abuse installer functionality to introduce executable payloads, execute custom actions, establish persistence, modify system settings, or launch external processes. This lab builds a synthetic MSI package and examines its internal structure to understand how an analyst can review an installer without executing it.

The investigation was performed in Ubuntu 24.04.5 LTS running under WSL.

## Objectives

- Identify the MSI file format and its structural characteristics.
- Preserve the original sample and maintain a working copy.
- Calculate and compare SHA-256 hashes.
- Examine MSI summary information and product properties.
- Enumerate MSI database tables and internal streams.
- Review file, directory, component, and feature mappings.
- Inspect installation sequences and behavior-related tables.
- Extract the embedded payload without installing the MSI.
- Verify extracted files against their original source files.
- Document evidence, observations, limitations, and troubleshooting.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Environment | WSL |
| MSI Toolkit | msitools 0.103 |
| MSI Builder | wixl 0.103 |
| Sample | Lab38-SyntheticApp.msi |
| Analysis Type | Static analysis |
| Sample Origin | Locally generated synthetic MSI |

## Tools Used

- `msiinfo` – Inspect MSI summary information, tables, and database exports.
- `msidump` – Export MSI database tables and streams.
- `msiextract` – List and extract MSI payload files.
- `wixl` – Build the synthetic MSI package.
- `file` – Identify file format and metadata.
- `xxd` – Inspect file headers.
- `strings` – Extract printable strings.
- `sha256sum` – Calculate and compare SHA-256 hashes.
- `find`, `grep`, `cat`, `sort`, and `tee` – Evidence collection and file examination.

## Repository Structure

```text
lab38/
├── analysis/
│   ├── AppSearch-table.txt
│   ├── Component-table.txt
│   ├── CustomAction-table.txt
│   ├── Directory-table.txt
│   ├── Feature-table.txt
│   ├── File-table.txt
│   ├── IniFile-table.txt
│   ├── InstallExecuteSequence-table.txt
│   ├── InstallUISequence-table.txt
│   ├── LaunchCondition-table.txt
│   ├── Media-table.txt
│   ├── Property-table.txt
│   ├── Registry-table.txt
│   ├── ServiceControl-table.txt
│   ├── ServiceInstall-table.txt
│   ├── Shortcut-table.txt
│   ├── Upgrade-table.txt
│   ├── msi-strings.txt
│   └── msi-relevant-strings.txt
├── evidence/
│   ├── file-identification.txt
│   ├── msi-header.txt
│   ├── sample-hashes.txt
│   ├── msi-table-inventory.txt
│   ├── msi-stream-inventory.txt
│   ├── msi-payload-file-list.txt
│   ├── extracted-payload-inventory.txt
│   ├── extracted-payload-file-types.txt
│   ├── extracted-payload-hashes.txt
│   ├── original-payload-hashes.txt
│   ├── msidump-table-files.txt
│   └── msidump-stream-files.txt
├── extraction/
│   ├── msi-extracted/
│   ├── msidump-tables/
│   └── msidump-streams/
├── installer-source/
│   └── SyntheticApp/
│       ├── README.txt
│       └── config.txt
├── logs/
├── metadata/
│   ├── lab-environment.txt
│   ├── sample-provenance.txt
│   └── summary-information.txt
├── reports/
├── sample-intake/
│   ├── Lab38-SyntheticApp.msi
│   └── build/
│       └── lab38-installer.wxs
├── samples-original/
│   └── Lab38-SyntheticApp.msi
└── working-copy/
    └── Lab38-SyntheticApp.msi
```

## Sample Description

The MSI was locally generated using `wixl`.

The synthetic package contains:

- Product name: Lab38 SyntheticApp
- Product version: 1.0.0
- Manufacturer: DFIR Training Lab
- Two benign text files
- Two file components
- One application feature
- Embedded cabinet payload

The package was intentionally created without executable payloads, custom installation actions, service installations, or registry modifications.

## Investigation Workflow

### 1. Environment Preparation

Installed the MSI analysis utilities and recorded the operating system and tool versions.

### 2. Synthetic MSI Creation

Created a benign application directory containing `README.txt` and `config.txt`. Defined the package using WiX XML and built the MSI with `wixl`.

### 3. Sample Preservation

Copied the generated package into `samples-original/` and `working-copy/`. Calculated SHA-256 hashes to confirm the two copies matched.

### 4. File Identification

Used `file` and `xxd` to inspect the MSI format and header signature.

### 5. Metadata Analysis

Reviewed MSI summary information and the Property table to identify the product, manufacturer, version, language, and package identifiers.

### 6. Database Table Analysis

Enumerated MSI tables and exported relevant installation-related tables, including:

- Property
- File
- Directory
- Component
- Feature
- CustomAction
- InstallExecuteSequence
- InstallUISequence
- Registry
- ServiceInstall
- ServiceControl
- LaunchCondition
- Shortcut
- Upgrade
- AppSearch
- IniFile

### 7. Stream Enumeration

Enumerated internal MSI streams and exported the database tables and streams using `msidump`.

### 8. Payload Extraction

Listed and extracted the embedded MSI payload with `msiextract` without installing the package.

### 9. Hash Verification

Compared extracted payload hashes against the original source payload hashes.

### 10. String Analysis

Extracted printable strings and reviewed relevant terms related to installer behavior, execution, services, registry operations, scripting, and network references.

## Key Findings

### File Identification

The MSI was identified as a Windows Installer database stored in Compound File Binary Format.

The first eight bytes were:

```text
d0cf11e0a1b11ae1
```

### Hash Verification

The original MSI and working copy produced identical SHA-256 hashes:

```text
a6ce5139608f6ac561a7d85740937f3bf6bdb031a6bf23ec9a11c9108bf76c4a
```

### Package Metadata

The Property table identified:

- ProductName: Lab38 SyntheticApp
- ProductVersion: 1.0.0
- Manufacturer: DFIR Training Lab
- ProductLanguage: 1033

### Payload

Two text files were listed and extracted:

- `README.txt`
- `config.txt`

The extracted files were located under:

```text
Program Files/Lab38SyntheticApp/
```

### Installation Sequence

The InstallExecuteSequence table contained standard Windows Installer operations such as:

- CostInitialize
- FileCost
- CostFinalize
- InstallValidate
- InstallInitialize
- ProcessComponents
- RemoveFiles
- InstallFiles
- RegisterProduct
- PublishFeatures
- InstallFinalize

### Behavior-Related Tables

The exported CustomAction, Registry, ServiceInstall, and ServiceControl tables contained their table headers but no populated records in the inspected exports.

This is consistent with the intentionally simple synthetic package design. It does not establish that these tables are unimportant in real-world MSI investigations.

## Troubleshooting Encountered

### MSI Extraction Path

The extracted files were not located directly in the extraction root. They were nested under:

```text
extraction/msi-extracted/Program Files/Lab38SyntheticApp/
```

Using `find` to locate the files resolved the path issue.

### Feature and Media Table Export

Initial `msiinfo export` attempts failed because the MSI filename was incorrectly entered in the command. The initial output files were empty and were not treated as evidence of absent table contents.

The MSI database was subsequently exported using `msidump`, which successfully exported the package's table set.

### Evidence Integrity

Original MSI and working-copy hashes matched. The extracted payload hashes also matched the locally generated source payload hashes.

## Conclusion

This lab demonstrated a static MSI investigation workflow covering sample preservation, format identification, metadata analysis, database table review, stream enumeration, payload extraction, string inspection, and hash verification.

The synthetic MSI contained two benign text files and standard installation metadata. The reviewed behavior-related table exports contained no populated records for custom actions, registry operations, or service operations.

The investigation was conducted without installing or executing the MSI.

## Safety Boundary

- No MSI installation was performed.
- No installer execution occurred.
- No payload execution occurred.
- No persistence mechanism was created.
- Analysis remained within a locally generated synthetic sample.

## Skills Demonstrated

- Windows Installer forensic analysis
- Static malware triage
- MSI database inspection
- Installer metadata analysis
- Sample preservation
- SHA-256 integrity verification
- Payload extraction
- Evidence documentation
- Investigation troubleshooting
- Evidence-based interpretation
