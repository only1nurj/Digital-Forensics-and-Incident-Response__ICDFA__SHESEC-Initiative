# DFI102 Lab 04: Evidence Search Using File Metadata

**Examiner:** Rita Nwali <br>
**Course:** DFI102, Introduction to Computer and Digital Forensics <br>

## Overview

This lab examines a USB disk image, `NTFS.001` (262,694,912 bytes), using Linux file metadata searches. The aim is to find files and directories of interest with `find`, verify the metadata of a result with `stat`, and explain what timestamps can and cannot prove about file activity. The work was done on a Kali Linux VM in VirtualBox, in the working folder `~/searchLab`.


## What is in this package

| File | What it is |
|---|---|
| `CIP-B102_Lab-04_Rita_Nwali.pdf` | The read only report (25 pages, 19 screenshots, tagged EVID_01 to EVID_19) |
| `README.md` | This file |
| `searchLab_work.zip` (already on my PC, in the VirtualBox shared folder) | My lab work files: `testlab/`, `demo/`, `demo_copy/`, `demo_preserved/`. The 250 MB image is not in it |


## Report structure

1. Cover and examiner details
2. Authority and scope
3. Image provenance and integrity
4. Mounting method (replaces "Autopsy method", because this lab uses the command line only)
5. Findings and screenshots
6. Timestamp analysis (replaces "Keyword analysis")
7. Conclusion and limitations
8. Supporting evidence


## The task in one paragraph

Download a USB image (`NTFS.001`), mount it **read-only** on Kali, search it with `find` (by name, type, pattern, permissions, size and time), verify a result with `stat`, test how timestamps change on a file in a **separate writable folder**, review fake-timestamp tricks (`touch -t`, `touch -r`) and a folder copy, then explain why timestamp results must be corroborated. Submit a PDF report with labelled screenshots through an approved HTTPS evidence folder link on the portal.


**What was done**
- **Evidence handling.** The image was downloaded and checked (`ls -l`, `file`, `md5sum`). It was attached as a read-only loop device (`/dev/loop0`) and mounted read-only at `/mnt/newvolume`. Nothing was written to the image.
- **Mounting problem.** The slide path `/media/student/NEW VOLUME` did not exist on this VM. The duplicate loop devices were cleaned up, and the volume was mounted manually. `tree` then showed 14 files in `forTeaching`, the root and `System Volume Information`.
- **Searches.** Name, type and pattern searches (`-iname`, `-name`, a wildcard and a regex), a permissions search (`-perm 777`), a size search (`-size +100k` and `-size -40c`) and timestamp searches (`-mtime +365` and `-mmin -60`). `stat` on `forTeaching/hash.txt` verified a result. Searches with no match were recorded and explained.
- **Timestamp tests.** In a separate writable folder, a test file was created, edited, had its permissions changed and was read, with `stat` after each action. This showed which of mtime, ctime, atime and birth time change, and how `relatime` affects atime.
- **Fake timestamps and copying.** `touch -t` and `touch -r` showed that atime and mtime can be set to any value while ctime stays real. `cp -r` and `cp -rp` showed how copying changes or preserves timestamps.
- **Corroboration.** The report explains why a timestamp result must be confirmed with an independent source, such as system or application logs.
- **Clean-up and transfer.** The image was unmounted and detached, and the work files were zipped (without the image) and copied to the VirtualBox shared folder.

**Key observations**
- Every file on the mounted image shows permissions 777 and owner root. This reflects how NTFS is mounted in Linux, not the original permissions.
- All 14 files were last modified more than a year ago. `hash.txt` shows a modify time of 2 October 2018 and an access time of 8 October 2018.
- On the test file, editing changed mtime and ctime, `chmod` changed only ctime, and reading changed atime.
- Copying without `-p` replaces the original modification times with the time of the copy.

**Deliverables**
- A word report with 8 sections and 19 labelled screenshots (EVID_01 to EVID_19) was exported to PDF.
- `searchLab_work.zip` with the test and demo files.



## Evidence map

