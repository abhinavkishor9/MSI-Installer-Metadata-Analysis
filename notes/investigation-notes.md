# Lab 38 – MSI Installer Metadata Analysis
## Investigation Notes

## 1. Investigation Overview

This investigation examined a locally generated Windows Installer package (`Lab38-SyntheticApp.msi`) using static analysis techniques in Ubuntu 24.04.5 LTS under WSL.

The objective was to understand the MSI package structure, review installer metadata and database tables, enumerate streams, extract the embedded payload, and verify file integrity without installing or executing the package.

## 2. Sample Information

| Field | Value |
|---|---|
| Filename | Lab38-SyntheticApp.msi |
| Sample Type | Windows Installer Package |
| Origin | Locally generated |
| Builder | wixl |
| Product | Lab38 SyntheticApp |
| Version | 1.0.0 |
| Manufacturer | DFIR Training Lab |
| Analysis Environment | Ubuntu 24.04.5 LTS / WSL |
| Analysis Type | Static |
| Installation Performed | No |
| Execution Performed | No |

## 3. Sample Preservation

The generated package was copied into the original-sample and working-copy directories.

SHA-256:

```text
a6ce5139608f6ac561a7d85740937f3bf6bdb031a6bf23ec9a11c9108bf76c4a
```

The original sample and working copy produced identical hashes.

### Assessment

The matching hashes demonstrate that the two files were byte-identical at the time of verification.

## 4. File Identification

The `file` utility identified the package as a Windows MSI Installer database using Compound Document File format.

The first eight bytes were:

```text
d0cf11e0a1b11ae1
```

### Assessment

The header is consistent with the Compound File Binary Format used by MSI packages.

The header alone does not establish whether an installer is malicious or benign.

## 5. Summary Information

The summary information contained the following values:

| Field | Observed Value |
|---|---|
| Title | Installation Database |
| Subject | Lab38 SyntheticApp |
| Author | DFIR Training Lab |
| Keywords | Installer |
| Template | Intel;1033 |
| Created | Dec 1, 2026 |
| Last Saved | Dec 1, 2026 |
| Application | msitools 0.103 |

### Assessment

The summary metadata was consistent with the locally generated training package.

Metadata is useful for triage but should not be considered authoritative proof of file origin because it can be modified.

## 6. Property Table

The Property table contained:

| Property | Value |
|---|---|
| ProductName | Lab38 SyntheticApp |
| ProductVersion | 1.0.0 |
| Manufacturer | DFIR Training Lab |
| ProductLanguage | 1033 |
| ProductCode | `{0037E965-0B64-46DE-A31A-FC0883D9B126}` |
| UpgradeCode | `{8D2B8C40-2E57-4A11-9A40-38B8D5E71234}` |

### Assessment

The package identity values were consistent with the synthetic application definition.

Product and upgrade identifiers are useful during installer analysis because they can help correlate packages, product versions, and upgrade behavior.

## 7. File Table

Two payload files were listed in the File table.

| File Identifier | Component | Filename | Size |
|---|---|---|---:|
| SyntheticAppReadme | SyntheticAppReadmeComponent | README.txt | 498 bytes |
| SyntheticAppConfig | SyntheticAppConfigComponent | config.txt | 112 bytes |

### Assessment

The File table mapped two text payload files to their respective installer components.

No executable payload was intentionally included in the package.

## 8. Directory Table

The Directory table contained the installation directory structure:

```text
TARGETDIR
└── ProgramFilesFolder
    └── INSTALLFOLDER
        └── Lab38SyntheticApp
```

### Assessment

The directory mapping was consistent with the intended application installation path.

The extracted files appeared under the corresponding `Program Files/Lab38SyntheticApp/` directory within the extraction workspace.

## 9. Component Table

Two components were identified:

- SyntheticAppReadmeComponent
- SyntheticAppConfigComponent

Each component was associated with the INSTALLFOLDER directory and its respective file key path.

### Assessment

The component mapping was consistent with the two-file synthetic application package.

## 10. Feature and Media Tables

The Feature and Media tables were present in the MSI table inventory.

Initial direct export attempts failed because the MSI path was entered incorrectly. The resulting empty files were not treated as reliable evidence of empty tables.

The database was subsequently exported with `msidump`, which exported the table set.

### Assessment

Table presence and table contents must be distinguished during MSI analysis. A failed export is not evidence that a table is empty.

## 11. Custom Action Table

The exported CustomAction table contained the table header but no populated action records.

### Assessment

No custom action records were observed in the inspected export.

Custom actions are important during real-world MSI investigations because they can execute additional operations beyond standard installation actions.

## 12. Installation Execution Sequence

The InstallExecuteSequence table contained standard installer actions, including:

- CostInitialize
- FileCost
- CostFinalize
- ValidateProductID
- InstallValidate
- InstallInitialize
- ProcessComponents
- UnpublishFeatures
- RemoveFiles
- InstallFiles
- RegisterUser
- RegisterProduct
- PublishFeatures
- PublishProduct
- InstallFinalize

