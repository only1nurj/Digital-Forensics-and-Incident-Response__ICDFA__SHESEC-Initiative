# DFI102 Practical Lab 05: Data Carving and Deleted File Recovery

**Examiner:** Rita Nwali <br>
**Course:** DFI102, Basic Computer Skills for Digital Forensics (module CIP-B102) <br>
**Lab:** Data Carving and Deleted File Recovery (Lab 05)
**Environment:** Kali GNU/Linux Rolling (kernel 6.18.12) in Oracle VirtualBox <br>
**Working folder:** `/home/kali/carvingLab` <br>


## Objective

Examine the binary structure of three evidence files, identify their file signatures, recover embedded and deleted files with data carving, verify evidence integrity, and document everything in a forensic report.


## Evidence files

| File | Size (bytes) | Hashes |
|---|---|---|
| `J_ub_law.jpg` | 1,692,150 | MD5 `83a360ac7f7e0ca318e5bfe39f95f137`<br>SHA-1 `58b239b5fbdd1893dff12fa7db3a0540013012ad` |
| `File_carving.docx` | 97,702 | MD5 `9b1439ffd4a30d86a08299e659210590` |
| `120M.7z` | 36,720,470 | MD5 `dfe7b5424e54cd1bf50d5df47aceeb3c`<br>SHA-1 `2810745018afaa2da31dc17a8eb590fca66eeef7` |
| `usb_fat_carving.001` (from the archive) | 124,780,544 | MD5 `ba4a1d0ba49f4a6667b00a3b3e85e604`<br>SHA-1 `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` |

The USB image hashes match the checksums supplied in `usb_fat_carving.001.txt`. The image MD5 was unchanged after carving.


## Tools

| Tool | Version | Used for |
|---|---|---|
| xxd | 2026-06-16 | Hex dumps, offset reads, rebuilding from hex |
| dd | coreutils 9.7 | Extracting a byte range |
| Binwalk | v2.4.3 | Finding embedded files |
| The Sleuth Kit | 4.15.0 | `fls`, `istat`, `icat`, `mmls`, `fsstat` |
| fdisk | util-linux 2.41.3 | Partition table |
| Scalpel | 1.60 | Automated carving |
| 7-Zip | 26.06 | Archive listing and extraction |
| hashdeep | 4.4 | MD5 and SHA-1 (with `md5sum`, `sha1sum`) |
| ImageMagick | apt | `display`, `identify` |


## Tasks and key results

| Task | What I did | Result |
|---|---|---|
| 1. JPEG in hex | Read header, footer and metadata with `xxd` | Header `ffd8 ffe1` (Exif), footer `ffd9` at offset `0x19d1f4`. Metadata: NIKON D4, Adobe Photoshop 21.1, 2020:08:20 |
| 2. Hex conversion | `xxd -p`, then `xxd -r -p` | Rebuilt JPEG identical to the original (same MD5, SHA-1, `cmp`) |
| 3. Embedded image | Binwalk found `image1.jpeg` at offset 3882 in the .docx | Data starts at 3934, length 85,046. `dd` and `binwalk -e` gave the same file (MD5 `597cef9fa6bab3b73312e8e274364b04`) |
| 4. USB image integrity | Hashed the archive and image, set read-only, made a working copy | Hashes match the supplied checksums. All work done on `work/usb_work.001` |
| 5. Partition and file system | `fdisk`, `mmls`, `fsstat`, `fls`, `istat`, `icat` | One FAT16 (LBA) partition at sector 128. 29 deleted entries (28 files, 1 folder) |
| 6. Scalpel carving | Enabled the two JPEG rules (Exif, JFIF) in a copy of `scalpel.conf` | 17 JPEGs carved (8 Exif, 9 JFIF) in 12 seconds. 16 readable, 1 damaged (`00000002.jpg`, 6,868 bytes) |


## Main commands

```bash
# Task 1 and 2
xxd J_ub_law.jpg | head
xxd -p J_ub_law.jpg | tr -d "\n" > J_ub_law_hexdump.txt
xxd -r -p J_ub_law_hexdump.txt J_ub_law_reconstructed.jpg
cmp J_ub_law.jpg J_ub_law_reconstructed.jpg && echo IDENTICAL

# Task 3
binwalk File_carving.docx
dd if=File_carving.docx skip=3934 of=cat_again.jpg count=85046 bs=1

# Task 4
7z e 120M.7z
hashdeep -c md5,sha1 usb_fat_carving.001
chmod a-w usb_fat_carving.001 120M.7z
cp usb_fat_carving.001 work/usb_work.001

# Task 5
fdisk -l usb_fat_carving.001
mmls usb_fat_carving.001
fls -o 128 usb_fat_carving.001
istat -o 128 usb_fat_carving.001 41

# Task 6 (jpg rules enabled in scalpel.conf)
scalpel -c scalpel.conf work/usb_work.001 -o output
```


## Evidence handling

- Originals were made read-only with `chmod a-w`.
- Scalpel was run only on a working copy whose MD5 matched the original.
- All outputs were written to separate folders (`work`, `output`, `submission`).
- The original image MD5 was re-checked after carving: unchanged.


## Submission files

`submission/` holds: `scalpel_audit.txt`, `00000000.jpg`, `00000008.jpg`, `cat_again.jpg`, `J_ub_law_hexdump.txt` and `J_ub_law_reconstructed.jpg`. These are zipped as `carving_evidence.zip`.


## Evidence index

The report has 36 tagged screenshots, EVID_01 to EVID_36, indexed against the lab brief in Section 8.1 of `CIP-B102_Lab-05_Rita_Nwali.pdf`.


## Limitations

- Only JPEG signatures were enabled, so other file types in the image were not carved.
- Carved files have no names, folders or timestamps. `fls` and `istat` give those for the same disk.
- The `REVERSE` option can carve extra data after a picture, which likely explains why `00000008.jpg` (4,965,752 bytes) is much larger than `cat_again.jpg` (85,046 bytes). This was not compared byte by byte.
- Scalpel assumes files are stored in one piece, so fragmented files may carve badly.
- Only two of the 17 carved pictures were opened on screen. The rest were checked with `file`, `xxd` and `identify`.


## Problems encountered

- A pasted URL split over two lines on the first download attempt. Repeated with the full address, and the folder was rebuilt for a clean session.
- A `dpkg` error from a conflicting `libtsk` file (Autopsy's `sleuthkit-java`). Fixed with `apt --fix-broken` and a reinstall.
- `binwalk -e` warned that some files failed to extract. The needed image was still extracted.
- `cp` failed with "missing destination file operand" until `submission/` was added to the command.