| Tag | What the screenshot shows | Section |
|---|---|---|
| EVID_01 | Working folder `searchLab` created | 3.1 |
| EVID_02 | `wget`, `ls -l`, `md5sum` of NTFS.001 | 3.1, 3.3 |
| EVID_03 | `file NTFS.001` and read-only `losetup` (`/dev/loop0`) | 3.2, 4.2 |
| EVID_04 | `tree` error with the slide path | 4.3 |
| EVID_05 | Three duplicate loop devices, `losetup -D` | 4.4 |
| EVID_06 | Clean state, no loop devices | 4.4 |
| EVID_07 | `lsblk -f`: partition found but not mounted | 4.5 |
| EVID_08 | Read-only mount and `tree /mnt/newvolume` | 4.5 |
| EVID_09 | `-iname`, `-name`, wildcard and regex searches | 5.1 |
| EVID_10 | `-perm` and `-size` searches | 5.2 |
| EVID_11 | `-mtime`, `-mmin`, `stat hash.txt` | 5.3 |
| EVID_12 | Test file created | 6.1 |
| EVID_13 | After edit, `chmod`, `cat` | 6.1 |
| EVID_14 | `relatime` mount option and `touch -t` | 6.1, 6.2 |
| EVID_15 | Normal file vs fake-time file | 6.2 |
| EVID_16 | `touch -r` copy of a timestamp | 6.2 |
| EVID_17 | `cp -r` vs `cp -rp` (`ls --full-time`) | 6.3 |
| EVID_18 | `stat` of `file1.txt` in three folders | 6.3 |
| EVID_19 | Unmount, detach, zip, copy to shared folder | 8.2 |

## Commands used (in the order of the lab)

```bash
# Setup and image (slides 6-7)
mkdir searchLab && cd searchLab
wget -q https://www.dropbox.com/s/a0lhsmzeh68wk1i/NTFS.001
ls -l ; md5sum NTFS.001 ; file NTFS.001

# Read-only mount (slides 8-9), adapted for user "kali"
sudo losetup --partscan --find --show --read-only NTFS.001   # run ONCE
sudo mkdir -p /mnt/newvolume
sudo mount -o ro /dev/loop0p1 /mnt/newvolume
tree /mnt/newvolume

# Name, type and pattern searches (slides 10-16)
cd /mnt/newvolume
find . -iname "hello*"
find . -type f -name "*.txt"
find . -type f -iname "*.txt"
find . -name "*123*"
find . -regextype posix-extended -regex '.*[0-9]+\.pdf$'

# Metadata searches (slides 17-38)
find . -type f -perm 777
find . -type f ! -perm 777
ls -lh forTeaching
find . -type f -size +100k
find . -type f -size -40c
find . -type f -mtime +365
find . -type f -mmin -60
stat forTeaching/hash.txt

# Timestamp test in a writable folder (slides 21-25)
cd ~/searchLab && mkdir testlab && cd testlab
echo "line one" > test.txt  ; stat test.txt
echo "line two" >> test.txt ; stat test.txt
chmod 600 test.txt         ; stat test.txt
cat test.txt               ; stat test.txt
mount | grep " / "

# Fake timestamps (slides 42-44)
touch -t 203501231145.20 test.txt ; stat test.txt
touch normal.txt ; touch -a -m -t 203501231145.20 fakeTime2.txt
touch copied.txt ; touch -r fakeTime2.txt copied.txt ; stat copied.txt

# Folder copy (slide 47)
cd ~/searchLab && mkdir demo && cd demo
touch -t 202001010900 file1.txt ; touch -t 202106151230 file2.txt
cd .. ; cp -r demo demo_copy ; cp -rp demo demo_preserved
ls -l --full-time demo demo_copy demo_preserved
stat demo/file1.txt demo_copy/file1.txt demo_preserved/file1.txt

# Clean-up and transfer
cd ~
sudo umount /mnt/newvolume
sudo losetup -d /dev/loop0
zip -r searchLab_work.zip searchLab -x "searchLab/NTFS.001"
cp searchLab_work.zip /media/sf_KaliShare/
```

The system-clock example on slides 40-41 (`sudo date -s ...`) is **not** run, because the lab says to review it without changing the system clock.

## Lab requirements against the report

Every task is covered by my screenshots and the report.

| Lab requirement (from the video) | Done | Where |
|---|---|---|
| Get the image, show its info, mount it read-only, show the directory structure (slides 6-9) | Yes | EVID_02 to EVID_08 |
| Case-insensitive name search, `.txt` search, wildcard or regex search, with command and result (slides 10-16) | Yes | EVID_09, Section 5.1 |
| At least one permissions, one size and one timestamp search (slides 17-38) | Yes | EVID_10, EVID_11, Section 5.2 |
| `stat` on at least one result | Yes | EVID_11 (`hash.txt`), Section 5.3 |
| A search with no matches, recorded and explained | Yes | `! -perm 777` and `-mmin -60` |
| Test file in a separate writable folder: create, modify, change permissions, read, with `stat` after each | Yes | EVID_12, EVID_13, Section 6.1 |
| If atime stays the same, note the access-time settings | Yes | EVID_14 (`relatime`); here atime did change |
| Keep the image read-only; do not change the system clock | Yes | Read-only mount; `date -s` only reviewed |
| Explain why timestamp results need corroboration, with one independent source (slides 39-45) | Yes | Section 6.4 |
| PDF report with labelled screenshots | Export to PDF | See Report folder |
| Link to an approved HTTPS evidence folder | Yes | This current repository |