### Assessment

The inspected sequence was consistent with standard Windows Installer processing for the synthetic package.

The presence of standard installation actions alone does not indicate malicious behavior.

## 13. Installation UI Sequence

The InstallUISequence table contained standard actions including:

- CostInitialize
- FileCost
- CostFinalize
- ExecuteAction
- ValidateProductID

### Assessment

The inspected UI sequence was consistent with a conventional installer workflow.

## 14. Registry Table

The exported Registry table contained its schema/header but no populated registry-operation records.

### Assessment

No registry modification records were observed in the inspected export.

This finding applies to the reviewed MSI database content and does not represent a general statement about all installer behavior.

## 15. Service Installation and Control Tables

The ServiceInstall and ServiceControl tables were exported.

The inspected exports contained their headers but no populated records.

### Assessment

No service installation or service control records were observed in the inspected tables.

## 16. MSI Streams

The MSI stream inventory contained:

```text
Lab38Payload.cab
SummaryInformation
```

### Assessment

The package contained an embedded cabinet stream holding the application payload and a SummaryInformation stream.

## 17. MSI Database Export

`msidump` exported the MSI database tables into the extraction workspace.

The exported table inventory included:

- Property
- File
- Directory
- Component
- Feature
- FeatureComponents
- CustomAction
- InstallExecuteSequence
- InstallUISequence
- Registry
- ServiceInstall
- ServiceControl
- Shortcut
- Upgrade
- AppSearch
- LaunchCondition
- IniFile
- Media
- Binary
- MsiFileHash
- Other standard MSI database tables

### Assessment

The table export provided a structured view of the installer database for further inspection.

Table presence should not be confused with populated records.

## 18. Payload Extraction

The MSI payload was listed and extracted using `msiextract`.

Extracted files:

```text
Program Files/Lab38SyntheticApp/README.txt
Program Files/Lab38SyntheticApp/config.txt
```

The files were benign text-based training artifacts.

### README.txt

The file described the synthetic application and the intended purpose of the lab.

### config.txt

The file contained:

```text
ApplicationName=SyntheticApp
ApplicationVersion=1.0.0
Lab=38
Purpose=MSI metadata analysis
Environment=Training
```

### Assessment

The extracted payload matched the intended synthetic application content.

## 19. Payload Integrity Verification

The extracted payload hashes matched the source payload hashes.

### README.txt

```text
a92ac9a896843e407119c2b5befd316cad82239aa4adf3d6e7a7a9e860c2f384
```

### config.txt

```text
9543f5ff04ad5aea5201448749f9c75bdba422bdda1aef1db75d0025198d6535
```

### Assessment

The matching hashes demonstrate that the extracted files were byte-identical to their locally generated source counterparts at the time of verification.

## 20. String Analysis

Printable strings were extracted from the MSI using `strings`.

The reviewed strings included:

- MSI database table names
- Installer sequence actions
- Product properties
- File and component identifiers
- Directory identifiers
- Embedded cabinet name
- Synthetic application names
- Standard installer metadata

The relevant-string filtering command searched for terms associated with:

- CustomAction
- InstallExecuteSequence
- ServiceInstall
- ServiceControl
- Registry
- PowerShell
- Command shell
- Windows Script Host
- Rundll32
- MSI execution
- HTTP and HTTPS references

### Assessment

The string output was consistent with the MSI database structure and the synthetic package design.

Strings analysis is a supporting technique and should not replace structured MSI table inspection.

## 21. Troubleshooting

### Extraction Path Issue

The files were initially expected directly under:

```text
extraction/msi-extracted/
```

The actual location was:

```text
extraction/msi-extracted/Program Files/Lab38SyntheticApp/
```

The issue was resolved by searching recursively with `find`.

### Feature and Media Export Errors

Initial direct table exports failed due to an incorrectly entered MSI filename.

The empty output files were not treated as evidence of empty table contents.

The subsequent `msidump` table export completed successfully.

### Evidence Inventory

The investigation generated evidence, analysis, metadata, and extraction files.

A directory inventory was used to confirm the artifacts produced during the lab.

## 22. Final Assessment

The inspected package was a locally generated synthetic MSI containing two benign text files and standard installer metadata.

The original and working-copy MSI hashes matched. The extracted payload hashes matched the source files.

The reviewed CustomAction, Registry, ServiceInstall, and ServiceControl table exports contained no populated records.

The investigation did not identify suspicious installer behavior within the reviewed synthetic package content.

This conclusion is limited to the synthetic package and the static evidence collected during the lab.

## 23. Limitations

- The package was synthetic and intentionally benign.
- The MSI was not installed or executed.
- Static analysis cannot establish runtime behavior.
- Table presence alone does not indicate malicious activity.
- Metadata can be modified and should not be treated as definitive attribution.
- Findings apply only to the inspected package and collected evidence.

## 24. Safety Statement

The MSI was never installed or executed.

All investigation steps involved static inspection, metadata extraction, database export, payload extraction, string review, and hash verification.
