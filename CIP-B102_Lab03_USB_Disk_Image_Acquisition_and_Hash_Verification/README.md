# DFI102 Practical Lab: USB Disk Image Acquisition and Hash Verification

**Examiner:** Rita Nwali <br>
**Course:** DFI102, Introduction to Computer and Digital Forensics <br>
**Case number:** CAS/ICDFA/2026/12/001 (evidence 001, "Simple Case 1") <br>

## Overview

In this lab I acted as a digital forensics examiner. I created a text file on a USB drive, made a bit-for-bit forensic image of the whole physical drive, verified it with hashes, and opened the image read-only to confirm my file was inside it.

**Headline result:** FTK Imager's MD5 and SHA-1 verification matched, the image opens correctly and contains `Rita_Nwali.txt`, but the SHA-256 of the source USB (calculated later) did **not** match the SHA-256 of the image. The report documents this discrepancy and what I did to investigate it.

## Environment

| Item | Value |
|---|---|
| Platform | Windows 11 Pro (64-bit), OS build 6.3.26300 |
| Computer | DESKTOP-SBPA495, Intel Core i7-8650U, 16 GB RAM |
| Acquisition tool | Exterro FTK Imager 8.3.1.6 |
| Hash tool | Windows PowerShell 5.1 (SHA-256 and MD5) |
| Image format | Raw (dd), single file |
| Source device | `\\.\PHYSICALDRIVE1`, FLASH UDISK USB Device, serial 55555FLASI, 62 GB (122,880,000 sectors x 512 bytes = 62,914,560,000 bytes) |
| Source file | `Rita_Nwali.txt` (58 bytes), inside the folder `Disk Image Acquisition` |
| Image | `C:\FTK_Images\DD Image\rita_nwali_case1_usb.001` (61,440,000 KB) |

## Contents

| File | Description |
|---|---|
| `CIP-B102_Lab-03_Rita_Nwali.pdf` | The full lab report (follows the Lab 01 report template, EVID_xx tagged screenshots) |
| `README.md` | This file |

## Workflow

1. Created `Rita_Nwali.txt` and saved it to the USB drive.
2. Recorded the platform, tool and version.
3. Identified the physical USB in FTK Imager (`\\.\PHYSICALDRIVE1`, not the internal `PHYSICALDRIVE0`).
4. File > Create Disk Image > **Physical Drive** > Raw (dd) > destination `C:\FTK_Images`, fragment size 0, verify after creation ticked.
5. Compared the hashes of the source and the image.
6. Opened the image via File > Add Evidence Item > Image File (read-only) and found `Rita_Nwali.txt`.
7. Investigated the SHA-256 mismatch.

## Results

| Algorithm | Value for | Hash | Result |
|---|---|---|---|
| MD5 | Source USB (recorded during imaging) | `f950c4192e67297642eacfba58ec87ef` | |
| MD5 | Image (FTK verification) | `f950c4192e67297642eacfba58ec87ef` | Match |
| MD5 | Image (recalculated 12 Dec) | `f950c4192e67297642eacfba58ec87ef` | Match |
| SHA-1 | Source USB (recorded during imaging) | `34c37bbc630c406acffd074257f6f05e5c756a99` | |
| SHA-1 | Image (FTK verification) | `34c37bbc630c406acffd074257f6f05e5c756a99` | Match |
| SHA-256 | Source USB (12 Dec) | `7816b6656a7318f48d4d728e8f841c718828004b5b6305449e9981933ed65cce` | |
| SHA-256 | Image (12 Dec) | `bf3aaca5877690d7196e0ec8ca560970202288245bf13ce8cfe7c259346fadce` | **No match** |

FTK Imager reported no bad blocks. Acquisition took 2 hours 25 minutes; the FTK verification took roughly 20 minutes.

## The SHA-256 discrepancy (summary)

- The image has not changed since it was made: its MD5 today equals the MD5 FTK Imager recorded from the source during imaging.
- The USB was ejected and reconnected once before imaging and once after imaging (before the SHA-256 run). No write blocker was used and Windows had the drive mounted as D:.
- Most likely cause (not proven): Windows wrote small changes to the FAT32 file system after imaging. Other causes (moved folders, hashing error, imaging error) are considered unlikely in the report.
- No block-by-block comparison was done, so the exact differing bytes are unknown.
- If matching SHA-256 values are required: image the drive again and hash the source **before** ejecting it, ideally with a write blocker or the USB set read-only.

## Hashing commands

Image (progress version, run in administrator PowerShell):

```powershell
$p   = "C:\FTK_Images\DD Image\rita_nwali_case1_usb.001"
$buf = New-Object byte[] 4194304
$sha = [System.Security.Cryptography.SHA256]::Create()
$fs  = New-Object System.IO.FileStream($p, "Open", "Read", "Read", 4194304)
$total = $fs.Length
$read = [int64]0; $mark = [int64]0
$sw = [Diagnostics.Stopwatch]::StartNew()
while (($n = $fs.Read($buf, 0, $buf.Length)) -gt 0) {
    [void]$sha.TransformBlock($buf, 0, $n, $null, 0)
    $read += $n
    if ($read - $mark -ge 2147483648) {
        $mark = $read
        "{0:N1}%  {1:N0} MB/s" -f (100 * $read / $total), ($read / 1MB / $sw.Elapsed.TotalSeconds)
    }
}
[void]$sha.TransformFinalBlock($buf, 0, 0)
$fs.Close()
($sha.Hash | ForEach-Object { $_.ToString("x2") }) -join ""
"Bytes read: $read"
```

