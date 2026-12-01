# MSI-Installer-Metadata-Analysis
## Overview
### What Is an MSI File?

An MSI file is a Windows Installer package used to install, update, repair, or remove software on Windows systems.

Unlike a simple archive, an MSI is a structured database that contains installation information, package properties, file mappings, components, features, installation directories, execution sequences, and potentially additional embedded resources or installation logic.

From a cybersecurity and DFIR perspective, an MSI package must not automatically be considered benign simply because it is a software installer. Malicious installers may abuse legitimate Windows Installer functionality to deploy payloads, execute additional commands, modify system configuration, establish persistence, or perform other actions during installation.

### Why Analyze MSI Metadata?

During malware triage, an MSI package may be received as an attachment, downloaded from the internet, discovered on an endpoint, or associated with suspicious software installation activity.

Static metadata analysis helps an analyst understand the package without installing it.

The analyst can examine the package identity, file contents, internal database structure, installation behavior, and embedded payloads before deciding whether further investigation is necessary.

### MSI Package Structure

An MSI package commonly contains several important database tables and streams.

#### Property Table

Contains package properties such as:

- Product name
- Product version
- Manufacturer
- Product code
- Upgrade code
- Product language

These properties help identify and correlate the installer.

#### File Table

Maps files included in the package to their associated components.

Analysts use this table to identify packaged files, filenames, sizes, and component relationships.

#### Directory Table

Defines the installer directory structure and destination paths.

It helps an analyst understand where files may be placed during installation.

#### Component Table

Defines installation components and their associated directories, identifiers, attributes, conditions, and key paths.

Components are important because MSI installation behavior is organized around them.

#### Feature Table

Defines selectable or installable package features and their relationships to components.

#### CustomAction Table

Contains custom installer actions that may extend standard Windows Installer functionality.

Custom actions are important to inspect because they may invoke additional programs, scripts, DLL functions, or other operations.

#### InstallExecuteSequence

Defines the sequence of actions performed during the installation execution phase.

Reviewing this table helps an analyst understand the order in which installation operations may occur.

#### InstallUISequence

Defines actions associated with the installer user-interface sequence.

#### Registry Table

Contains installer-defined registry operations.

These entries can help identify configuration changes, application settings, or potential persistence-related activity.

#### ServiceInstall and ServiceControl Tables

These tables describe service installation and service control operations associated with the MSI.

Service-related entries should be reviewed carefully because Windows services can provide persistence or privileged execution capabilities.

### MSI Streams

MSI packages may contain internal streams, including embedded cabinets and other package data.

Enumerating streams helps identify embedded resources that may require further inspection.

### Payload Extraction

Payload extraction allows an analyst to inspect packaged files without installing the MSI.

Extracted files should be inventoried, identified, hashed, and analyzed individually.

Extraction does not execute the payload.

### Static Analysis Workflow

A safe MSI investigation generally follows this sequence:

1. Preserve the original sample.
2. Create a working copy.
3. Calculate hashes.
4. Identify the file format.
5. Inspect summary information.
6. Enumerate database tables.
7. Review package properties and file mappings.
8. Inspect installation-related tables.
9. Enumerate internal streams.
10. Extract payload files without installation.
11. Identify and hash extracted files.
12. Review strings and relevant metadata.
13. Document findings, limitations, and conclusions.

### Evidence-Based Interpretation

The presence of a particular MSI table is not proof of malicious activity.

The presence of a custom action, registry operation, service operation, or executable payload requires context and further investigation.

Likewise, an empty table export is only a finding about the inspected package content. It does not establish that the table is universally unimportant or that no behavior can occur through other installer mechanisms.

### Lab Safety

This lab uses a locally generated synthetic MSI containing benign text files.

The package is examined using static analysis only.

The MSI is not installed or executed, and the extracted payload is not launched.

### Key Takeaway

MSI analysis is an important part of DFIR and malware triage because installers can contain both ordinary software deployment information and potentially suspicious installation behavior.

Structured metadata inspection, table review, stream enumeration, payload extraction, and hash verification allow an analyst to examine an MSI while preserving a controlled, non-execution analysis workflow.

This lab focuses on the static forensic examination of a Windows Installer (`.msi`) package. MSI files are structured installer databases containing installation properties, file mappings, directory structures, components, features, embedded streams, and installation sequences.

A malicious MSI may abuse installer functionality to introduce executable payloads, execute custom actions, establish persistence, modify system settings, or launch external processes. This lab builds a synthetic MSI package and examines its internal structure to understand how an analyst can review an installer without executing it.

The investigation was performed in Ubuntu 24.04.5 LTS running under WSL.

## Lab Objectives
### Primary Objectives

- Understand the structure and purpose of Windows Installer (`.msi`) packages.
- Identify MSI packages using file-format identification and header inspection.
- Establish sample integrity through preservation and SHA-256 hash verification.
- Examine installer summary information and package identity properties.
- Enumerate and inspect MSI database tables.
- Understand the relationship between files, directories, components, and features.
- Review installer execution sequences and behavior-related database tables.
- Identify and enumerate internal MSI streams.
- Extract packaged files without installing the MSI.
- Verify extracted payload integrity using cryptographic hashes.
- Perform printable-string analysis to support package triage.
- Maintain evidence inventories and investigation documentation.
- Troubleshoot extraction paths, command errors, and incomplete exports.
- Distinguish observed evidence from assumptions and analytical conclusions.

### Technical Skills

- Linux command-line investigation
- MSI database inspection with `msiinfo`
- MSI table and stream extraction with `msidump`
- MSI payload extraction with `msiextract`
- Synthetic package creation with `wixl`
- File identification with `file`
- Header inspection with `xxd`
- String analysis with `strings`
- SHA-256 integrity verification
- Evidence organization and documentation

### Expected Learning Outcome

By completing this lab, the analyst should be able to conduct a basic static investigation of an MSI installer, identify its metadata and internal structure, review installation-related information, extract and verify packaged files, and document findings without executing the installer.

## Lab Scenario

A Windows Installer package has been obtained during a software investigation. The package has not yet been installed, and its origin and internal contents need to be reviewed before any decision is made about its safety.

The analyst is provided with an MSI file and must determine what information can be recovered through static analysis. The investigation should identify the package, examine its metadata and database structure, review its file and component mappings, and inspect installation-related tables for potentially significant behavior.

To practice the workflow in a controlled environment, a synthetic MSI package is created locally. It contains a simple text-based application payload and installer metadata designed for forensic examination.

The analyst must preserve the original package, verify its integrity, inspect the MSI structure, enumerate its internal streams, extract the payload without installation, and compare the extracted files against the original source files.

During the investigation, the analyst encounters an extraction-path issue and an incorrectly formatted table-export command. These issues must be resolved without treating failed commands or empty output files as evidence of maliciousness or absence.

The investigation concludes with a documented assessment based on the collected evidence, clearly distinguishing verified observations, interpretation, and limitations.

**Investigation boundary:** The MSI is never installed or executed. All analysis is conducted using static inspection and safe payload extraction within the lab environment.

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

