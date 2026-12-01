# text-apz, Udāna (kn-ud): 40 confirmed errors against the Pāli, 2 unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 305 entries of `public/static/text-apz/kn-ud.json`: the entries in which under 90% of the words are
de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long,
moved, with words dropped or with Pāli words, and without the entries flagged `ai`. Each was read in full against its
BJT Pāli entry, clause by clause. A row is given only where something in the Pāli entry is missing, wrong or reversed,
or where Pāli is left in the text; restatements, loose wording, word choice, the commentary's glosses in brackets,
spelling and style are left alone. Two rows (9:13, 29:3) are entries outside that list, seen beside a listed twin entry
with the same omission.

**Attached: `kn-ud-step5_c6c7fa8.tsv`, 40 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text
pali_excerpt  reason`). `current_text` is the whole entry as it stands at c6c7fa8, copied by script; `proposed_text`
changes only what is wrong.

| kind | rows |
|---|---|
| clause-missing | 16 |
| list-item-missing | 7 |
| pali-left-in | 5 |
| negation | 4 |
| wrong-word | 4 |
| phrase-missing | 3 |
| wrong-subject | 1 |

Many of the `clause-missing` rows are of one kind: BJT's Pāli writes a repeated passage out and the text gives “...” or
“... (පෙර පරිදිම) ...” for it (mostly in sutta 5.5, the ocean's eight qualities, and in the monks' reports of what the
sutta has just told). Each is written out by script in the words the text itself has for the same passage nearby, so
no new wording comes in. If such rows are not wanted, they can be told by their reason, which names the “...”.

The rows, one line each (the same reason as in the file):

- `kn-ud` 1:2, phrase-missing: The place, උරුවෙලායං (at Uruvelā), is not in the text; added as the file has it in 31:5 (“උරුවෙලාවෙහි නෙරඤ්ජරා ගංතෙර”). Nothing else changed.
- `kn-ud` 1:8, phrase-missing: The place, උරුවෙලායං (at Uruvelā), is not in the text; added as the file has it in 31:5 (“උරුවෙලාවෙහි නෙරඤ්ජරා ගංතෙර”). Nothing else changed.
- `kn-ud` 2:5, phrase-missing: The place, උරුවෙලායං (at Uruvelā), is not in the text; added as the file has it in 31:5 (“උරුවෙලාවෙහි නෙරඤ්ජරා ගංතෙර”). Nothing else changed.
- `kn-ud` 3:5, pali-left-in: The entry gives the Pāli verse and then its translation in brackets. The Pāli and the brackets are taken out, the translation kept; nothing else changed.
- `kn-ud` 9:13, list-item-missing: The Pāli lists eight things; the last, මහානුභාවතරො (of greater power), is not in the text. Added in the file's own wording (“මහත් ආනුභාව ඇත්තේ”). (Not on the step-5 reading list; seen while wording 10:0, which has the same omission.)
- `kn-ud` 10:0, clause-missing: Two things of the Pāli are not in the text: උපට්ඨානසාලායං (in the attendance hall; “උපස්ථාන ශාලාවෙහි” as in 9:12) and the eighth item of the list, මහානුභාවතරො. Nothing else changed.
- `kn-ud` 12:11, clause-missing: The wanderer's second answer stands without its sentence දුතියම්පි ඛො සො පරිබ්බාජකො තං පරිබ්බාජිකං එතදවොච; added in the entry's own words. Nothing else changed.
- `kn-ud` 14:5, pali-left-in: The opening එවං මෙ සුතං is left in Pāli (“එවම්මෙ සුතං”); translated as everywhere else in the file. Nothing else changed.
- `kn-ud` 17:10, pali-left-in: The opening එවං මෙ සුතං is left in Pāli (“එවම්මෙ සුතං”); translated as everywhere else in the file. Nothing else changed.
- `kn-ud` 18:5, pali-left-in: The opening එවං මෙ සුතං is left in Pāli (“එවම්මෙ සුතං”); translated as everywhere else in the file. Nothing else changed.
- `kn-ud` 23:5, negation: පටිසම්මොදමානා: the visiting monks were exchanging greetings with the resident monks; the text negates it (“සතුටු නොවන්නාහු”, not being glad with them). BJT's Sinhala: “පිළිසඳර විසින් සතුටු වෙමින්”. Only the negation is taken out, with the entry's own verb (25:4 has “සතුටුවනසේක්වා” for පටිසම්මොදතු).
- `kn-ud` 23:6, negation: පටිසම්මොදමානා: the visiting monks were exchanging greetings with the resident monks; the text negates it (“සතුටු නොවන්නාහු”, not being glad with them). BJT's Sinhala: “පිළිසඳර විසින් සතුටු වෙමින්”. Only the negation is taken out, with the entry's own verb (25:4 has “සතුටුවනසේක්වා” for පටිසම්මොදතු).
- `kn-ud` 24:0, negation: පටිසම්මොදමානා: the visiting monks were exchanging greetings with the resident monks; the text negates it (“සතුටු නොවන්නාහු”, not being glad with them). BJT's Sinhala: “පිළිසඳර විසින් සතුටු වෙමින්”. Only the negation is taken out, with the entry's own verb (25:4 has “සතුටුවනසේක්වා” for පටිසම්මොදතු).
- `kn-ud` 29:3, list-item-missing: The first list has five senses in the Pāli; smell (ඝානෙන ගන්ධෙ ඝායිතුං) is not in the text, though the second list of the same entry has it. Added in that sentence's words. (Not on the step-5 reading list; seen while wording 29:5.)
- `kn-ud` 29:5, clause-missing: The Pāli entry writes the monks' talk out (the five senses, the honour, “let us too be alms-food eaters”, and only then one -පෙ-); the text gives the first clause and “... (විස්තර වශයෙන් පෙර පරිදිමයි) ...”. Written out in the words of 29:3, with the -පෙ- where the Pāli has it. Nothing else changed.
- `kn-ud` 30:7, clause-missing: The Pāli entry writes out all twelve crafts; the text gives the first and the last with “... (පෙර පරිදිමයි) ...” between. Written out in the words of 30:5. Nothing else changed.
- `kn-ud` 34:6, wrong-word: නිබ්බෙධිකාය (penetrating) is given as “නිර්වේදය ඇති කරන්නා වූ” (producing disenchantment, the word the same page uses for නිබ්බිදාය in 34:4). BJT's Sinhala: නිර්වේධභාගික. Worded as text-apz has it elsewhere (“නිර්වේධිකවූ (කෙලෙස් විනිවිදින)”).
- `kn-ud` 35:2, wrong-word: As 34:6: නිබ්බෙධිකාය (penetrating) given as “නිර්වේදය ඇති කරන්නා වූ” (producing disenchantment). BJT's Sinhala: නිර්වේධභාගික.
- `kn-ud` 43:0, clause-missing: The Pāli writes the people's abuse out in full; the text gives its first and last words with “... (පෙර පරිදි)...”. Written out in the words of 42:3 (the same passage), nothing else changed.
- `kn-ud` 44:1, wrong-subject: තුදන්ති … ජනා අසඤ්ඤතා: the unrestrained people pierce (others) with speech; the text has them pierced (“විදිනු ලබත්”). BJT's Sinhala: “බාලජනයෝ වචනයෙන් විදිත්”. Only the passive taken out.
- `kn-ud` 49:8, clause-missing: In the second request the Pāli writes out එකංසං චීවරං කත්වා යෙන භගවා තෙනඤ්ජලිං පණාමෙත්වා; the text has “... (පෙර පරිදිම)...” for it. Written out in the entry's own words for the first and third requests.
- `kn-ud` 51:1, clause-missing: In the repeated statement the five rivers are written out in the Pāli; the text has “...” for them. Written out in the entry's own words.
- `kn-ud` 52:0, clause-missing: The Pāli writes the repeated statement out (the beings and the sizes of their bodies); the text has “... (පෙර පරිදිම)...”. Written out in the entry's own words just before.
- `kn-ud` 53:0, clause-missing: The Pāli writes the person's description out again; the text has “... (පෙර පරිදිම)...”. Written out in the words of the entry before (52:5).
- `kn-ud` 53:1, clause-missing: The Pāli writes the repeated statement out; the text has “... (පෙර පරිදිම)...”. Written out in the entry's own words just before.
- `kn-ud` 54:0, clause-missing: The Pāli writes the repeated statement out (the seven sets); the text has “... (පෙර පරිදිම)...”. Written out in the entry's own words just before.
- `kn-ud` 54:1, list-item-missing: The Pāli writes all five sizes out; the text has “...” for the bodies of three and four hundred yojanas. Written out in the words of 52:0.
- `kn-ud` 55:1, list-item-missing: In the elder's advice the second list has එකභත්තං and බ්රහ්මචරියං but not එකසෙය්යං (sleeping alone), which the first list of the same entry has (“හුදකලාව සයනයකිරීමද”). Added in those words.
- `kn-ud` 55:2, clause-missing: Soṇa's words to the elder are written out in the Pāli; the text has “...” from the first clause to the request. Written out in the entry's own words for the same thought just before; පබ්බාජෙතු මං භන්තෙ, අය්යො මහාකච්චායනො as 56:2 has it.
- `kn-ud` 56:0, list-item-missing: In the elder's advice the second list has එකභත්තං and බ්රහ්මචරියං but not එකසෙය්යං (sleeping alone), which the first list of the same entry has (“හුදකලාව සයනයකිරීමද”). Added in those words.
- `kn-ud` 56:2, clause-missing: The Pāli writes Soṇa's thought out; the text has “...” for නයිදං සුකරං … බ්රහ්මචරියං චරිතුං. Written out in the words of the entry before (56:1).
- `kn-ud` 61:0, negation: In the list of what the disciples will not yet do, පට්ඨපෙස්සන්ති alone is left without its negation (“පිහිටුවන්නාහුද” among “නොපනවන්නාහුද … විවෘත නොකරන්නාහුද”); and the quality යොගක්ඛෙමා is not in the list (worded as sn-5-7 has it in the same passage).
- `kn-ud` 61:1, list-item-missing: The quality යොගක්ඛෙමා is not in the list of the disciples' qualities; added in the words sn-5-7 has for the same passage.
- `kn-ud` 62:7, wrong-word: කච්ඡ (the armpits: grown armpit hair, nails and body hair) is given as “කකුල්” (legs). BJT's Sinhala: “වැඩුණු කිසිලිලොම් ද නියපොතු ද”. Only that word changed.
- `kn-ud` 63:0, wrong-word: කච්ඡ (the armpits: grown armpit hair, nails and body hair) is given as “කකුල්” (legs). BJT's Sinhala: “වැඩුණු කිසිලිලොම් ද නියපොතු ද”. Only that word changed.
- `kn-ud` 64:2, pali-left-in: The opening එවං මෙ සුතං: එකං සමයං is left in Pāli; translated as in the other suttas of the file (68:12). Nothing else changed.
- `kn-ud` 65:5, list-item-missing: The brahmins of නානාතිත්ථියා සමණබ්රාහ්මණ පරිබ්බාජකා are not in the list (sectarians, recluses, wanderers only); added in the word 67:2 and 68:6 have for the same list.
- `kn-ud` 70:3, clause-missing: After the -පෙ- the Pāli writes the closing sentence out (quarrelling, disputing, piercing each other with verbal daggers, both halves of the saying); the text has only “‘ධර්මය එබඳුය, ධර්මය මෙබඳු නොවෙයි’ කියා ඩබර කරති”. Replaced by script with the text's own sentence for the same Pāli in 70:1.
- `kn-ud` 71:8, clause-missing: The Pāli writes the monks' report out in full; the text gives “...” for the quarrel and the blows with hands, clods, sticks and knives. Written out by script in the text's own words for the same Pāli in 71:7 (the rule of an-7-2 page 33).
- `kn-ud` 79:5, clause-missing: The verse line භබ්බරූපො’ව දිස්සති (it looks as if it were capable) is not translated; added after the first clause, following BJT's reading (“හේතු සම්පන්නයක්හු මෙන් දක්නා ලැබේ”). Nothing else changed.

**Unsure: `kn-ud-step5_c6c7fa8_unsure.tsv`, 2 rows** (doubt about the reading; attached separately):

- `kn-ud` 17:3, wrong-word: BJT's Pāli reads ලොහිතකුම්භියං (a pot of blood; BJT's Sinhala “ලේසැළියෙක”); the text has “ලොහෝ සැළියක” (a metal pot), which is the variant BJT's footnote gives from the Burmese edition (ලොභකුම්භියා). Unsure whether a rendering of the variant counts as an error.
- `kn-ud` 43:5, negation: සපන්ති (they swear) is given as “(තමන් කළා නම් බොරුවට) නොදිවුරත්” (they do not swear, falsely, had they done it). BJT's Sinhala has no negation (“ශාප දෙත්”). Doubt: the bracketed gloss may be meant to carry the sense (they would not swear falsely).
