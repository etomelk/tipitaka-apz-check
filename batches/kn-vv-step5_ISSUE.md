# text-apz, Vimānavatthu (kn-vv): 7 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 92 entries of `public/static/text-apz/kn-vv.json`: the entries in which under 90% of the words are
de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long,
moved, with words dropped or with Pāli words, and without the entries flagged `ai`. Each was read in full against its
BJT Pāli entry. A row is given only where something in the Pāli entry is missing, wrong or reversed, or where Pāli is
left in the text; restatements, loose wording, word choice, the commentary's glosses in brackets, spelling and style
are left alone. Many of the 92 are the stock verses of question and answer, which are sound in the forms they take
but for the rows below.

**Attached: `kn-vv-step5_c6c7fa8.tsv`, 7 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| clause-added | 2 |
| negation | 1 |
| wrong-person | 2 |
| wrong-word | 2 |

- `kn-vv` 19:4, negation: අනච්ඡරියං ඛො පනෙතං (this is no wonder) is given as “එය පුදුම සහගතය” (it is a wonder): the negation is lost. Nothing else changed.
- `kn-vv` 26:8, wrong-word: සංවිභාගා (sharing, giving a share) is given as “සීලය වෙන් වෙන්ව සිතීමෙන්” (thinking of virtue separately), and සීලෙසු සංවුතා is not said; put as the same verse has it in 13:2 (“සීලයෙහි සංවර”, “හික්මීම හා බෙදා දීම”). The last clause is left as it stands. Nothing else changed.
- `kn-vv` 35:7, wrong-person: භික්ඛූ චහං භික්ඛුනියො ච අද්දසාසිං පන්ථපටිපන්නෙ: I saw monks and nuns who were on the road. The text makes the monks and nuns see with her (“භික්ෂූහුද මමද භික්ෂුණීහුද … භික්ෂූන් දැක්කෙමු”): the wrong subject. Nothing else changed.
- `kn-vv` 53:7, clause-added: After the verse's four lines the text goes on with the translation of another verse (කෙන ත්වං විමලොභාසා අතිරොචසි දෙවතෙ …), which is not in this entry's Pāli nor anywhere in this vimāna (it stands at 7:9, 8:3 and 22:8). Taken out; nothing else changed.
- `kn-vv` 57:0, clause-added: As 53:7: after the verse's four lines the text goes on with the translation of another verse (කෙන ත්වං විමලොභාසා අතිරොචසි දෙවතෙ …), which is not in this entry's Pāli nor in this vimāna. Taken out; nothing else changed.
- `kn-vv` 84:2, wrong-word: The verse's first line here is දෙවිද්ධිපත්තොසි මහානුභාවො (you have attained divine power, you are mighty); the text gives the other form of the verse, පුච්ඡාමි තං දෙවි මහානුභාවෙ (“… දෙවතාවෙනි, ඔබ විචාරමි”). Put in the words 81:11 has for the same line. Nothing else changed.
- `kn-vv` 92:1, wrong-person: සො දෙවපුත්තො (that son of the gods) is given as “ඒ දෙවතාතොමෝ” (that goddess), the wording of the women's vimānas; put as 84:3 and 96:3 have the same verse (“ඒ දිව්‍ය පුත්‍රතෙමේ”). Nothing else changed.

**Unsure:** none (`kn-vv-step5_c6c7fa8_unsure.tsv` is empty).
