# Checksum notes

Checked 16 December 2026 at commit `e479f4b`, as part of an internal check of every checksum list in the public CAIN-42 repositories.

Some checksum lists here name files that are not in this repository, or whose contents differ from the listed checksum. The lists and the files have been left exactly as they were. This note only records the differences.

| | Entries |
|---|---:|
| Entries in all checksum lists | 4,443 |
| Present here, but different from the listed checksum | 1 |
| Not in this repository; identical copy in another public CAIN-42 repository | 21 |
| Not in any public CAIN-42 repository | 15 |

## Files that differ from the listed checksum

Each of these files has only one version in this repository's public history. The difference was therefore already there when the file was first published here.

| List | File | Listed | Published | What was found |
|---|---|---|---|---|
| `bundles/e157-research-organism-2026-11-23/MANIFEST_V1_ORIGINAL.json` | `bundles/e157-research-organism-2026-11-23/verify_e157_offline.py` | `75add7c563dc` | `a3687f5cb6fe` | The listed version is public in [`cain-42-e100-199`](https://github.com/cainstudio/cain-42-e100-199/blob/main/e157/verify_e157_offline.py). |

## Listed files that are not here

Entries with no public copy: 15. Found in the project's private archive: 13. Not found there either: 2. Outside readers cannot check the private archive.

Some lists name withheld source code on purpose, so that its checksum is on record. Others name files that were never uploaded. The lists do not always say which, so this note does not guess.

| List | Copy in another public repository | No public copy |
|---|---:|---:|
| `bundles/e145-mass-scale-research-2026-11-22/baseline_manifest.json` | 9 | 2 |
| `bundles/e157-research-organism-2026-11-23/MANIFEST_V1_ORIGINAL.json` | 9 | 7 |
| `bundles/e163-recursive-generalization-2026-11-24/baseline/E162_RAW_EVIDENCE_MANIFEST.json` | 3 | 0 |
| `bundles/e165-self-improver-breakthrough-2026-11-24/E165_MANIFEST.json` | 0 | 4 |
| `bundles/e184-rsi-compounding-2026-11-24/E184_MANIFEST.json` | 0 | 2 |

Every entry, with its full checksum and the location of any public copy, is in [`CHECKSUM_GAPS.csv`](CHECKSUM_GAPS.csv).

## Limits of this check

It compares checksums only. It does not test whether any result is correct, and archives such as `.zip` files were not opened. The private archive was searched by file name, so a renamed copy could have been missed. It was run by the project itself and is not an external review.
