# Forensics Lab F3 - Recovering Deleted Files (File Carving) (23 Dec 2026)

Lab: Kali Linux, case folder `~/case003`, a 20 MB disk image used as a simulated USB pen drive.
Goal: show that deleted files can be recovered, prove the recovered file is identical, and see what really erases data.
Tools: `dd`, `mkfs.vfat`, `mount`, `sync`, `strings`, `grep`, `foremost`, `sha256sum`.

## Background

Deleting a file removes its **directory entry** (name, size, location), like throwing away a library catalogue card.
The data itself stays on the disk until something overwrites it.
**File carving** scans the raw disk for known file signatures (a JPG starts with `FF D8 FF`) and rebuilds files without the file system.

## 1. Build the "USB" and add evidence

```
dd if=/dev/zero of=usb.img bs=1M count=20
mkfs.vfat usb.img
mount -o loop usb.img /mnt/usb
cp photo.jpg /mnt/usb/holiday.jpg
echo "Secret plan: transfer 90000 on Friday" > /mnt/usb/plan.txt
sha256sum /mnt/usb/holiday.jpg
54465b256f5170408156daad1df553b4f37bb3c1b7c48a347d2c1f566c56090a
```
FAT showed both files as `rwxr-xr-x`: FAT does not store Linux permissions.

## 2. First attempt - nothing to recover

The files were deleted a second after being written, then the image was unmounted. `foremost` found **0 files** and
`grep -c "Secret plan" usb.img` returned **0**. The photo itself was a valid JPG (`ffd8 ffe0 ... JFIF`).

Cause: Linux keeps new writes in memory (page cache) and writes them out a few seconds later. The files were deleted
before that happened, so their data never reached the disk. This is the same reason investigators collect **RAM before disk**.

## 3. Second attempt - with `sync`

```
cp photo.jpg /mnt/usb/holiday.jpg; echo "Secret plan..." > /mnt/usb/plan.txt
sync                      # force the data to disk
rm /mnt/usb/holiday.jpg /mnt/usb/plan.txt
sync; umount /mnt/usb
sha256sum usb.img | tee usb.img.sha256     # seal the evidence before analysis
```
`ls -l /mnt/usb` showed `total 0` - the drive looked empty.

## 4. Recovery

| Check | Command | Result |
|---|---|---|
| Deleted text | `strings usb.img \| grep -i secret` | `Secret plan: transfer 90000 on Friday` |
| Deleted photo | `foremost -t jpg -i usb.img -o recovered2` | `00000120.jpg`, 108366 bytes |
| Same photo? | `sha256sum recovered2/jpg/*.jpg` | `54465b25...6c56090a` - **exact match** |
| Evidence unchanged? | `sha256sum -c usb.img.sha256` | `usb.img: OK` |

The recovered photo lost its name: `00000120` is its position on the disk (sector 120), because the name was only in the
deleted directory entry. Carving recovers content, not names or timestamps.

## 5. What actually erases data

The free space was filled with zeros (`dd if=/dev/zero of=/mnt/usb/wipe`, then removed).
Afterwards `grep -c "Secret plan"` returned **0** and `foremost` recovered **nothing**.

| Action | Recoverable? |
|---|---|
| Delete / empty Recycle Bin | Yes, by carving |
| Quick format | Usually yes - only the file system is reset |
| Overwrite with zeros | No (on a traditional disk or disk image) |

On SSDs and USB flash, wear levelling can leave old copies that a zero-fill misses. Use encryption from day one,
the manufacturer's secure erase, or physical destruction for sensitive drives.

## 6. Lessons learned

- Deleting removes the **name**, not the **data**.
- Carving finds files by **signature**; names and dates are lost.
- A **hash match** proves a recovered file is identical to the original.
- Data can exist in **memory before it reaches the disk** - collect RAM first.
- **Seal the image with a hash** before analysis and verify it afterwards.
- When one tool finds nothing, check the raw data before concluding it is gone.
- Only **overwriting** (or encryption) really protects data on a drive you give away.
