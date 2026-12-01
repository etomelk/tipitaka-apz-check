# text-apz, Dhammapada (kn-dhp): 1 confirmed error against the Pāli

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the row applies to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 157 entries of `public/static/text-apz/kn-dhp.json`: the verses in which under 90% of the words are
de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long,
moved, with words dropped or with Pāli words, and without the one entry flagged `ai`. Each was read in full against
its BJT Pāli verse, line by line. A row is given only where something in the Pāli entry is missing, wrong or reversed,
or where Pāli is left in the text; restatements, loose wording, word choice, the commentary's glosses in brackets,
spelling and style are left alone. Near-twin verses (44–45, 47–48, 51–52, 127–128, 186–187, 296–301, 356–359) were
compared with each other: none stands under its neighbour's number.

**Attached: `kn-dhp-step5_c6c7fa8.tsv`, 1 row** (`file  page_idx  entry_idx  kind  current_text  proposed_text
pali_excerpt  reason`). `current_text` is the whole entry as it stands at c6c7fa8, copied by script; `proposed_text`
changes only what is wrong.

| kind | rows |
|---|---|
| wrong-number | 1 |

- `kn-dhp` 51:4 (the second verse of the book's summary of vaggas): මග්ගවග්ගෙන වීසති, “with the Magga vagga, twenty”,
  is given as “… යන වර්ග දසයකි” (ten).

The other 156 entries are sound against the Pāli.

**Unsure: none** (`kn-dhp-step5_c6c7fa8_unsure.tsv` has no rows).
