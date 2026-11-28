# CIP-B102 Lab 01: Autopsy Image Examination

**Examiner:** Rita Nwali <br>
**Course:** DFI102: Introduction to Digital Forensics and Autopsy Image Examination Digital Forensics <br>
**Lab:** Lab01: Evidence Acquisition Autopsy Analysis and Deleted File Recovery <br>
**Date:** 27 November 2026 <br>
**Report:** `CIP-B102_Lab-01_Rita_Nwali.pdf`

## What this lab is about

I was given a training disk image, `Ch01InChap01.dd`, and asked to examine it in Autopsy as a trainee forensic examiner. The tasks were to keep the evidence unchanged, find the deleted office documents, tag and export two of them, run keyword searches, and produce an Autopsy report. I worked on a Kali Linux VM in VirtualBox.

## Environment

| Item | Version |
|---|---|
| Oracle VirtualBox Manager | 7.2.6r172322 |
| Kali Linux VM | 2026.1 |
| Autopsy | 4.23.1 |
| Java | BellSoft Liberica JDK 17 (Full) |
| Sleuth Kit Java | sleuthkit-java 4.14.0 |

Autopsy runs on Java 17 and uses the Sleuth Kit library from the sleuthkit-java package to read the image. I installed all three manually because installing Java through `apt` kept failing on Kali.

## Folder layout

```
~/CIP-B102-Lab1/
├── evidence/        Ch01InChap01.dd (read-only)
├── outputs/
│   ├── CIP-B102-Lab1/   Autopsy case folder
│   └── exported_files/  Billing Letter.doc, Regrets.doc
├── reports/         hash files and the Autopsy HTML report
└── screenshots/
```

## Evidence

| Field | Value |
|---|---|
| File | Ch01InChap01.dd |
| Size | 1,474,560 bytes |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |

I hashed the image with `sha256sum` and `md5sum`, saved the results in `reports/`, and removed write permission with `chmod a-w`. I re-ran `sha256sum -c` after importing the image and after exporting files. Both checks returned OK.

## What I did

1. Created the workspace folders, downloaded the image into `evidence/` and checked it with `file` and `ls -lh`.
2. Hashed the image and made it read-only.
3. Created an Autopsy single-user case, added the image as a data source (time zone Africa/Lagos) and ran ingest.
4. Looked at **File Views > Deleted Files > File System** to find deleted documents.
5. Tagged two Word documents as *Recovered Office Documents*, added a comment to each, and exported them with **Extract File(s)**.
6. Hashed the exported files and re-checked the original image.
7. Searched for **George**, **Laura** and **$500** with Keyword Search.
8. Generated the Autopsy HTML report.

## Main results

**Deleted files found (all flagged Unallocated):**

| File | Size (bytes) |
|---|---|
| Billing Letter.doc | 24,064 |
| confirmation.txt | 227 |
| letter1.txt | 121 |
| Regrets.doc | 23,552 |

**Exported files (SHA-256):**

| File | SHA-256 |
|---|---|
| Billing Letter.doc | `7eefeb4187bb551f366da33bcab5b7224f905bb98f37797c28f183f72aec2e99` |
| Regrets.doc | `109048540a0a1a452f9346522a325219b471eae41b85a6298890e94ae750b965` |

**Keyword searches:** George returned 11 results, Laura 7 and $500 4. The hits in the recovered letters agree with the text of the letters. I treated them as observations only and made no assumption about the people named or why the files were deleted.

## Screenshots

| Reference | Shows |
|---|---|
| EVID_01 | Required tools and package hash check |
| EVID_02 | Investigation folders and teaching image |
| EVID_03 | Hashing and protecting the evidence |
| EVID_04 | Autopsy case details |
| EVID_05 | Ingest module startup failure (Windows-only modules) |
| EVID_06A, 06B | Data source properties and the hash check after import |
| EVID_07 | Deleted files listed in Autopsy |
| EVID_08 | Tagging a deleted document |
| EVID_09A, 09B | Extract File(s) window and the exported files with hashes |
| EVID_10A, 10B, 10C | Keyword searches: George, Laura, $500 |
| EVID_11 | Autopsy HTML report generated |

## Problems I ran into

- **Java installation:** `apt` could not install Java 17, so I installed the Autopsy zip, the BellSoft JDK and the sleuthkit-java package by hand.
- **Sleuth Kit version:** Autopsy 4.23.1 expects Sleuth Kit 4.15.0, but only the 4.14.0 Java package was available for Linux. I linked the 4.14.0 jar under the name Autopsy expected. Autopsy then started and read the image, but this is not an officially tested combination.
- **Ingest modules:** the Android Analyzer, iOS Analyzer and YARA Analyzer only run on Windows, so I switched them off.
- **Keyword search:** my first search reported "No files were indexed". I ran ingest again with Keyword Search enabled and searched after indexing finished.
- **Image hash:** Autopsy did not show an image hash, so I relied on my own hashes.

## Files to submit

- `CIP-B102-Lab1-Rita-Nwali.pdf`
- `CIP-B102-Lab1-Rita-Nwali.zip` with `outputs/exported_files`, `reports` and `screenshots`
