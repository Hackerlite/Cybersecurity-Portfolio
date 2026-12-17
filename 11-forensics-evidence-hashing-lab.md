# Forensics Lab F1 - Evidence Integrity with Hashing (17 Dec 2026)

Lab: Kali Linux, a case folder `~/case001` with a simulated evidence file.
Goal: prove that evidence has not changed since collection, detect tampering, and keep a chain-of-custody record.
Tools: `md5sum`, `sha256sum`, `sed`, `touch`, `ls -l`.

## Background - the 4 golden rules of digital forensics

| Rule | Meaning |
|---|---|
| Don't touch the original | Examine a copy (forensic image), never the original |
| Prove nothing changed | Hash the evidence at collection and verify it later |
| Chain of custody | Record who handled the evidence, when and why |
| Order of volatility | Collect what disappears fastest first: RAM -> network -> disk -> backups |

A **hash** is a fixed-length fingerprint of a file's **content**. MD5 (32 hex characters) and SHA-1 (40) are broken;
**SHA-256** (64) is the standard for evidence.

## 1. Collect and seal the evidence

```
echo "Payment of 50000 approved by manager" > evidence.txt
md5sum evidence.txt
ff2332e6be4ac073b8cc9bd4b237980e  evidence.txt
sha256sum evidence.txt > evidence.sha256
b2ab5159243ab2c2c29ba529e00e958b4a7ace5bace8e6e97405709d45b1b61b  evidence.txt
```
Saving the hash to `evidence.sha256` is the digital "sealed evidence bag".

## 2. Working copy

```
cp evidence.txt working_copy.txt
sha256sum evidence.txt working_copy.txt
b2ab5159...d45b1b61b  evidence.txt
b2ab5159...d45b1b61b  working_copy.txt
```
Identical hashes prove the copy is exact, so analysis can be done on the copy.

## 3. Tampering with the copy - avalanche effect

```
sed -i 's/50000/90000/' working_copy.txt
Payment of 90000 approved by manager
b2ab5159...d45b1b61b  evidence.txt
3ff2e252903e02285256c3329ce139aed1a8e3a3cad53b286ebc4f7c1fa5ad5e  working_copy.txt
```
One digit changed, and the **whole hash** changed.

## 4. Verifying the sealed evidence

| Test | Command | Result |
|---|---|---|
| Original untouched | `sha256sum -c evidence.sha256` | `evidence.txt: OK` |
| Original modified (`echo "x" >> evidence.txt`) | `sha256sum -c evidence.sha256` | `FAILED` - "1 computed checksum did NOT match" |

The file size also went from 37 to 39 bytes.

## 5. Metadata does not change the hash

```
touch working_copy.txt                     # new modified time
cp working_copy.txt renamed_file.txt       # new name
sha256sum working_copy.txt renamed_file.txt
3ff2e252...fa5ad5e  working_copy.txt
3ff2e252...fa5ad5e  renamed_file.txt
```
The name and timestamps are **metadata**, stored outside the content, so the hash stayed the same.
- Good: a renamed file (e.g. malware disguised as `invoice.pdf.exe`) can still be identified by its hash.
- Limit: hashing alone does not catch timestamp changes, so metadata must be recorded separately.

## 6. Chain-of-custody record

`custody_log.txt`:

| Time | Action | By | Hash check |
|---|---|---|---|
| 16:02 | Collected, hashed, sealed (evidence.sha256) | Analyst | - |
| 16:05 | Working copy made for examination | Analyst | Match |
| 16:12 | Original modified (test) | Analyst | FAILED - integrity broken |

## 7. Lessons learned

- **Hash at collection, verify before use** - this is how evidence is proven unchanged.
- **Always work on a verified copy**; the original stays sealed.
- **Avalanche effect:** a 1-character change gives a completely different hash, so tampering cannot hide.
- **Hashes cover content only** - names and timestamps need their own record.
- Use **SHA-256**; MD5 and SHA-1 are broken (collisions can be crafted).
- A **chain of custody** answers who, what and when for every hand-off.
- Note device **clock differences** - wrong clocks give wrong timelines.
