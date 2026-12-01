# text-apz, Itivuttaka (kn-iti): 3 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 280 entries of `public/static/text-apz/kn-iti.json`: the entries in which under 90% of the words are
de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long,
moved, with words dropped or with Pāli words, and without the entries flagged `ai`. Each was read in full against its
BJT Pāli entry. A row is given only where something in the Pāli entry is missing, wrong or reversed, or where Pāli is
left in the text; restatements, loose wording, word choice, the commentary's glosses in brackets, spelling and style
are left alone. Most of the 280 are
the three frame sentences of each sutta (වුත්තං හෙතං භගවතා …, එතමත්ථං භගවා අවොච …, අයම්පි අත්ථො වුත්තො භගවතා …),
which are sound in every form they take; 86 entries are distinct texts.

**Attached: `kn-iti-step5_c6c7fa8.tsv`, 3 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| clause-missing | 1 |
| pali-left-in | 1 |
| wrong-word | 1 |

- `kn-iti` 29:10, clause-missing: The Dukanipāta's summary verse: its first two lines (the ten suttas of the first vagga, ද්වෙ ඉන්ද්රියා … සංවෙජනීයෙන තෙ දස) are not in the text, the total බාවීසති (22) is given as twelve, and විතක්කා as “තථාගත”. The ten added as key words in the manner of 20:10, the count put as 22; the rest kept. (A summary verse: skip if these are left as they stand.)
- `kn-iti` 59:4, pali-left-in: The verse's second line is left in Pāli. Its දෙවදත්තො’ති විස්සුතො is already in the sentence (“දෙව්දත්තෙමේ … ප්‍රසිද්ධවිය”); ජලං’ව යසසා අට්ඨා translated after BJT's reading, in the words vp-cv-5 157:2 has for the same verse (“යසසින් බබළමින්”).
- `kn-iti` 80:2, wrong-word: කුම්මග්ගං (the wrong path) is given as “කුමන්ත්‍රණයට” (a conspiracy); put as “වැරදි මාර්ගයට” (the form kn-snp-3 has). Nothing else changed.

The first row (29:10) is a summary verse (uddāna); it is given because two lines and the count are lost, and can be
skipped if summary verses are left as they stand.

**Unsure:** none (`kn-iti-step5_c6c7fa8_unsure.tsv` is empty).
