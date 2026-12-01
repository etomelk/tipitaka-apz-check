# text-apz, Therīgāthā (kn-thig): 3 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 95 entries of `public/static/text-apz/kn-thig.json`: the entries in which under 90% of the words are
de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as duplicated, long,
moved, with words dropped or with Pāli words, and without the entries flagged `ai`. 39 of them are the one-line closing
sentence of a therī's verses. Each was read in full against its BJT Pāli entry. A row is given only where something in
the Pāli entry is missing, wrong or reversed, or where Pāli is left in the text; restatements, loose wording, word
choice, the commentary's glosses in brackets, spelling and style are left alone.

**Attached: `kn-thig-step5_c6c7fa8.tsv`, 3 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| wrong-subject | 1 |
| clause-wrong | 1 |
| negation | 1 |

- 29:11 (verse 261, Ambapālī), wrong-subject: තං ජරාය ඛලිතං තහිං තහිං says that her sweet speech now falters here
  and there through ageing; the text has “දැන් ජරාවෙන් ඒ ඒ තැන දත් වැටුනේය” (teeth fell out here and there), the
  commentary's cause in place of the verse's statement. Put “දැන් ඒ කථාව ජරාවෙන් ඒ ඒ තැන පැකිළෙයි”.
- 32:14 (verse 294, Cāpā), clause-wrong: කොධ නාලාය වච්ඡති is the question “who will live here in Nālā?” (BJT's
  Sinhala “මේ නාලායෙහි කවරෙක් වසන්නේ ද”); the text reads කොධ as anger, “ක්‍රෝධය (මා හා) නාලා ගමට නොඑන්නේය”, and gives
  පක්කමිස්සං (I shall go away) as a past “නික්ම පැවිදිවීමි”. Those two sentences are replaced.
- 33:4 (verse 299, Cāpā), negation: න මං ත්වං බාධයිස්සසි (“you will not trouble me”) stands without its negation,
  “නුඹ මා පෙළන්නෙහිය”, mended by a bracket “(නමුත් මා බැඳිය නොහැක)”. Put “නුඹ මා නොපෙළන්නෙහිය”.

**Unsure: `kn-thig-step5_c6c7fa8_unsure.tsv`**, empty (attached for completeness).
