# CIP-B102 Lab 02: The Sleuth Kit Command-Line Forensic Image Investigation

**Examiner:** Rita Nwali <br>
**Course:** DFI102: Introduction to Digital Forensics and Autopsy Image Examination Digital Forensics <br>
**Lab:** Lab02: The Sleuth Kit Command-Line Forensic Image Investigation <br>
**Date:** 28 November 2026 <br>
**Report:** `CIP-B102_Lab-02_Rita_Nwali.pdf` <br>

## What this lab is about

I examined the same training image, `Ch01InChap01.dd`, but this time with The Sleuth Kit command-line tools on Kali Linux and no Autopsy. The tasks were to identify the image and its file system, list deleted entries, recover a deleted text file, recover `INCOME.XLS` in three different ways, compare the results with hashes, and run one extra Sleuth Kit command.

## Environment

| Item | Version |
|---|---|
| Oracle VirtualBox Manager | 7.2.6r172322 |
| Kali Linux VM | 2026.1 |
| Sleuth Kit | 4.15.0 |
| Ch01InChap01 | Disk Image |

### How I set up the tools

`apt install sleuthkit` failed because of a library conflict with the sleuthkit-java package that I installed for another lab. To avoid breaking that setup, I unpacked the Kali packages into my own folder instead:

```
apt download sleuthkit libtsk23
mkdir -p ~/tsk-kali
dpkg -x sleuthkit_*.deb ~/tsk-kali
dpkg -x libtsk23_*.deb ~/tsk-kali
export PATH=$HOME/tsk-kali/usr/bin:$PATH
export LD_LIBRARY_PATH=$HOME/tsk-kali/usr/lib/x86_64-linux-gnu
fls -V
```

The two `export` lines only last for the terminal session, so I run them again in any new terminal.

## Folder layout

```
~/CIP-B102-Lab02/
├── evidence/    Ch01InChap01.dd
├── recovered/   letter1_icat.txt, INCOME_icat.xls, INCOME_blkcat_full.bin,
│                INCOME_blkcat.xls, tsk_output/
├── reports/     image_md5.txt, image_sha256.txt, 01_img_stat.txt ... 09_ifind_income_sector285.txt
└── screenshots/
```

## Evidence

| Field | Value |
|---|---|
| File | Ch01InChap01.dd |
| Size | 1,474,560 bytes (matches the slide reference) |
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` (matches the slide reference) |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| File system | FAT12, 2,880 sectors of 512 bytes |

## Commands I ran, in order

```
img_stat Ch01InChap01.dd | tee ../reports/01_img_stat.txt
mmls Ch01InChap01.dd | tee ../reports/02_mmls.txt
fsstat Ch01InChap01.dd | tee ../reports/03_fsstat.txt
fls Ch01InChap01.dd | tee ../reports/04_fls_root.txt
fls -r Ch01InChap01.dd | tee ../reports/05_fls_recursive.txt
fls -r -d Ch01InChap01.dd | tee ../reports/06_deleted.txt

icat -r Ch01InChap01.dd 15 > ../recovered/letter1_icat.txt
istat Ch01InChap01.dd 15 | tee ../reports/07_letter1_istat.txt
blkcat Ch01InChap01.dd 312 | xxd | head -n 16

istat Ch01InChap01.dd 13 | tee ../reports/08_income_istat.txt
icat Ch01InChap01.dd 13 > ../recovered/INCOME_icat.xls
blkcat Ch01InChap01.dd 285 27 > ../recovered/INCOME_blkcat_full.bin
head -c 13824 ../recovered/INCOME_blkcat_full.bin > ../recovered/INCOME_blkcat.xls
tsk_recover -e Ch01InChap01.dd ../recovered/tsk_output

sha256sum ../recovered/INCOME_icat.xls ../recovered/INCOME_blkcat.xls
cmp -s ../recovered/INCOME_icat.xls ../recovered/INCOME_blkcat.xls && echo MATCH || echo DIFFER
ifind -d 285 Ch01InChap01.dd | tee ../reports/09_ifind_income_sector285.txt
```

`15` is the metadata address of `letter1.txt` and `13` is the metadata address of `INCOME.XLS`. Both come from the `fls` listing, so on another image these numbers will be different.

## Main results

- **Deleted entries:** `fls -r -d` shows 4: Billing Letter.doc (8), confirmation.txt (11), letter1.txt (15) and Regrets.doc (17). Client Info.mdb (5) and Income.xls (13) are allocated.
- **letter1.txt:** not allocated, 121 bytes, sector 312. SHA-256 `341065f2c3c2168e246aa9a346439dfa4e6e4c55de4b1b8ecc78e4b83206545f`. The rest of sector 312 is zero padding.
- **INCOME.XLS:** allocated (not deleted), 13,824 bytes, sectors 285 to 311 (27 sectors, no gaps). The icat and blkcat copies have the same SHA-256, `8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d`, and `cmp` printed MATCH.
- **tsk_recover:** recovered 6 files (2 allocated and 4 deleted) and put `Income.xls` in `recovered/tsk_output/`.
- **ifind:** `ifind -d 285` returned 13, which is the metadata address of INCOME.XLS.

## Screenshots

| Reference | Shows | Section |
|---|---|---|
| EVID_01 | Sleuth Kit installation and tool check | 2.4 |
| EVID_02 | Workspace directory structure | 3.1 |
| EVID_03 | Download, identification and hashing of the image | 3.2 |
| EVID_04 | img_stat, mmls and fsstat | 4.1 |
| EVID_05 | fls listings and deleted entries | 4.2 |
| EVID_06 | letter1.txt recovery and istat | 5.1 |
| EVID_07 | letter1.txt content and the hex view of sector 312 | 5.1 |
| EVID_08 | INCOME.XLS location, istat and icat recovery | 5.2 |
| EVID_09 | INCOME.XLS sector-level recovery with blkcat | 5.2 |
| EVID_10 | tsk_recover and the location of the recovered file | 5.2 |
| EVID_11 | Hash comparison and file inspection | 6 |
| EVID_12 | ifind sector lookup | 7 |

## Problems I ran into

- **Installing the tools:** `apt` could not install sleuthkit, so I unpacked the packages by hand (see above).
- **curl:** my first download failed with "URL rejected" because the backslash and the URL were on the same line. I ran it again with the URL on the next line.
- **icat:** my first attempt used the letter `N` from the lab sheet instead of the real metadata address, so it failed with "Invalid inode address: N". I replaced it with 15.
- **mmls:** it printed nothing, so I took it that the image has no partition table and ran `fsstat` without an offset.
- **Comment:** I ran some comments which I was not supposed to but there was no error or output. Hence, you should not run it when performing your lab but let it serve as a guide.

## Files to submit

- `CIP-B102-Lab02-Rita-Nwali.pdf` with the `reports`, `recovered` and `screenshots` folders

