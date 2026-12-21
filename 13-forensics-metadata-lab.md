# Forensics Lab F2 - File Metadata and Timestamps (22 Dec 2026)

Lab: Kali Linux, case folder `~/case002`, with files created for the exercise.
Goal: read file metadata, spot a faked timestamp, and find and remove hidden data in a photo.
Tools: `stat`, `touch`, `timedatectl`, `exiftool`, `sha256sum`.

## 1. Check the clock first

`timedatectl` showed **America/New_York (EST, -0500)**, while the analyst is in India (IST, +0530).
The Kali timestamps are therefore **10.5 hours behind** local time: 21 Dec 15:54 EST is 22 Dec 02:24 IST.
Always record the time zone before building a timeline.

## 2. The four Linux timestamps

| Time | Updated when |
|---|---|
| Access | The file is read (not every read is recorded) |
| Modify | The content changes |
| Change | The content or metadata (permissions, owner, name) changes |
| Birth | The file is created |

## 3. Spotting a faked date (timestomping)

```
echo "Quarterly report" > report.txt
chmod 600 report.txt
touch -d "2020-01-01 09:00" report.txt
```
`ls -l` shows only the faked date: `Jan  1  2020 report.txt`. `stat` shows all four:
```
Access: 2020-01-01 09:00:00.000000000 -0500
Modify: 2020-01-01 09:00:00.000000000 -0500
Change: 2026-12-21 15:54:03.326546655 -0500
 Birth: 2026-12-21 15:53:58.272020654 -0500
```

Red flags:
- The file was "modified" almost seven years **before it was created**.
- The faked times end in `.000000000`; the real ones have natural fractions of a second.

These are clues, not proof: copying or extracting files can also preserve old dates.

## 4. Hidden data in a photo (EXIF)

Test EXIF data (camera, date, GPS of a public landmark) was added to a sample image, then read back:
```
exiftool photo.jpg | grep -Ei "make|model|original|gps"
Make                : Samsung
Camera Model Name   : Galaxy S24
Date/Time Original  : 2026:12:20 18:30:00
GPS Position        : 18 deg 55' 19.20" N, 72 deg 50' 4.92" E
```

| Metadata | Stored | Changes the file hash? |
|---|---|---|
| Name, times, permissions | Outside the file (file system) | No (see lab 11) |
| EXIF | Inside the file | Yes: `54465b25...` became `ef9128f3...` |

EXIF can be written by anyone with one command, so it must be checked against other evidence.

## 5. Removing EXIF, and the leftover backup

`exiftool -all= clean.jpg` removed the camera and GPS data, but `exiftool` keeps a backup by default:

| File | Bytes | Contents |
|---|---|---|
| photo.jpg_original | 108366 | Untouched image |
| photo.jpg | 108710 | With the added EXIF |
| clean.jpg_original | 108710 | Backup of the copy made before cleaning |
| clean.jpg | 108348 | Cleaned |

The backup has the same size as the tagged photo, as it was made before cleaning. For a real clean-up, use
`exiftool -overwrite_original -all= file.jpg`. For an investigator, leftover backups are worth looking for.

## 6. Lessons learned

- `ls -l` shows one time, which is easy to fake. **`stat` shows all four, so compare them.**
- **Note the time zone** of every device before building a timeline.
- File system metadata is outside the hash; **EXIF is inside it**.
- Metadata is a **clue, not proof**.
- Remove EXIF before posting photos, since it can reveal a location.
