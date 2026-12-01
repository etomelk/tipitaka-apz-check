# text-apz, Theragāthā (kn-thag, kn-thag-11): 48 confirmed errors against the Pāli, 3 unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 270 entries of `public/static/text-apz/kn-thag.json` (131) and `kn-thag-11.json` (139): the entries
in which under 90% of the words are de Zoysa's (as archived), together with the entries a comparison with the archived
de Zoysa lists as duplicated, long, moved, with words dropped or with Pāli words, and without the entries flagged `ai`;
and seven entries beside them (the refrain of Mahāmoggallāna's verses, below). Each was read in full against its BJT
Pāli entry. A row is given only where something in the Pāli entry is missing, wrong or reversed, or where Pāli is left
in the text; restatements, loose wording, word choice, the commentary's glosses in brackets, spelling and style are
left alone.

**Attached: `kn-thag-step5_c6c7fa8.tsv`, 48 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| pali-left-in | 37 |
| negation | 7 |
| wrong-word | 2 |
| wrong-number | 1 |
| clause-missing | 1 |

- `kn-thag`, 37 rows, pali-left-in: the closing sentence of a thera's verse stands as “ඉත්ථං සුදං ආයස්මා … තෙරණුවෝ මේ
  ගාථාව වදාළහ”, its first three words in Pāli (17:3 to 24:14, the Ekakanipāta's vaggas 9–12; 17:11, 19:15 and 20:6 are
  translated). Put “මෙසේ ආයුෂ්මත්”, as the translated lines of the same file have it (6:10, 17:11). It is narration, not
  a name or a quoted formula.
- `kn-thag` 31:8 (verse 164), wrong-number: ඡසහස්සානි සත්තධා stands as “හයදහස් හත්සියයක්” (six thousand seven hundred);
  put “හයදහසක් සත් ආකාරයකින්”.
- `kn-thag-11` 53:0, 53:2, 53:4, 53:6, 53:8, 53:12 and 54:0 (verses 1200, 1202, 1204, 1206, 1208, 1212, 1214),
  negation: the refrain's last line, තාදිසං භික්ඛුමාසජ්ජ කණ්හ දුක්ඛං නිගච්ඡසි (“having attacked such a bhikkhu, Dark
  One, you come to suffering”), stands as “එබඳු භික්ෂුවකට ගටා දුකට පත්නොවන්නේය” (will not come to suffering): a
  negation the verse does not have, in the third person and without the address. Put “මාරය, එබඳු භික්ෂුවකට ගටා දුකට
  පැමිණෙන්නෙහිය”, as text-apz has the same verse in the Māratajjanīya sutta (`mn-1-5` 62:3). These seven are de Zoysa's
  own text and outside the entries listed for reading; they were seen beside 53:9 and 53:11.
- `kn-thag-11` 49:4 and 49:5 (1153, 1154), wrong-word: උඤ්ඡාපත්තාගතෙ රතා stands as “පඤ්චචරියාවෙහි ඇලුනාවූද”
  (delighting in the five conducts); the verse has no “five” (probably a slip for උඤ්ඡාචරියා). Put “පිඬු සිඟීමෙහි
  ඇලුනාවූද”, as the verse before has the same words (49:3).
- `kn-thag-11` 53:11 (1211), clause-missing: Brahmā's question සො’හං අජ්ජ කතං වජ්ජං අහං නිච්චොම්හි සස්සතො (“how could I
  say today ‘I am permanent, eternal’?”; BJT's Sinhala “කෙසේ කියම් දැ”) stands as a statement that the views of
  permanence “arose from living long (but now I have given them up)”, which the verse does not say. Only that sentence
  is replaced.

**Unsure: `kn-thag-step5_c6c7fa8_unsure.tsv`, 3 rows** (attached separately). `kn-thag` 58:12, 58:13 and 58:14 (verses
382–384, Tekicchakāni): the exhortation (අනුස්සර … හොහිසි, “recollect … you will be”) is told as the elder's own past,
with “not oppressed by hunger and thirst”, which the verses do not have. Unsure because all six of the elder's verses
(381–386) are told this way in the first person, a free telling, and the other three were not among the entries read;
it is for you to say whether you want the six rewritten.
