# Forensics Lab F4 - Investigating a USB Image with Autopsy on Windows (24 Dec 2026)

Lab: Windows 11, a 100 MB virtual disk (VHD, FAT32) used as a test USB drive, analysed with Autopsy 4.23.1.
Goal: repeat the Kali carving lab with Windows tools, recover deleted files with their names, and verify them by hash.
Tools: Windows Settings (Create VHD), PowerShell `Get-FileHash`, Autopsy.

## 1. Test media and evidence

A fixed-size 100 MB VHD was created and formatted FAT32 as `TESTUSB (T:)`. Two files were added and hashed before deletion:

| File | SHA-256 (before deletion) |
|---|---|
| plan.txt ("Secret plan: transfer 90000 on Friday") | A8516102...31CBD2 |
| holiday.jpg (a Windows wallpaper) | A37491A5...4864F |

Both were deleted with Shift+Delete, and the drive was ejected.

## 2. Tooling issue - FTK Imager blocked

The FTK Imager installer failed (error 1723) on an optional Apple/iTunes component. Windows **Smart App Control** had blocked
an unsigned helper DLL inside it. Smart App Control was left on: once disabled on Windows 11 it cannot be re-enabled
without resetting Windows. The installer also offered to add its folder to the **Windows Defender exclusion list**,
which was declined.

Instead, the VHD file itself was treated as the disk image and sealed:
```
Get-FileHash testusb.vhd -Algorithm SHA256
6383468E02BDCE5F5CD5739F1656D4F770510A153F1B7D3FEDFA7AFB1D8E31E3   (104,858,112 bytes)
```

## 3. Autopsy analysis

New case `case004`, data source "Disk Image or VM File", time zone **Asia/Kolkata**, default ingest modules plus PhotoRec Carver.

**File Views -> Deleted Files -> File System** showed five deleted files:

| Name | Created (IST) | Size | SHA-256 vs. recorded |
|---|---|---|---|
| `_lan.txt` | 02:07:52 | 39 | f9cdb2d9... - **does not match** |
| `_oliday.jpg` | 02:09:01 | 1,602,752 | a37491a5... - **match** |
| `MSIe6f5a.tmp` | 02:14:26 | 0 | - |
| `MSIf6a15.tmp` | 02:15:28 | 0 | - |
| `MSI4b638.tmp` | 02:21:15 | 0 | - |

- **Names were recovered** apart from the first letter: FAT marks a deleted entry by overwriting its first character.
  (Carving in lab 14 recovered no names at all.)
- FAT keeps only the **date** of last access, so access times show 00:00:00.
- `_oliday.jpg`: Modified 2024-04-01, Created 2026-12-24. Not tampering - `Copy-Item` kept the wallpaper's original
  modified date. A timestamp mismatch is a clue to explain, not proof (see lab 13).

## 4. Finding - the evidence was overwritten

The three `MSI*.tmp` files were created at exactly the times the FTK Imager installer was run. Windows Installer used
the attached T: drive for temporary files and then deleted them.

- `_lan.txt` kept its name and size (stored in the directory entry), but its **content was gibberish** in Autopsy's Text view.
- Keyword search in Autopsy and a raw search of the image found **0** occurrences of "Secret plan", "90000" or "Friday".
- Conclusion: the installer's temporary files **reused the space freed by the deleted text file and overwrote it**.

## 5. Evidence integrity

The image SHA-256 was re-checked after the Autopsy analysis: still `6383468E...E31E3`. Autopsy opened the image read-only.

## 6. Lessons learned

- Autopsy recovers deleted files **with names and metadata** on FAT, not just content.
- A **hash match** proved the recovered photo was identical; a **mismatch** exposed the damaged text file.
- **Any activity on a drive after deletion can destroy evidence** - here, a software installer. Seize the drive,
  use a write-blocker, image it immediately and work only on the image.
- Set the **time zone** when adding a data source.
- Don't weaken security controls (Smart App Control, antivirus exclusions) just to install a tool; find another way.
