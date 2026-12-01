# Lab 38 – MSI Installer Metadata Analysis
## Troubleshooting Notes

This document records the issues encountered during the MSI metadata analysis lab, the diagnostic steps used, and the resolutions.

---

## Issue 1 – MSI Analysis Tools Not Installed

### Symptom

Commands such as `msiinfo`, `msidump`, `msiextract`, and `wixl` were initially unavailable.

### Cause

The MSI analysis and package-building tools were not installed in the Ubuntu environment.

### Resolution

Installed the required packages:

```bash
sudo apt update

sudo apt install -y \
  msitools \
  wixl \
  file \
  xxd \
  binutils \
  coreutils
```

### Verification

```bash
command -v msiinfo
command -v msidump
command -v msiextract
command -v wixl
command -v file
command -v xxd
command -v strings
command -v sha256sum
```

The tools were located successfully under `/usr/bin/`.

---

## Issue 2 – Initial MSI Build

### Symptom

The synthetic MSI needed to be generated from the WiX XML package definition.

### Resolution

Built the package using:

```bash
cd ~/malware-yara-labs/lab38

wixl \
  -o sample-intake/Lab38-SyntheticApp.msi \
  sample-intake/build/lab38-installer.wxs
```

### Verification

```bash
file sample-intake/Lab38-SyntheticApp.msi

ls -lh sample-intake/Lab38-SyntheticApp.msi
```

The package was generated and identified as an MSI Installer database.

---

## Issue 3 – Original Sample and Working Copy Integrity

### Symptom

The original sample and working copy needed to be verified as identical.

### Resolution

```bash
sha256sum \
  samples-original/Lab38-SyntheticApp.msi \
  working-copy/Lab38-SyntheticApp.msi
```

### Result

Both files produced the same SHA-256 hash:

```text
a6ce5139608f6ac561a7d85740937f3bf6bdb031a6bf23ec9a11c9108bf76c4a
```

### Interpretation

The hashes confirmed that both files were byte-identical at the time of verification.

---

## Issue 4 – MSI Format Identification

### Symptom

The MSI file needed to be verified as an installer database rather than relying on its extension.

### Resolution

```bash
file working-copy/Lab38-SyntheticApp.msi

xxd -l 64 working-copy/Lab38-SyntheticApp.msi
```

### Result

The file was identified as a Windows MSI Installer database stored in Compound Document File format.

The first eight bytes were:

```text
d0cf11e0a1b11ae1
```

---

## Issue 5 – Feature and Media Table Export Errors

### Symptom

The following exports initially failed:

```bash
msiinfo export working-copy/Lab38-SyntheticApp Feature

msiinfo export working-copy/Lab38-SyntheticApp Media
```

### Cause

The MSI filename was incorrectly entered. The `.msi` extension was missing.

### Resolution

The correct command format is:

```bash
msiinfo export working-copy/Lab38-SyntheticApp.msi Feature
```

For the Media table:

```bash
msiinfo export working-copy/Lab38-SyntheticApp.msi Media
```

### Additional Verification

The database table export was subsequently completed using:

```bash
msidump -t \
  -d extraction/msidump-tables \
  working-copy/Lab38-SyntheticApp.msi
```

### Lesson Learned

An export failure is not evidence that a table is absent or empty.

Always verify:

- Correct file path
- Correct filename
- Correct table name
- Command syntax
- Error output

Do not treat a zero-byte export file as valid table evidence without confirming the export succeeded.

---

## Issue 6 – Extracted Files Not Found at the Extraction Root

### Symptom

The following commands failed:

```bash
cat extraction/msi-extracted/README.txt

cat extraction/msi-extracted/config.txt
```

### Cause

The extracted files were stored within the MSI's directory hierarchy, rather than directly in the extraction root.

### Diagnostic Commands

```bash
find extraction/msi-extracted -type f -print

find extraction/msi-extracted -type d -print
```

### Actual File Locations

```text
extraction/msi-extracted/Program Files/Lab38SyntheticApp/README.txt

extraction/msi-extracted/Program Files/Lab38SyntheticApp/config.txt
```

### Resolution

Used recursive searches to locate and read the files.

```bash
find extraction/msi-extracted \
  -type f \
  -name "README.txt" \
  -exec cat {} \;
```

```bash
find extraction/msi-extracted \
  -type f \
  -name "config.txt" \
  -exec cat {} \;
```

### Lesson Learned

MSI payloads may be extracted using their internal directory mappings.

Do not assume that extracted files will be located directly in the extraction root.

Use `find` to determine the actual extraction paths before attempting to read the files.

---

## Issue 7 – Confirming Extracted Payload File Types

### Symptom

The extracted payload needed to be examined without executing it.

### Resolution

```bash
find extraction/msi-extracted \
  -type f \
  -print0 \
  | xargs -0 -r file
```

### Result

Both extracted files were identified as ASCII text.

---

## Issue 8 – Payload Hash Comparison

### Symptom

The extracted payload needed to be verified against the original files used to build the MSI.

### Resolution

Hash the extracted payload:

```bash
find extraction/msi-extracted \
  -type f \
  -print0 \
  | sort -z \
  | xargs -0 -r sha256sum
```

Hash the original source payload:

```bash
find installer-source \
  -type f \
  -print0 \
  | sort -z \
  | xargs -0 -r sha256sum
```

### Result

The hashes matched for both `README.txt` and `config.txt`.

### Lesson Learned

Hash comparison is useful for validating extracted payload integrity and identifying whether the extraction process produced files identical to the original source artifacts.

---

## Issue 9 – Reviewing Empty Behavior-Related Table Exports

### Symptom

The CustomAction, Registry, ServiceInstall, and ServiceControl exports contained table headers but no populated records.

### Verification

```bash
cat analysis/CustomAction-table.txt

cat analysis/Registry-table.txt

cat analysis/ServiceInstall-table.txt

cat analysis/ServiceControl-table.txt
```

### Result

The inspected exports contained no populated records.

### Interpretation

This was consistent with the intended synthetic package design.

An empty table export should be reported as an observation about the inspected package, not as a general conclusion about MSI files.

---

## Issue 10 – Evidence Inventory

### Symptom

The lab generated a large number of analysis, evidence, metadata, and extraction files.

### Resolution

Created an inventory of collected artifacts:

```bash
find evidence analysis metadata logs \
  -maxdepth 2 \
  -type f \
  -printf '%p\n' \
  | sort \
  | tee logs/lab38-evidence-inventory.txt
```

Created an extraction inventory:

```bash
find extraction \
  -type f \
  -printf '%p\n' \
  | sort \
  | tee logs/lab38-extraction-inventory.txt
```

### Lesson Learned

Maintaining evidence inventories helps track generated artifacts, identify missing outputs, and support investigation documentation.

---

## Final Troubleshooting Lessons

- Verify command syntax before interpreting failures.
- Check filenames and extensions carefully.
- Distinguish table existence from table contents.
- Do not treat empty or failed exports as proof of absence.
- Use recursive searches when extraction paths are unknown.
- Verify extracted files with `file`.
- Compare SHA-256 hashes for integrity checks.
- Record errors and resolutions in troubleshooting documentation.
- Preserve original samples and perform analysis on working copies.
- Avoid executing installers during static analysis.
