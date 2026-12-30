# JMdict with Tadashumi modifications

The 2026-12-29 release is based on the Electronic Dictionary Research and Development Group's English JMdict (`JMdict_e`), created 2026-07-06. The data is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The full dictionary contains 218,542 entries. The 6,071 records in `data/changes.jsonl` cover 4,859 distinct entry identifiers. Each sense record covers one field on one sense. Labels on new forms are part of the form or entry record.

| Change | Count | Description |
| --- | ---: | --- |
| `entry_add` | 767 | An entry supplies forms and grammatical labels for a new word. |
| `entry_combine` | 7 | A new entry combines forms from multiple JMdict entries. |
| `entry_merge` | 700 | The change list points from one entry to another while retaining both in the XML. |
| `form_add` | 2,099 | An entry gains a writing or reading. |
| `form_remove` | 74 | An entry loses a writing or reading. |
| `form_order` | 0 | Shared writings or readings appear in a different order. |
| `form_tag_add` | 5 | An existing writing or reading gains a label. |
| `form_tag_remove` | 0 | An existing writing or reading loses a label. |
| `sense_pos_add` | 2,400 | An existing sense gains one or more parts of speech. |
| `sense_misc_add` | 0 | An existing sense gains one or more usage labels. |
| `sense_xref_add` | 19 | An existing sense gains one or more cross-references. |

The repository's license does not cover Tadashumi's own senses or definition text. This release omits both and keeps JMdict's original English glosses. Added and combined words therefore have no English meaning in this file.
