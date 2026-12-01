# text-apz, Suttanipāta (kn-snp, five files): 23 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 251 entries of `public/static/text-apz/kn-snp.json` (89), `kn-snp-2.json` (21), `kn-snp-3.json`
(122), `kn-snp-4.json` (10) and `kn-snp-5.json` (9): the entries in which under 90% of the words are de Zoysa's (as
archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long, moved, with
words dropped or with Pāli words, and without the entries flagged `ai`. Each was read in full against its BJT Pāli
entry. A row is given only where something in the Pāli entry is missing, wrong or reversed, or where Pāli is left in
the text; restatements, loose wording, word choice, the commentary's glosses in brackets, spelling and style are left
alone. Two rows are for entries outside that list, each beside a listed one: `kn-snp-3` 37:5 (the twin of 37:6) and
`kn-snp-5` 14:3 (it holds the line missing from 14:2).

**Attached: `kn-snp-step5_c6c7fa8.tsv`, 23 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| belongs-to-another-entry | 1 |
| clause-missing | 3 |
| negation | 1 |
| pali-left-in | 11 |
| phrase-missing | 1 |
| wrong-number | 1 |
| wrong-person | 1 |
| wrong-word | 4 |

- `kn-snp` 6:1, negation: දුස්සඞ්ගහා (hard to support, hard to please) is given as “සංග්‍රහකොට හැක්කේය” (can be supported): the sense is reversed. Put as “සංග්‍රහ කිරීමට අපහසුය”; nothing else changed.
- `kn-snp` 23:4, wrong-word: මුසා ච සො න භණති (he does not speak falsely) is given as “නපුරු බස් නොකියන්නේය” (does not speak bad words); the question in 23:3 has “මුසාව නොකියාද”, and the harsh speech is the next clause. Put in the question's word; nothing else changed.
- `kn-snp-2` 6:4, pali-left-in: Maṅgala sutta, verse 261: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 6:5, pali-left-in: Maṅgala sutta, verse 262: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 6:6, pali-left-in: Maṅgala sutta, verse 263: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 6:7, pali-left-in: Maṅgala sutta, verse 264: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 6:8, pali-left-in: Maṅgala sutta, verse 265: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 6:9, pali-left-in: Maṅgala sutta, verse 266: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 6:10, pali-left-in: Maṅgala sutta, verse 267: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 7:0, pali-left-in: Maṅgala sutta, verse 268: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 7:1, pali-left-in: Maṅgala sutta, verse 269: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-2` 7:2, pali-left-in: Maṅgala sutta, verse 270: the refrain එතං මඞ්ගලමුත්තමං stands in Pāli with its translation in brackets after it; the Pāli and the brackets taken out, the translation kept. Nothing else changed.
- `kn-snp-3` 10:7, clause-missing: The opening sentence අථ ඛො සුන්දරිකභාරද්වාජො බ්රාහ්මණො භගවන්තං එතදවොච is not translated: the entry begins with the brahmin's words. Added in the words 14:6 has for the same formula; the closing quotation mark moved to the end of his words, so that the narrator's sentences (he received the going forth … became one of the arahants) no longer stand inside his speech. Nothing else changed.
- `kn-snp-3` 15:3, clause-missing: In Sabhiya's reflection the Pāli writes the clause out again (අසම්පායන්තා කොපඤ්ච දොසඤ්ච අප්පච්චයඤ්ච පාතුකරොන්ති); the text passes from “පිළිතුරු නොදෙන්නාහු” to “මගෙන්ම අසත්”. Added by script in the entry's own words for the same clause a few lines above. Nothing else changed.
- `kn-snp-3` 16:0, wrong-person: අපි ච මඤ්ඤෙවෙත්ථ පටිපුච්ඡන්ති (they question me in return; the same clause as in 15:3, “මගෙන්ම අසත්”) is given as “නැවත අන් කෙනෙකුගෙන් අසත්ද” (do they ask someone else): the wrong person. Put in 15:3's words; nothing else changed.
- `kn-snp-3` 37:5, wrong-word: Verse 642: අනාගාරො පරිබ්බජෙ (goes forth homeless) is given as “පිරිනිවියේද” (attained final Nibbāna), and කාමභවපරික්ඛීණං as “තණ්හාවද භවයද ක්ෂය කළේ”, the next verse's words (643, තණ්හාභව-). Put as the same verse has it in kn-dhp 50:1 (“මහණවේද”, “කාමයන් හා භවයන්”). Outside the reading list (de Zoysa's own text), beside its twin 37:6.
- `kn-snp-3` 37:6, wrong-word: Verse 643: අනාගාරො පරිබ්බජෙ (goes forth homeless) is given as “පිරිනිවියේද” (attained final Nibbāna). Put as the same verse has it in kn-dhp 50:2 (“මහණවේද”); nothing else changed.
- `kn-snp-3` 42:3, phrase-missing: The line සබ්බස්සාපි සහාපි අත්තනා (the loss of everything, oneself included) is not translated. Added in the words the same verse has in an-10-2 71:0 (“තමාත් සමග සියල්ලම පිරිහීම”) and sn-1-3 70:7; nothing else changed.
- `kn-snp-3` 42:4, wrong-number: ඡත්තිංසති පඤ්ච ච අබ්බුදානි: the five abbudas are given as “පන් දහසක්” (five thousand), a number the Pāli does not have, and the thirty-six is put with the abbudas. Put as the same verse has it in sn-1-3 70:8 and an-10-2 71:1 (a hundred thousand nirabbudas and thirty-six more, and five abbudas); nothing else changed.
- `kn-snp-3` 58:1, clause-missing: In this last round the Pāli writes the question out in full (සම්මා ද්වයතානුපස්සනාති, ඉති චෙ භික්ඛවෙ පුච්ඡිතාරො අස්සු, සියාතිස්සු වචනීයා), with no -පෙ-; the text abbreviates it with “...පෙ...”. Written out in the words 52:3 has for the same sentence. Nothing else changed.
- `kn-snp-4` 17:9, wrong-word: යක්ඛස්ස සුද්ධිං (the being's purity) is given as “සත්වයාගේ ශ්‍රේෂ්ඨ භූමිය” (the being's highest ground); the answering verse 880 (17:11) has “සත්වයාගේ ශ්‍රේෂ්ඨ ශුද්ධිය” for the same words, and that word is used. Nothing else changed.
- `kn-snp-5` 14:2, pali-left-in: The verse's last line නාහං තත්ථ අභිරමිං stands in Pāli; its translation “මම එහි සතුටු නොවීමි.” stands at the head of the next entry (14:3, verse 1090). Put here in those words (the row for 14:3 takes it out there). Nothing else changed.
- `kn-snp-5` 14:3, belongs-to-another-entry: The entry opens with “මම එහි සතුටු නොවීමි.”, the translation of නාහං තත්ථ අභිරමිං, the last line of verse 1089 (14:2), which is not in this verse's Pāli; taken out here and put in 14:2 by its own row. Nothing else changed.

Ten of the rows (`kn-snp-2` 6:4–7:2) are one case: the Maṅgala sutta's refrain stands in Pāli with its translation in
brackets after it; the Pāli and the brackets are taken out and the translation kept.

**Not given as rows, said once:** the suttas' closing lines stand in Pāli throughout the five files
(“මඞ්ගලසුත්තං නිට්ඨිතං.” and the like, 59 centred lines): sutta names in headings, left as they stand. The speaker
marks in brackets inside verse lines ((ඉති මාඝො මාණවො), (ඉති මාගන්දියො), (ඉච්චායස්මා හෙමකො)) are mostly not rendered;
no row is given for them.

**Unsure:** none (`kn-snp-step5_c6c7fa8_unsure.tsv` is empty).
