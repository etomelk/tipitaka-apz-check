# text-apz, Petavatthu (kn-pv): 5 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 65 entries of `public/static/text-apz/kn-pv.json`: the entries in which under 90% of the words are
de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long,
moved, with words dropped or with Pāli words, and without the entries flagged `ai`; and one entry beside them (40:2).
Each was read in full against its BJT Pāli entry. A row is given only where something in the Pāli entry is missing,
wrong or reversed, or where Pāli is left in the text; restatements, loose wording, word choice, the commentary's
glosses in brackets, spelling and style are left alone.

**Attached: `kn-pv-step5_c6c7fa8.tsv`, 5 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| clause-added | 2 |
| pali-left-in | 3 |

- `kn-pv` 40:2 (verse 429), clause-added: the clothes that appear (වත්ථානි උදපජ්ජිසුං) are described in the words of the food of verse 425 (“පවිත්‍රවූ ප්‍රණීතවූ මිහිරිවූ නොයෙක් රසමසවුලෙන් යුක්තවූ”), which this verse does not have; taken out.
- `kn-pv` 40:3 (430), clause-added: the entry opens with “රියනක් පමණ රෙදිකඬේ යම්බඳු විපාකයක් ඇද්ද බලනු මැනවි”, the first line of verse 110 (පාණිමත්තස්ස චොලස්ස විපාකං පස්ස යාදිසං, 11:6), which is not in this verse or this story; taken out.
- `kn-pv` 75:10 (777), 76:3 (785) and 79:7 (818), pali-left-in: the verse's last words ඉදං දුක්ඛං නිගච්ඡසි stand in Pāli; translated “මේ දුකට පැමිණියෙහිද?” (821 has “මෙබඳු දුකට පැමිණියෙමි” for ඉදං දුක්ඛං නිගච්ඡිසං).

**Unsure:** none (`kn-pv-step5_c6c7fa8_unsure.tsv` is empty).