Source USB (reads exactly 122,880,000 sectors x 512 bytes, read-only):

```powershell
$path  = "\\.\PHYSICALDRIVE1"
$total = [int64]122880000 * 512
$buf   = New-Object byte[] 1048576
$sha   = [System.Security.Cryptography.SHA256]::Create()
$fs    = New-Object System.IO.FileStream($path, "Open", "Read", "ReadWrite", 1048576)
$read  = [int64]0; $mark = [int64]0
$sw = [Diagnostics.Stopwatch]::StartNew()
while ($read -lt $total) {
    $remaining = $total - $read
    $want = 1048576
    if ($remaining -lt $want) { $want = [int]$remaining }
    $n = $fs.Read($buf, 0, $want)
    if ($n -le 0) { break }
    [void]$sha.TransformBlock($buf, 0, $n, $null, 0)
    $read += $n
    if ($read - $mark -ge 2147483648) {
        $mark = $read
        "{0:N1}%  {1:N0} MB/s" -f (100 * $read / $total), ($read / 1MB / $sw.Elapsed.TotalSeconds)
    }
}
[void]$sha.TransformFinalBlock($buf, 0, 0)
$fs.Close()
($sha.Hash | ForEach-Object { $_.ToString("x2") }) -join ""
"Bytes read: $read"
```

`Bytes read` must be `62914560000`. A hash starting with `e3b0c442` means nothing was read.

## Evidence map

| Label | Screenshot file | Shows |
|---|---|---|
| EVID_01 | `Screenshot_2026-12-10_131215.png` | FTK Imager installer extracted to `C:\FTK` |
| EVID_02 | `Screenshot_2026-12-10_130614.png` | `Rita_Nwali.txt` on the source USB |
| EVID_03 | `Screenshot_2026-12-10_114143.png` | USB and C: capacity in File Explorer |
| EVID_04 | `Screenshot_2026-12-10_142510.png` | Physical Drive selected as source type |
| EVID_05 | `1796984595470_image.png` | Drive list: `PHYSICALDRIVE0` and `PHYSICALDRIVE1` |
| EVID_06 | `Screenshot_2026-12-10_151648.png` | Raw (dd) image type |
| EVID_07 | `Screenshot_2026-12-11_114805.png` | Create Image settings |
| EVID_08 | `1796919137519_image.png` | Destination-on-imaged-disk error |
| EVID_09 | `Screenshot_2026-12-11_144904.png` | Image created successfully |
| EVID_10 | `Screenshot_2026-12-11_144944.png` | Image Summary: case and system info |
| EVID_11 | `Screenshot_2026-12-11_145206.png` | Image files in `C:\FTK_Images\DD Image` |
| EVID_12 | `Screenshot_2026-12-11_145018.png` | Source details and computed hashes |
| EVID_13 | `Screenshot_2026-12-11_143244.png` | Verify results (MD5, SHA-1: Match) |
| EVID_14 | `Screenshot_2026-12-12_101547.png` | `Rita_Nwali.txt` inside the opened image |
| EVID_15 | `Screenshot_2026-12-12_032605.png` | SHA-256 of the image |
| EVID_16 | `Screenshot_2026-12-12_080446.png` | SHA-256 of the source USB |
| EVID_17 | `Screenshot_2026-12-12_094112.png` | MD5 of the image recalculated |
| EVID_18 | `Screenshot_2026-12-12_095633.png` | Root of the USB listed in PowerShell |

Screenshots not used: `Screenshot_2026-12-11_234457.png` (hash of the wrong file, the 3 KB summary) and `Screenshot_2026-12-12_031349.png` (disk speed test and partial progress). The `_1` duplicates are identical to the originals.

## Submission checklist

- [x] Source file created and screenshotted
- [x] Platform, tool and version recorded
- [x] Physical device identified (identifier and capacity)
- [x] Raw image created outside the source USB
- [x] FTK verification (MD5, SHA-1) matched
- [x] SHA-256 of the source USB and the image calculated and screenshotted
- [x] Mismatch documented and investigated
- [x] `Rita_Nwali.txt` shown inside the opened image
- [x] Read through the report once and check every statement is true to what happened
- [x] Export the report to PDF and submit on the lab portal

## Problems encountered

- Windows zip error ("insert the last disk of the Multi-Volume set"): damaged download. Re-downloaded and extracted with 7-Zip into `C:\FTK`.
- CodeMeter "SETUP_1.CAB: Corrupt cabinet": same cause. Ran the installer from the clean copy on C: as administrator.
- "The image destination cannot be on the disk being imaged": destination was on the USB. Changed it to `C:\FTK_Images`.
- FTK Imager 8.3.1.6 does not offer SHA-256: calculated with PowerShell.
- `Get-FileHash` gave no output for a long time, so the final scripts print progress. A first script bug (a 32-bit overflow) read 0 bytes and gave the empty-input hash `e3b0c442...`; it was fixed.
- Hashed the summary file (`.001.txt`) by mistake once and tried to open it in FTK Imager once. Both were corrected.
