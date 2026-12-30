# JMdict data used by Tadashumi

This repository contains a modified snapshot of the English edition of [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html),
used by the Japanese dictionary [Tadashumi](https://tadashumi.com). It includes the modifications described in
[CHANGES.md](CHANGES.md). Further changes used by Tadashumi are not included in this release.

## Contents

| File | What it is |
|---|---|
| [`data/JMdict_e_tadashumi.xml.gz`](data/JMdict_e_tadashumi.xml.gz) | The complete English JMdict with our modifications, in JMdict's own XML format |
| [`data/changes.jsonl`](data/changes.jsonl) | Every entry-level modification included in this release, one per line |
| [`data/manifest.json`](data/manifest.json) | Version, counts and SHA-256 values |
| [`CHANGES.md`](CHANGES.md) | A summary of the modifications |
| [`FORMAT.md`](FORMAT.md) | How to read the files |

## Upstream version

Forked from the English edition of JMdict (`JMdict_e`), **created 2026-07-06** by EDRDG.

SHA-256 of the upstream `JMdict_e.gz`:
`343f88789dfece1e4d1b052b4cfaca0d5bd61cb18a9ccc562066f2575d357eed`

## License

JMdict is copyright James William Breen and the Electronic Dictionary Research and Development Group. It is the property of the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/) (EDRDG) and
is used in conformance with the Group's [licence](https://www.edrdg.org/edrdg/licence.html).

The data in this repository, including our modifications, is licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/).
See [LICENSE](LICENSE).

## What is not included

The word senses and definition text written by or for Tadashumi (the "Tadashumi Definitions") are not part of this
repository and are not licensed by it. All rights in them are reserved.

## Contact

TadashumiApp@gmail.com
