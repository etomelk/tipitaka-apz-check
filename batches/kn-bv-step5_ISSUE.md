# text-apz, Buddhavaṃsa (kn-bv): 2 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 107 entries of `public/static/text-apz/kn-bv.json`: the entries in which under 90% of the words are
de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long,
moved, with words dropped or with Pāli words, and without the entries flagged `ai`. About sixty of them are the four
stock verses of each Buddha's prophecy (අහු කපිලව්හයා රම්මා … බුජ්ඣිස්සති මහායසො), which de Zoysa abbreviates and
text-apz writes out; each was read against its own Pāli entry. A row is given only where something in the Pāli entry is
missing, wrong or reversed, or where Pāli is left in the text; restatements, loose wording, word choice, the
commentary's glosses in brackets, spelling and style are left alone.

**Attached: `kn-bv-step5_c6c7fa8.tsv`, 2 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| wrong-subject | 1 |
| line-missing | 1 |

- 14:11 (Sumedha, verse 68), wrong-subject: අනාසවා වීතරාගා සන්තචිත්තා සමාහිතා are plural nominatives, said of the two
  chief women disciples of verse 67 (as of the two chief disciples in verse 66); the text joins them to තස්ස භගවතො,
  as qualities of the Blessed One whose tree is named, and has no word for වීතරාගා. Made a sentence of its own.
- 99:10 (Vessabhū, verse 10), line-missing: the verse has three lines; the second,
  නිමන්තෙත්වා මහාවීරං දානං දත්වා මහාරහං, is not translated. “මහාවීරවූ බුදුරදුන්ට ආරාධනා කොට, ඉතා අගනා දානයක් දී,”
  added.

**Unsure: `kn-bv-step5_c6c7fa8_unsure.tsv`**, empty (attached for completeness).
