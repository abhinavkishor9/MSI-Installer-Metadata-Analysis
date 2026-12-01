# Lab 38 – MSI Installer Metadata Analysis
## Investigation Timeline

| Phase | Activity | Evidence / Result |
|---|---|---|
| 01 | Created the Lab 38 workspace | Analysis, evidence, metadata, extraction, logs, and sample directories created |
| 02 | Updated Ubuntu package repositories | Package repositories refreshed |
| 03 | Installed MSI analysis utilities | `msitools`, `wixl`, and supporting utilities installed |
| 04 | Verified tool availability and versions | `msiinfo`, `msidump`, `msiextract`, `wixl`, `file`, `xxd`, `strings`, and `sha256sum` available |
| 05 | Recorded the lab environment | Ubuntu 24.04.5 LTS and tool versions documented |
| 06 | Created synthetic application payload | `README.txt` and `config.txt` generated |
| 07 | Created the WiX MSI package definition | `lab38-installer.wxs` created |
| 08 | Built the synthetic MSI | `Lab38-SyntheticApp.msi` generated using `wixl` |
| 09 | Recorded sample provenance | Synthetic origin and package characteristics documented |
| 10 | Preserved original sample and working copy | MSI copied into `samples-original/` and `working-copy/` |
| 11 | Calculated sample hashes | Original and working-copy SHA-256 hashes matched |
| 12 | Identified MSI file format | `file` identified a Windows Installer database in Compound File format |
| 13 | Inspected MSI header | Compound File signature recorded |
| 14 | Examined summary information | Package title, subject, author, version information, and timestamps recorded |
| 15 | Enumerated MSI database tables | MSI table inventory collected |
| 16 | Exported Property table | Product name, manufacturer, version, language, ProductCode, and UpgradeCode identified |
| 17 | Exported File table | Two text payload files identified |
| 18 | Exported Directory table | Installation directory structure identified |
| 19 | Exported Component table | Two file components identified |
| 20 | Reviewed Feature and Media export attempts | Initial command errors identified and documented |
| 21 | Exported MSI database using `msidump` | MSI database tables exported into the analysis workspace |
| 22 | Reviewed CustomAction table | No populated action records observed in the inspected export |
| 23 | Reviewed InstallExecuteSequence | Standard Windows Installer actions observed |
| 24 | Reviewed InstallUISequence | Standard installer UI sequence observed |
| 25 | Reviewed Registry table | No populated registry-operation records observed in the inspected export |
| 26 | Reviewed ServiceInstall table | No populated service installation records observed in the inspected export |
| 27 | Reviewed ServiceControl table | No populated service control records observed in the inspected export |
| 28 | Enumerated MSI streams | Embedded cabinet and SummaryInformation streams identified |
| 29 | Listed MSI payload files | Two text payload files identified |
| 30 | Extracted MSI payload | Files extracted without installing the MSI |
| 31 | Investigated extraction-path issue | Files located beneath `Program Files/Lab38SyntheticApp/` |
| 32 | Examined extracted payload types | Both files identified as ASCII text |
| 33 | Read extracted README | Benign training-purpose content confirmed |
| 34 | Read extracted configuration | Synthetic application configuration confirmed |
| 35 | Extracted printable MSI strings | Installer-related strings collected |
| 36 | Filtered relevant strings | Installer, execution, registry, service, scripting, and network-related terms reviewed |
| 37 | Verified extracted payload hashes | Extracted files matched the original source files |
| 38 | Generated evidence inventories | Analysis and extraction artifacts inventoried |
| 39 | Completed static assessment | Synthetic package findings documented |
| 40 | Finalized investigation documentation | README, investigation notes, troubleshooting notes, timeline, concept, objectives, and scenario prepared |

## Final Status

- MSI sample generated locally.
- Original sample and working copy preserved.
- Hash verification completed.
- MSI metadata and database tables reviewed.
- Streams enumerated.
- Payload extracted without installation.
- Extracted payload hashes verified.
- Troubleshooting documented.
- Static analysis completed.
