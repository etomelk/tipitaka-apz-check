# text-apz, Apadāna (kn-ap, eight files): 27 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 610 entries of the eight files `public/static/text-apz/kn-ap.json`, `kn-ap-1-5`, `kn-ap-1-19`,
`kn-ap-1-33`, `kn-ap-1-41`, `kn-ap-1-45`, `kn-ap-1-53` and `kn-ap-2` (68, 76, 43, 64, 60, 108, 85 and 106): the entries
in which under 90% of the words are de Zoysa's (as archived), together with the entries a comparison with the archived
de Zoysa lists as duplicated, long, moved, with words dropped or with Pāli words, and without the entries flagged `ai`.
Each was read against its BJT Pāli entry (in `kn-ap-1-45` and `kn-ap-1-53`, 34 entries that are the stock verse
පටිසම්භිදා චතස්සො … letter for letter in the Pāli and the one stock sentence in the text were set aside by script
after the first twenty had been read one by one). A row is given only where something in the Pāli entry is missing,
wrong or reversed, or where Pāli is left in the text; restatements, loose wording, word choice, the commentary's glosses
in brackets, spelling and style are left alone. Five rows are entries outside that list, found while reading their
neighbours or by a search for the same error: `kn-ap-1-33` 66:5, `kn-ap-1-41` 7:5, `kn-ap-2` 46:11 and 50:11 (and
`kn-ap-1-33` 4:8 and others on the list are de Zoysa's own text, not the model's).

**Attached: `kn-ap-step5_c6c7fa8.tsv`, 27 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| wrong-number | 5 |
| pali-left-in | 4 |
| phrase-missing | 3 |
| wrong-word | 3 |
| clause-wrong | 3 |
| wrong-subject | 2 |
| clause-missing | 2 |
| list-item-missing | 2 |
| moved | 1 |
| negation-reversed | 1 |
| clause-added | 1 |

By file (page:entry, the verse number in brackets):

- `kn-ap` : no rows.
- `kn-ap-1-5`: 12:12 (1288) අට්ඨවීසෙ කප්පසතෙ given as 2,080; 31:8 (1519) හිමවන්තම්හි not translated; 42:12 (1647)
  the second line බුද්ධස්ස … දිපදින්දස්ස තාදිනො not translated; 56:5 (1814) සත්තා’සුං පදවික්කමා, the seven strides
  given to “beings”.
- `kn-ap-1-19`: 39:16 (2571) එකනවුතෙ given as ninety-fourth; 58:11 (2755) සීමාය not translated.
- `kn-ap-1-33`: 4:8 (2881) සතිමා given as “ගතිමත්” a second time; 29:9 a closing sentence half in Pāli; 38:5 (summary
  verse) එකූනසට්ඨිකා given as sixty-one; 62:12 (3607) the speaker's walking about given to Keṇiya; 66:4 (3655) two
  benefits not translated, and the next verse's last clause standing here; 66:5 (3656) that clause moved to its own
  verse; 66:10 (3661) a Pāli line left in beside its translation; 79:13 (3830) නානාදිජ given as beasts.
- `kn-ap-1-41`: 3:5 (3932), 5:4 (3959), 7:5 (3988): the Pāli has the stock verse with සබ්බාසවා පරික්ඛීණා, the text
  the other stock verse's elephant line; 15:6 (4100) the particle “අථො” left in.
- `kn-ap-1-45`: 39:1 (5167) මා වො පමත්තා අහුවත්ථ not translated; 54:1 (summary verse) 109 verses given as “a hundred
  and one, and nine more”, and “අථ” left in the list of names; 56:12 (5391) පටිසම්භිදා given as “ප්‍රතිපදා”.
- `kn-ap-1-53`: 9:0 (5638) දයාසයො given as “without compassion”, and two words of the list not translated; 16:1 a
  closing sentence half in Pāli; 46:11 (6118) සතසහස්සම්හි කප්පෙ given as the thousandth aeon.
- `kn-ap-2`: 4:1 (42) the elephant line added to a verse whose Pāli, written out in full, does not have it; 46:11
  (561) and 50:11 (612) සුධම්මා, the sixth of the seven sisters, left out (the same verse is complete at 447, 657 and
  708).

**One question, not a row.** The stock sentence for ස්වාගතං වත මෙ ආසි … තිස්සො විජ්ජා අනුප්පත්තා in `kn-ap-1-45`,
`kn-ap-1-53` (and once in `kn-ap-2`), “ඒකාන්තයෙන් බුද්ධශ්‍රේෂ්ඨයන් වහන්සේගේ සමීපයට මාගේ පැමිණීමක් විය. පමුණුවන ලද
ත්‍රිවිද්‍යා ඇත්තෝය.”, about a hundred times, has no word for the “su” of ස්වාගතං (a good coming) and a clumsy second
sentence. It is de Zoysa's own and was left alone as loose wording; if you want it replaced by the other stock form
(“… මාගේ පැමිණීම ඒකාන්තයෙන් යහපත් විය. ත්‍රිවිද්‍යාවෝ ලබන ලදහ.”), that is a change by script and not a row per entry.

**Unsure: `kn-ap-step5_c6c7fa8_unsure.tsv`**, empty (attached for completeness).
