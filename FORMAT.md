# Reading the dictionary and change list

All text uses UTF-8 and LF line endings. Treat entry identifiers as integers wide enough for ten digits. The data files are relative to the repository root.

## Dictionary XML

Decompress `data/JMdict_e_tadashumi.xml.gz` with gzip. Read the internal DTD to resolve entity references such as `&n;`. No external declarations are needed. Each `entry` starts with its `ent_seq`. Original entries retain JMdict order. Added and combined entries follow in ascending identifier order. They contain one sense with the union of parts of speech and only the fields and usage labels shared by all senses. The DTD permits zero glosses.

Two part-of-speech entities extend the JMdict declarations.

| Code | Meaning |
| --- | --- |
| `suffix-noun` | noun used as a suffix, directly after a noun, a name or a verb stem |
| `suffix-verb` | verb used as a suffix, directly after a verb stem |

## Change records

Read `data/changes.jsonl` one JSON object per line. Sort order is numeric `ent_seq`, then `type`, then `text`, with sense number and kind breaking ties. Every record contains `ent_seq`, `type`, `kind`, `text`, `sense`, `before`, `after` and `in_xml` in that order. A dash in the table means JSON `null`. The Boolean `in_xml` is true except for `entry_merge`. Merge links are independent of any form changes to those entries.

| Type | Kind | Text | Sense | Before | After |
| --- | --- | --- | --- | --- | --- |
| `entry_add` | — | First form | — | — | Entry summary |
| `entry_combine` | — | First form | — | Source identifiers in ascending order | Entry summary |
| `entry_merge` | — | First form | — | — | Destination identifier |
| `form_add` | Form kind | Form | — | — | Label codes |
| `form_remove` | Form kind | Form | — | Label codes | — |
| `form_order` | Form kind | — | — | Original shared forms | Reordered shared forms |
| `form_tag_add` | Form kind | Form | — | Original codes | Updated codes |
| `form_tag_remove` | Form kind | Form | — | Original codes | Updated codes |
| `sense_pos_add` | — | — | Number | Original parts of speech | Updated parts of speech |
| `sense_misc_add` | — | — | Number | Original usage codes | Updated usage codes |
| `sense_xref_add` | — | — | Number | Original references | Updated references |

The first form is the first writing, or the first reading when there are no writings. Entry summaries are objects with three arrays named `writings`, `readings` and `pos`. Form kind is `kanji` for a writing or `kana` for a reading. Form labels, form orders, source identifiers and sense values are arrays. An empty array means there are no values. Sense numbers start at 1 within the original entry. A replacement has separate removal and addition records. Use the XML for the full form order, restrictions and labels.

## Integrity

Read `data/manifest.json` and compare each value in `files` with the corresponding file's byte length and lowercase SHA-256 digest. Hash the gzip file as stored, before decompression. For example, from the repository root use `sha256sum data/JMdict_e_tadashumi.xml.gz data/changes.jsonl` or PowerShell's `Get-FileHash -Algorithm SHA256 data/JMdict_e_tadashumi.xml.gz,data/changes.jsonl`. The upstream digest covers the original compressed `JMdict_e.gz`.
