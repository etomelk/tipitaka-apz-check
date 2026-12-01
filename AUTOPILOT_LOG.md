# Autopilot log

## 2026-11-12 (interactive session, the pilot)

Commit e4db85e. Read all 22 step-1 entries of `dn-1`. Findings: 39:4 pali-left-in (sure); 64:5 clause-missing (unsure);
63:5 clause-added (unsure). Batch `batches/dn-1_e4db85e.tsv` (1 row) and `_unsure.tsv` (2 rows). The other 19 entries are sound.

## 2026-11-12 (autopilot run 1)

Commit e4db85e (unchanged upstream since the pilot). Step 1, `dn-1-3`: all 137 entries read, each in full against its
Pāli; the file is finished in step 1. Batch `batches/dn-1-3_e4db85e.tsv` (5 rows, 0 unsure, nothing refused).

Findings, all sure:
- 12:1 pali-left-in: the entry opens with the Pāli of its own passage (“ඉධ අම්බට්ඨ, භික්ඛු පාණාතිපාතං පහාය... ඉදම්පි’ස්ස හොති
  සීලස්මිං.”) before a complete translation; the Pāli is removed.
- 23:0 wrong-word: ඉදම්පි’ස්ස හොති විජ්ජාය is given as “සීලාදියෙහි වන්නකි”; pages 24–27 of the same file give “විද්‍යාවෙහි”.
- 22:2 wrong-word: the same closing sentence. This entry is not on the step-1 list (it is 90% or more de Zoysa); only
  its closing sentence was read against the Pāli, when checking how the file renders the formula. Take the row out if
  rows from outside the list are not wanted.
- 36:4 clause-missing: සො ධම්මං දෙසෙති is not translated (wording taken from 49:6 of the same file).
- 63:0 clause-missing: the Pāli writes the four groups out; the Sinhala gives “...” for the members of groups 2–4.

Left alone, as the rules say: glosses in brackets (53:6 “(ධර්ම දේශනා කරති)”), dropped single words (සද්ධෙන 42:0, පාණෙහි
40:7), other word choices, and 61:0, where the Sinhala opens with a clause that belongs to the entry before it in the
Pāli (a different cut of the same passage, nothing lost).

Seen in passing, not read, not reported: 20:6 (not on the step-1 list) ends with a sentence that looks like the
Sāmaññaphala's refrain where the Pāli has ඉදම්පි’ස්ස හොති චරණස්මිං; it should come up in step 2 or 3, or be read then.

The add_repo tool named in the task prompt was not available in this session; the repository was already cloned in
the workspace with push access, so the run went ahead.

Left in step 1: 5,091 of 5,250 entries (DN: 754 of 913; next file `dn-1-6`, 212 entries).

## 2026-11-12 (autopilot run 2)

Commit e4db85e (unchanged upstream). Step 1, `dn-1-6`: the first 116 of its 212 entries read (pages 0–26: the Mahāli,
Jāliya and the first half of the Mahāsīhanāda sutta), each in full against its Pāli. The file is not finished, so no
batch file was written; the findings are in `verdicts/dn-1-6.json` (`work.py batch` was tried on them: 5 rows, 1 unsure,
nothing refused, and the trial files removed).

Findings, sure:
- 14:7 wrong-script: the first two letters of අන්නපානයෙන් are Telugu (అన్న). It is the only run of another script
  in the whole of text-apz (counted by script).
- 22:2, 23:4, 23:5 wrong-number: සායතතියකම්පි උදකොරොහන… is given as “දින තුනකට වරක් දියට බැසීමේ” (once in three
  days); it is three times a day, the evening the third. 25:1 of the same file has “සවස තුන්වැනි කොට (දිනකට තුන් වරක්)”;
  the correction uses “සවස තුන්වැනි කොට”.
- 26:5 pali-left-in: “සොතෙන සද්දං සුත්වා -පෙ- … කායෙන ඵොට්ඨබ්බං ඵුසිත්වා -පෙ-” stands in Pāli in the Sinhala; replaced
  by the wording text-apz uses for the same run elsewhere.

Unsure:
- 0:3 clause-missing: සො ධම්මං දෙසෙති has no verb of its own; the Dhamma's qualities are run into “බ්‍රහ්මචර්යාව ගෙන හැර
  දක්වති”. **For the owner:** this is de Zoysa's stock rendering of the formula (at least seven entries of DN and MN 1
  have it in this form), so it is a feature of the translation more than a slip of one entry. Run 1 reported one such
  entry as sure (`dn-1-3` 36:4); consider moving that row to the unsure file, or leaving the formula out altogether.
  From here on the formula is noted once per file as unsure, not per entry.

Left alone: “මුත්‍රාචාර” for මුත්තාචාරො (24:3; also an-4-4 and dn-3, there with the gloss “ආචාරශීලී පැවතුම් නැතිව”): a
habitual spelling, not a slip of one entry, though the word as spelt means something else; single dropped words
(දාරුපත්තික 5:2, සක්යපුත්තො 0:3, විඤ්ඤූ 19:2); CST-style instructions in brackets left out (15:1); passages the Pāli
abbreviates and the Sinhala writes out.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,975 of 5,250 entries (DN: 638 of 913; `dn-1-6` 96 left, starting at page 26).

## 2026-11-13 (autopilot run 3)

Commit e4db85e (unchanged upstream). Step 1, `dn-1-6`: the last 96 of its 212 entries read (pages 27–79: the end of
the Mahāsīhanāda, the Poṭṭhapāda and the Subha sutta), each in full against its Pāli; the file is finished in step 1.
Batch `batches/dn-1-6_e4db85e.tsv` (10 rows: run 2's 5 and this run's 5) and `_unsure.tsv` (1 row, run 2's);
nothing refused.

Findings of this run, all sure:
- 27:3 negation: අප්පහීණෙ is given as “පහකළාවූ”, so the monk sees the *abandoned* hindrances as a debt, a sickness
  and so on; corrected to “පහනොකළාවූ” (38:6 of the same file has “පහනොකළ” for the same sentence).
- 37:3 wrong-word: අබ්යාසෙකසුඛං is given as “අශ්‍රැතවත් (අබ්‍යාසේක) සැපය” (unlearned happiness); corrected to
  “කෙලෙසුන්ගෙන් තෙත් නොවූ”, the wording of mn-1-3 65:2 and mn-1-4 67:3.
- 69:4, 70:1, 71:2 pali-left-in (Subha sutta, first, second and fourth jhāna): the sentence “සො ඉමමෙව කායං …” stands
  in Pāli in the Sinhala, and in 70:1 and 71:2 the next clause (“නාස්ස කිඤ්චි … අප්ඵුටං හොති”) is not translated at
  all. Translated in the wording of 71:0 (the third jhāna of the same sutta). These may be among the entries the
  maintainer is already retranslating; a row applies only while the text still matches.

Left alone: 27:3 addresses “කාශ්‍යපය” where BJT's Pāli entry has ආවුසො (the sutta is spoken to Kassapa; the Pāli entry
seems to carry the address of another sutta); 34:2 has the stock rendering of සො ධම්මං දෙසෙති without a verb of its
own (noted once for this file in run 2, unsure); 44:4–11 give තථාගතො as “සත්ත්වයා” (the commentary's reading);
53:4–5 give ඔළාරිකො / මනොමයො අත්තපටිලාභො as “කාමභවයෙහි / රූපභවයෙහි ආත්ම ලැබීම” (a gloss, while 52:1 says “මනෝමය”);
single dropped words (අරියො 71:2, එවං පස්සතො 79:1); passages abbreviated in the Pāli.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,879 of 5,250 entries (DN: 542 of 913; next file `dn-1-11`, 114 entries).

## 2026-11-13 (autopilot run 4)

Commit e4db85e (unchanged upstream). Step 1, `dn-1-11`: all 114 entries read (the Kevaḍḍha sutta from §38, the
Lohicca sutta, the Tevijja sutta), each in full against its Pāli; the file is finished in step 1. Batch
`batches/dn-1-11_e4db85e.tsv` (5 rows) and `_unsure.tsv` (none); nothing refused.

Findings, all sure, all kind clause-missing:
- 48:4 (Lohicca §76): ආවීභාවං තිරොභාවං (he appears, he vanishes) is not translated; added as “ප්‍රකට බවටද,
  අප්‍රකට බවටද පැමිණෙයි” (the wording of dn-3-5; “ප්‍රකට බවට, මුවහ බවට” is the commonest form but does not stand as a
  sentence here). In the same entry පල්ලඞ්කෙන is “පරෙවි අයුරින් (පළඟින්)” (in the manner of a dove); changed to
  “පළඟින් හිඳගෙනම”, as text-apz has it elsewhere.
- 47:2, 48:1, 49:0, 50:2 (Lohicca §69, 73, 77, 83): after the simile the Pāli writes the passage out in full and the
  Sinhala gives “...” for part of it: in 47:2 the eight qualities of the mind and the whole description of the body, in
  48:1 and 49:0 the eight qualities, in 50:2 the qualities and the kinds of mind between the first and the last two.
  Each is filled with the wording of the entry just before it, copied by script, nothing newly written. Where the
  “...” stands for the Pāli's own -පෙ- it is kept.

**For the owner:** these four rows rest on the rule in `CLAUDE.md` (“where the Pāli writes a passage out and the
Sinhala gives "..." for it, it is [an error]”). They lose a repetition, not a new statement; if the maintainer does
not want such rows, drop them from the batch. 49:2 (§79) has the same “...”, but what it leaves out stands in the
first half of the same entry, so it was left alone.

Left alone: the barber's name, “රොසික” where BJT's Pāli has භෙසිකා (28:5 gives it as “රොසික (භේසික)” at the first
mention, de Zoysa's own note of the two readings; 29:3 ends with “භේසිකය”); “කල්ප විස්සකින් යුත් කල්පයන්” for
සංවට්ටකප්පෙ (19:1, de Zoysa's gloss); the glosses “මිථ්‍යාදෘෂ්ටි නමැති නරාවළ”, “ධර්මදේශනාව නමැති අතින්” (54:4);
“මසුන් රංචුද” in the man's thought where BJT's Pāli entry has no මච්ඡගුම්බා there (54:0); the Pāli formula
“අයමෙව උජුමග්ගො …” kept with its translation in brackets (58:0, 59:2, 60:2, 61:2: a quoted formula); single dropped
words (දක්ඛො 17:0, බලං 29:1, මහින්ද spelt “මහින්ධි” 62:1).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,765 of 5,250 entries (DN: 428 of 913; next file `dn-2`, 79 entries).

## 2026-11-13 (autopilot run 5)

Commit e4db85e (unchanged upstream). Step 1, `dn-2`: all 79 entries read (the Mahāpadāna sutta and the Mahānidāna
sutta), each in full against its Pāli; the file is finished in step 1. Batch `batches/dn-2_e4db85e.tsv` (12 rows) and
`_unsure.tsv` (2 rows); nothing refused.

Findings, sure:
- 6:0 pali-left-in (Mahāpadāna §15, the monks' report): two stretches stand in Pāli, the opening
  (“අච්ඡරියං ආවුසො … සාවකසන්නිපාතතොපි අනුස්සරිස්සති”) and the first question (“කින්නු ඛො ආවුසො … ඉතිපීති?”).
  Translated with the wording text-apz has for the same passage at 4:3 and 5:0 and the list of the entry's own third
  part, put together by script; nothing newly written.
- 21:0 pali-left-in (§61): the answer of the one gone forth (the six “සාධු …”) stands in Pāli; translated in the
  words the same entry uses for the prince's reply.
- 38:2 clause-missing (§122): of the six ways of recollecting, by name and by clan (නාමතොපි, ගොත්තතොපි) are not
  in the Sinhala; added in the entry's own form.
- 39:4, 39:5, 39:6, 39:7, 40:0, 40:1, 40:2, 40:3, 40:4 clause-added (Mahānidāna §3, the nine questions): පුට්ඨෙන සතා
  is given as “ඇසූ කල්හි සතිය පිහිටුවා ගෙන” (when asked, having set up mindfulness). සතා is “being” (by one who is
  asked), not sati; BJT's Sinhala has “විචාරන ලද්දාහු විසින්”. The words are removed and the address ආනන්ද, which
  the Sinhala lacks, stands in their place. One reading, nine rows; the commentary was not at hand in this run, so
  the rows rest on the grammar and on BJT's Sinhala.

Unsure:
- 46:0 (§22): (එත්තාවතා) ඉත්ථත්තං පඤ්ඤාපනාය is not translated; the added words are newly written after BJT's reading.
- 47:2 (§28): the entry opens with a Pāli heading, “නඅත්තපඤ්ඤත්ති”, and gives the number 28 twice (the Pāli entry
  has no heading); not an error of meaning.

Left alone: a stray Pāli “ඛො” in 17:0 (“‘එසේය දේවයන් වහන්සැයි’ ඛො මහණෙනි”); the Pāli sentence kept with its
translation in brackets after it (51:8 “නො හෙතං භන්තෙ”, 53:1 the closing line); “පබ්බජිත නාම නම් සාධුය” in 21:0
(de Zoysa keeps “පබ්බජිත නාම” in 20:3 too); උස්සඞ්ඛපාදො as “උස්ව සිටි විලුම්” (11:8; BJT “බොලට”); එවංගොත්තා
missing from the first list of 6:0 (a single word); “අත්ථි ඉදප්පච්චයා ජරාමරණං” given as “when this condition is
there, is there ageing and death?” (39:4 and the eight after it; the answer still reads rightly).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,686 of 5,250 entries (DN: 349 of 913; next file `dn-2-3`, 46 entries).

## 2026-11-13 (autopilot run 6)

Commit e4db85e (unchanged upstream). Step 1, three files finished: `dn-2-3` (46 entries, the Mahāparinibbāna sutta),
`dn-2-4` (17, the Mahāsudassana, Janavasabha and Mahāgovinda suttas) and `dn-2-7` (30, the Mahāsamaya, Sakkapañha,
Mahāsatipaṭṭhāna and Pāyāsi suttas): 93 entries, each read in full against its Pāli. Batches
`batches/dn-2-3_e4db85e.tsv` (1 row), `dn-2-4_e4db85e.tsv` (no rows), `dn-2-7_e4db85e.tsv` (1 row) and
`dn-2-7_e4db85e_unsure.tsv` (2 rows); nothing refused.

Findings, sure:
- dn-2-3 54:6 pali-left-in (the four places to be seen): the third place stands in Pāli (“මෙහි තථාගතෙන අනුත්තරං
  ධම්මචක්කං පවත්තිතන්ති”); the other three are translated. Replaced with the wording of the same clause in entry 9 of
  the same page, copied by script.
- dn-2-7 0:2 pali-left-in (Mahāsamaya §1): the last sentence stands in Pāli (“අථ ඛො චතුන්නං සුද්ධාවාසකායිකානං
  දෙවතානං එතදහොසි:”). Replaced with text-apz's own wording of the sentence in `sn-1` 23:0 (the Samaya sutta),
  copied by script.

Unsure:
- dn-2-7 50:3 (separation from the dear): ජෙට්ඨා වා කනිට්ඨා වා is missing from the list of relatives; two list
  words, and the added words are newly written.
- dn-2-7 61:5 (Pāyāsi §2): the whole Pāli paragraph stands in the entry with its translation after it in brackets;
  the proposed text is the bracketed translation alone. The translation is sound, so not an error of meaning.

Left alone: the gloss “(සංඝයාගේ මනා පිළිවෙතට ද)” added in brackets to the verse of dn-2-4 35:1; “(බුදු වී අටවැනි
සතියෙහි)” in dn-2-3 33:5; three words for the four of අඛණ්ඩානි අච්ඡිද්දානි අසබලානි අකම්මාසානි (dn-2-3 8:0); “ප්‍රිය”
dropped once in a repeated sentence (dn-2-4 5:6); “ආනන්ද” for “ආනන්දය” (dn-2-3 54:6, 54:7). In dn-2-4 41:2 the BJT
Sinhala shown beside the entry belongs to another of the eight praises; the apz entry agrees with its Pāli.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,593 of 5,250 entries (DN: 256 of 913; next file `dn-3`, 87 entries).

## 2026-11-13 (autopilot run 7)

Commit e4db85e (unchanged upstream). Step 1, one file finished: `dn-3` (87 entries: the Pāthika, Udumbarika,
Cakkavatti and Aggañña suttas), each read in full against its Pāli. Batches `batches/dn-3_e4db85e.tsv` (4 rows) and
`dn-3_e4db85e_unsure.tsv` (2 rows); nothing refused.

Findings, sure:
- 28:3 wrong-number (Udumbarika §1): තිංසමත්තෙහි පරිබ්බාජකසතෙහි, thirty hundred wanderers, is given as three hundred
  (“තුන් සියයක් පමණ”). One word changed (“තුන් දහසක් පමණ”); text-apz has “තුන් දහසක් පමණවූ” for the same words in
  `dn-1-6`, and BJT's Sinhala has තුන් දහසක්.
- 33:5 negation (Udumbarika §8, the ascetic who sorts his food): තං සාපෙක්ඛො පජහති, “gives it up with longing”, is
  given as “අපේක්ෂා රහිතව දුරු කරයි” (without longing), the same words the purified ascetic gets for අනපෙක්ඛො in
  36:3. One word changed (“අපේක්ෂා සහිතව”).
- 61:0 and 61:1 wrong-number (Cakkavatti §18): the life span of 320 years (වීසංතිවස්සසතායුකා: 160, 320, 640) is given
  as 360 (“තුන්සිය හැටක්”) in both entries. Changed to “තුන්සිය විස්සක්” (text-apz writes “එකසිය විස්සක්”,
  “දෙසිය විස්සක්” elsewhere).

Unsure:
- 36:4 (Udumbarika §11): ලාභසක්කාරසිලොකනිකන්තිහෙතු is not in the Sinhala; added in the words of the matching entry
  34:0. One compound, and the quoted thought carries most of its sense.
- 59:0 (Cakkavatti §16): the Pāli writes the application of the hunter simile out in full, the Sinhala gives “...”;
  filled with the entry's own words, copied by script. A repetition inside the entry, nothing of the meaning lost.

Left alone: 26:0 opens with the last sentences of the Pāli entry before it (a different cut of the same passage,
nothing lost) and gives “...” for the gods' gazing at each other, which the entry before it has in full; the going
forth abbreviated with the -පෙ- passage in 26:2; අජ්ඣාසයං not rendered in 29:2 and 30:1 (30:2 has it); භාතු පි භාතරි
(brother to brother) missing from the list of 59:0 (one list item); the list of abstentions given as “ප්‍රාණඝාතයෙන්...”
in 62:0–63:1 where the Pāli repeats it in full; “එවං මෙ සුතං:” kept before its translation in 47:2; ලොකක්ඛායිකං as
“ලොකායත කථාය” (28:4).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,506 of 5,250 entries (DN: 169 of 913; next file `dn-3-5`, 96 entries, then `dn-3-10`, 73: the DN
batch for the owner is due when both are read).

## 2026-11-13 (autopilot run 8)

Commit e4db85e (unchanged upstream). Step 1, one file finished: `dn-3-5` (96 entries: the end of the Sampasādanīya,
the Pāsādika, the Lakkhaṇa, the whole Siṅgāla and the Āṭānāṭiya suttas), each read in full against its Pāli. Batches
`batches/dn-3-5_e4db85e.tsv` (3 rows) and `dn-3-5_e4db85e_unsure.tsv` (2 rows); nothing refused.

Findings, sure:
- 25:1 pali-left-in and 25:2 clause-missing (Pāsādika §16, a pair): the reflection on alms food (ඉති පුරාණඤ්ච වෙදනං
  පටිහඞ්ඛාමි … ඵාසුවිහාරො චාති) stands in Pāli at the end of 25:1; in BJT it is the first sentence of the next Pāli
  entry, 25:2, whose Sinhala does not have it. Removed from 25:1 and added, translated, at the head of 25:2, in the
  words text-apz has for the same formula elsewhere; the closing “’යි කියායි” is newly written.
- 41:5 pali-left-in (Lakkhaṇa §6, the seven convex places): three Pāli sentences stand in the middle of the entry
  (තතො චුතො … සත්තස්ස උස්සදා හොන්ති:). Replaced with text-apz's own wording from the same sutta.

Unsure (Pāli that stands beside its own translation, as dn-2-7 61:5 in run 6):
- 79:2 (Āṭānāṭiya, verse 10): the first verse line stands in Pāli before the translation of the whole verse.
- 82:4 (Āṭānāṭiya §15): the opening Pāli words stand with their translation after them in brackets.

Left alone: in 22:2 (Pāsādika §13) the Sinhala explains ඉදමෙව with the “complete holy life” of the next entry
(de Zoysa's explanation, the next entry has it in its place); 66:3 භයස්ස කිච්චං කරොති is given as “(තමාගේ) කටයුතු
කරගනී” where BJT's Sinhala reads “does his friend's work only when he himself is in danger” (a bracketed gloss, the
Pāli allows both); 71:1 follows BJT's Pāli ඡහි ඨානෙහි in the closing sentence; 87:6 උපට්ඨිතං not rendered and
මහාරාජස්ස යසස්සිනො given twice; 91:4 හිරිනෙත්ති as two names; “සදිශාවෝ” for the six directions (spelling).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,410 of 5,250 entries (DN: 73 of 913; next and last DN file `dn-3-10`, 73 entries: the DN batch for
the owner is due when it is read).

## 2026-11-13 (autopilot run 9)

Commit e4db85e (unchanged upstream). Step 1, one file finished: `dn-3-10` (73 entries: the Saṅgīti and Dasuttara
suttas, mostly the short list entries of the threes to the sixes), each read in full against its Pāli. Batches
`batches/dn-3-10_e4db85e.tsv` (1 row) and `dn-3-10_e4db85e_unsure.tsv` (0 rows); nothing refused.

Finding, sure:
- 9:3 wrong-word (Saṅgīti, the three intoxications): the third, ජීවිතමදො (intoxication with life), is given as
  “ජාති (උසස් ජාතියකය යන) මදය” (pride of high birth). Replaced with “ජීවිත මදය”, which text-apz has for the same
  three in `an-3` and `an-5-2`; BJT's Sinhala reads ජීවිත මදය.

Left alone: 62:2 (Dasuttara, the fours' summary) writes out nine of the ten heads where the Pāli abbreviates with
-පෙ- (අභිඤ්ඤෙය්යා is not among them; an expansion of an abbreviation, the Pāli entry itself does not have it);
71:2 gives උපෙක්ඛා චෙතොවිමුත්ති as “උපෙක්ෂා සමාධිය” (word choice); 27:1 gives සුවිමුත්තං as “බැසගන්නාලදී”, as it
gives විමුච්චති throughout the passage; 8:2 “චිත්තාමය” for චින්තාමය with the right gloss (spelling); the bold Pāli
heads kept before each list, as everywhere in these two suttas; the jhānas and the heavens written out where the
Pāli abbreviates (11:2, 45:2, 31:5).

**The Dīgha Nikāya is finished in step 1** (913 entries read over runs 1–9, all at e4db85e). The batch for the owner
to post: `batches/dn-step1_e4db85e.tsv` (43 rows: 12 pali-left-in, 9 clause-missing, 9 clause-added, 6 wrong-number,
4 wrong-word, 2 negation, 1 wrong-script) and `batches/dn-step1_e4db85e_unsure.tsv` (11 rows), with the issue text
`batches/dn-step1_ISSUE.md`. Built afresh from all eleven verdict files against the current text: nothing refused,
so no entry reported has changed upstream since it was read. This run's kind was first written “wrong-item” and
renamed “wrong-word”, the kind already used for a wrong person or thing.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,337 of 5,250 entries (MN 1,089, SN 1,630, AN 1,618; next file `mn-1`, 75 entries).

## 2026-11-13 (autopilot run 10)

Commit 96aedf5 (upstream has moved on from e4db85e; its last commit is “Word alignments for AN 1-11”). The comparison
was rebuilt; the step lists have the same counts as before. **The Dīgha batch still holds at the new commit:**
`work.py batch dn-step1 …` run against 96aedf5 gave the same 43 rows and 11 unsure, nothing refused, byte for byte the
file of run 9 (so `batches/dn-step1_e4db85e.tsv` can be posted as it is; the copy named for 96aedf5 was not kept).

Step 1, the Majjhima begun: `mn-1` finished (75 entries: the Mūlapariyāya, Sabbāsava, Dhammadāyāda, Bhayabherava,
Anaṅgaṇa, Ākaṅkheyya, Sallekha, Sammādiṭṭhi and Satipaṭṭhāna suttas and the vagga's closing verses) and the first 26
entries of `mn-1-2` (the Cūḷasīhanāda sutta and the opening of the Mahāsīhanāda), 101 entries, each read in full
against its Pāli. Batches `batches/mn-1_96aedf5.tsv` (8 rows) and `mn-1_96aedf5_unsure.tsv` (1 row); nothing refused.

Findings, sure (all in `mn-1`):
- 7:2 wrong-word (Mūlapariyāya §36, the arahant free of delusion): the Pāli abbreviates the series and ends with
  Nibbāna known as Nibbāna; the entry writes the whole series out as one list and says that all of these (water, fire,
  the gods … and Nibbāna) are taken “as Nibbāna”. Replaced with the abbreviated form that page 6 entries 2 and 6 have.
- 57:5, 58:3, 59:1, 59:6 pali-left-in (Sammādiṭṭhi, the closing of the sections on ageing and death, birth, existence
  and clinging): the closing sentences එත්තාවතාපි ඛො ආවුසො … ආගතො ඉමං සද්ධම්මන්ති stand in Pāli. Replaced with
  text-apz's own wording of them, copied by script from page 59 entry 4 (a full stop it lacks there added).
- 58:2, 59:0, 59:5 pali-left-in (the same sutta): the two sentences “from the arising of X the arising of Y, from the
  cessation of X the cessation of Y” stand in Pāli (භවසමුදයා ජාතිසමුදයො. භවනිරොධා ජාතිනිරොධො. and the like).
  Translated with each entry's own terms (“භවසමුදයෙන් ජාතිසමුදය වේ. භවනිරොධයෙන් ජාතිනිරොධය වේ.”): this wording
  is newly written, on the pattern of page 60 entry 2.

Unsure:
- 76:4 wrong-number (the fourth closing verse of the vagga, a compressed verse): “five hundred suttas, another hundred
  and fifty, two expositions and two others” where the Pāli has පඤ්ඤස, fifty: the first fifty and another hundred, a
  hundred and fifty, and two others (BJT's Sinhala reads it so). The proposed wording is newly written.

Left alone: `mn-1` 6:1 and the like give සම්මදඤ්ඤා විමුත්තො as “සසරින් මිදුනාවූ” and අභිජානාති as “හඟියි” (word
choice); 11:2 “මුවණින්” (spelling); 28:1 කංසපාති as “රන් තලියක්”; 20:3–22:1 leave out අකුසලං in “භයභෙරවං
අව්හයන්ති”; 76:5 gives the suttas' names where the verse has key words. `mn-1-2` 0:4 gives the wanderers' quotation
twice, the second time in Pāli with its translation in brackets after it (a quoted formula beside its translation;
nothing is missing).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,236 of 5,250 entries (MN 988 of 1,089; next file `mn-1-2`, 205 of its 231 entries still to read).

## 2026-11-13 (autopilot run 11)

Commit 96aedf5 (unchanged since run 10). The comparison was rebuilt; the step lists have the same counts.

Step 1, the Majjhima: the next 108 entries of `mn-1-2` (pages 6–34: the rest of the Mahāsīhanāda sutta, the
Mahādukkhakkhandha sutta from §7, and the Cūḷadukkhakkhandha sutta to §18), each read in full against its Pāli. The
file is not finished (97 of its 231 entries left), so no batch file was written; the seven findings were test-built
with `work.py batch` (6 rows, 1 unsure, nothing refused) and the test files removed.

Findings, sure (all in `mn-1-2`):
- 8:5 and 9:0 wrong-person (Mahāsīhanāda §16, the recollection of past lives): the quotation is in the first person
  (අමුත්රාසිං … සො තතො චුතො අමුත්ර උදපාදිං; තත්රාපාසිං … ඉධූපපන්නො) and the entries end it “හෙතෙම එතැනින් චුතව …
  උපන්නේය” (he … was born). Changed to “ඒ මම … උපන්නෙමි”; text-apz has the first person in this formula in its 40
  other places.
- 18:3 wrong-word (§47, the great-filth eating): පට්ඨිතගාවො, the pens the cattle have gone out of, is given as the pens
  “where the cattle are” (ගවයන් සිටින). Changed to “ගවයන් පිටත්ව ගිය”.
- 19:3 and 20:2 clause-missing (§50 and §53, the emaciated body): two of the six similes are left out, the gleam of
  water sunk deep in a deep well (the eyes) and the bitter gourd cut unripe and shrivelled by wind and sun (the scalp);
  only what they are said of is given. The two similes are newly written, after text-apz's own rendering of the same
  passage in `mn-2-4` page 46 entry 1.
- 20:1 clause-missing (§52, the rice grain): the sentences “you may think the rice grain was large then; it should not
  be seen so” are left out. Added in the wording page 19 entry 3 has for the jujube (with that entry's straight quotes).

Unsure:
- 17:3 clause-missing (§43, the garments): no item for තිරීටානි (bark garments). The entry has shroud-cloth instead,
  which this Pāli entry lacks but BJT's Sinhala has; it may be meant for තිරීටානි. The item added is newly written
  after BJT's reading.

Left alone: 9:0 opens with a paragraph number “17.” that its Pāli entry (the continuation of §16) does not have (the
kind `number` is skipped); 13:1 and the like give තසිතො as “තැතිගත්” beside “පිපාසිත” (word choice); 22:1 gives the
statement once where the Pāli has it twice; 20:1 writes out the mung-bean and sesame cases the Pāli abbreviates; 34:0
(Cūḷadukkhakkhandha §16) has the three tortures එණෙය්‍යක, බළිසමංසික, කහාපණක that this Pāli entry lacks and BJT's
Sinhala has; 32:2 softens ඛුප්පිපාසාය මීයමානො to “suffering from hunger and thirst”; 33:3 and 26:1 give පක්කට්ඨි
and අභිවග්ග otherwise than BJT (word choice).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,128 of 5,250 entries (MN 880 of 1,089; next file `mn-1-2`, 97 of its 231 entries still to read).

## 2026-11-13 (autopilot run 12)

Commit 96aedf5 (unchanged since run 10). The comparison was rebuilt; the step lists have the same counts.

Step 1, the Majjhima: the last 97 entries of `mn-1-2` (pages 35–77: the end of the Cūḷadukkhakkhandha sutta from §18,
the Anumāna, Cetokhila, Vanapattha, Madhupiṇḍika, Dvedhāvitakka and Vitakkasaṇṭhāna suttas, and the vagga's summary
verse), each read in full against its Pāli. The file is finished in step 1: `batches/mn-1-2_96aedf5.tsv` (8 rows) and
`_unsure.tsv` (1 row), nothing refused.

Findings, sure (both in `mn-1-2`):
- 35:1 wrong-person (Cūḷadukkhakkhandha §19): the summing-up “so, friends Nigaṇṭhas, you do not know …” (ඉති කිර තුම්හෙ
  ආවුසො නිගණ්ඨා න ජානාථ) is still spoken to the Nigaṇṭhas; the entry addresses it to Mahānāma (“මහානාමය, … ඔබලා …
  නොදන්නහුය”). The address is changed to “ඇවැත්නි නිගණ්ඨයෙනි” and the quotation mark the speech needs is opened (the
  entry already closes it).
- 72:0 pali-left-in (Dvedhāvitakka §14, the herd of deer): the first sentence, එවං හි සො භික්ඛවෙ මහාමිගසඞ්ඝො අපරෙන
  සමයෙන අනයව්යසනං තනුත්තං ආපජ්ජෙය්ය, stands in Pāli. Translated on the pattern of the entry's own last sentence; the
  words for අනයව්යසනං තනුත්තං (“විපතටද විනාශයටද අඩුවීමටද”) are newly written.

Unsure: none.

Left alone: 36:3 has “පෑ දවල් පහක්” for “රෑ දවල් පහක්” (a misprint, not a meaning error; the owner may want to
mention it); 40:3 “ලද්ේ” (misprint); 35:1 and 62:0, 65:2, 66:0 shorten a repetition the Pāli writes out (62:0 and
66:0 without “by his wise companions in the holy life”, විඤ්ඤූනං සබ්රහ්මචාරීනං), with or without an abbreviation
mark; 35:1 has no word for මනුස්සෙසු පච්චාජාතා; 35:2 and the like give අධිගච්ඡෙය්ය as “ලබාගත යුතුය”; 60:3 and
60:4 have no word for සදෙවමනුස්සාය; 74:0 gives the three verbs අට්ටීයෙය්ය හරායෙය්ය ජිගුච්ඡෙය්ය as one, and 76:4
two of three; 77:1 gives the suttas' names where the verse has key words.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 4,031 of 5,250 entries (MN 783 of 1,089; next file `mn-1-3`, 39 entries).

## 2026-11-13 (autopilot run 13)

Commit 96aedf5 (unchanged since run 10). The comparison was rebuilt; the step lists have the same counts.

Step 1, the Majjhima: all 39 entries of `mn-1-3` (the Alagaddūpama, Vammika, Rathavinīta, Nivāpa, Ariyapariyesana,
Cūḷahatthipadopama, Mahāhatthipadopama, Mahāsāropama and Cūḷasāropama suttas), all 38 of `mn-1-4` (the two Gosiṅga
suttas, the two Gopālaka suttas, the two Saccaka suttas, the two Taṇhāsaṅkhaya suttas, the two Assapura suttas) and
the first 36 of `mn-1-5` (pages 1–15: the Sāleyyaka and Verañjaka suttas and the Mahāvedalla to §20): 113 entries,
each read in full against its Pāli. `mn-1-3` and `mn-1-4` are finished in step 1: `batches/mn-1-3_96aedf5.tsv`
(8 rows, no unsure) and `batches/mn-1-4_96aedf5.tsv` (no rows), nothing refused.

Findings, sure (all in `mn-1-3`):
- 9:3 pali-left-in (Alagaddūpama §8): the first Pāli sentence of the entry stands before its translation; removed.
- 25:5 clause-missing (Vammika, “blazing by day”): කායෙන වාචාය මනසා is given as body and speech only; “සිතින් හෝ” added.
- 31:1 pali-left-in (Rathavinīta §15): the Pāli word තමෙනං stands at the head of the sentence that translates it; removed.
- 36:0 pali-left-in (Nivāpa, the third herd): two Pāli sentences stand before their translations (“යෙපි තෙ තතියා
  මිගජාතා එවං සමචින්තෙසුං:” and “යන්නූන මයං අමුං නිවාපං … ආසයං කප්පෙය්‍යාම.”); both removed.
- 51:5 clause-missing (Ariyapariyesana §28): of the pair ස්වාකාරෙ ද්වාකාරෙ only the first is translated;
  “අයහපත් ආකාර ඇත්තාවූද” added (the wording of dn-2 27:4). The bracketed [දුවිඤ්ඤාපයෙ] is also not in the
  entry; left as it is, since the Pāli brackets it.
- 52:2 and 52:3 wrong-word (Ariyapariyesana §30–31): මහාජානියො (“has had a great loss”; BJT “මහත් පිරිහීමෙක”) is
  given as “මහා ප්‍රඥාවන්තයෙකි” (a man of great wisdom), of Āḷāra and of Uddaka. Replaced with text-apz's own
  wording of the same sentences in mn-2-4 50:3–4 (“මහාපරිහානියකට පත්විය”). 52:2 is not on the step-1 list (it is
  de Zoysa's text, above 90%); it was read because it is the twin of 52:3 and has the same word.
- 53:0 pali-left-in (Ariyapariyesana, the group of five): the entry opens with “බහුකාරා ඛො මෙ පඤ්චවග්ගියා භික්ඛූ...”
  and the translated thought ends in the Pāli “’න්ති”; the Pāli words removed, the ending written “’යි”.

Unsure: none.

Left alone: `mn-1-3` 25:1 calls the deity (දෙවතා) “බ්‍රහ්මයා”, as de Zoysa does throughout the sutta (24:1, after
the commentary); 26:5 gives කොධූපායාස as “ක්‍රෝධය”; 36:0 does not repeat, inside the second herd's thought, the
recap of the first herd that the Pāli writes out (no abbreviation mark); 52:3 gives two of the three words පණ්ඩිතො
බ්‍යත්තො මෙධාවී; 92:1 and the like are plain. `mn-1-4` 22:0 gives උත්තරං තීරං as “එතෙරවූ”; 41:0 has four of the
five words කාමච්ඡන්දො … කාමපරිළාහො (no කාමපිපාසා) and 82:1 no word for විපුලෙන in the karuṇā and muditā
passages; 80:1 gives මිත්තාමච්චා as “මිත්‍රරාජ්‍යමාත්‍යයෝ” and එහි ත්වං භද්‍රමුඛ in the plural (word choice);
83:5 gives the suttas' names where the verse has key words. `mn-1-5`: nothing to note in the 36 entries read.

The add_repo tool was again not available; the repository was already cloned with push access. GitHub answered 503
(“authorization temporarily unavailable”) for the first minutes of the run, then worked.

Left in step 1: 3,918 of 5,250 entries (MN 670 of 1,089; next file `mn-1-5`, 78 of its 114 entries still to read).

## 2026-11-13 (with the owner: the maintainer's answer to the sample)

The owner sent three sample rows of `dn-1`. The maintainer accepted the sample (39:4 and 64:5; 63:5 left as a
restatement) and added: no restatements, redundancy or loose wording; a row only when something in the Pāli is missing,
wrong or reversed, or Pāli is left in the text; a sure error goes in the main file even if the sense can be pieced
together from nearby text; keep to e4db85e (he holds his other edits to text-apz); post each collection as it
finishes (DN, MN, SN, AN, then the Khuddaka books). `CLAUDE.md` (“Added 2026-11-13”), `AUTOPILOT.md` and
`tools/setup.sh` say so now.

**The commit is pinned** (`data/pin_commit.txt`, read by `tools/setup.sh`): runs 10–13 had followed upstream to
96aedf5. All batches were rebuilt at e4db85e with nothing refused, so the Majjhima entries read at 96aedf5 are the
same text at e4db85e; the batch files are named for e4db85e again.

**The findings of runs 1–13 and what those runs left alone were gone over by the new instruction:**
- Moved from unsure to the main file: dn-1 64:5; dn-2 47:2 (a Pāli heading, the number twice); dn-2-7 50:3 (two list
  members missing); dn-2-7 61:5, dn-3-5 79:2 and 82:4 (Pāli beside its own translation); dn-3 36:4 (a compound
  missing); dn-3 59:0 (“...” where the Pāli writes out; භාතු පි භාතරි added to its list too).
- Dropped: dn-1 63:5 (a restatement).
- New rows from what was left alone: dn-2 17:0 (a stray Pāli “ඛො”), 51:8 and 53:1 (Pāli before its bracketed
  translation); dn-2 6:0 also gets එවංගොත්තා in its first list; dn-3 47:2 (“එවං මෙ සුතං:” before its translation);
  dn-3 62:0, 62:1, 62:2, 63:0, 63:1 (“ප්‍රාණඝාතයෙන්...” where the Pāli writes the abstentions out; filled from 61:2,
  62:2 and 63:0 by script); mn-1-2 0:4 (the wanderers' quotation in Pāli before its bracketed translation); mn-1-2
  62:0 and 66:0 (විඤ්ඤූනං සබ්රහ්මචාරීනං left out, so the esteem is given to the Teacher; wording of 63:0).
- Moved to unsure, to match dn-1-6 0:3: dn-1-3 36:4. Both are de Zoysa's stock rendering of සො ධම්මං දෙසෙති …
  බ්රහ්මචරියං පකාසෙති as one clause, found in many entries: one question for the maintainer, asked in the DN issue
  text, not a row per entry.
- Still unsure (the reading is in doubt): dn-2 46:0, mn-1 76:4, mn-1-2 17:3.
- Still left alone: single dropped words and one of several near-synonyms (mn-1-4 41:0); quoted formulas; glosses;
  loose or shortened renderings with an abbreviation mark (mn-1-2 35:1, 65:2; mn-1-3 36:0); misprints.

**The Dīgha batch, rebuilt:** `batches/dn-step1_e4db85e.tsv`, **59 rows** (20 pali-left-in, 17 clause-missing,
9 clause-added, 6 wrong-number, 4 wrong-word, 2 negation, 1 wrong-script), `dn-step1_e4db85e_unsure.tsv`, 3 rows, and
a new `dn-step1_ISSUE.md`. It replaces the batch of run 9 (43 rows, 11 unsure); post this one.

The maintainer asked that Claude post the issues. Claude has no access to pathnirvana/tipitaka.lk: the owner posts
each collection. The Khuddaka is asked for after AN; `tools/work.py` has no step for it yet.

Left in step 1: 3,918 of 5,250 entries (MN 670 of 1,089; next file `mn-1-5`, 78 of its 114 entries still to read).

## 2026-11-13 (run 14)

Commit e4db85e (pinned). Step 1: the last 78 entries of `mn-1-5` (the Mahāvedalla from §20, the end of the
Cūḷavedalla, the Mahādhammasamādāna, Vīmaṃsaka, Kosambiya, Brahmanimantanika and Māratajjanīya suttas) and all 24 of
`mn-2` (Aṭṭhakanāgara, Sekha, Potaliya, Jīvaka, Kukkuravatika, Abhayarājakumāra, Bahuvedanīya, Apaṇṇaka): 102 entries,
each read in full against its Pāli. Both files are finished: `batches/mn-1-5_e4db85e.tsv` (1 row, none unsure) and
`batches/mn-2_e4db85e.tsv` (no rows), nothing refused.

Confirmed (main file):
- `mn-1-5` 48:0 pali-left-in (Kosambiya §6, the eight ways a mind is overcome): the Pāli verb හොති stands in the
  Sinhala sixteen times (“මැඩුණේ හොති, මැඩුණු සිත් ඇත්තේම හොති”, “යෙදුනේ හොති”). Written “වේ නම්” after ඉදින්
  and “වෙයි” at the end of each sentence, by script; nothing else changed. The form is found in no other entry of
  mn-1 … mn-1-5.

Unsure: none.

Left alone: `mn-1-5` 43:1 opens “4. 4.” (the paragraph number twice; a number, not a meaning error); 43:2 gives
සඞ්කිලිට්ඨා once as “ලාමක” and once as “කෙලෙස් සහිත” (word choice); 46:5 gives අප්පටිවිභත්තභොගී as
“නොබෙදා නොවළඳන්නේ” (a defensible reading); 16:3 puts the body as the subject of ජහන්ති (loose, the answer in 16:4
is the same); 63:10 names the monk of the verse (භික්ඛු) as Mahāmoggallāna. `mn-2`: the entries that write out what
the Pāli abbreviates with -පෙ- (10:2–11:2, 16:1–17:0, 24:1) were read through their expansions; nothing to note.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,816 of 5,250 entries (MN 568 of 1,089; next file `mn-2-2`, 21 entries, then `mn-2-3`, 42).

## 2026-11-13 (run 15)

Commit e4db85e (pinned). Step 1: all 21 entries of `mn-2-2` (Mahārāhulovāda, Cūḷamāluṅkya, Mahāmāluṅkya, Bhaddāli,
Laṭukikopama, Naḷakapāna, Gulissāni, Kīṭāgiri), all 42 of `mn-2-3` (Aggivacchagotta, Mahāvacchagotta, Māgandiya,
Sandaka, Mahāsakuludāyi, Samaṇamaṇḍikā, Cūḷasakuludāyi, Vekhanassa) and the first 40 of `mn-2-4` (Raṭṭhapāla,
Makhādeva, Madhura, Bodhirājakumāra to the meeting with the five monks, 51:8): 103 entries, each read in full against
its Pāli. `mn-2-2` and `mn-2-3` are finished: `batches/mn-2-2_e4db85e.tsv` (2 rows) and `batches/mn-2-3_e4db85e.tsv`
(4 rows), none unsure, nothing refused. `mn-2-4` is not finished, so no batch yet (its three findings were test-built:
nothing refused).

Confirmed (main file):
- `mn-2-2` 32:2 and 33:0 wrong-word (Laṭukikopama): අප්පොස්සුක්කා is given as “උදාසීන නොවී” (“without becoming
  indifferent”), the reverse of the word. Written “උත්සාහ රහිතව”, text-apz's own rendering elsewhere (mn-2-4 48:4,
  mn-3-3 40:4).
- `mn-2-3` 34:2 wrong-number (Sandaka): චත්තාරො අබ්රහ්මචරියවාසා without the four; “වාස සතර” as in 34:1.
- `mn-2-3` 49:5, 50:1, 50:2 pali-left-in (Mahāsakuludāyi, the fifth, seventh and eighth bases of mastery): the sentence
  තානි අභිභුය්ය ජානාමි පස්සාමීති එවංසඤ්ඤී හොති stands in Pāli, and the rest is Pāli with Sinhala endings
  (“බහිද්ධාරූපයන්”, “යම්සේ වා පන”, “ලෝහිතකවූ”, “ඕදාතවූ”). The neighbour 50:0 (the sixth base, the same Pāli with
  yellow) is sound, so the three are proposed whole on its pattern, by script (colour, simile and number changed;
  50:2 keeps its last sentence). These are whole-entry proposals, not small edits: the owner may want to look at them.
- `mn-2-4` 49:4 and 50:0 clause-added (Bodhirājakumāra): the list of beings has “අයහපත් ආකාර ඇත්තාවූද” (ද්වාකාරෙ),
  which BJT's Pāli does not have in these two entries (it has ස්වාකාරෙ සුවිඤ්ඤාපයෙ only; BJT's Sinhala likewise).
  The item is taken out.
- `mn-2-4` 50:3 wrong-word: සත්තාහකාලකතො is “කළුරිය කොට සතක් විය” in both places; written “සතියක් විය”.

Unsure: none.

Left alone: `mn-2-2` 27:3 and 28:0 cut the passage on the one-eyed man at another place than the Pāli entries do
(the simile stands in 28:0; nothing lost, as dn-1-3 61:0); 33:1 leaves out න පරමරූපං throughout (an epithet).
`mn-2-3` 23:3 has no word for සුභාසිතං; 71:2 “උදාන් ඇසුවේය” (a misprint for ඇනුවේය); 75:4, the uddāna, names nine
suttas and says ten (uddāna key words are outside the brief). `mn-2-4` 49:4 also has a bracketed “(විරුද්ධ වූ)”
before පරලොව (a gloss, left); 50:5 ends “රාජකුමාරය, මා දකින ලද්දේය.” where the Pāli sentence runs on into 51:0.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,713 of 5,250 entries (MN 465 of 1,089; next file `mn-2-4`, 73 of its 113 entries still to read).

## 2026-11-13 (run 16)

Commit e4db85e (pinned). Step 1: the last 73 entries of `mn-2-4` (Bodhirājakumāra from the five monks' reply, 52:0;
Aṅgulimāla, Piyajātika, Dhammacetiya, Kaṇṇakatthala and the vagga's uddāna) and all 41 of `mn-2-5` (Brahmāyu, Sela,
Assalāyana, Ghoṭamukha, Caṅkī, Esukārī, Dhanañjāni, Vāseṭṭha, Subha, Saṅgārava): 114 entries, each read in full
against its Pāli. Both files are finished: `batches/mn-2-4_e4db85e.tsv` (13 rows, with the three of run 15) and
`batches/mn-2-5_e4db85e.tsv` (1 row), none unsure, nothing refused.

Confirmed (main file):
- `mn-2-4` 79:2, 79:3, 79:4, 80:0, 80:1 moved (Kaṇṇakatthala, the opening): the Sinhala stands one entry late against
  the Pāli. The Pāli of 79:2 also holds the man's going to the Blessed One and his message, which the Sinhala gives in
  79:3; so the sisters' request (Pāli 79:3) stands in 79:4, the king's visit (Pāli 79:4) in 80:0, and the king's
  account (Pāli 80:0) in 80:1 before that entry's own one sentence (සුඛිනියො හොන්තු …). Proposed by script, no word
  changed: 79:2 = 79:2 + 79:3; 79:3 = 79:4; 79:4 = 80:0; 80:0 = 80:1 without its last sentence; 80:1 = that sentence.
  79:3 is not on the step 1 list (0.94 de Zoysa); it was read in full for this. **The five rows belong together: the
  owner may want to say so in the issue.**
- `mn-2-4` 52:1 wrong-number (Bodhirājakumāra): the Pāli has two monks taught while three go for alms, then three
  taught while two go; the entry has the two cases the other way round (mn-1-3, the same passage, has the Pāli's
  order). The numbers are exchanged; “නොබෝ කලකින්ම” added for න චිරස්සෙව, which the last sentence leaves out.
- `mn-2-4` 65:1 and 65:3 pali-left-in (Piyajātika): “සා” (she) and “ඛිත්තචිත්තව” stand in the Sinhala; written
  “ඕ තොමෝ” and “පෙරළුණු සිත් ඇතිව”, the wording of 65:2 and 65:4. 65:3 is not on the step 1 list (0.96 de Zoysa);
  read in full because it has the same word.
- `mn-2-4` 81:2 clause-missing (Kaṇṇakatthala): after “භගවා ආහ” the Pāli repeats the statement (නත්ථි සො සමණො වා
  බ්රාහ්මණො වා … නෙතං ඨානං විජ්ජතී); the Sinhala leaves it out with no mark. Added in the words of 81:1.
- `mn-2-4` 83:1 wrong-person (Kaṇṇakatthala, Viḍūḍabha's question): the bracket “(ඒ අනාගාමී දෙවියන් විසින්)” makes
  the gods who do not return the ones who remove; in the Pāli the gods with affliction (තෙ දෙවා) would remove those
  without (තෙ දෙවෙ), as the entry's own 84:2 has it. The bracket is written “(ඒ ව්‍යාපාද සහිත දෙවියන් විසින්)”.
- `mn-2-5` 6:1 pali-left-in (Brahmāyu's message): the clause “තිණ්ණං වෙදානං පාරගූ … අනවයො” stands in Pāli.
  Translated in the words of 0:3 (the same clause about the same brahmin), put in the sentence's form; “ලොකායන” and
  “ලක්ෂන” of 0:3 written ලොකායත, ලක්ෂණ.

Unsure: none.

Left alone:
- `mn-2-4` 66:0, 66:4, 66:5, 66:9, 66:14, 67:0, 67:1, 67:4, 67:5, 67:9, 67:10, 67:11 (Piyajātika): the stock list
  සොකපරිදෙවදුක්ඛදොමනස්සුපායාසා is given with four members, no උපායාස (the other entries of the sutta have five).
  One of several near-synonyms in a stock list, left alone as mn-1-4 41:0 was. **A doubt for the owner:** twelve
  entries in a row; if the maintainer wants list members restored, these are a one-word edit each.
- `mn-2-4` 52:0 gives the monks' second and third speeches and the second answer as “එසේම කීවාහ / කීමි” where the
  Pāli writes them out (a shortened repetition); 63:4 has “ඒ එසේමය” twice; 83:3 glosses චාවෙතුං as “(මරවීමට)”;
  65:2 (not on the list) has its words out of order (“දෙයින් උපදනාහුය, ප්‍රිය යන”), a misprint.
- `mn-2-5` 3:1–3:3 (and the other marks of the page) add “මෙයද … මහා පුරුෂ ලක්ෂණයෙකි” after each mark, which the
  Pāli of the Brahmāyu sutta does not have (true of each mark, nothing said wrongly). 18:3, 18:6, 19:2, 20:3, 20:6
  (Assalāyana) give කිඤ්චාපි භවං ගොතමො එවමාහ as a question, “කිසියම් කරුණක් නිසා … කීසේක්ද?”, followed by
  “එසේ වී නමුදු”; 19:6 has it right (“මෙසේ කියන සේක් නමුදු”). A wrong construal of කිඤ්චාපි that leaves the
  sense of the reply standing; not sent. **The owner may want to ask the maintainer whether he wants these five.**
  49:4 gives “...” where the Pāli has a few words and then -පෙ- (both abbreviate); 56:0 and 56:2 have no word for
  සහෙතුකා; 28:2 is hard to follow but has every clause.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,599 of 5,250 entries (MN 351 of 1,089; next file `mn-3`, 48 entries, then `mn-3-2`, 113).

## 2026-11-13 (run 17)

Commit e4db85e (pinned). Step 1: all 48 entries of `mn-3` (Devadaha, Pañcattaya, Sāmagāma, Sunakkhatta,
Gaṇakamoggallāna, Gopakamoggallāna, Mahāpuṇṇama and the vagga's uddāna) and the first 48 of `mn-3-2` (Chabbisodhana,
Sappurisa, Sevitabbāsevitabba to 28:4): 96 entries, each read in full against its Pāli. `mn-3` is finished:
`batches/mn-3_e4db85e.tsv` (3 rows), none unsure, nothing refused. `mn-3-2` is not finished, so no batch yet (its four
findings were test-built: nothing refused).

Confirmed (main file):
- `mn-3` 15:0 clause-missing (Pañcattaya): the first case (රූපිං … සඤ්ඤිං අත්තානං පඤ්ඤාපෙන්ති) breaks off after
  “මරණින් මතු නිත්‍යවූ,” and runs into the second. The missing words “සංඥාවෙන් යුක්තවූ ආත්මය හෝ පණවත්. ඒ” are
  added, in the entry's own words for the next case.
- `mn-3` 58:2 clause-missing (Mahāpuṇṇama, the aggregates): the Pāli writes the definition out for feeling,
  perception and formations; the Sinhala gives “...” for අජ්ඣත්තං වා … සන්තිකෙ වා in all three. Filled by script
  with the entry's own words for form and consciousness.
- `mn-3` 59:1 clause-missing (Mahāpuṇṇama, no identity view): the Pāli writes the four ways out for feeling,
  perception and formations; the Sinhala gives the first way and “...”. Filled by script on the pattern of the
  entry's own sentence for consciousness. (58:2 and 59:1 follow the rule of `CLAUDE.md` and dn-3 59:0, 62:0: “...”
  where the Pāli has no -පෙ-. **They are fill-ins of a repetition, not new sense: the owner may want to look.**)
- `mn-3-2` 6:0 wrong-person (Chabbisodhana): the Blessed One's words to the monks (තස්ස භික්ඛවෙ) open with
  “ඇවැත්නි”; written “මහණෙනි”, as 4:5 has it. The same word opens 5:1 and 6:1, which are not on the step 1 list
  (de Zoysa's own text); a row is given for each with the one-word edit, their openings read against the Pāli, the
  rest of those two entries not read.
- `mn-3-2` 23:4 clause-missing (Sevitabbāsevitabba, the arising of mind): the unwholesome list has greed and ill will
  but no විහෙසා; the wholesome half of the entry has all three. “විහෙසා සහිත වූ” added.

Unsure: none.

Left alone: `mn-3` 10:2 has no word for අබ්යාසෙක (an epithet); 15:0 gives පරිත්තසඤ්ඤිං as “හීන සංඥා”; 60:1 has no
word for අවිද්වා and gives ඨානං … විජ්ජති යං … මඤ්ඤෙය්ය as a plain statement; 59:3, 59:5, 60:13 abbreviate where
the Pāli does. `mn-3-2` 6:0 has the paragraph number “101.” in the middle of the entry and writes out the ear's
section, which the Pāli abbreviates; 18:1 writes out the witness's four answers where BJT's Pāli has two; 28:1 has
“වදාරණ ලදී” in the Blessed One's own mouth (style).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,503 of 5,250 entries (MN 255 of 1,089; next file `mn-3-2`, 65 of its 113 entries still to read,
then `mn-3-3`, 64).

## 2026-11-13 (run 18)

Commit e4db85e (pinned). Step 1: the last 65 entries of `mn-3-2` (Anupada's end, Mahācattārīsaka, Ānāpānasati,
Kāyagatāsati, Saṅkhārupapatti) and the first 40 of `mn-3-3` (Mahāsuññata 9:1, Acchariyabbhuta, Bakkula, Dantabhūmi,
Bhūmija, Anuruddha, Upakkilesa to 42:9): 105 entries, each read in full against its Pāli. `mn-3-2` is finished:
`batches/mn-3-2_e4db85e.tsv` (7 rows, with the four of run 17), none unsure, nothing refused. `mn-3-3` is not
finished, so no batch yet (its two findings were test-built: nothing refused).

Confirmed (main file):
- `mn-3-2` 51:0, 51:1, 51:2 clause-added (Ānāpānasati, the tranquillity, concentration and equanimity factors): each
  entry holds its text three times where the Pāli entry has the passage once (the entry before them, 50:3, abbreviates
  feelings, mind and mental objects with -පෙ-, as the Pāli does; the three copies look like de Zoysa's written-out
  repetitions gathered into one entry). One copy is kept, cut out by script. In 51:0 and 51:2 none of the three copies
  has the clause යස්මිං සමයෙ භික්ඛවෙ … (“මහණෙනි, යම් කලක … ද”), which the neighbouring entries have; it is added
  in the entry's own words. 51:1 is its first copy unchanged. **A new kind of row (a tripled entry): the owner may
  want to look.**
- `mn-3-3` 23:1 pali-left-in, with 24:0 clause-missing (Dantabhūmi, the elephant's training; a pair): the sentence
  තමෙනං හත්ථිදමකො උත්තරිං කාරණං කාරෙති stands in Pāli at its first occurrence; written as the entry itself has it
  two lines on. And the entry ends with the head, ears, tusks, tail and trunk the elephant does not move, which in
  BJT open the next Pāli entry (24:0, across the page break), whose Sinhala lacks them; moved word for word. 24:0 is
  not on the step 1 list (it was read in full for this).

Unsure: none.

Left alone:
- `mn-3-3` 23:1 and 24:0 call the elephant “රජුගේ හස්තියා / රජුගේ ඇතා” four times where BJT's Pāli has ආරඤ්ඤකො
  නාගො (BJT's footnote gives the other reading, රඤ්ඤො නාගො; BJT's Sinhala has ආරණ්‍යකනාග). A recorded variant
  reading, de Zoysa's; not sent. **A doubt for the owner: by "the BJT Pāli decides" these could be rows.**
- `mn-3-2` 51:1 has no word for සුඛිනො; 42:5 gives සෙඛො as “සේඛ ප්‍රතිපදාව” (the footnote's reading); 63:3 keeps
  the -පෙ- before “දීර්ඝායුෂ” as the Pāli has it; 64:3 and 64:4 write out what the Pāli abbreviates.
- `mn-3-3` 31:1 gives යොනි හෙසා as “නුවණින් කරන උත්සාහයක්” (loose); 26:2 and 26:3 write out what the Pāli
  abbreviates; 42:3 addresses the one park keeper as “ඇවැත්නි”.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,398 of 5,250 entries (MN 150 of 1,089; next file `mn-3-3`, 24 of its 64 entries still to read,
then `mn-3-4`, 42, and `mn-3-5`, 84).

## 2026-11-13 (run 19) — the Majjhima's step 1 is finished

Commit e4db85e (pinned). Step 1: the last 24 entries of `mn-3-3` (Upakkilesa's end, Bālapaṇḍita, Devadūta), all 42 of
`mn-3-4` (Bhaddekaratta to Dakkhiṇāvibhaṅga) and all 84 of `mn-3-5` (Anāthapiṇḍikovāda to Indriyabhāvanā): 150
entries, each read in full against its Pāli (more than the usual 100: the entries of `mn-3-5` are short, and
finishing the file finished the Nikāya). The three files' batches are built, nothing refused.

**The Majjhima's batch is ready to post:** `batches/mn-step1_e4db85e.tsv` (69 rows), `mn-step1_e4db85e_unsure.tsv`
(3 rows), issue text `batches/mn-step1_ISSUE.md`. 1,089 entries read in fifteen files.

Confirmed (main file):
- `mn-3-3` 61:0 clause-missing (Devadūta, the first messenger): the infant is described in the Pāli as lying on its
  back in its own urine and excrement (මන්දං උත්තානසෙය්යකං සකෙ මුත්තකරීසෙ පලිපන්නං සෙමානං); the Sinhala has only
  “ළදරුවෙකු” (de Zoysa's archived text abbreviates here). Added in the words text-apz uses for the same Pāli
  elsewhere (mn-2 47:0, an-10-2 99:3); the last three words (“ගැලී වැතිර සිටින”) are newly written. In the same
  row: තථා කරිස්සන්ති (they will do) stands as Yama's “කරන්නෙමි”; written “කරන්නාහුය”, as 61:1 has it.
- `mn-3-4` 64:0 pali-left-in (Dakkhiṇāvibhaṅga): the last sentence, ඉමා ඛො ආනන්ද, චතස්සො දක්ඛිණා විසුද්ධියොති,
  stands in Pāli; written in the words of 63:3.
- `mn-3-5` 24:10 clause-missing (Cūḷarāhulovāda): “එය මාගේය” (එතං මම) is missing from the three; added as 24:4 and
  24:16 have it.
- `mn-3-5` 30:3, 30:4, 31:0 clause-missing (Chachakka): the Pāli writes “… සමනුපස්සති” out for each item; the
  Sinhala names the items with “...” between them and gives the sentence once. Filled by script with the entry's own
  sentence. (The same kind as mn-3 58:2, 59:1 of run 17: **fill-ins of a repetition, not new sense; the issue text
  says he may skip them. The owner may want to look.**)
- `mn-3-5` 31:1, 31:3, 32:0 pali-left-in (Chachakka): “දිට්ඨෙව ධම්මෙ (මේ ආත්මයෙහි ම)”; the Pāli taken out, the
  translation kept, as 31:2 has the same sentence.

Unsure:
- `mn-3-3` 60:6 clause-missing (Devadūta): of the five failings the Sinhala has four; for අසාමඤ්ඤො අබ්රහ්මඤ්ඤො it
  has the one phrase “උතුමන් නොහඳුනන්නෙක” (de Zoysa's), which names neither ascetics nor brahmins. A proposal on the
  pattern of the entry's own words for mother and father. Unsure because the one phrase may be meant to cover both.

Left alone:
- `mn-3-3` 43:8 and 44:0 give the Bodhisatta's “I perceived” with the plural verb of the monks' sentence before it
  (“මම ද … හඳුනා ගනිමු”, “(දකිමු)”); the subject මම is stated, so grammar, not sense. 57:4 opens with a sentence
  the BJT Pāli entry does not have (“ඍද්ධි සතරකින්ද යුක්තවූයේ වෙයි”) and has the paragraph number “259.” in the
  middle; 52:2 has no word for පුබ්බෙ.
- `mn-3-4` 5:0 gives ධම්මියා කථාය as “භද්දෙකරත්ත ධර්ම කථාවක්” (loose); 3:11 writes out what the Pāli abbreviates.
- `mn-3-5` 27:3 is the stock rendering already asked about in the DN issue (ධම්මං … දෙසිස්සාමි … බ්රහ්මචරියං
  පකාසිස්සාමි as “බ්‍රහ්මචර්යාව දේශනා කරන්නෙමි. ප්‍රකාශ කරන්නෙමි”, no “Dhamma” of its own); not multiplied.
  1:6 writes out what the Pāli abbreviates; 31:1–32:0 give අනුසෙති as “වැඩෙයි”.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,248 of 5,250 entries (DN and MN finished; next the Saṃyutta, 1,625 entries, first file `sn-1`, 33).

## 2026-11-13 (run 20) — the Saṃyutta begun

Commit e4db85e (pinned). Step 1: all 33 entries of `sn-1` (Devatā and Devaputta saṃyuttas) and the first 70 of
`sn-1-3` (Kosala saṃyutta to the Māra saṃyutta's daughters, up to 49:4): 103 entries, each read in full against its
Pāli. `sn-1`'s batch is built (`batches/sn-1_e4db85e.tsv`, 3 rows), nothing refused; the four findings of `sn-1-3`
were tried through the batch script (nothing refused) and its batch waits for the file's end.

Confirmed (main file):
- `sn-1` 47:8 pali-left-in (Suriya): “ගාථාහි අජ්ඣභාසි” stands in Pāli at the sentence's end; written “ගාථාවලින්
  වදාළහ”, as the twin sentence of the Candima sutta has it.
- `sn-1` 50:17 clause-missing (Kakudha): මං එකමාසීනං (me, sitting alone) is only “මා”; added in the words of the
  question at 50:15 (“හුදෙකලාව ඉන්නා”).
- `sn-1` 53:8 clause-missing (Siva): the first of the verse's two opening clauses, සබ්භිරෙව සමාසෙථ, is missing;
  the sutta's five other verses have both. Added in their words.
- `sn-1-3` 14:11 wrong-word (Dhītu): සස්සුදෙවා (she who holds her mother-in-law as a deity) is turned round,
  “නැන්දම්මාට දේවතාවියක වැනි වූ”; written “නැන්දම්මා දෙවියක සේ සලකන” (newly written words).
- `sn-1-3` 16:2 pali-left-in (Kalyāṇamitta): the particle ඛො in “මෙසේ ඛො භික්ෂුව”; taken out.
- `sn-1-3` 19:5 wrong-number (Dutiya-aputtaka): සතං සතසහස්සානං, a hundred hundred-thousands, stands as
  “ලක්ෂයකි”; written “සිය ලක්ෂයකි” on the pattern of 18:0 (“අසූ ලක්ෂයකි”).
- `sn-1-3` 49:1 wrong-number (Māradhītu): the hundred of සකිං විජාතවණ්ණසතං is missing; added as 49:3 and 49:5
  have it (“වෙස් සියය බැගින්”).

Unsure: none.

Left alone:
- `sn-1-3` 14:11, the same verse: සෙය්යා පොස is given as “පිරිමියාටත් වඩා උතුම්” (better than a man), the other
  recorded reading (posā); BJT's Sinhala takes පොස as “nourish (her)”. Not sent, as the elephant of `mn-3-3` in
  run 18. **The same doubt for the owner: by "the BJT Pāli decides" this could be a row.**
- `sn-1-3` 49:0 has “...පෙ...” for එකසතං එකසතං (a hundred each), two words the Pāli writes out here and
  abbreviates in the entries after it; the hundred itself is there. 15:3 has no word for the first එකමන්තං නිසීදි.
  18:0 and 19:5 give බිලඞ්ගදුතියං as “මිරිස් හොදි සමග” (BJT: කාඩි) and අතිහරිත්වා ආගච්ඡාමි as “ගෙන එමි” (loose).
- `sn-1` 4:2, `sn-1-3` 26:1, 38:5, 41:0, 44:4 write out what the Pāli abbreviates.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,145 of 5,250 entries (SN 1,522 of 1,625; next file `sn-1-3`, 66 of its 136 entries still to read,
then `sn-1-7`, 41).

## 2026-11-13 (run 21) — `sn-1-3` and `sn-1-7` finished

Commit e4db85e (pinned). Step 1: the last 66 entries of `sn-1-3` (Māra's daughters' end, the Bhikkhunī and Brahma
saṃyuttas, 49:5 to 77:13) and all 41 of `sn-1-7` (Brāhmaṇa, Vaṅgīsa, Vana, Yakkha and Sakka saṃyuttas): 107 entries,
each read in full against its Pāli. Both files' batches are built (`batches/sn-1-3_e4db85e.tsv`, 7 rows;
`batches/sn-1-7_e4db85e.tsv`, no rows), nothing refused.

Confirmed (main file):
- `sn-1-3` 55:16 pali-left-in (Cālā): the verse's last quarter stands in Pāli, “යො මං සච්චෙ නිවෙසයි”, with its
  translation in brackets after it; the Pāli taken out, the translation kept.
- `sn-1-3` 68:9 wrong-word (Pamāda): තයා ච … මයා ච, “than you and than me”, has මයා as an agent (“තොපටත් වඩා මා
  විසින් ද”); written “තොපටත් මටත් වඩා”.
- `sn-1-3` 71:4 clause-missing (Kokālika): of the eight sizes of the boils the jujube fruit (කොලමත්තියො) is missing
  between the jujube stone and the myrobalan; added in the words of the same passage in `an-10-2` (“ඩෙබර ගෙඩි පමණ”).

Unsure: none.

Left alone:
- `sn-1-3` 65:11 ends with a sentence the Pāli does not have, “(එහි) මෙලොව උපදින (සත්වයෝ) නැතැයි කියායි”, after the
  brahmā's view is given in full; read as a restatement of the view (no one comes to this world), so no row. **The
  owner may want to look: if it is read as a second, different view, it is an added clause.**
- `sn-1-3` 72:0 and 72:1 address the one monk (භික්ඛු) as “මහණෙනි”, twelve times in all; number of address only, as
  the park keeper of `mn-3-4` 42:3. 67:3 lacks a closing quotation mark.
- `sn-1-7` 18:0 gives විසූකං as “විශූක දර්ශනයකි” and 18:9 makes the Buddha “ලෝකාධිපතියා” in a garbled clause
  (de Zoysa's wording in both; the verses' other clauses are there); 20:5 reads විස්සං as “මුළු” (all), the other
  recorded reading (BJT: foul); 18:5 has the Pāli word “(කට්ඨහාරකා)” in brackets after its own translation, a gloss,
  not text left untranslated.
- The uddāna verses (51:4, 58:13, 72:8, 77:13; `sn-1-7` 10:5, 22:4, 33:1, 40:7, 49:3, 60:4, 67:14, 71:1, 71:3) are
  key words and stay as they are. `sn-1-3` 49:5, 49:7, 71:2, 71:3 write out what the Pāli abbreviates.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 3,038 of 5,250 entries (SN: `tools/work.py list 1 sn` gives 1,630 entries, 1,420 to read; next file
`sn-2`, 46).

## 2026-11-13 (run 22) — `sn-2`, `sn-2-1-5` and `sn-2-2` finished

Commit e4db85e (pinned). Step 1: all 46 entries of `sn-2` (Nidāna saṃyutta, Buddha and Āhāra vaggas to the
Dasabala vagga and the ñāṇavatthu suttas), all 30 of `sn-2-1-5` (Gahapati vagga to the Abhisamaya saṃyutta) and all
32 of `sn-2-2` (Dhātu, Anamatagga and Kassapa saṃyuttas): 108 entries, each read in full against its Pāli. The three
files' batches are built (`batches/sn-2_e4db85e.tsv`, 3 rows; `batches/sn-2-1-5_e4db85e.tsv`, no rows;
`batches/sn-2-2_e4db85e.tsv`, 2 rows), nothing refused.

Confirmed (main file):
- `sn-2` 15:9 wrong-word (Acela Kassapa): Kassapa's four questions on suffering (සයංකතං දුක්ඛං …) stand as
  “සැප දුක්” (pleasure and pain, the next sutta's wording); entries 3–6 of the page and the rest of the entry have
  “දුක”. Changed in the four places.
- `sn-2` 19:7 pali-left-in (Paccaya): the links from භවපච්චයා ජාති to සඞ්ඛාරපච්චයා විඤ්ඤාණං stand in Pāli
  (“භවය පච්චයා ජාති … සඞ්ඛාර පච්චයා විඤ්ඤාණං”) with no translation; written in the words of 13:6 of the same file.
  The last link, translated in the sentence that follows, is not repeated; the quoted formula with its gloss at the
  end is kept (as in 19:6, where the formula is translated first and then quoted).
- `sn-2` 20:0 clause-missing (Paccaya): the Pāli writes the sentence out for birth and for existence; the Sinhala
  has “ජාතිය අනිත්‍යය... භවය අනිත්‍යය...”. Filled with the entry's own words for ageing-and-death.
- `sn-2-2` 52:0 wrong-person (Jhānābhiññā): Kassapa's half ends “දැනගනිමි” (I know) for පජානාති; “දැනගනියි”.
- `sn-2-2` 56:7 pali-left-in (Cīvara): Kassapa's words “ඉධ භන්තෙ, භගවා නිසීදතු, යං මමස්ස දීඝරත්තං හිතාය
  සුඛායා”ති stand untranslated; translated (newly written words).

Unsure: none.

Left alone:
- `sn-2` 18:5 opens with the sutta's setting (“එක්කලෙක … වදාළ සේක”), which the Pāli gives in the entry before it
  as සාවත්ථියං only; an opening written out, no row. 13:6 ends with a closing quotation mark and “කියායි” without
  an opening mark.
- `sn-2` 19:1 keeps “අධිප්පායක්, නානාකරණයක්” as Sinhala-ised terms in a clumsy sentence (model-written); every
  clause of the Pāli is there. 16:0 and 17:6 quote the Pāli formula and gloss it in brackets.
- `sn-2-1-5` 57:5: සත්ත මුග්ගමත්තියො පාසාණසක්ඛරා (seven pebbles the size of mung beans) is “මුංඇට හතක් පමණවූ
  ගල්කැට” (pebbles the size of seven mung beans); the seven is there, wording only.
- `sn-2-2` 3:7: BJT's Pāli has “නො ධම්මපරිළාහං පටිච්ච උප්පජ්ජති ධම්මපරියෙසනා” where the series needs the
  positive sentence (a slip in the Pāli entry); the Sinhala has the positive, as the sense requires. No row.
- Many entries of these three files write out what the Pāli abbreviates (the twelve links, the seven days and nights,
  the Dhātu saṃyutta's triads in three times): not errors.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,930 of 5,250 entries (SN: 1,312 of 1,630 to read; next file `sn-2-5`, 67).

## 2026-11-13 (run 23) — `sn-2-5` and `sn-3` finished

Commit e4db85e (pinned). Step 1: all 67 entries of `sn-2-5` (Lābhasakkāra, Rāhula, Lakkhaṇa, Opamma and Bhikkhu
saṃyuttas) and all 45 of `sn-3` (Khandha saṃyutta, Nakulapitu vagga to the Bhāra vagga's neighbours, pages 4–45):
112 entries, each read in full against its Pāli. The long Rāhula entries (16:13–21:9), which write out six or five
repetitions of one frame, were read sentence by sentence with the repeated sentences counted by script (each frame
complete, each item named once). The two files' batches are built (`batches/sn-2-5_e4db85e.tsv`, 5 rows;
`batches/sn-3_e4db85e.tsv`, 7 rows), nothing refused.

Confirmed (main file):
- `sn-2-5` 0:10 clause-missing (Dāruṇa): කටුකො ඵරුසො stands as “දරුණුය...”; filled with the file's own words
  (“දරුණුය, කටුකය, ඵරුෂය”, 33 times in the file). In the same entry එවං සික්ඛිතබ්බං stands as “නික්මිය යුතු”
  (should leave); “හික්මිය යුතු”, as the entry's last sentence has it.
- `sn-2-5` 6:4 pali-left-in: “න චායමායස්මා - (මේ ආයුෂ්මත්තෙම -)”; the Pāli taken out, the translation kept.
- `sn-2-5` 42:5 clause-missing (Nava): the two descriptions of the four jhānas, ආභිචෙතසිකානං
  දිට්ඨධම්මසුඛවිහාරානං, are not translated; added (newly written words, on the pattern of an-11 and an-5-4).
- `sn-2-5` 43:3 pali-left-in (Sujāta): “දූරතොව (දුරදීම) ආගච්ඡන්තං (එනු)”; the Pāli taken out.
- `sn-2-5` 43:5 pali-left-in (Sujāta, verse): “විප්පමුත්තො (…), විසඤ්ඤුත්තො (…)”; the Pāli taken out.
- `sn-3` 8:1 negation-reversed (Hāliddikāni): ගිහීහි අසංසට්ඨො is “ගිහියන් හා මිශ්‍රව” (mixed with householders);
  “මිශ්‍ර නොවී”.
- `sn-3` 11:3, 11:4, 11:5 pali-left-in (Samādhi): the Pāli pronoun සා stands in “… වේද, සා නිරුද්ධ වෙයි”;
  “එය”, as 13:0 has the same sentence. (A fourth, 11:6, on consciousness, is outside step 1: 92.5% of its words are
  de Zoysa's, above the 90% line; the owner may want to add it by hand.)
- `sn-3` 13:6 pali-left-in (Upādāparitassanā): the verb හොති stands in the Sinhala sentence; taken out.
- `sn-3` 15:2 negation-reversed (Upādāparitassanā): අනුපාදා අපරිතස්සනා හොති is “අනුපාදා අපරිතස්සනාව (… භය
  ඇතිවීමක්) නොවෙයි” (does not come to be); put as the question in 14:3 has it.
- `sn-3` 26:2 wrong-word (Assāda): the written-out sentence on perception ends “සත්වයන් සංස්කාරයන්හි ඇලෙත්”
  (cling to formations); “සත්වයෝ සංඥාවෙහි ඇලෙත්”.

Unsure: none.

Left alone:
- `sn-2-5` 41:4 gives ආකඞ්ඛමානො as “ආකංඛමාන වන්නේ නම්”, and 43:4 keeps “අභිරූපද, දස්සනීයද, පාසාදිකද” and 42:5
  “උජ්ඣායනය (නුගුණ කියන්නට)”: Sinhala-ised terms (de Zoysa's), not Pāli sentences left in; as the terms of `sn-2`
  19:1 in run 22. **A doubt about the rules:** if the maintainer counts such Sinhala-ised words as Pāli left in,
  these are three more rows.
- `sn-2-5` 6:5 writes out in brackets what the Pāli abbreviates; 29:9 gives the Buddha's sentences in another
  order, all there; 19:10 gives the plural රූපා … ධම්මා in the singular.
- `sn-3` 9:8 gives චෙතසො අධිට්ඨානාභිනිවෙසානුසයා loosely (“අකුසල් සිතට ස්ථානවූ අනුසයයෝ”); 26:3 writes the
  sentence out for feeling, perception and formations where BJT's Pāli entry has consciousness only (the fuller
  text, no row); 43:8–43:13 give one answer three times for the three aggregates of the question.
- The uddāna verses (`sn-2-5` 6:16, 48:4) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,818 of 5,250 entries (SN: 1,200 of 1,630 to read; next file `sn-3-1-2`, 55).

## 2026-11-13 (run 24) — `sn-3-1-2` and `sn-3-1-3` finished

Commit e4db85e (pinned). Step 1: all 55 entries of `sn-3-1-2` (Khandha saṃyutta, Upaya vagga to the Puppha vagga,
pages 4–83) and all 35 of `sn-3-1-3` (Anta vagga to the Diṭṭhi vagga, pages 2–32): 90 entries, each read in full
against its Pāli. The two files' batches are built (`batches/sn-3-1-2_e4db85e.tsv`, 2 rows;
`batches/sn-3-1-3_e4db85e.tsv`, no rows), nothing refused. The run stopped at the file's end: the next file,
`sn-3-2`, has 106 entries.

Confirmed (main file):
- `sn-3-1-2` 7:6 pali-left-in (Sattaṭṭhāna): two clauses stand in Pāli in the Sinhala sentence, “රූපස්ස අස්සාදං
  පජානාති, රූපස්ස ආදීනවං පජානාති”; put as the same sutta has them for feeling (“… ආස්වාදය දනී, … ආදීනව දනී”).
- `sn-3-1-2` 49:6 clause-missing (Yamaka; a list item): in the sentence on consciousness, which the Pāli writes
  out, හීනං වා is missing (“සියුම්වූ හෝ උතුම්වූ හෝ”); the entry's sentences on form, feeling and formations have
  “හීනවූ හෝ”. Added.

Unsure: none.

Left alone:
- `sn-3-1-2` 25:8 glosses the seven good qualities as “සද්ධා, හිරි, ඔතප්ප, බාහුසච්ච විරිය, සති, සඤ්ඤා” (the last
  should be paññā, and there is no comma after බාහුසච්ච): a gloss in brackets that the Pāli entry does not have
  (de Zoysa's), so no row; the owner may want to mention it.
- `sn-3-1-2` 27:5 has no word for විප්පමුත්තස්ස and 83:3 none for භික්ඛුනා (single words; the sentences stand);
  83:3's first sentence is clumsy (“නොමදකිමි”), every clause there. 68:4 leaves ලොකෙ out of the second of the
  two twin sentences. 41:7 and 41:8 add a bracketed remark that the answer is the same for the other aggregates.
- `sn-3-1-2` 45:6: BJT's Pāli entry has no විගතඡන්දස්ස (a slip; the twin entries have it); the Sinhala has it.
- `sn-3-1-3` 2:4 gives සක්කායනිරොධගාමිනී පටිපදා as “තමා නැති කිරීමේ මාර්ගය” (de Zoysa's wording for sakkāya):
  loose, no row.
- Most entries of both files write out for the four other aggregates what the Pāli abbreviates (the questions on
  permanence, 16 entries of `sn-3-1-3` alone): not errors; each was counted (four aggregates, each once).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,728 of 5,250 entries (SN: 1,110 of 1,630 to read; next file `sn-3-2`, 106).

## 2026-11-13 (run 25) — `sn-3-2` finished

Commit e4db85e (pinned). Step 1: all 106 entries of `sn-3-2` (the Rādha, Diṭṭhi, Okkanti, Uppāda and Kilesa
saṃyuttas, pages 2–62), each read in full against its Pāli. The file's batch is built
(`batches/sn-3-2_e4db85e.tsv`, 14 rows; no unsure rows), nothing refused. The run stopped at the file's end: the
next file, `sn-3-7`, has 210 entries.

Confirmed (main file):
- `sn-3-2` 10:6 pali-left-in (Rādha, Māra): the closing sentence ends in Pāli, “… ඡන්දය පහාතබ්බො, රාගො
  පහාතබ්බො, ඡන්දරාගො පහාතබ්බො”; put in the entry's own words for the same clause.
- `sn-3-2` 25:2 wrong-word (Diṭṭhi): the Pāli entry is the answer අනිච්චං භන්තෙ; the first of the entry's four
  answers reads “ස්වාමීනි දුකය”. Put like the other three (“ස්වාමීනි, අනිත්‍යය”).
- `sn-3-2` 29:4 pali-left-in (Mahādiṭṭhi): twice “… සුඛදුක්ඛං පලෙන්තී’ති එවං දිට්ඨි උප්පජ්ජති”; put in the
  words of 29:2 (“සුවදුක් කෙළවර කරති’ යන මේ දෘෂ්ටිය උපදියි”).
- `sn-3-2` 31:4 pali-left-in: the last sentence, අයං වුච්චති භික්ඛවෙ, අරියසාවකො සොතාපන්නො … සම්බොධිපරායනොති,
  stands in Pāli; put in the words the same file has for it at the end of other suttas of the saṃyutta.
- `sn-3-2` 39:5 clause-missing (Vāta): the Pāli writes out the last clause of the monks' answer, භගවතො සුත්වා
  භික්ඛූ ධාරෙස්සන්ති; the Sinhala stops before it. Added in text-apz's own words for it.
- `sn-3-2` 43:11 pali-left-in: “විඤ්ඤාණය නිත්‍ය වා අනිත්‍ය වා”; put as 43:8 has the question for form.
- `sn-3-2` 39:4, 39:6, 39:11, 39:13, 39:15, 39:17, 45:0, 45:5 pali-left-in: the Pāli quotation particle ති after
  the closing quotation mark (“… සිටියේය”ති”, “… ආත්මය වෙයි”ති”); written “යි”, as 40:3 and 42:23 end the same
  kind of sentence. (A stray particle, as the “ඛො” of `dn-2` 17:0 and `sn-1-3` 16:2 and the “’න්ති” of run 12;
  eight small rows of one kind, which the owner may want to say in a line when he posts SN.)

Unsure: none.

Left alone:
- `sn-3-2` 16:4 (and the entries like it) writes out the opening “මා විසින් මෙසේ අසනලදී … ජේතවනාරාමයෙහි” where
  the Pāli has only සාවත්ථියං in the entry before: the abbreviated opening written out, no row.
- The entries of the Diṭṭhi saṃyutta that give one question or answer four or five times with “...” between
  (20:0, 21:8, 22:10, 23:15, 23:17, 25:3–25:6, 27:2, 27:4, 28:8): de Zoysa's writing-out for the five aggregates of
  what the Pāli gives once; restatements, no row (25:2 is a row only because its first answer is the wrong word).
  28:5 carries de Zoysa's paragraph numbers “[9] … [13]” inside the text.
- 23:17 and 40:14 give නො චස්සං නො ච මෙ සියා … loosely (“අතීතයෙහි නුවූයෙම්නම් දැන් නොවෙමි …”); 43:5–44:7 give
  රූපී / අරූපී as “අරමුණ” / “ධ්‍යානය” with the Pāli word in brackets (de Zoysa's reading); 10:11 and 16:10 read
  මාරධම්මො as “මාර ධර්මය” where BJT's Sinhala reads “මරණධර්ම”; 59:11–62:4 give නෙක්ඛම්මනින්නං as “ලොකොත්තර
  ධර්මයට නැඹුරු”: word choices, no row. 45:3 has the form “සංස්කාරා”.
- 39:15: BJT's Pāli entry reads තං උපාදාය (the twin entries අනුපාදාය); the Sinhala follows the entry (“එය නිසා”).
- 43:19 writes the passage out where the Pāli entry is only the instruction to expand; 41:7 and 40:23 add a little
  of the abbreviated passage. Three of the file's closing sentences on the stream-enterer (outside this step's
  list, seen while looking for wording) have no word for නියතො: a single word, left.
- The uddāna verses (45:8–45:11) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,622 of 5,250 entries (SN: 1,004 of 1,630 to read; next file `sn-3-7`, 210).

## 2026-11-13 (run 26) — `sn-3-7`, first 137 of 210

Commit e4db85e (pinned). Step 1: the first 137 entries of `sn-3-7` (the Sāriputta, Nāga, Supaṇṇa, Gandhabbakāya,
Valāhaka and Vacchagotta saṃyuttas, and the Jhāna saṃyutta as far as the Abhinīhāra sutta; pages 1–39, to 39:10),
each read in full against its Pāli. Most are short (the abbreviated peyyāla suttas), so the run went past 100. The
file is not finished (73 left, from 39:11), so no batch is built yet; the one finding was tried through
`work.py batch` (nothing refused) and the trial files removed.

Confirmed (main file):
- `sn-3-7` 36:16 wrong-word (Jhāna saṃyutta, Ṭhiti sutta): the Pāli pairs සමාධිකුසලො with ඨිතිකුසලො in four
  sentences. The first gives සමාධිකුසලො as “ධ්‍යානාංග දැනීමෙහි සමත්”; the other three give it as “සමාධියට
  සමවැදීමෙහි”, the file's wording for සමාපත්තිකුසලො in the sutta before (36:6–36:10), which this entry's Pāli does
  not have. Put as the first sentence has it (the second already has it in brackets).

Unsure: none.

Left alone:
- 21:9 and 24:8 give the line සාවත්ථියං as “(මේ සූත්‍ර ද පෙර සූත්‍ර මෙන් ජේතවනාරාමයේදී දේශනා කරන ලදී.)”: loose,
  nothing wrong against the Pāli, no row.
- 36:11–39:2 give the simile ගවා ඛීරං, ඛීරම්හා දධි … partly as “දෙනට වඩා කිරිද, කිරට වඩා දීද …” (“than”, where
  36:11 has “දෙනගෙන් කිරිද …”): de Zoysa's loose wording, the point of the simile stands; no row. The owner may
  want to mention it.
- 28:0, 28:5, 28:10, 29:4 give the closing sentence අයං ඛො වච්ඡ, හෙතු … with “ඊට” for the list of views the Pāli
  repeats; 1:3 and 3:3 have no word for ආගච්ඡන්තං, 3:2 none for දිවාවිහාරං, 7:15 none for එකච්චෙ, 28:0 none for
  ලොකෙ (single words). 27:11 and the entries like it give තථාගතො as “සත්ත්වතෙමේ” (BJT's Sinhala reads the same).
- 24:10: BJT's Pāli entry ends with සීතවලාහකානං (a slip for වස්සවලාහකානං); the Sinhala has වස්සවලාහක.
  35:0: the Pāli entry reads න හොති ච න ච හොති for the third of the four; the Sinhala gives the usual “is and is
  not”.
- The terms of the Jhāna saṃyutta (කල්ලිතකුසලො “සිත ශක්තිමත් කිරීමෙහි”, ආරම්මණකුසලො “කසිණාරම්මණයන්හි”,
  ගොචරකුසලො “සුදුසු කමටහන්හි හා යෝග්‍ය පිණ්ඩපාතයෙහි”, අභිනීහාරකුසලො “කර්මස්ථානය පැමිණවීමෙහි”) follow the
  commentary: word choices, no row.
- The uddāna verses (13:1, 22:5, 26:13) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,485 of 5,250 entries (SN: 867 of 1,630 to read; next `sn-3-7` from 39:11, 73 left).

## 2026-11-14 (run 27) — `sn-3-7` finished; `sn-4`, first 24 of 118

Commit e4db85e (pinned). Step 1: the last 73 entries of `sn-3-7` (the Jhāna saṃyutta from 39:11 to its end, with the
closing uddāna verses of the Khandhavagga, pages 39–53) and the first 24 of `sn-4` (the Saḷāyatana saṃyutta, pages
8–23, to 23:2), 97 entries, each read in full against its Pāli. `sn-3-7` is finished: its batch is built
(`batches/sn-3-7_e4db85e.tsv`, 1 row, the 36:16 of run 26; no unsure rows), nothing refused. `sn-4` is not finished
(94 left, from 23:3), so no batch for it yet.

Confirmed (main file): none in this run.

Unsure: none.

Left alone:
- `sn-3-7` 44:4: BJT's Pāli entry reads නෙව සමාධිස්මිං සප්පායකාරී හොති, න සමාධිස්මිං සමාපත්තිකුසලො where the
  sutta's second person should be “සප්පායකාරී හොති, න … සමාපත්තිකුසලො” (BJT's own Sinhala reads it so; a slip in
  the Pāli entry). The text-apz entry follows the Pāli entry as it stands (“neither”), so it says the same as 44:5.
  Right against the Pāli entry, so no row; the owner may want to mention it to the maintainer as a point in BJT's
  Pāli.
- `sn-3-7` 42:19 gives the two negated skills in the other order; 42:3, 42:12 and 43:1 write out the list
  අග්ගො ච … පවරො ච and add the abbreviated simile where the Pāli has -පෙ-: nothing wrong, no row.
- The model-written entries from 43:5 on keep the Jhāna saṃyutta's terms as terms (“සප්පායකාරී”, “ඨිති කුසල”,
  “වුට්ඨාන කුසල”, “කල්ලිත කුසල”, “සාතච්චකාරී”), as BJT's Sinhala does: technical terms, not Pāli left in.
- The uddāna verses (53:4–53:11) stay as they are; 53:8–53:10 call the vaggas “සූත්‍ර”, 53:11 keeps BJT's Pāli
  “ගන්ධ” (for Rādha): uddāna key words, no row.
- `sn-4` 17:2 gives ඉදං ඛො භික්ඛවෙ, සබ්බං අභිජානං … භබ්බො දුක්ඛක්ඛයාය loosely (“this is the dhamma fit for
  ending suffering, having known the all …”): loose wording, no row.
- `sn-4` 16:1, 16:2, 17:0 write out for flavours, tongue-consciousness and tongue-contact (and for mind) what the
  Pāli abbreviates; 20:5–20:7 read අන්ධභූතං / අද්ධභූතං as “මඩනා ලද්දේ”, as BJT's Sinhala does; 22:2 gives
  න පරිතස්සති as “ආශා නොකරන්නේය” (BJT's Sinhala: craving): not errors.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,388 of 5,250 entries (SN: 770 of 1,630 to read; next `sn-4` from 23:3, 94 left).

## 2026-11-14 (run 28) — `sn-4` finished

Commit e4db85e (pinned). Step 1: the last 94 entries of `sn-4` (the Saḷāyatana saṃyutta from the Jātidhamma vagga to
the Yogakkhemi vagga, pages 25–94), each read in full against its Pāli. `sn-4` is finished: its batch is built
(`batches/sn-4_e4db85e.tsv`, 1 row; no unsure rows), nothing refused.

Confirmed (main file):
- `sn-4` 74:3 pali-left-in (Dutiyadvaya sutta, its last paragraph): the entry opens with the whole Pāli entry left
  in (“යොපි හෙතු යොපි පච්චයො මනොසම්ඵස්සස්ස උප්පාදාය … ද්වයං පටිච්ච විඤ්ඤාණං සම්භොතීති.”) and then gives its
  translation. The Pāli is taken out, nothing else changed.

Unsure: none.

Left alone:
- Most of the file's entries write out for ear, nose, tongue, body and mind what the Pāli abbreviates with -පෙ-
  (30:4, 31:19, 37:4, 42:3–44:0, 58:0, 60:0, 61:1, 66:0, 66:2, 69:2, 89:7, 90:2, 94:10), and 58:4–58:5 shorten
  three of the six questions with “…” where the Pāli has -පෙ-: abbreviation on both sides, no row.
- 68:3 gives පටිවෙදෙසි as “ධර්මාවබෝධය කරවීය”, as BJT's Sinhala does; 45:5–46:2 give -පටිසංවෙදී as
  “දැනගන්නේ”; 56:3 adds de Zoysa's glosses in brackets: word choices, no row.
- 74:3's translation gives ඵුට්ඨො වෙදෙති, සඤ්ජානාති, චෙතෙති in the order feels, intends, perceives (all three
  there); 82:5: BJT's Pāli entry reads ඝානින්ද්රියා සංවුතස්ස, කායින්ද්රියා සංවුතස්ස, මනින්ද්රියා සංවුතස්ස (slips
  for අසංවුතස්ස in the Pāli entry); the Sinhala has “unrestrained” throughout, as the sutta requires. No row.
- The uddāna verses (32:5, 32:8, 38:9) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,294 of 5,250 entries (SN: 676 of 1,630 to read; next file `sn-4-1-12`, 101).

## 2026-11-14 (run 29) — `sn-4-1-12` finished

Commit e4db85e (pinned). Step 1: all 101 entries of `sn-4-1-12` (the Saḷāyatana saṃyutta from the Lokakāmaguṇa vagga
to the Āsīvisa vagga, pages 0–90), each read in full against its Pāli. `sn-4-1-12` is finished: its batch is built
(`batches/sn-4-1-12_e4db85e.tsv`, 0 rows; no unsure rows), nothing refused.

Confirmed (main file): none in this run.

Unsure: none.

Left alone:
- Most of the file's entries write out for ear, nose, tongue, body and mind (and, in the peyyāla vaggas, for each
  of the six bases or the whole closing formula) what the Pāli abbreviates with -පෙ- or “(විත්ථාරෙතබ්බං)”
  (0:6, 10:1, 16:5, 16:7, 17:2, 17:5, 18:4, 20:1, 20:3, 25:3, 25:5, 29:6, 34:10–35:7, 39:1–41:1, 49:1, 49:7,
  51:13–54:14, 60:7–61:2, 78:0, 80:3, 80:4, 90:4): abbreviation on one side only, no row.
- 56:3, 56:11, 57:3, 57:7: the entry gives the closing paragraph (“එවං පස්සං … නාපරං ඉත්ථත්තායාති පජානාති”)
  three times over, once for each of the three suttas the Pāli gives as one (207-209, 213-215, 216-218, 219-221);
  the neighbouring 56:7 gives it once. A restatement, nothing wrong against the Pāli: no row. (These four are
  likely to come up again in step 2 as `length-long`.)
- BJT's Pāli entries have slips the Sinhala does not follow, rightly: 20:1 ends “යෙන මිධෙකච්චෙ සත්තා දිට්ඨෙව ධම්මෙ
  පරිනිබ්බායන්තීති” (for නො පරිනිබ්බායන්ති), 20:3 has “තන්නිස්සිතං විඤ්ඤාණං හොති” without න, 67:1 has
  “තං ධම්මා මනස්ස සඤ්ඤොජනං” for න ධම්මා. BJT's own Sinhala reads as the sutta requires, and so does text-apz.
  No row; the owner may want to mention them to the maintainer as points in BJT's Pāli.
- 56:3 and the like give නාපරං ඉත්ථත්තාය as “මෙයින් අන්‍යවූ ආත්මයක් නැතැයි” (de Zoysa's stock wording, “no
  other existence after this”); 61:5–63:2 gloss පරිත්තා / අධිමත්තා as (අනිෂ්ට) / (ඉෂ්ට), as BJT's Sinhala does;
  60:1 gives ගුළාගුණ්ඨිකජාතා with both of the commentary's readings: word choices, no row.
- The uddāna verses (15:10, 35:11, 43:9, 43:11, 50:8) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,193 of 5,250 entries (SN: 575 of 1,630 to read; next file `sn-4-2`, 44).

## 2026-11-14 (run 30) — `sn-4-2` and `sn-4-8` finished

Commit e4db85e (pinned). Step 1: all 44 entries of `sn-4-2` (the Vedanā, Mātugāma, Jambukhādaka, Sāmaṇḍaka,
Moggallāna and Citta saṃyuttas) and all 95 entries of `sn-4-8` (the Gāmaṇi, Asaṅkhata and Abyākata saṃyuttas; most
of them one-line peyyāla entries), 139 in all, each read in full against its Pāli. Both files are finished: their
batches are built (`batches/sn-4-2_e4db85e.tsv`, 0 rows; `batches/sn-4-8_e4db85e.tsv`, 7 rows; no unsure rows),
nothing refused.

Confirmed (main file):
- `sn-4-8` 16:4 pali-left-in (Maṇicūḷaka sutta): the last three sentences are left in Pāli (“ඉක්බිති මණිචූළක ගාමණි
  යෙන භගවා තෙනුපසඞ්කමි. … භගවන්තං එතදවොච:”); translated in the wording the file has for the same formula
  (4:8, 19:4). In the same entry නික්ඛිත්තමණිසුවණ්ණා is missing beside අපෙතජාතරූපරජතා; added in the words of
  16:5 and 17:0 (“ශ්‍රමණ ශාක්‍ය පුත්‍රයෝ බහා තබන ලද රන් රුවන් ඇත්තාහ.”).
- `sn-4-8` 42:7 pali-left-in: ඉදං වුච්චති භික්ඛවෙ අසඞ්ඛතං stands in Pāli in the middle of the entry; written
  “මහණෙනි, මේ අසංඛතයයි කියනු ලැබේ.”, as in 39:8 and 50:2.
- `sn-4-8` 50:3 pali-left-in: the entry opens with “ඉති ඛො භික්ඛවෙ දෙසිතං වො මයා අසඞ්ඛතං...” and gives the whole
  translation in brackets; the Pāli and the brackets are taken out.
- `sn-4-8` 70:3, 70:4, 71:1, 71:2 negation (Khandha / Vacchagotta sutta, the questions to the Buddha and to
  Moggallāna): the fourth alternative නෙව හොති න න හොති stands, twice in each entry, as “නොවන්නේත් නොවේ
  නොවන්නේත් නොවේ” (න න හොති for both halves). Written “නොවෙයි, නොවන්නේත් නොවේ”, text-apz's own form for it
  elsewhere. (These eight are the only places in text-apz with the doubled form. BJT's own Sinhala has the same
  slip in 70:4, “නො ම නො වේ, නො ම නො වේ”, and reads rightly in 70:3.)

Unsure: none.

Left alone:
- `sn-4-8` 70:3 opens with a setting the Pāli entry does not have (“මා විසින් මෙසේ අසන ලදී. … ජේතවනාරාමයෙහි වාසය
  කරන සේක.”; the Pāli begins අථ ඛො වච්ඡගොත්තො). De Zoysa's opening, written out as in `sn-2` 18:5 (run of
  that file): no row, as there. If the maintainer wants such added openings taken out, it is one edit in the row
  that is already in the batch for 70:3.
- Entries that write out what the Pāli abbreviates with -පෙ- (`sn-4-2` 14:0–16:2 the nine cessations, 21:5, 25:7,
  26:9–27:5, 43:3, 56:3; `sn-4-8` 41:2) and the Sinhala's “...පෙ...” where the Pāli has -පෙ-: no row.
- `sn-4-2` 21:6, 22:0 give එතං පරමං සන්තං සුඛං as “මේ අතිශයින් ශාන්ත වූ සැපය” (සන්තං taken as “peaceful”);
  60:2, 62:3 say “හුන්” (seated) once for ඨිතං beside “සිටියේය” in the same sentence; 61:0, 61:2, 63:1 shorten
  the quoted Buddha formula to “ශාස්තෲවරය”; `sn-4-8` 41:2 has one phrase for හිතෙසිනා අනුකම්පකෙන අනුකම්පං
  උපාදාය; 53:2 reads අබ්භූත as “without arising”; 72:0 and its like give තථාගතො as “සත්වතෙමේ”: word choices or
  quoted formulas, no row.
- The uddāna verses (`sn-4-2` 22:4, 29:6, 64:19, 82:4; `sn-4-8` 41:5, 76:3, 76:6) stay as they are; 41:5 gives
  කායසමථ as “කායගතාසති, සමථ” and 76:6 gives සඞ්ඛතං as “අසංඛත” (the saṃyuttas' names).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 2,054 of 5,250 entries (SN: 436 of 1,630 to read; next file `sn-5`, 84).

## 2026-11-14 (run 31) — `sn-5` finished

Commit e4db85e (pinned). Step 1: all 84 entries of `sn-5` (the Magga saṃyutta, from the Bhadda sutta to the
Uddhambhāgiya suttas; most of them peyyāla entries of one frame), each read in full against its Pāli. The file is
finished: its batch is built (`batches/sn-5_e4db85e.tsv`, 3 rows; no unsure rows), nothing refused.

Confirmed (main file):
- `sn-5` 51:5 pali-left-in (175-178, the Kāsi cloth): the Pāli sentence “ඉධ භික්ඛවෙ, භික්ඛු සම්මාදිට්ඨිං භාවෙති
  -පෙ- … වොස්සග්ගපරිණාමිං.” stands in the middle of the entry, before its translation; taken out.
- `sn-5` 58:1 wrong-word (Āgantuka sutta): පඤ්චුපාදානක්ඛන්ධා is given as “පඤ්ඤා උපාදානස්කන්ධයෝ” (පඤ්ඤා for
  පඤ්ච; the only place in text-apz); written “පඤ්ච උපාදානස්කන්ධයෝ”.
- `sn-5` 59:0 clause-missing (Nadī sutta): භොගෙහි අභිහට්ඨුං පවාරෙය්යුං is given only as “කියන්නාහු නම්”;
  written “භෝග සම්පත් ගෙනවුත් පවරන්නාහු නම්” (text-apz has “පවරන්නාහු” for the same passage in `sn-4-1-12` 86:4
  and `sn-5-7` 36:0).

Unsure: none.

Left alone:
- `sn-5` 58:1 gives විජ්ජා ච විමුත්ති ච as “මාර්ගඵල නිර්වාණ යන මොහුය” (de Zoysa's gloss; `mn-3-5` 35:2 has
  “අර්හත් මාර්ගඥාන විද්‍යාවද ඵලවිමුක්තියද” for the same words). A gloss in the commentary's direction with
  “නිර්වාණ” beside it, not a plain mistranslation: left out of the row (which changes only පඤ්ඤා). The owner may
  want to mention it to the maintainer.
- 22:3 gives අද්ධානපරිඤ්ඤත්ථං as “සංසාර ගමන නැති කිරීම පිණිස”; 55:2 gives නො පච්චාවමති as “නොරඳයි”; 54:2's
  last sentence has “වැඩීමට නැගීමට මහත් බවට” for මහන්තත්තං වෙපුල්ලත්තං; 37:8 and the like give
  වොස්සග්ගපරිණාමිං as “නිවනට නැමුනු”, as BJT's Sinhala does; 59:0 has “අසල්වැස්සෝ” for අමච්චා: word choices,
  no row.
- Entries that write out what the Pāli abbreviates with -පෙ- (17:3, 18:4, 18:12, 48:5, 65:3, 65:7, 66:2 the eight
  factors; 22:3–23:2 the second question) and the glosses in brackets on the ogha, yoga and gantha (65:3–66:2; BJT's
  Sinhala has them for the ogha): no row.
- The uddāna verses (23:9, 31:5, 35:5, 64:12) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,970 of 5,250 entries (SN: 352 of 1,630 to read; next file `sn-5-2`, 61).

## 2026-11-14 (run 32) — `sn-5-2` and `sn-5-3` finished

Commit e4db85e (pinned). Step 1: all 61 entries of `sn-5-2` (the Bojjhaṅga saṃyutta) and all 33 entries of `sn-5-3`
(the Satipaṭṭhāna saṃyutta), 94 in all, each read in full against its Pāli. Both files are finished: their batches
are built (`batches/sn-5-2_e4db85e.tsv`, 6 rows; `batches/sn-5-3_e4db85e.tsv`, 1 row; no unsure rows), nothing refused.

Confirmed (main file):
- `sn-5-2` 12:2 pali-left-in (Gilāna sutta): the Buddha's question to Mahākassapa stands in Pāli (“කච්චි තෙ කස්සප,
  ඛමනීයං? … නො අභික්කමොති?”) with its translation after it in brackets; the Pāli and the brackets are taken out.
- `sn-5-2` 38:2 wrong-person (Aggi sutta): the Pāli abbreviates with -පෙ- from the monks' entering Sāvatthi to the
  Buddha's answer; the Sinhala writes the opening out as far as “අන්‍යතීර්ථක පරිබ්‍රාජකයෝ මෙය කීහ:” and goes straight
  on to the Buddha's words (“මහණෙනි, මෙසේ කියන්නාවූ පරිබ්‍රාජකයන්ට මෙසේ කියයුතුය”), so that the wanderers seem to
  say them. The row only puts -පෙ- where the passage is left out.
- `sn-5-2` 41:1 pali-left-in (Mettāsahagata sutta, the monks' report): the end of the entry is in Pāli (“… ඵරිත්වා
  විහරථ. තථා දුතියං … ඵරිත්වා විහරථා”ති.”) and “පංචනීවරණෙ පහාය” stands before its translation; written in the words
  of 40:0.
- `sn-5-2` 41:2 pali-left-in: the last sentence is in Pāli (“ඉධ නො ආවුසො, කො විසෙසො … අනුසාසනින්ති.”); written as
  in 40:1. In the same row තථා දුතියං, තථා තතියං, තථා චතුත්ථිං and චෙතසො උපක්කිලෙසෙ පඤ්ඤාය දුබ්බලීකරණෙ, both
  left out, are added in the words of 40:0.
- `sn-5-2` 40:1 clause-missing: චෙතසො උපක්කිලෙසෙ පඤ්ඤාය දුබ්බලීකරණෙ is left out of the wanderers' words (40:0 and
  41:1 have it); added. This is the slightest row of the run (two stock epithets of the hindrances): the owner may
  drop it if he finds it below the bar.
- `sn-5-2` 56:3 clause-missing (723-734, the Ganges): the Pāli writes out the question, the answer and the closing
  sentence; the Sinhala gives them as fragments joined by “...” (the answer as a question, without විවෙකනිස්සිතං …),
  and the Pāli word ඛො stands in “මෙසේ ඛො භික්ෂුව”. Written out in the entry's own words and the file's wording
  of the formula (22:3).
- `sn-5-3` 42:6 clause-added (1684, the higher fetters): the Pāli entry has one aim, පහානාය, in both sentences; the
  Sinhala gives the Magga saṃyutta's four (“මනා දැනුම පිණිස, සම්පූර්ණයෙන් දැනගැනීම පිණිස, විනාශය පිණිස,
  සම්පූර්ණයෙන් පහකිරීම පිණිස”). BJT's own Sinhala has only “පැහීම පිණිස”. Written “ප්‍රහාණය පිණිස” (as 39:8).

Unsure: none.

Left alone:
- `sn-5-3` 27:2 (and 26:6, 25:2, outside the step) open with de Zoysa's paragraph numbers (“393.”, “390.”) where
  the Pāli has 1206, 1205, 1202, and 40:3, 40:12 carry his numbers “417-428.”, “429-438.” inside the text; `sn-5-2`
  26:7 has his marks “[2]”, “[4]”. Numbers and marks, not meaning errors (as in earlier runs): no row. The owner may
  want to tell the maintainer of the three wrong paragraph numbers.
- Settings written out where the Pāli entry begins later or gives only the place (`sn-5-2` 29:2, `sn-5-3` 27:2,
  35:3), entries that write out what the Pāli abbreviates with -පෙ- (`sn-5-2` 14:0, 17:0, 28:9–29:11, 43:0, 47:1;
  `sn-5-3` 2:0, 24:1–26:7, 31:2–33:5) and de Zoysa's instructions for the peyyāla runs (`sn-5-2` 52:23, 54:2,
  58:3–59:3; `sn-5-3` 40:3–42:7): no row.
- `sn-5-2` 12:2's bracketed translation gives පටික්කමොසානං පඤ්ඤායති නො අභික්කමො loosely (“ඒ දුක් වේදනාවන්ගේ
  කෙළවරක් නොපෙනෙත්දැයි”); 43:0 has “කුමක් නිපදවීම කොට” for කිංගතිකා; `sn-5-3` 35:3 gives මා වො අමතං පනස්ස as
  “නැතහොත් නුඹලාට නිවනක් නොවන්නේය”; 39:2 gives යෙ ච සොතබ්බං මඤ්ඤෙය්යුං as “යම් කිසිවකු ඇසියයුත්තකු කොට
  සිතන්නහුද”; 24:1 and its like give දොමනස්සං as “ක්‍රෝධය” or “ද්වේෂය”: loose or de Zoysa's stock wording, no row.
- The uddāna verses (`sn-5-2` 21:3, 27:6, 30:11; `sn-5-3` 29:5, 34:4, 39:11) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,876 of 5,250 entries (SN: 258 of 1,630 to read; next file `sn-5-4`, 29).

## 2026-11-14 (run 33) — `sn-5-4` and `sn-5-7` finished

Commit e4db85e (pinned). Step 1: all 29 entries of `sn-5-4` (the Indriya, Sammappadhāna and Bala saṃyuttas) and all
61 entries of `sn-5-7` (the Iddhipāda, Anuruddha, Jhāna and Ānāpāna saṃyuttas), 90 in all, each read in full against
its Pāli. Both files are finished: their batches are built (`batches/sn-5-4_e4db85e.tsv`, 1 row;
`batches/sn-5-7_e4db85e.tsv`, 4 rows; no unsure rows), nothing refused.

Confirmed (main file):
- `sn-5-4` 46:2 clause-added (2780, the higher fetters, Bala saṃyutta): the Pāli entry has one aim, අභිඤ්ඤාය, in
  both sentences; the Sinhala gives four (“විශේෂයෙන් දැනගැනීම පිණිස පිරිසිඳ දැනීම පිණිස ක්ෂය කිරීම පිණිස පහ කිරීම
  පිණිස”). BJT's own Sinhala has only “වෙසෙසින් දැනුම පිණිස”. The other three are taken out (as `sn-5-3` 42:6 in
  run 32).
- `sn-5-7` 64:0, 64:1, 64:2, 65:0 clause-missing (3764, the four satipaṭṭhānas fulfilled by mindfulness of
  breathing): in each entry the Pāli writes out the closing sentence (තස්මාතිහ භික්ඛවෙ, කායෙ කායානුපස්සී / වෙදනාසු … /
  චිත්තෙ … / ධම්මෙසු … භික්ඛු තස්මිං සමයෙ විහරති ආතාපී සම්පජානො සතිමා විනෙය්ය ලොකෙ අභිජ්ඣාදොමනස්සං) and the Sinhala
  gives “...” for ආතාපී … අභිජ්ඣාදොමනස්සං (“… අනුව බලමින්... වාසය කරයි.”). Written out in the words each entry
  itself uses for the sentence before it. These four are one kind of row (the rule “the Pāli writes a passage out
  and the Sinhala gives "..."”); the words left out stand a sentence earlier in the same entry, so the owner may
  drop all four together if he finds them below the bar.

Unsure: none.

Left alone:
- `sn-5-4` 46:2 and `sn-5-7` 62:2 write out the setting where the Pāli entry has none or abbreviates it; entries
  that write out what the Pāli abbreviates with -පෙ- (`sn-5-4` 11:2–13:5, 34:2–34:8, 39:6, 48:7; `sn-5-7` 4:3,
  18:2, 29:15, 61:6) and the instructions for the peyyāla runs (`sn-5-4` 36:4–37:12, 44:13, 46:10–47:20; `sn-5-7`
  41:7, 62:4, 67:12): no row.
- `sn-5-4` 19:5 says the verse's second line twice (a restatement); 22:0 has four of the five words අඤ්ඤාතං
  අදිට්ඨං අවිදිතං අසච්ඡිකතං අඵස්සිතං (a synonym); 14:2 and 14:5 give කායිකං වා චෙතසිකං වා with “ද … ද” and අසාතං
  as “අවහිරයක්”; 46:2 gives වොස්සග්ගපරිණාමිං as “නිවනට නැමුණු” (the file's stock wording); `sn-5-7` 64:2 gives
  විමොචයං චිත්තං as “සිත මිදෙමින්”; 65:2–65:3 give අසල්ලීනං as “නොසැලුනාවූ”: loose wording, no row.
- The stray “...” in `sn-5-7` 64:0–65:0 after “වාසය කරයි” and “එහෙයින්”, where nothing of the Pāli is left out,
  stays as it is.
- The uddāna verses (`sn-5-4` 4:5, 18:4; `sn-5-7` 7:5, 21:5, 37:7 left in Pāli, 67:15, 67:18) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,786 of 5,250 entries (SN: 168 of 1,630 to read; next file `sn-5-11`, 101, then `sn-5-12`, 67;
the SN collection for the owner is due when those two are done).

## 2026-11-14 (run 34) — `sn-5-11` finished

Commit e4db85e (pinned). Step 1: all 101 entries of `sn-5-11` (the Sotāpatti saṃyutta), each read in full against
its Pāli. The file is finished: its batch is built (`batches/sn-5-11_e4db85e.tsv`, 9 rows; no unsure rows), nothing
refused.

Confirmed (main file):
- `sn-5-11` 12:5 and 14:0 clause-missing (3777–3778, the mirror of the Dhamma): the Pāli writes the declaration out
  (ඛීණනිරයොම්හි ඛීණතිරච්ඡානයොනියො ඛීණපෙත්තිවිසයො ඛීණාපායදුග්ගතිවිනිපාතො, සොතාපන්නොහමස්මි අවිනිපාතධම්මො නියතො
  සම්බොධිපරායණො) and the Sinhala gives “...” for everything between the first and the last item (“මම ක්ෂය කරන ලද
  නිරය ඇත්තේ වෙමි... සෝවාන් පුද්ගලයෙක් වෙමියි”). Written out in the words of 13:5, which has the sentence whole.
  In 14:0 only the closing sentence is changed (the first has -පෙ- in the Pāli). These two are the same kind of row
  as run 33's four (“the Pāli writes a passage out and the Sinhala gives "..."”); the owner may drop them together if
  he finds them below the bar. BJT's own Sinhala writes the sentence out.
- `sn-5-11` 18:3 wrong-word (3785): in the fourth part the Pāli has සො වත අරියකන්තෙහි සීලෙහි සමන්නාගතො අරියසාවකො;
  the Sinhala repeats “බුදුරජාණන් වහන්සේ කෙරෙහි අචල ප්‍රසාදයෙන් යුක්තවූ ඒ ආර්‍ය්‍යශ්‍රාවකතෙම”. Replaced with the
  entry's own words for the virtue. (The second and third parts say the same of the Dhamma and the Saṅgha, but the
  Pāli entry abbreviates them with -පෙ-, so they are left.)
- `sn-5-11` 38:6 pali-left-in (3798, Nandaka): සොතාපන්නො හොති අවිනිපාතධම්මො නියතො සම්බොධිපරායණො left after its
  translation in the first sentence, and the whole closing sentence ඉමෙහි ඛො නන්දක … left in Pāli. Written in the
  entry's own words for the first sentence.
- `sn-5-11` 49:6 clause-added (3812, the first Mahaddhana sutta): the Pāli has three words, අඩ්ඪො මහද්ධනො මහාභොගො;
  the Sinhala adds “මහත් යසස් ඇත්තේය” (මහායසො) in both sentences, the word that belongs to 3813 and tells the two
  suttas apart. BJT's own Sinhala has three. Taken out.
- `sn-5-11` 50:8, 51:2, 51:5 wrong-person (3815–3817): the Buddha speaks to Nandiya, Bhaddiya and Mahānāma the
  Sakyans (ඉධ නන්දිය / භද්දිය / මහානාම); in each entry the Sinhala says “මහණෙනි” at that one place, with the right
  name in the sentences before and after. One word each. (Unlike `sn-1-3` 72:0, where one monk was addressed in the
  plural, here laymen are addressed as monks; the owner may drop the three together if he finds them below the bar.)
- `sn-5-11` 58:14 wrong-number (the summary verse of the Sappañña vagga): the Sinhala adds a count the verse does
  not have and gives it as twelve (“සූත්‍ර දොළහකි”); the verse names eleven (3819–3829), and BJT's own Sinhala says
  “මුළුල්ල එකොළොසෙකි”. Changed to “එකොළහකි”.

Unsure: none.

Left alone:
- Entries that write out what the Pāli abbreviates with -පෙ- (most of the file: the four factors of stream-entry),
  entries that abbreviate with -පෙ- or “...” where the Pāli has -පෙ-, the peyyāla suttas written out (59:6–60:14)
  and the instruction 12:6: no row. 19:4 and 20:3 give -පෙ- for sentences the Pāli writes out (an abbreviation
  mark); 55:0 gives “ධර්මය කෙරෙහි... සංඝයා කෙරෙහි...” for the two frames අස්සසතායස්මා, අත්ථායස්මතො ධම්මෙ / සඞ්ඝෙ
  අවෙච්චප්පසාදො, whose formulas the Pāli itself abbreviates: no row.
- The quoted formulas left in Pāli (“ඉතිපි සො භගවා … බුද්ධො භගවා”ති and its like: 17:9, 18:0, 29:5–30:2,
  49:6–51:5, 55:0) stay, as the rule on quoted formulas says.
- 3:4 has “මහණෙනි” for ඉධාවුසො (Sāriputta to Ānanda) and 20:2 “නිදුකාණනි” for ආවුසො (Moggallāna to the devas):
  the form of address only, the same persons; no row.
- One word of a run dropped: 40:7 has no word for පයතපාණි (48:2 has it), 54:0 none for ලොකුත්තරා (BJT's Sinhala
  has “ලොවුතුරු වූ”), 17:6's last sentence none for භය: left by the rule on a single dropped epithet. The owner may
  want to tell the maintainer of 54:0.
- 17:9 and 18:0–18:3 give යෙ ච සොතබ්බං මඤ්ඤෙය්යුං as “ඇසිය යුත්තන් වශයෙන් … හඟින්නාහුද” (as `sn-5-3` 39:2), 18:3
  gives තත්රිදං අඤ්ඤථත්තං as “එහි ඒකාන්තයෙන්”, 42:6 gives එතීති as “එනුමැනවයි”: loose or stock wording, no row.
- de Zoysa's marks “[1]”, “[2]”, “[7]” … (50:8, 52:3, 54:0, 54:1) and the opening “මා විසින් මෙසේ අසන ලදී”
  where the Pāli entry has none (38:6, 50:8, 52:3): marks and written-out settings, no row.
- The uddāna verses (14:3, 21:3, 39:3, 51:11, 60:20, 60:23) stay as they are, 58:14 but for its count.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,685 of 5,250 entries (SN: 67 of 1,630 to read, all in `sn-5-12`; the SN collection for the owner
is due when that file is done, in the next run).

## 2026-11-14 (run 35) — `sn-5-12` finished; the Saṃyutta's step 1 is finished

Commit e4db85e (pinned). Step 1: all 67 entries of `sn-5-12` (the Sacca saṃyutta), each read in full against its
Pāli. The file is finished: its batch is built (`batches/sn-5-12_e4db85e.tsv`, 11 rows; no unsure rows), nothing
refused.

**The Saṃyutta's batch is ready to post:** `batches/sn-step1_e4db85e.tsv` (87 rows: 38 pali-left-in,
22 clause-missing, 9 wrong-word, 6 negation, 5 wrong-person, 4 wrong-number, 3 clause-added),
`sn-step1_e4db85e_unsure.tsv` (no rows), issue text `batches/sn-step1_ISSUE.md`. 1,630 entries read in twenty-three
files. Built afresh from all the Saṃyutta's verdict files against the pinned text: nothing refused.

Confirmed (main file):
- `sn-5-12` 3:2 clause-missing (3850, the Cintā sutta): the Pāli has the four positions on the Tathāgata after death
  (හොති, න හොති, හොති ච න ච හොති, නෙව හොති න න හොති); the Sinhala has two (“වෙයි හෝ නොවෙයි කියාද” and the
  neither-nor). Written out as four in the words text-apz has in `sn-4`. In the same entry මා … චින්තෙථ is given as
  “නොසිතමි” (I do not think): “නොසිතව්”.
- 11:2 clause-missing (3858): එවං ඛො ත්වං භික්ඛු, ධාරෙහි මයා චත්තාරි අරියසච්චානි දෙසිතානි is not translated; added
  in the words of 11:1. In the same entry වදෙය්ය stands as “කියන්නෙමි” (I say): “කියන්නේ නම්”, as 11:1.
- 11:5 and 12:2 pali-left-in (3859, 3860, Avijjā and Vijjā): the whole opening, the monk's coming and his question,
  is left in Pāli. Translated in the words text-apz has for the same passage in the Khandha saṃyutta.
- 12:5 wrong-word (3861): in the fourth part the Sinhala repeats the third truth (“දුක්ඛ නිරෝධාර්‍ය්‍ය සත්‍ය වේයයි”)
  for ඉතිපිදං දුක්ඛනිරොධගාමිනී පටිපදා අරියසච්චන්ති.
- 12:8 clause-missing (3862): the Pāli writes all four closing sentences out; the Sinhala gives “...” for the second
  and third. The same kind of row as run 33's four and run 34's two; the issue text lists the nine of the Saṃyutta
  so that the maintainer can skip them together.
- 28:1 wrong-number (the Vāla sutta): සතධා භින්නස්ස වාළස්ස (BJT's Sinhala “සියක්වර පැළූ”) is given as
  “සත්කඩක් කොට” (seven), the reading සත්තධා of the other editions, which BJT has only in its footnote. The BJT
  Pāli decides and BJT's own Sinhala does not read seven, so it is in the main file; the issue text says he may skip
  it. The owner may drop it if he finds an edition difference below the bar.
- 29:0 and 29:1 clause-missing (the Andhakāra sutta): the Pāli has තෙ ජාතිසංවත්තනිකෙසු සඞ්ඛාරෙසු අභිරමන්ති … අභිරතා
  … අභිසඞ්ඛරොන්ති (29:1: නාභිරමන්ති -පෙ- අනභිරතා -පෙ- නාභිසඞ්ඛරොන්ති) before (අන)අභිසඞ්ඛරිත්වා; the Sinhala of both
  begins at “රැස් කොට” / “රැස් නොකොට” with no mark. Added in the words of 26:3 and 26:4 (the Pariḷāha sutta, which
  has the passage), with -පෙ- where the Pāli has it.
- 46:17 pali-left-in (3957): “-පෙ- යොගො කරණීයොති.” at the end; “වීර්යය කළ යුතුය”, as 45:6.
- 50:5 pali-left-in (3977, the last sutta): දුක්ඛස්ස අරියසච්චස්ස -පෙ- … අරියසච්චස්ස. තස්මාතිහ left in Pāli. The Pāli
  entry writes the four truths out, so they are written out.

Unsure: none.

Left alone:
- Entries that write out what the Pāli abbreviates with -පෙ- (the closing sentence in most of the file; 32:6–34:8 and
  35:3, the simile suttas; 39:3, which also writes out the setting), and entries that give “...” or -පෙ- where the
  Pāli has -පෙ-: no row. 22:3 has three directions for the Pāli's four, of which the Pāli abbreviates two.
- 25:2, 26:3, 26:4, 29:0, 29:1 address the one monk (භික්ඛු) as “මහණෙනි”: number of address only, as `sn-1-3` 72:0.
- One word dropped: පාපකෙ (2:5), අරහං (14:8), උපායාස in one of 29:0's lists; 31:0 has no word for අප්පමත්තකං.
- 18:0 gives තාලපක්කං as “තල් කොළයක්” (the other editions' තාලපත්තං; one word in a simile, not a number; BJT's
  footnote has the reading); 20:6 gives ආචික්ඛනා once as “දැකීමක්”, once as “කීම”; 31:3 and 34:8 give සත්ත
  මුග්ගමත්තියො / සාසපමත්තියො පාසාණසක්ඛරා as one pebble the size of seven beans or seeds; 10:4 gives the question ධාරෙථ
  නො as a command; 18:0 has one clause twice: loose or stock wording, no row. The owner may want to tell the
  maintainer of 18:0's තල් කොළයක් together with 28:1.
- de Zoysa's marks “[1]” … “[5]” (36:3, 39:3) and the bracketed gloss in 15:11: no row.
- The uddāna verses (22:6, 38:8, 40:14, 42:17, 44:5) stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,618 of 5,250 entries, all in the Aṅguttara (28 files, from `an-1`). Next run: `an-1`.

## 2026-11-14 (run 36) — the Aṅguttara begun: `an-1`, `an-2`, `an-3`, `an-3-2` finished

Commit e4db85e (pinned). Step 1: 114 entries, each read in full against its Pāli: all 44 of `an-1`, all 15 of
`an-2`, all 20 of `an-3`, all 35 of `an-3-2`. The four files are finished and their batches built
(`batches/an-1_e4db85e.tsv` 3 rows, `an-2` no rows, `an-3` 8 rows, `an-3-2` 8 rows; no unsure rows), nothing refused.

Confirmed (main files):
- `an-1` 19:1 and 19:8 pali-left-in (1. 10. 34-42., 1. 11. 2-10.): in the last four items the Pāli words අනාචිණ්ණ,
  ආචිණ්ණ, අපඤ්ඤත්ත, පඤ්ඤත්ත stand untranslated (“අනාචිණ්ණ දේ ආචිණ්ණ යැයි පවසත් ද”) and තථාගතෙන is not there.
  Translated as text-apz has the same items in `an-10` (“පුරුදු කරණ ලද්ද”, “පනවන ලද්ද”), in the form the entry
  gives the items before them.
- `an-1` 37:5 clause-missing (1. 16. 4. 16-18.): the Pāli entry opens with the Jambudīpa simile written out; the
  Sinhala begins at “එපරිද්දෙන්ම”. Added in the words of the peyyāla's first sutta (page 35). In the same entry
  තිරච්ඡානයොනියා පච්චාජායන්ති, පෙත්තිවිසයෙ පච්චාජායන්ති are left in Pāli: as 37:7.
- `an-3` 13:2 clause-missing (§21, Saviṭṭha): the opening එවං මෙ සුතං … ජෙතවනෙ අනාථපිණ්ඩිකස්ස ආරාමෙ is not
  translated: added in the words of §25 of the same file.
- `an-3` 13:4 clause-missing: the sentence ඉමෙ ඛො ආවුසො තයො පුග්ගලා සන්තො සංවිජ්ජමානා ලොකස්මිං is not
  translated (the entries beside it have it).
- `an-3` 15:9 negation, and 15:8 with it (the Gilāna sutta's third person): ලභන්තො’ව … නො අලභන්තො (only when he
  gets to see the Tathāgata and hear the Dhamma) is given as “ලබන්නේම නොලබන්නේ හෝ” (whether or not he gets it),
  which is the second person's case. 15:8 is outside the step's list (de Zoysa's own words); it has the same
  two phrases and is the entry 15:9 repeats, so it has a row too.
- `an-3` 33:4 wrong-number, and 33:2, 33:7, 33:10 with it: අට්ඨඞ්ගසුසමාගතං (the uposatha of eight factors) is
  “ගුණාඞ්ගයකින් යුක්තවූ”, without the eight; the verse stands four times on the page in the same words (three of
  the four are outside the step's list). The owner may drop the three if he wants only the step's entries.
- `an-3-2` 5:7 clause-missing (verse 9): වෙස්සෙ is missing from the list of births.
- `an-3-2` 32:9 pali-left-in (§16, Sāḷha): “එවං මෙ සුතං :” at the head of the entry.
- `an-3-2` 35:2 clause-missing: in place of the ten grounds (මා අනුස්සවෙන … මා සමණො නො ගරූති), which the Pāli
  writes out, the Sinhala has “... [සම්පූර්ණ උපදෙස] ...”, a placeholder. Written out in the words of 33:0.
- `an-3-2` 33:0, 34:1 clause-added and 34:0 clause-missing (the Sāḷha sutta; outside the step's list, read because
  35:2 quotes them): each opens with “තොප විසින් සැක ෂාංකා ඉපදවීමට සුදුසුය …”, the Kesaputti sutta's අලං හි වො
  කඞ්ඛිතුං, which the Sāḷha sutta's Pāli does not have anywhere; taken out (as in 35:2). 34:0 also gives “-පෙ-”
  for nine of the ten grounds the Pāli writes out, and 34:1 has two of the grounds twice.
- `an-3-2` 34:4 pali-left-in: “අදොසො ඇත්තේද?” (the entries beside it: “අලෝභය”, “අමෝහය”): “අද්වේෂය”.
- `an-3-2` 60:0 pali-left-in: the second sentence (ඉමානි ඛො භන්තෙ, තීණි ගන්ධජාතානි …) is left in Pāli.

Unsure: none.

Left alone:
- අමොඝං (රට්ඨපිණ්ඩං භුඤ්ජති) has no word in `an-1` 39:9 and 42:9, nor in de Zoysa's own 39:7 beside them: his stock
  sentence, one word; no row. The owner may want to ask the maintainer once, as with සො ධම්මං දෙසෙති in the DN.
- `an-3-2` 29:9 and 31:1 (the Kesaputti sutta's “what we said” entries) repeat the three sentences on doubt from
  28:3, which their Pāli entries do not repeat: a restatement of nearby Pāli, no row. 31:1's opening
  (“කාලාමයෙනි, මෙසේ කාලාමයෙනි,”) and its “උපසම්පදාව වාසය කරන්නාහුය” are clumsy, not wrong.
- Entries that write out what the Pāli abbreviates (`an-1` 32:1, 42:7, 42:9; `an-2` 49:5; `an-3-2` 9:5, 32:7,
  78:8, 85:6), and “...” where the Pāli has -පෙ- (`an-3` 31:1).
- One word dropped or loose: පාපං in `an-3-2` 84:4, 84:5, 85:5, 85:6 (“ස්වල්ප මාත්‍ර කර්මය”); දොමනස්සං once in 2:2;
  අලපිතං in `an-1` 19:1; සම්මොසාය as “සම්මෝහය” in `an-1` 18:3; අප්පමාණවිහාරී as “රහත් භික්‍ෂුවක්” (the
  commentary's reading) in `an-3-2` 84:5.
- Pāli terms kept as names with a gloss in brackets (`an-2` 48:9, the Vinaya acts; `an-3` 36:1; `an-3-2` 18:0).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,504 of 5,250 entries, all in the Aṅguttara (24 files, from `an-3-3`). Next run: `an-3-3`.

## 2026-11-14 (run 37) — `an-3-3`, `an-4`, `an-4-2`, `an-4-3` finished

Commit e4db85e (pinned). Step 1: 111 entries, each read in full against its Pāli: all 23 of `an-3-3`, all 22 of
`an-4`, all 44 of `an-4-2`, all 22 of `an-4-3`. The four files are finished and their batches built
(`batches/an-3-3_e4db85e.tsv` 3 rows, `an-4` 2 rows, `an-4-2` and `an-4-3` no rows; no unsure rows), nothing refused.

Confirmed (main files):
- `an-3-3` 26:14 clause-missing (the warrior simile, “far-shooter”): the Pāli writes all five aggregates out; the
  Sinhala gives “...” for the list under විඤ්ඤාණං and leaves යා දූරෙ වා සන්තිකෙ වා out under feeling, perception
  and formations. Written out in the words the entry has under form.
- `an-3-3` 28:3 pali-left-in (Kesakambala): “නත්ථි කම්මං, නත්ථි කිරියං, නත්ථි විරිය”න්ති is left in Pāli;
  translated as 28:4 has it.
- `an-3-3` 28:5 clause-missing (outside the step's list, read beside 28:3): තෙපි භගවන්තො කම්මවාදා චෙව භවිස්සන්ති
  කිරියවාදා ච විරියවාදා ච is not translated; added in 28:4's words. The owner may drop it if he wants only the
  step's entries.
- `an-4` 20:7 wrong-word (Uruvela): සමාධිසම්පන්නතරං is “ශීලයෙන් වැඩිවූ”, the word of the entry before.
- `an-4` 36:7 pali-left-in (Vassakāra): the first sentence, අහං හි බ්රාහ්මණ, බහුජනහිතාය පටිපන්නො බහුජනසුඛාය, is
  left in Pāli; translated in the words of 36:2.

Unsure: none.

Left alone:
- `an-4` 24:10 (Kāḷaka): තමහං අබ්භඤ්ඤාසිං and තං තථාගතස්ස විදිතං are given as one clause (“තථාගතයන් විසින්
  ප්‍රකටව දැන ගන්නා ලදී”): two near-synonymous clauses merged, no row.
- `an-3-3` 37:11 spells the term ආගාළ්හ as “ආහාළ්හ” twice: a spelling, no row.
- `an-4-2` 44:3 ends with a stray “භවත් ගෞතමයන් වහන්ස, ඉතා යහපති” after the sentence that already says it; `an-4`
  36:6 and `an-4-2` 22:12 are clumsy sentences with nothing missing; `an-3-3` 28:4 gives පටිබාහති in the words of
  28:3 (“මෙබඳු වාද ඇත්තේ”): loose, no rows.
- Entries that write out what the Pāli abbreviates (`an-3-3` 32:10; `an-4-3` 3:2) and the “(පෙර පරිදි වේ)” entries
  of `an-3-3` page 35, where the Pāli has -පෙ-.
- One word loose: සොරච්චෙන as “පිරිසිදු ස්වභාවයෙන්” (`an-4-3` 12:9); සමුස්සයා as “මානයන්” (`an-4` 40:5).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,393 of 5,250 entries, all in the Aṅguttara (21 files, from `an-4-4`). Next run: `an-4-4`.

## 2026-11-14 (run 38) — `an-4-4`, `an-4-5`, `an-5` finished

Commit e4db85e (pinned). Step 1: 103 entries, each read in full against its Pāli: all 50 of `an-4-4`, all 37 of
`an-4-5`, all 16 of `an-5`. The three files are finished and their batches built (`batches/an-4-4_e4db85e.tsv` 7 rows,
`an-4-5` 1 row, `an-5` no rows; no unsure rows), nothing refused.

Confirmed (main files):
- `an-4-4` 32:1 pali-left-in (fear of death): the first Pāli sentence, ඉධ බ්රාහ්මණ එකච්චො කාමෙසු අවීතරාගො හොති …
  අවිගතතණ්හො, stands in the text before its own translation; taken out.
- `an-4-4` 46:1 pali-left-in: “ඉධ පන භික්ඛවෙ එකච්චො (නමුත් මහණෙනි මෙහි ඇතමෙක්)”; the Pāli taken out, the
  translation kept.
- `an-4-4` 47:0 pali-left-in: “තථා හි අයමායස්මා (…) ගම්භීරං අත්ථපදං (…) උදාහරණය නොකරයි...” stands before the
  sentence that translates the same clause in full; the Pāli and the half-sentence taken out.
- `an-4-4` 47:1 pali-left-in: “තථා හි (එසේ හෙයින්)”; the Pāli taken out.
- `an-4-4` 49:1 clause-missing (Bhaddiya): the quoted teaching stops after the ten grounds; ඉමෙ ධම්මා අකුසලා …
  අථ තුම්හෙ භද්දිය, පජහෙය්යාථ, which the Pāli writes out after its -පෙ-, is not translated. Added in the words of
  48:4 (copied by script).
- `an-4-4` 52:5 pali-left-in (Vappa): the opening sentence එකං සමයං භගවා සක්කෙසු විහරති කපිලවත්ථුස්මිං
  නිග්රොධාරාමෙ is left in Pāli; translated as text-apz has it elsewhere in the Aṅguttara.
- `an-4-4` 62:0 wrong-word: රජාපථො (a path of dust) is “රාජාපථයකි” (a royal road); put as text-apz has the phrase
  elsewhere (“රාගාදී කෙලෙස් සහිත මාර්ගයෙකි”).
- `an-4-5` 20:1 clause-added (bright kamma): after the four abstentions the Sinhala adds five items the Pāli entry
  does not have (abstaining from drink, virtuous, of good character, living at home free of stinginess, not abusing
  ascetics and brahmins; BJT's Sinhala has none of them); taken out.

Unsure: none.

Left alone:
- `an-4-4` 61:6: ඉමං ලොකං has no word (“දෙවියන් සහිත … ප්‍රජාවද දෙවි මිනිසුන්ද … ප්‍රකාශ කරති”): two words, the
  sense unchanged; no row.
- `an-4-4` 36:1: නිබ්බෙධිකපඤ්ඤො is “කලකිරෙන ප්‍රඥා ඇත්තේ” (de Zoysa reads it by නිබ්බිදා; BJT: “කෙලෙස් බිඳ ලන
  නුවණ”). A reading of the word, not an omission; no row. The owner may want to ask the maintainer.
- `an-4-4` 60:6: උබ්බට්ටකො has no word of its own beside ආසනපටික්ඛිත්තො, and උක්කුටික carries an odd gloss
  “(ප්‍රවීණව)”; 60:3 gives එකාහිකං as “එක් වරක්”: one word loose each, no rows.
- Pāli terms in brackets after their Sinhala (`an-4-4` 47:0 “රළ ගැසීම (ඌමිඝාතො)”, 47:1 “(උම්මග්ගො)”,
  “(අභිනීහාරො)”, “(පඤ්හසමුදාචාරො)”): glosses, left.
- `an-4-4` 53:2 says the third condition twice (a restatement); 38:6 and 48:6 are clumsy with nothing missing.
- `an-4-5` 19:11 and 20:7: කතමානි චත්තාරි? is translated at the head of the next entry (19:12) or not at all (20:7,
  where the next entry in the step's list opens a question of its own): a question formula, no row.
- Entries that write out what the Pāli abbreviates (`an-4-4` 11:5, 41:2, 48:6, 67:0; `an-4-5` 19:7, 20:2, 20:3,
  34:6, 41:5).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,290 of 5,250 entries, all in the Aṅguttara (18 files, from `an-5-2`). Next run: `an-5-2`.

## 2026-11-14 (run 39) — `an-5-2`, `an-5-3` finished

Commit e4db85e (pinned). Step 1: 98 entries, each read in full against its Pāli: all 33 of `an-5-2`, all 65 of
`an-5-3`. The two files are finished and their batches built (`batches/an-5-2_e4db85e.tsv` 3 rows,
`an-5-3_e4db85e.tsv` 2 rows; no unsure rows), nothing refused.

Confirmed (main files):
- `an-5-2` 28:1 wrong-word (the third warrior, applied to the monk): the closing sentence says “this third warrior is
  found in the world”; the Pāli has තතියො යොධාජීවූපමො පුග්ගලො … භික්ඛූසු (the third person like a warrior, among the
  monks). Put in the words of 23:4.
- `an-5-2` 46:17 wrong-word: ආනාපානසතිං භාවෙන්තො is “සේවනය කරන්නේ”, the word of the sutta before (ආසෙවන්තො,
  46:11); the three suttas (46, 47, 48) differ only in this word. Made “වඩන්නේ”.
- `an-5-2` 46:15 wrong-word (outside the step's list, read beside 46:17): the same word in the opening of the same
  sutta. The owner may drop it if he wants only the step's entries.
- `an-5-3` 0:18 other-entry-text: the sutta's closing sentence (ඉමෙහි ඛො … පඤ්චහි ධම්මෙහි) is given as its opening,
  “by five things …” with the question “කවර පසකින්ද යත්:”, which the Pāli entry does not have. Made the closing
  statement (two edits).
- `an-5-3` 26:0 wrong-person: in the monk's own thought තථාරූපා මෙ ධම්මා බහුස්සුතා is “මොහු විසින්” (by him), the
  wording of the third-person entry before; made “මා විසින්”. (The same entry keeps third-person verb endings,
  “වේද”, “කෙරේද”, after “මම වනාහි”, and ends “… යන පසිනි”: clumsy, left as they are.)

Unsure: none.

Left alone:
- `an-5-3` 9:9: භාවනීයො is “බුහුමන් කරන්නෙක්” (the unpleasant twin 9:6 has “බුහුමන් නැත්තෙක්”): one word loose.
- `an-5-3` 16:5: දූපට්ඨාකො (hard to tend) is “උපස්ථාන කරන්ට නොහැකිවේ”: loose, no row.
- `an-5-3` 35:7: සාධු has no word; `an-5-2` 6:2 gives පක්ඛායන්ති twice (“වැටහෙත්, පැමිණ සිටිත්”): nothing missing.
- Entries that write out what the Pāli abbreviates (`an-5-2` 29:1, the eleven similes of sensual pleasures;
  `an-5-3` 25:8) and “...” where the Pāli has -පෙ- (`an-5-3` 6:12, 6:14, 24:4).
- Uddāna entries (`an-5-2` 44:6; `an-5-3` 8:7, 14:6, 19:21, 32:6): key words, as they stand.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,192 of 5,250 entries, all in the Aṅguttara (16 files, from `an-5-4`). Next run: `an-5-4`.

## 2026-11-14 (run 40) — `an-5-4`, `an-5-5` finished

Commit e4db85e (pinned). Step 1: 94 entries, each read in full against its Pāli: all 36 of `an-5-4`, all 58 of
`an-5-5`. The two files are finished and their batches built (`batches/an-5-4_e4db85e.tsv` 3 rows,
`an-5-5_e4db85e.tsv` 2 rows; no unsure rows), nothing refused.

Confirmed (main files):
- `an-5-4` 16:6 pali-left-in: the entry opens “ඉමෙහි ඛො ස්වාමීනි, ධර්‍ම පසකින් …”; the Pāli words taken out,
  “ස්වාමීනි, මේ ධර්‍ම පසකින් …”.
- `an-5-4` 34:1 clause-missing (Gavesī, the third round): the lay followers' first sentence, අය්යො ඛො ගවෙසී අම්හාකං
  බහුකාරො පුබ්බඞ්ගමො සමාදපෙතා, is not translated; in its place stands “… ශීලයන්හි සම්පූර්‍ණ කිරීම ඇත්තෙක්
  වන්නේය”, the wording of the first round (33:2), which this Pāli entry does not have. Put in the words of 33:6
  (copied by script).
- `an-5-4` 41:4 clause-missing (Doṇa, the brahmin like Brahmā): the Pāli writes the passage on equanimity out in
  full; the Sinhala gives “එසේ දෙවන දිශාවද... මුළු ලොවම උපේක්‍ෂා සහගත සිතින්... පැතිර වාසය කරයි”. Written out
  in the words the same entry has for loving-kindness (copied by script). Of the same kind as the “...” rows of runs
  33 and 34; the owner may drop it with them if he wants.
- `an-5-5` 25:8 wrong-number: the third sentence says the third jhāna a second time where the Pāli has චතුත්ථං
  ඣානං; made “සතරවන” (as 25:6).
- `an-5-5` 26:17 wrong-word: the second sentence says the fruit of stream-entry a second time where the Pāli has
  සකදාගාමිඵලං; made “සකෘදාගාමී” (as 26:14).

Unsure: none.

Left alone:
- `an-5-5` 25:3, 25:6, 26:3, 26:6, 26:12, 27:3, 27:6: the closing question කතමෙ පඤ්ච has no “කවර පසක්ද යත්”
  (the entries write the abbreviated jhānas or fruits out as whole sentences): a question formula, no rows, as in
  run 38.
- `an-5-5` 33:2: මුණ්ඩසාවකො is “නිඝණ්ඨ ශ්‍රාවක” and ජටිලකො “තාපස”: BJT's Sinhala reads the same (“නුවටසවු”,
  “දුළුලු”); no row.
- `an-5-4` 16:6 and `an-5-5` 14:15: සබ්රහ්මචාරීනං is “බ්‍රහ්මචාරීන්ට”; `an-5-4` 7:2 පඤ්ඤාකථා is “talk about the
  wise”; `an-5-4` 41:4 divides සංසුද්ධගහණිකො යාව සත්තමා පිතාමහයුගා oddly: loose wording, nothing missing.
- Entries that write out what the Pāli abbreviates (`an-5-4` 14:6; `an-5-5` 22:6 and the jhāna and fruit suttas of
  pages 25–27), and uddāna entries (`an-5-4` 8:14, 56:5; `an-5-5` 3:20, 22:12).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 1,098 of 5,250 entries, all in the Aṅguttara (14 files, from `an-6`). Next run: `an-6` (134 entries;
about 100 of them).

## 2026-11-14 (run 41) — `an-6` finished

Commit e4db85e (pinned). Step 1: 134 entries, each read in full against its Pāli: all of `an-6` (the file was
finished rather than stopped at 100, the last 26 entries being short). Its batch is built
(`batches/an-6_e4db85e.tsv` 22 rows, no unsure rows), nothing refused. `batches/an-5-4_e4db85e.tsv` was rebuilt
(now 5 rows) and `verdicts/an-11.json` begun, for the “ඵලය” rows below.

Confirmed (main files):
- `an-6` 15:0 negation-reversed (Nakulamātā): in the second list “වෙන්වූ” stands before the wrong item, “වෙන්වූ
  සැනසීම ඇත්තාවූ … සැක ඇත්තාවූ” (comfort gone … having doubt) for අස්සාසප්පත්තා … විගතකථංකථා; the word moved
  back, as in the first list of the same entry.
- `an-6` 27:0, 27:1, 27:2, 27:3, 28:5, 28:6, 29:0, 29:2, 29:3 clause-missing (the six recollections, the Buddha's
  sutta and Mahākaccāna's): the Pāli writes “his mind is not obsessed by lust, by hatred, by delusion; it is
  straight, gone out from greed” out in every item; the Sinhala gives “...” for hatred and delusion (in 27:0–27:3
  also for නික්ඛන්තං මුත්තං වුට්ඨිතං ගෙධම්හා). Written out in the words of 26:13 and 26:15, where the same
  sentences stand in full (copied by script). In 27:3 the deities' recollection, which the Pāli writes out (the
  seven classes, those beyond, the sentence on faith), is “the first class ... I too have such wisdom”; in 29:2 and
  29:3 the words of the recollection are not translated at all (“… සිහි කරයි...”), and in 29:3 “his own and those
  deities' faith, virtue, learning, generosity and wisdom” is “the deities”. Filled from an-11 20:1, 27:2 and 27:3
  (copied by script), with -පෙ- where the Pāli has it. These nine are of the same kind as the “...” rows of runs
  33, 34 and 40; the owner may drop them together if he wants.
- `an-6` 51:0 list-item-missing (Nāgita): සහධම්මිකො වා, the third of those who may disturb the monk, is not
  translated; added as “සහධාර්මිකයෙක් (එක්ව මහණදම් පුරන්නෙක්) හෝ”, newly written.
- `an-6` 54:12, 55:0, 55:4 wrong-word (Migasālā): භගවතා ධම්මො දෙසිතො අඤ්ඤෙය්යො is “how was a different Dhamma
  taught by the Blessed One” (අඤ්ඤෙය්යො read as “different”); made “… දේශනා කරණ ලද මේ ධර්මය කෙසේ කෙසේ නම් දත
  යුතුද”, the words text-apz has for the same question in an-10-2 40:6 (copied by script). 55:4 has it twice
  (a whole proposed text, both replaced by script).
- `an-6` 56:2 wrong-subject, with 55:8 and 56:0 (outside the step's list, the same sentence in the two entries
  before): අභිනන්දන්ති සබ්රහ්මචාරී එකත්තවාසෙන (his fellows in the holy life are glad to live with him) is “he is
  glad to live with his fellows”; made “සබ්‍රහ්මචාරීහු ඔහු හා එකතුව …”. The owner may drop the two outside rows
  if he wants only the step's entries.
- `an-6` 59:0 clause-missing (the debt): under bodily misconduct මා මං ජඤ්ඤාති වාචං භාසති is not translated; the
  entry has “වචනයෙන් කියයි” under verbal and mental misconduct; put in.
- `an-6` 64:9, 65:1 wrong-word (the tree simile): ඵෙග්ගු, the sapwood, is “ඵලය” (the fruit), a misprint of
  “එළය”, which text-apz has elsewhere (an-7-2 23:5, an-11 4:1). The same misprint stands in three entries
  outside the step's list (word for word de Zoysa, so no step would read them): `an-5-4` 20:4, 20:6 (added to
  that file's verdicts, batch rebuilt) and `an-11` 3:5 (put in `verdicts/an-11.json` now; the run that reads
  `an-11` keeps it).
- `an-6` 66:0 list-items-missing (Sāriputta's praise of Ānanda): of the elders' five qualities only බහුස්සුතා is
  translated; ආගතාගමා ධම්මධරා විනයධරා මාතිකාධරා put in, in the words of 65:9 and “ආගම දත්”.
- `an-6` 74:4 wrong-sense (verse 57): න සාධුරූපං ආසීදෙ දිට්ඨිට්ඨානප්පහායිනං is “one does not even get to give
  up the good-natured sixty-two views”; rewritten as “one should not harm a good person who has given up the
  sixty-two views”, with the entry's own words.

Unsure: none.

Left alone:
- `an-6` 30:4, 48:7: නිසීදි is “සිටියේය”; 30:5 has no word for දස්සනාය; 31:3, 33:1 address “මහණෙනි” where the
  Pāli has භික්ඛු: loose, no rows.
- `an-6` 15:0, 15:4: පතිගාධප්පත්තා has no word and අපරප්පච්චයා is “උසස් ගුණ විශේෂ”; 63:10, 64:1: වුසිතවා has
  no word; 65:9: ආගතාගමා has no word (one of five; in 66:0, where four of the five are missing, it is a row);
  66:0: one of the three verbs of (5) has no word. Single words, left as the rules say.
- `an-6` 54:12: a second question, “කෙසේ නම් … සමසම ගති ඇත්තෝ වන්නාහුද”, restates the first: no row beyond the
  wrong word. 55:4: පෙත්තෙය්යො is “මට ප්‍රියවූ පිය පරම්පරාවෙන් පැවතෙන” (the other reading, පෙත්තාපියො): no row.
- `an-6` 55:6, 57:5: the sentence on Migasālā is rendered freely; 47:5: මාහං … අද්දසං වා is “I have not seen”:
  loose, nothing missing.
- `an-6` 27:4, 34:1, 35:5: “අනුස්සතිට්ඨාන” kept as a term, as BJT's Sinhala has it.
- The stray “...” in 26:15 (cov 1.0, outside the list) after “ඇද නැති බවට ගියේ වේ.”, where nothing is left out.
- Entries that write out what the Pāli abbreviates (26:12, 26:14, 56:6, 63:1), “...” or -පෙ- where the Pāli has
  -පෙ- (25:11, 33:3, 49:8, 50:0, 67:7, 68:5–68:8), and the uddāna entries (23:6, 74:10).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 964 of 5,250 entries, all in the Aṅguttara (13 files, from `an-6-2`). Next run: `an-6-2` (169
entries; about 100 of them).

## 2026-11-15 (run 42) — `an-6-2` finished

Commit e4db85e (pinned). Step 1: 169 entries, each read in full against its Pāli: all of `an-6-2` (the file was
finished rather than stopped at 100: more than half of its entries are one line, openings, closings, the
“[සාවත්ථිනිදානං]” lines and the abbreviated series at the end). Its batch is built (`batches/an-6-2_e4db85e.tsv`
5 rows, no unsure rows), nothing refused.

Confirmed (main file), all five Pāli left in the text:
- `an-6-2` 7:1 pali-left-in (the six classes of birth): the whole Pāli sentence එවමෙව ඛො ආනන්ද පූරණෙන කස්සපෙන …
  stands in the entry with its translation after it in brackets; the Pāli taken out, the translation kept.
- `an-6-2` 19:5 pali-left-in (Devadatta): “කිං නු ඛො” stands at the head of the Sinhala question; taken out.
- `an-6-2` 25:10 pali-left-in (Nibbedhika): the quoted statement “කාමා මහණෙනි වෙදිත්තබ්බා -පෙ- … වෙදිතබ්බා”ති is
  left in Pāli; put in the Sinhala of the statement itself, 24:7 (copied by script), with -පෙ- as in the Pāli.
- `an-6-2` 26:8 pali-left-in (the same sutta): the closing words “ඉදමෙතං පටිච්චි වුත්තං” are left in Pāli; made
  “මෙය සඳහා කියන ලදී”, the words of 29:4 (copied by script).
- `an-6-2` 58:15 pali-left-in: “අජ්ඣත්තබහිද්ධා ධර්‍මයන්හි”; made “අධ්‍යාත්මික බාහිර”, the words of 58:13.

Unsure: none.

Left alone:
- `an-6-2` 2:1, 2:2, 2:3 (Soṇa, the six things an arahant is intent on): the Pāli writes “ඛීණාසවො … කරණීයං අත්තනො
  අසමනුපස්සන්තො කතස්ස වා පතිචයං” and the clause on hatred out again; the Sinhala gives “... -පෙ-” for them.
  Each has the abbreviation mark, and the same sentences stand in full in 1:8 and 2:0 just before, so by the
  rule on abbreviation marks no rows. (They differ from the “...” rows of runs 33, 34, 40 and 41, where words
  were left untranslated with no -පෙ- and nowhere near in full.) A doubt about the rule, for the owner: if he
  wants these written out too, they are three small rows.
- `an-6-2` 1:7: පරික්ඛීණභවසංයොජනො, one of the arahant's eight epithets, has no word; 18:4: පරියායෙන has no word;
  19:5, 20:0: නෙරයිකො has no word beside ආපායිකො. Single words, left as the rules say.
- `an-6-2` 2:0: “(රහත් බව) ප්‍රකාශ කරයි” added to the other monk's thought; 4:1, 4:4: න ඛමනීයං is “මට රුචි දෙයක්
  නැත”; 20:2: “ඊට මේ කාලයයි” also in the Buddha's own sentence; 57:4: දොවචස්සතා is “නපුරු වචන ඇති බව”;
  18:1: “සක්කාය (ආත්ම දෘෂ්ටිය)”. Loose, nothing missing or reversed: no rows.
- `an-6-2` 36:7: de Zoysa's cross-reference “(දීඝ නිකායේ, 3 සූත්‍රයේ, 70 ඡේදයේ … යොදාගත යුතුයි.)” stands where
  the Pāli has -පෙ-: an abbreviation, no row.
- `an-6-2` 61:10: the abbreviated series keeps “දස්සනානුත්තරිය … අනිච්ච සඤ්ඤා” as key words and “පටිනිස්සග්ගය”
  as a term (60:14 has “අත්හැරීම”): key words of a peyyāla, no row. Pāli terms in brackets after their Sinhala
  (“තද විවේකයෙහි (පවිවෙක)”, “(චෙතසො වික්ඛෙපො)”) are glosses, no rows.
- The uddāna entries (32:8, 32:9, 39:11, 49:15).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 795 of 5,250 entries, all in the Aṅguttara (12 files, from `an-7`). Next run: `an-7` (90 entries).

## 2026-11-15 (run 42, continued) — `an-7` finished

The owner wrote during the run that it could go on a little longer, so `an-7` was read in the same session.
Commit e4db85e (pinned). Step 1: 90 entries, each read in full against its Pāli: all of `an-7`. Its batch is built
(`batches/an-7_e4db85e.tsv` 1 row, no unsure rows), nothing refused.

Confirmed (main file):
- `an-7` 18:9 negation-reversed (the conditions of non-decline): න පාපිකානං ඉච්ඡානං වසං ගතා is “පවිටු අදහස්වල
  වසඟයට නොගියාහු නොවෙද්ද”, a double negative (are not ones who have not come under the sway of evil wishes);
  the first “නො” taken out.

Unsure: none.

Left alone:
- `an-7` 18:9: “පාප සම්පවංක” kept as a term, the third of three synonyms; 8:6, 10:3, 10:4, 10:5, 10:11:
  “ආහුණෙය්‍ය … අඤ්ජලිකරණීය” kept as terms with their glosses; 7:5: the names of the seven anusayas. No rows.
- `an-7` 30:2, 31:10: නිද්දසො is “කල් පිරුණු” and, in 31:10, also “නිර්දෝෂී” and “කල් පත්” in the one entry:
  word choice, no row. 39:8: පතිලීයති is “නොඇලෙයි” where the other entries have “සැඟවෙයි”; 41:4: සම්පජානො
  is “මනා සිහි ඇත්තේ”: loose.
- `an-7` 48:3: the second sentence is tangled (“… අත බහා තබන ලද සැරියුත් මහ තෙරුන් වහන්සේ එකත්පසෙක හුන් නන්‍ද
  මව් වූ උපාසිකාවට …”) and has no finite verb for එකමන්තං නිසීදි, but nothing of the Pāli is missing: no row.
- `an-7` 20:4, 20:7: වොයොගං / න වොයොගං read as BJT's Pāli has it.
- Entries that write out what the Pāli abbreviates (7:11, 10:4, 10:5, 10:11) and the uddāna entries (31:13, 50:8).

Left in step 1: 705 of 5,250 entries, all in the Aṅguttara (11 files, from `an-7-2`). Next run: `an-7-2`
(134 entries; about 100 of them).

## 2026-11-15 (run 43) — `an-7` read a second time; 2 rows added

This scheduled run started while run 42 was still going on with `an-7` (it pushed its `an-7` commit while this run
was reading), so the same 90 entries were read twice, independently, at e4db85e (pinned). The two readings agree
on 18:9 (the reversed negation) and on everything left alone; run 42's commit is kept as it is, and this run adds
two rows to `verdicts/an-7.json`. The batch is rebuilt: `batches/an-7_e4db85e.tsv` 3 rows, no unsure rows,
nothing refused. No new entries were read beyond `an-7`, so that a run still open would not be doubled again.

Confirmed (main file), added by this run:
- `an-7` 49:10 clause-missing (Nandamātā, (6)): the sentence න ඛො මෙ භන්තෙ, එසොව අච්ඡරියො අබ්භුතො ධම්මො has no
  translation (only “තවත් … ධර්මයක් ඇත”); put in in the words of the same sentence in (4), 49:4 (copied by script).
- `an-7` 50:1 clause-missing (the same sutta, (7)): the same sentence, with its භන්තෙ, has no translation; put in in
  the words of (5), 49:7 (copied by script). In (3), (4) and (5) of the sutta (49:1, 49:4, 49:7) the sentence is
  translated, so these two are omissions, not a way of rendering; by the rule of 2026-11-13 a sure omission goes
  in the main file even when the sense can be pieced together (“තවත්”, “අනිකුදු”).

Unsure: none.

Left alone, beyond run 42's list:
- `an-7` 1:4: “කවර සතකින්ද යත්?” at the head of the entry repeats the question of the entry before: a restatement.
- `an-7` 19:1, 19:8, 19:15 (සන්දිස්සන්ති), 18:2 (යාවකීවඤ්ච as “යම් හෙයකින්”), 34:7 (සයං පඨමං සමාරම්භති … හන්තුං as
  “… මරත්වායි, තෙමේ පළමුකොට මරයි”), 41:4 (විධාසමතික්කන්තං as “මානය ඉක්මවූ”): loose, nothing missing or reversed.
- `an-7` 48:3: සන්තප්පෙසි has no word beside සම්පවාරෙසි: a single word.
- `an-7` 36:14: the paragraph number “49.” is not bold as in the Pāli: form, no row.
- A doubt for the owner on 8:6, 10:3, 10:4, 10:5, 10:11: the epithets “ආහුණෙය්‍ය … අඤ්ජලිකරණීය” stand as terms with
  their meaning in brackets after them (BJT's Sinhala keeps them as terms in 8:6). Both readings left them; if the
  maintainer counts them as Pāli left in with its translation beside it, they are five rows a script can make.

For the owner: two runs overlapped today (run 42 was extended in a conversation while the hourly task fired).
Nothing was lost, but the shared lock the Nikāya sites' autopilots use is not in this repository.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 705 of 5,250 entries, all in the Aṅguttara (11 files, from `an-7-2`). Next run: `an-7-2` (134
entries; about 100 of them).

## 2026-11-15 (run 44) — `an-7-2`, the first 102 entries

Commit e4db85e (pinned). Step 1: 102 of the 134 entries of `an-7-2` (0:7 – 57:7), each read in full against its
Pāli. The file is not finished, so its batch is not built yet; `verdicts/an-7-2.json` has 14 rows and 1 unsure,
tested with the batch tool (nothing refused).

Confirmed (main file):
- `an-7-2` 2:4 pali-left-in (the seven destinations of persons): “න භවිස්සති” stands untranslated in the Sinhala
  sentence (“නොවූයේය, මට නොවන්නේය. න භවිස්සති, මට ඇති නොවන්නේය”); made “ඇති නොවන්නේය”, the sentence's own words
  for භවිස්සති. The same words stand in 2:3, 4:1 and 4:6, which are outside the step-1 list (90% or more de Zoysa);
  each was read in full and has a row too, since the error is the same. 4:6 also keeps the bracketed
  “(චෙතොවිමුත්තිං පඤ්ඤාවිමුත්තිං)” in Pāli; given in the words of 36:2.
- `an-7-2` 32:5, 32:7, 32:8, 33:0, 33:1 clause-missing (the seven qualities, ධම්මඤ්ඤූ … පරිසඤ්ඤූ): the Pāli writes
  the list or the quoted thought out in the second sentence (and, but for 32:5, in the third); the Sinhala gives
  “...” for it. Written out in each entry's own words, copied by script (in 33:0 and 33:1 without the glosses in
  brackets, which stand at the first use). This is the place `CLAUDE.md` names for the rule (“an-7-2 page 33”).
- `an-7-2` 36:3, 36:4 pali-left-in (the Pāricchattaka sutta): ඉත්ථන්නාමො is left as “ඉත්ථන්නාම ඇති” (five times
  in the two entries, nowhere else in text-apz) and දිට්ඨෙව ධම්මෙ as “දිට්ඨධම්මයෙහි”; made “අසවල් නම් ඇති”, on the
  entries' own “අසවල් ගමින්”, and “මෙලොවම”, the word of 36:2. In 36:4 the second announcement also gives “...” for
  ඉත්ථන්නාමස්ස ආයස්මතො … පබ්බජිතො, which the Pāli writes out; written out in the entry's own words in the same row.
- `an-7-2` 39:0, 39:2, 39:4 wrong-person (Sāriputta's reflection): Sāriputta speaks to the Buddha (භන්තෙ) and the
  Sinhala has “මහණෙනි” at that one place; made “ස්වාමීනි”, the word of 38:2 and 38:3. Of the same kind as the three
  rows of `sn-5-11` (run 34); the owner may drop them together if he finds them below the bar.

Unsure:
- `an-7-2` 6:6 list-items-missing (Tissa the Brahmā): the Pāli ends සඋපාදිසෙසෙ වා සඋපාදිසෙසොති, අනුපාදිසෙසෙ වා
  අනුපාදිසෙසොති; the Sinhala gives only the alternative that fits the person (“අනුපාදිශෙෂයෙහි අනුපාදිශෙෂයයි”).
  7:0 and 7:1 (outside the list) do the same, 6:5 and 7:2 give both, so it may be meant as a rendering.

Left alone:
- `an-7-2` 0:7: the one monk addressed as “මහණෙනි” (number of address only); 0:8, 1:1: තථාගතො is “සත්ත්‍වයා”, as
  BJT's Sinhala glosses it.
- `an-7-2` 1:3: “ජරා, මරණ, ශොක, පරිදෙව, දුක්ඛ, දොමනස්ස, උපායාස” kept as terms; 35:0–36:1: “ජාලකජාත”, “ඛාරකජාත”,
  “කුඩුමලකජාත”, “කොකාසකජාත” kept as terms with a gloss at the first use; 54:5: the names of the seven ways of
  settling a case; 32:6–33:1: “අත්ථඤ්ඤූ … පරිසඤ්ඤූ” with their glosses. No rows.
- `an-7-2` 30:2 (the troops of the frontier town): චෙලකා චලකා have the one rendering “වස්ත්‍ර සොළවන”; whether
  both are meant by it cannot be told. 29:0: බහුං has no word; 14:3: the address මොග්ගල්ලාන has no word. Single
  words.
- `an-7-2` 34:2: න අත්ථමඤ්ඤාය ධම්මමඤ්ඤාය ධම්මානුධම්මපටිපන්නො is “not knowing the meaning, not knowing the Dhamma,
  not practising”; BJT's Sinhala takes the negation with the last word only. A reading, no row.
- `an-7-2` 1:5 (එවං අව්යාකරණධම්මො), 14:4 (ආවිඤ්ජෙය්යාසි as “යා කරන්නෙහිය”), 30:3 (පරිහරති as “වඩයි”), 48:1 (අම්හං
  as “මාගේ”), 57:7 (අධිමුච්චමානො, පරියොගාහමානො): loose, nothing missing or reversed.
- Entries that write out what the Pāli abbreviates (52:4), “...” where the Pāli has -පෙ- (32:3, 34:5, 35:7–36:1,
  37:4), and the uddāna entries (54:9, 56:24).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 603 of 5,250 entries, all in the Aṅguttara (10 files; `an-7-2` has 32 left). Next run: the rest of
`an-7-2` and its batch, then `an-8`.

## 2026-11-15 (run 45) — the rest of `an-7-2` (32 entries) and `an-8` (82 entries)

Commit e4db85e (pinned). Step 1: the last 32 entries of `an-7-2` (57:12 – 61:10) and all 82 entries of `an-8`,
each read in full against its Pāli. Both files are finished and their batches built, nothing refused:
`batches/an-7-2_e4db85e.tsv` 14 rows and 1 unsure (all from run 44; this run added none),
`batches/an-8_e4db85e.tsv` 6 rows, no unsure.

Confirmed (main file):
- `an-8` 35:4 wrong-person (the eight unruly men, (2)): මඤ්ඤසි, the second person inside the monk's retort
  (ත්වම්පි නාම භණිතබ්බං මඤ්ඤසීති), is given as “… තොපටද කිය යුතුය’ යි හඟිමි” (“I think”), outside the quotation;
  made “තොපත් කියයුත්තෙකු කොට හඟින්නෙහිදැ’ යි”, the words text-apz has for the same Pāli sentence in `an-3-2`
  (copied by script, with the entry's own “තොප”).
- `an-8` 36:3 pali-left-in (the same sutta, (6)): “මේ ඡට්ඨො පුරුෂ දෝෂයයි”; made “සවැනි”, the word of 35:0.
- `an-8` 37:1 wrong-subject (the same sutta, the closing sentence): ඉමෙ … අට්ඨ පුරිසඛලුඞ්කා අට්ඨ ච පුරිසදොසා is
  given as the closing sentence of 35:2 on the horses (“අශ්ව ඛලුඞ්කයෝ … අශ්ව දෝශ”); the two words made “පුරුෂ”.
- `an-8` 47:2 clause-missing (the Uposatha sutta): යෙ දිස්වා දිස්වා අසුරා මහාසමුද්දෙ අභිරමන්ති has no translation;
  put in in the words of 48:0 and 47:3 (copied by script).
- `an-8` 70:4 pali-left-in (Anuruddha, the eight thoughts of a great man): the statements keep the Pāli words with
  Sinhala endings (“සන්තුට්ඨයාටය”, “පවිවිත්තයාටය”, “සඞ්ගණිකාරාමයාට”, “මුට්ඨස්සතියාට”, “දුප්පඤ්ඤයාට”,
  “නිප්පපඤ්චාරාමයාටය” …); each is given in the words in which the same statement stands in the exposition (71:1,
  71:2, 72:0–72:4), copied by script. “අල්පෙච්ඡ”, “මහිච්ඡ” and “කුසීත” are left, as the exposition keeps them.
  For the owner: this row goes further than the single stray words of earlier rows (thirteen words in one entry);
  the reading is not in doubt, so it is in the main file, but he may want to look at it before posting. The last
  statement follows 72:4, where de Zoysa gives පපඤ්ච as “ප්‍රමාදය”.
- `an-8` 97:2 clause-missing (Bojjhā): ඉදං ඛො පනෙතං බොජ්ඣෙ, සන්ධාය භාසිතං has no translation; put in in the
  words of 97:0 (“මේ සඳහා කියන ලදී.”, copied by script).

Unsure: none.

Left alone:
- `an-7-2` 57:12 – 61:10: the abbreviated peyyāla entries, one to one with the Pāli. 58:17 has “ඵොට්ඨබ්බ
  විචාරයෙහි” where the entries beside it say “ස්පර්‍ශ” (BJT's Sinhala keeps “පොට්ඨබ්බ” in 58:9): a term, no row.
  60:16 – 61:10 have no “මහණෙනි” for භික්ඛවෙ: a single word of address.
- `an-8` 66:4: ඛණං has no word of its own (“ශාසන බ්‍රහ්මචරියාව ප්‍රතිවේධ කළාහුය”): a single word, in apposition.
  66:5: ගුත්තො … විහරෙ in the plural: loose.
- `an-8` 107:4, 108:2: පරස්ස ලොකො ආරද්ධො හොති as “පරලොව සතුටුවන්නී වෙයි”; 16:1: සතිසම්පජඤ්ඤ as “සම්‍යක් සිහිය”;
  38:6, 38:8: කුසලො සහිතාසහිතස්ස as “සාහිත්‍යය අසාහිත්‍යය දන්නෙ”: loose, nothing missing or reversed.
- `an-8` 33:1 (“ආහුණෙය්‍ය වෙයි”), 34:3 – 37:1 (“ඛලුඞ්ක”), 39:4, 39:9 (“ආකල්ප”, “වනභංග”): terms that BJT's Sinhala
  keeps too. 57:1: the one layman addressed as “ඇවැත්නි” (number of address only).
- Entries that write out what the Pāli abbreviates (10:1, 10:3, 10:5, 29:2, 61:1, 64:0, 64:1) and the uddāna (73:7).

No run overlapped this one (the branch had no new commit when the run ended). The add_repo tool was again not
available; the repository was already cloned with push access.

Left in step 1: 489 of 5,250 entries, all in the Aṅguttara (8 files, from `an-8-2`). Next run: `an-8-2`
(87 entries).

## 2026-11-15 (run 46) — `an-8-2` (87 entries)

Commit e4db85e (pinned). Step 1: all 87 entries of `an-8-2`, each read in full against its Pāli. The file is
finished and its batch built, nothing refused: `batches/an-8-2_e4db85e.tsv` 10 rows, no unsure.

Confirmed (main file):
- `an-8-2` 9:3, 13:5 phrase-missing (Dīghajāṇu and Ujjaya, the simile of the pond): මහතො තළාකස්ස චත්තාරි චෙව
  ආයමුඛානි චත්තාරි ච අපායමුඛානි is given with the four inlets only (“පිරෙන දොරටු සතරක් වෙත්ද”); “පිටවෙන දොරටු
  සතරක් ඇද්ද” put in, the words of 14:0 for the same sentence (copied by script). 10:0 and 14:0 have both.
- `an-8-2` 35:1 clause-missing (Māra's reminder): the Pāli abbreviates the nuns and the laymen (-පෙ-) and writes
  the passage out for the laywomen; the Sinhala gives “...” for it there (and only the first five words with the
  nuns). Written out for the laywomen in the words of 34:2, the same passage for the monks (copied by script).
  The rule of `CLAUDE.md` (“an-7-2 page 33”).
- `an-8-2` 42:5 pali-left-in (the second mindfulness-of-death sutta): the Buddha's question stands in Pāli
  (“යථා කථං පන ත්වං භික්ඛු භාවෙසි මරණසතින්ති?”); given in the words of 42:1 and 42:3. In the same row the monk's
  thought gets its last clause, බහුං වත මෙ කතං අස්ස, which has no translation; put in in the words of 44:0, where
  the Buddha repeats the thought (“මා විසින් කටයුතු දේ ඒකාන්තයෙන් බොහෝ වන්නේය”, copied by script).
- `an-8-2` 42:1, 42:3, 42:7, 43:1, 43:3, 43:5 clause-missing (the same sutta, the other monks' answers; outside
  the step-1 list, read beside 42:5): each lacks බහුං වත මෙ කතං අස්ස in the same way; the same words put in.
  41:7 (the first monk) has the clause, and so has the sutta's twin in `an-6` (20:2 – 21:2). The owner may drop
  the six if he wants only the step's entries.

Unsure: none.

Left alone:
- `an-8-2` 34:2 (outside the list, read for the wording of 35:1): විභජිස්සන්ති has no word in the list of verbs;
  a single list word, and it is carried into the text copied for 35:1 as it stands. 35:1 also has no word for the
  address පාපිම.
- `an-8-2` 46:1: නත්ථි මෙ පාපකා අකුසලා ධම්මා අප්පහීනා යෙ මෙ අස්සු … අන්තරායාය is broken into two clumsy
  sentences (“… නැත. එය ප්‍රහීන නොවූයේ නම් …”); the sense is there. 13:1: භොගෙ ඛාදති as “විනාශ කරති”; 14:0:
  කල්යාණසම්පවඞ්කො as “කල්‍යාණ මිත්‍රයන් ඇසුරු කිරීමය”; 60:6, 61:0: උපනිසසම්පන්න as “ළංවීම් සහිත”: loose, nothing
  missing or reversed.
- `an-8-2` 22:3: සුතානං has no word (“ධර්මයන් සිතෙහි දරන්නේ”); 41:4, 45:2: the address භික්ඛවොති is not quoted.
  Single words.
- `an-8-2` 16:7 – 18:5 (“ආහුනෙය්‍ය”, “පාහුනෙය්‍ය”, “දක්ඛිණෙය්‍ය”), 29:5 (“අභිභායතන”, with a gloss), 31:5
  (“නේවසඤ්ඤානාසඤ්ඤායතනය”, “සඤ්ඤාවේදයිතනිරෝධය”): terms that BJT's Sinhala keeps too. 53:8, 54:1, 54:5 have
  “මහණෙනි” in Sāriputta's talk where the Pāli entry itself reads භික්ඛවෙ.
- Entries that write out what the Pāli abbreviates (53:3, 61:0, 61:4) and the uddāna entries (18:8, 59:6).

No run overlapped this one (the branch had no new commit when the run ended). The add_repo tool was again not
available; the repository was already cloned with push access.

Left in step 1: 402 of 5,250 entries, all in the Aṅguttara (7 files, from `an-9`). Next run: `an-9` (101 entries).

## 2026-11-15 (run 47) — `an-9` (101 entries)

Commit e4db85e (pinned). Step 1: all 101 entries of `an-9`, each read in full against its Pāli. The file is
finished and its batch built, nothing refused: `batches/an-9_e4db85e.tsv` 14 rows, no unsure. Six of the rows are
entries of the step's list; eight are their twins outside it (de Zoysa 0.96–1.0), read beside them because they
have the same error. The owner may drop the eight if he wants only the step's entries.

Confirmed (main file):
- `an-9` 8:3 negation (Nandaka, the simile of the four-footed animal): the thought by which the factor is to be
  fulfilled is an aspiration with every limb affirmed (කින්තාහං සද්ධො ච අස්සං සීලවා ච ලාභී ච අජ්ඣත්තං
  චෙතොසමථස්ස ලාභී ච අධිපඤ්ඤාධම්මවිපස්සනායාති); the Sinhala makes it a statement and denies the last limb (“නමුත්
  අධිපඤ්ඤා ධම්ම විපස්සනාවගේ ලැබීම ඇත්තෙක් නොවීමි”). The last limb is put as a wish (“… ඇත්තෙක්ද වන්නෙම් නම්
  යෙහෙක”, the form text-apz has for the same formula in `an-10` 9:3); nothing else is changed. The same in 8:0
  (the same text, the Buddha's own words) and 7:4 (the limb before, “… ලැබීම ඇත්තෙක් නොවූයෙමි”), both outside
  the list. 7:3 and 8:2 give the first step as a question (“… වූයෙම්දැ”) and are left.
- `an-9` 9:5 phrase-missing (the fifth benefit of hearing the Dhamma): සෙඛා අප්පත්තමානසා අනුත්තරං යොගක්ඛෙමං
  පත්ථයමානා විහරන්ති is given as “සේඛ (රහත් බවට නොපැමිණි) භික්‍ෂූහු වෙත්ද”; the aspiring has no translation.
  Put in in the words of `sn-5-7` 55:6 (“නිරුත්තරවූ නිර්වාණය ප්‍රාර්ථනා කරමින් වාසය කරත්ද”, copied by script).
- `an-9` 20:2 clause-missing (Sāriputta's lion's roar, the seventh simile): the Pāli entry opens with යස්ස නූන
  භන්තෙ කායෙ කායගතාසති අනුපට්ඨිතා අස්ස, සො ඉධ අඤ්ඤතරං සබ්රහ්මචාරිං ආසජ්ජ අප්පටිනිස්සජ්ජ චාරිකං පක්කමෙය්ය,
  written out before each of the nine similes; the Sinhala has it with the first (19:0) and the ninth (21:0) only
  and leaves it out with no mark. Put in in the words of 21:0 (copied by script). The same in 19:1, 19:2, 19:3,
  20:0, 20:1, 20:3 (similes 2–6 and 8), all outside the list. The precedent is `mn-2-4` 81:2.
- `an-9` 34:5 pali-left-in (Velāma): the opening stands as “එකං සමයං භගවා...”; the Pāli entry writes the sentence
  out. Translated in the words of 6:7 (copied by script). The stray “20.” after it is left.
- `an-9` 69:0 clause-missing (the war of the gods and the asuras): after the third battle පරාජිතා ව භික්ඛවෙ,
  අසුරා භීතා අසුරපුරඤ්ඤෙව පවිසිංසු has no translation; the Sinhala goes straight to the thought of the asuras
  who had gone to the city. Put in (“මහණෙනි, පැරදුනාවූද අසුරයෝ බියපත්ව අසුර පුරයටම පිවිසියාහුය.”, newly
  written in the entry's own words for the first two defeats).
- `an-9` 81:2 phrase-missing (Tapussa, the cessation of perception and feeling): ‘එතං සන්ත’න්ති පස්සතො has no
  translation; the eight parallel entries (74:1 – 80:2) all have it. Put in in the words of 80:2 (copied by script).

Unsure: none.

Left alone:
- `an-9` 69:0: දක්ඛිණෙන මුඛා is put with the gods who pursue, not with the asuras who flee (“දෙවියෝ
  දක්‍ෂිණවාරයෙන් ලුහුබැඳ ගියාහුය”), and “තියාවූ” stands for “ගියාවූ”: loose, and a misprint. 33:4: “පෙර
  මනුෂ්‍යවූ පැවිද්දෝ” for පුබ්බෙ මනුස්සභූතානං පබ්බජිතා (word order), with no word for අගාරානි: a single word.
- `an-9` 39:1: the Sinhala ends “වර්ණසම්පන්න ද වෙයි” where BJT's Pāli entry ends න වණ්ණසම්පන්නො ච; the body of
  the entry (ඉදමස්ස වණ්ණස්මිං වදාමි) and BJT's own Sinhala read as the Sinhala does. No row.
- `an-9` 28:4: නාමරූපාරම්මණා as “සිතට රූප ගොදුරුවීම හේතුකොට ගෙනය (නාම රූපාරම්මණා)”: loose, the term in
  brackets as a gloss. 2:7: නිසීදි as “සිටියේය”. 5:3: සික්ඛති as “වාසය කරයිද”. Loose, nothing missing or reversed.
- `an-9` 60:4 names three of the minds (with lust, without lust, freed) where the Pāli abbreviates between the
  first and the last; 100:8 writes out suttas 2–9 of the Iddhipāda vagga where the Pāli entry is only the
  instruction to expand them (with “කවර සතරක්ද යත්?” twice in each: a restatement). Entries that write out what
  the Pāli abbreviates (17:8, 51:6, 52:0, 52:1, 59:1) and the uddāna entries (17:11, 36:5, 82:5, 89:20, 101:10).

No run overlapped this one (the branch had no new commit when the run ended). The add_repo tool was again not
available; the repository was already cloned with push access.

Left in step 1: 301 of 5,250 entries, all in the Aṅguttara (6 files, from `an-10`). Next run: `an-10` (52
entries) and, if the number allows, a start on `an-10-2` (133).

## 2026-11-16 — step 1, `an-10` (whole file) and `an-10-2` (first 51 entries)

Upstream commit e4db85e (the pinned one). Comparison rebuilt. Read: `an-10`, all 52 entries of the step, and `an-10-2`,
the first 51 of its 133 (to 61:6, inside the Katthī sutta), 103 entries, each in full against its Pāli. `an-10` is
finished and its batch built, nothing refused: `batches/an-10_e4db85e.tsv` 8 rows, no unsure. Four of the rows are
entries of the step's list; four are neighbours outside it (de Zoysa's own text) with the same error, read beside
them. The owner may drop the four if he wants only the step's entries. `an-10-2` has 2 findings so far (no batch yet).

Confirmed (main file):
- `an-10` 75:2, 75:3, 75:4 wrong-number (Sakka): the four figures සතම්පි වස්සානි, සතම්පි වස්සසතානි, සතම්පි
  වස්සසහස්සානි, සතම්පි වස්සසතසහස්සානි are a hundred years, a hundred hundreds (ten thousand), a hundred thousands
  (a lakh) and a hundred lakhs (a koṭi); BJT's Sinhala counts them so. The Sinhala gives five figures: a hundred, a
  thousand, ten thousand, a lakh, ten lakhs. Written “වර්‍ෂ සීයක්, වර්‍ෂ දසදාහක්, වර්‍ෂ ලක්‍ෂයක්, වර්‍ෂ කෝටියක්”;
  only the figures are changed. The same in 74:6, 75:0, 75:1 (four figures there: a hundred, a thousand, ten
  thousand, a lakh), outside the list. The precedent is `sn-1-3` 19:5. (“කෝටියක්” is not used elsewhere in the four
  Nikāyas of text-apz; it is the modern number word the guidelines ask for.)
- `an-10` 71:1 wrong-word (Kusinārā): the closing sentence ඉමෙ පඤ්ච ධම්මා අජ්ඣත්තං පච්චවෙක්ඛිතබ්බා (the five to be
  reflected on) is given with the verb of the second five (“එලවිය යුතුය”, උපට්ඨපෙතබ්බා, 71:2). Put in the words
  the entry itself opens with (“නුවණින් සිහි කටයුතුය”).
- `an-10` 71:3 clause-missing (the same sutta's last sentence, outside the list): ඉමෙ පඤ්ච ධම්මෙ අජ්ඣත්තං
  උපට්ඨපෙත්වා has no translation; put in in the word of 70:3 (“පිහිටුවා”).
- `an-10-2` 44:4 wrong-word (Migasālā): those who measure ask “why (කස්මා) is one of them low and one excellent?”;
  the Sinhala has no “why” and makes it their statement (“ඔවුන් අතුරෙන් එකෙක් හීනය, එකෙක් ප්‍රණීතයයි”). Put as
  the question. The same in 42:1 (the same sentence, outside the list).

Unsure: none.

Left alone:
- `an-10` 8:2: the Sinhala ends with a clause (“යම් හෙයකින් (එබඳු සංඥාවක්) වීමි”) for the සඤ්ඤී ච පන අහොසිං that
  BJT's Pāli entry does not print here; it is the sutta's own sense, no row. 10:0 has no word for දිට්ඨෙව ධම්මෙ
  (one phrase of a stock formula); 16:5 gives the repeated යො සො භික්ඛවෙ භික්ඛු … clause once (a repeat).
- `an-10` 28:0 gives චතුරාපස්සෙනො as “විමසීම් සතරකින් යුක්ත” (de Zoysa's word, loose); 17:0 gives මිද්ධසුඛං as
  “හිඳීමේ සතුට”; 51:10 of `an-10-2` and others give නිසීදි as “සිටියේය”. Loose wording, as in earlier runs.
- `an-10-2` 58:2 and 60:3 leave out the four epithets ඣායී සමාපත්තිකුසලො පරචිත්තකුසලො පරචිත්තපරියායකුසලො at
  their third occurrence in the passage (58:0, 58:1, 60:2 have them): a dropped repeat, no row. 44:3 gives උද්ධතො
  as “උඩඟු සිත් ඇත්තේ” (the old Sinhala form of the word). 5:6 gives the four questions of the reflection twice
  (a restatement).
- `an-10-2` 42:2 and its repeats give ඛඤ්ඤති as “… පුද්ගලයෙක් කොහිද?” (outside the list; de Zoysa's reading of a
  hard word, not gone into).
- The uddāna entries (`an-10` 12:5, 29:5, 60:7, 81:7; `an-10-2` 34:10) and the entries that write out what the
  Pāli abbreviates or abbreviate with a mark where it does.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 198 of 5,250 entries, all in the Aṅguttara (`an-10-2` 82, `an-10-3` 32, `an-10-4` 26, `an-10-5` 24,
`an-11` 34). Next run: `an-10-2` from 61:7.

## 2026-11-16 — step 1, `an-10-2` (finished) and `an-10-3` (whole file)

Upstream commit e4db85e (the pinned one). Comparison rebuilt. Read: `an-10-2`, the last 82 of its 133 entries (from
61:7), and `an-10-3`, all 32 entries of the step, 114 entries, each in full against its Pāli. Both files are finished
and their batches built, nothing refused: `batches/an-10-2_e4db85e.tsv` 14 rows (2 from the run before, 12 new), no
unsure; `batches/an-10-3_e4db85e.tsv` no rows. Seven of the twelve new rows are entries of the step's list; five are
neighbours outside it with the same error (the same verse or sentence said twice), read beside them. The owner may
drop the five if he wants only the step's entries.

Confirmed (main file), all in `an-10-2`:
- 70:0 wrong-subject (Kokālika, the third time): කිඤ්චාපි මෙ භන්තෙ භගවා සද්ධායිකො පච්චයිකො is “although the
  Blessed One is worthy of my faith and trust”; the Sinhala says that the Blessed One has faith and trust in him
  (“මා කෙරෙහි ශ්‍රද්ධාව ඇත්තාහු නමුදු”). Put in the words of `sn-1-3` 71:0, the same sentence (“මට විශ්වාස
  කටයුතු …, ඇදහිය යුතු වචන ඇත්තාහු …”). The same in 69:7 (the second time, outside the list: “කිමෙක්ද, භාග්‍යවතුන්
  වහන්සේ මා අදහන්නේය. විශ්වාස කරන්නේය.”), replaced by the sentence of `sn-1-3` 71:0, copied by script.
- 73:1 wrong-number (the closing verse): සතං සහස්සානං නිරබ්බුදානං, ඡත්තිංසති පඤ්ච ච අබ්බුදානි is a hundred
  thousand nirabbudas and thirty-six, and five abbudas; the Sinhala gives “අබ්බුද ලක්‍ෂ ගණන්ද, නිරබ්බුද තිසක්ද
  පසක්ද”. Put as `sn-1-3` 70:8 has the same verse. The same in 71:1 (outside the list).
- 73:0 wrong-word (the verse before it): සබ්බස්සාපි සහාපි අත්තනා (the loss of everything, oneself included)
  belongs to the loss at dice, the small one; the Sinhala puts it with the second half (“තමා සමග සියල්ලන්ට මෙය
  මහත් පාපයකි”). Moved to the first sentence, as `sn-1-3` 70:7, `an-4` 3:2 and BJT's Sinhala have it. The same in
  71:0 (outside the list).
- 62:4 and 63:1 clause-missing (the monk who declares final knowledge out of conceit): the Pāli writes the passage
  out; the Sinhala gives “...” for අකතෙ කතසඤ්ඤී අනධිගතෙ අධිගතසඤ්ඤී and, in 62:4 with no mark, in 63:1 after its
  first words, for the declaration ඛීණා ජාති … පජානාමී. Written out in the words of 62:3 and 62:1, copied by script.
  (The rule of `CLAUDE.md`: “the Pāli writes a passage out and the Sinhala gives "..."”; the words left out stand in
  full in 62:3 just before, so the owner may drop the two if he wants.)
- 80:7 pali-left-in (the five fears and enmities): the last clause stands as “ආකඞ්ඛමානො අත්තනාව අත්තානං
  ව්යාකරෙය්ය:”. Translated in the words of 83:0 and `sn-2-1-5` 0:5. 80:6 (outside the list), the entry before it,
  ends “භාග්‍යවතුන් වහන්සේ එතදවොච:”; translated in the words of 64:10.
- 98:1 pali-left-in: the Pāli word ඉමෙහි stands in the sentence (“ඉමෙහි දස ධර්‍මයකින් යුක්තවූ”). Put as “මේ”.
- 100:3 negation (Upāli, the training): අදින්නාදානං පහාය අදින්නාදානා පටිවිරතො is given as “අනුන් දුන් දෙය
  ගැනීම හැර අනුන් දුන් දෙය ගැනීමෙන් වැළකුණේ” (he gives up taking what others have given). Put as “නුදුන් දෙය”.

Unsure: none.

Left alone:
- `an-10-2` 62:0 – 63:1 and the rest of the sutta give අඤ්ඤං බ්යාකරොති as “අන්‍ය දෙයක් ප්‍රකාශ කෙරෙයි”
  (“declares something else”; BJT: “අර්‍හත්‍වය ප්‍රකාශ කෙරෙයි”). It is de Zoysa's word through the whole sutta and
  the declaration itself follows each time, so it is left as a word choice; a doubt for the owner, not put as rows.
- `an-10-2` 62:1, 62:2, 63:0, 63:2 leave out the four epithets ඣායී සමාපත්තිකුසලො … at their later occurrences
  (a dropped repeat, as in the run before); 62:0 gives the questioning once (passive) where the Pāli has it active
  and passive; 63:3 – 63:5 have no word for බහුලං; 79:2 gives තෙ ච භොගෙ අගථිතො … පරිභුඤ්ජති once (as the fourth
  ground) where the Pāli has it twice; 102:2 has three words for අසිතෙ පීතෙ ඛායිතෙ සායිතෙ.
- `an-10-2` 87:4 ends with “ඉක්බිති, ඒ පරිබ්‍රාජකයෝ නිශ්ශබ්ද වූහ.”, the sentence that opens the Pāli of 87:5 (a
  different cut of the same passage, nothing lost; left as `dn-1-3` 61:0 was).
- `an-10-2` 103:6, 104:0, 104:3, 104:6, 104:10: නො ච ඛො තාව අනුප්පත්තසදත්ථා විහරන්ති as “යම්තාක් නොපැමිණි
  ස්වාර්ත්‍ථය ඇතිව වාසය කරත්ද, ඒතාක්ය” (loose; nothing reversed). 104:4: පටිඝසඤ්ඤානං as “ක්‍රොධ සංඥාවන්ගේ”
  (de Zoysa's stock word). 95:0: ක්යාහං වක්ඛාමි as “කවරෙකුට කියන්නෙම්ද”. 70:1 and 69:6: මා හෙවං as “එසේ නැත”.
  81:0 repeats “තෙමේම තමා ගැන ප්‍රකාශ කරන්නේය” (with “මතු ඵලයන් බලාපොරොත්තුවෙමින්” for ආකඞ්ඛමානො) after the
  declaration; with the row for 80:7 it becomes a restatement, left.
- `an-10-3` 4:0: සමාපත්තියා is put with the second sentence (“ලජ්ජා භය දෙක සමවැදීමට අනුවයි”): one word of a hard
  sentence, loose. 23:8 gives the brahmin's description (washed head, new linen, wet kusa grass) as “එසේ සිටි”,
  where 23:7 just before has it in full (a dropped repeat). 29:5 has no word for අනුප්පන්නා; 29:8 has no word
  for මහානිසංසා in its first sentence (it is in the second); 22:7 has no word for භාසිස්සාමි. Single words.
- Entries that write out what the Pāli abbreviates (`an-10-2` 67:5, 93:10, 96:2; `an-10-3` 8:0, 17:2, 25:8, 28:7 –
  30:2, 31:8, 33:2), “...” or -පෙ- where the Pāli has -පෙ-, and the uddāna entries (`an-10-2` 74:6, 105:13;
  `an-10-3` 11:6, 27:7).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 1: 84 of 5,250 entries, all in the Aṅguttara (`an-10-4` 26, `an-10-5` 24, `an-11` 34). Next run: these
three files, which finishes the Aṅguttara and step 1: build `an-step1` and `batches/an-step1_ISSUE.md` and notify the
owner.

## 2026-11-16 (second run) — step 1 finished: `an-10-4`, `an-10-5`, `an-11`; the Aṅguttara collection is built

Upstream commit e4db85e (the pinned one). Comparison rebuilt. Read: `an-10-4` (all 26 entries of the step),
`an-10-5` (all 24) and `an-11` (all 34), 84 entries, each in full against its Pāli. All three files are finished and
their batches built, nothing refused: `batches/an-10-4_e4db85e.tsv` 2 rows, `an-10-5` 1 row, `an-11` 2 rows (1 from an
earlier run, 1 new); `an-10-3` rebuilt with 1 row (a neighbour outside the list, below). No unsure rows.

**Step 1 is finished: 5,250 of 5,250 entries read.** The Aṅguttara collection for the owner to read and post:
`batches/an-step1_e4db85e.tsv` (146 rows), `batches/an-step1_e4db85e_unsure.tsv` (1 row, `an-7-2` 6:6) and the issue
text `batches/an-step1_ISSUE.md` (1,618 entries read in 28 files; rows by kind and by file; the 20 rows that fill a
“...”, the 41 rows outside the step's list and the one uddāna row are named there so that the maintainer can skip
them).

Confirmed (main file):
- `an-10-4` 11:0 wrong-word (Mahākaccāna repeats the summary): යථා ධම්මො යථා අත්ථො තථා පටිපජ්ජිතබ්බං is given as
  “අධර්‍මය යම්සේද, අන්‍ර්‍ථය යම්සේද, එසේ පිළිපැදිය යුතුය” (practise as the non-Dhamma is). Made “ධර්‍මය යම්සේද”, as
  7:3, 12:3 and `an-10-3` 14:4 have it.
- `an-10-4` 11:2 pali-left-in: the second half of the entry (තෙසං නො භන්තෙ අම්හාකං අචිරපක්කන්තස්ස භගවතො එතදහොසි
  … පටිපජ්ජිතබ්බන්ති) stands in Pāli. Translated with the thought copied by script from 7:3, the same sentence
  earlier in the sutta. The same “අධර්‍මය යම්සේද” as 11:0 is corrected in its first half. (It may be one of the
  entries the maintainer is already retranslating; a row applies only while the text still matches.)
- `an-10-3` 18:0 clause-missing and the same wrong word (outside the list, de Zoysa's own text; the Ānanda sutta's
  twin of the two entries above): the monks' report leaves out what they thought once the Blessed One had left
  (තෙසං නො භන්තෙ අම්හාකං අචිරපක්කන්තස්ස භගවතො එතදහොසි … විභජෙය්යාති, and තෙසං නො භන්තෙ අම්හාකං එතදහොසි).
  Put in, the thought copied by script from 14:5. The owner may drop the row if he wants only the step's entries.
- `an-10-5` 15:3 clause-missing: the last sentence, න ත්වෙවාහං … අප්පටිසංවිදිත්වා දුක්ඛස්ස අන්තකිරියං වදාමි, is
  not translated. Added in the words of 12:5 of the file, copied by script.
- `an-11` 45:7 wrong-number (the Anussati vagga's summary verse, model-written): දසමො ද්වෙ ච ගොපාලො is given as
  “දසවැන්න වූ ගෝපාල සූත්‍රය ද” (the Gopāla sutta, the tenth), so the Dasama sutta and the “two” are lost. Put as
  “දසම සූත්‍රය ද, ගෝපාල සූත්‍ර දෙක ද”. Earlier runs left uddāna verses as they stand (key words) but for a count
  (`sn-5-11` 58:14); this is a count and a sutta lost, so it is a row, and the issue text says it can be skipped.

Unsure: none.

Left alone:
- `an-10-4` 12:3 gives the four things to be known with the full stops in the wrong places (“අධර්මයද දතයුතුය.
  ධර්මයද, අනර්ත්‍ථයද දතයුතුය. අර්ත්‍ථයද, අධර්මයද දැන …”): all the items are there, loose. 11:4 puts විඤ්ඤූනං
  සබ්රහ්මචාරීනං with “to explain” instead of “esteemed by”, as 7:6 does (de Zoysa's sentence; loose). 19:7 has no
  word for මං (“me”).
- `an-10-5` 25:4 and 25:5 give the second and following items in short, in brackets (“නුදුන් දෙය ගැණීමෙන්,
  කාමයන්හි වැරදි හැසිරීමෙන් (යුක්තවූයේ වේද, අනුන්ද සමාදන් කරවයිද, එකඟවූයේ වේද, ගුණද කියාද)”), where the Pāli
  writes each out: de Zoysa's own abbreviation, with all four parts named for each item; nothing is lost, so no row.
  11:3 is loose (“වාක් කර්ම නම් විපත්තිවූ … දුක් විපාකයෝ සතර වැදෑරුම් වෙත්”).
- `an-11` 8:0 – 9:3 and 41:7 – 43:3 give න ඉධලොකෙ ඉධලොකසඤ්ඤී, න පරලොකෙ පරලොකසඤ්ඤී as “මෙලොව උපදනා ධ්‍යානයෙහි
  …” / “මෙලොව උපදනා සමාපත්තියෙහි …” (de Zoysa's gloss of “this world” and “the other world”; a gloss, not gone
  into; a doubt for the owner, not put as rows). 30:3 gives ඉමිනා සද්ධෙන භික්ඛුනා as “මේ සද්ධ නම් භික්ෂුව”
  (BJT's Sinhala reads the same). 3:6 ends at යථාභූතඤාණදස්සනං, as its Pāli entry does.
- Entries that write out what the Pāli abbreviates (`an-10-4` 19:7, 31:2; `an-10-5` 20:6, 21:4; `an-11` 9:1 – 9:3,
  11:1, 41:0 – 43:3), and -පෙ- or “... (පෙයියාලම) ...” where the Pāli has -පෙ-.

The add_repo tool was again not available; the repository was already cloned with push access.

Next: step 2 (`duplicate`, `length-long`, `moved`; 302 entries over the four Nikāyas, from `dn-1-3`), one batch.

## 2026-11-16 (third run) — step 2 begun: DN, MN and the first six SN files (98 entries); 7 confirmed rows

Upstream commit e4db85e (the pinned one). Comparison rebuilt. Step 2 (`duplicate`, `length-long`, `moved`; 302 entries
over the four Nikāyas) was begun. Read, each in full against its Pāli: all of step 2 in the Dīgha (`dn-1-3` 3,
`dn-1-6` 1, `dn-1-11` 8, `dn-2-4` 2, `dn-2-7` 3, `dn-3-5` 2, `dn-3-10` 1) and the Majjhima (`mn-1` 1, `mn-1-3` 2,
`mn-1-4` 1, `mn-1-5` 1, `mn-2-4` 1, `mn-2-5` 4, `mn-3-2` 2, `mn-3-4` 6), and in the Saṃyutta `sn-1` 25, `sn-2-1-5` 11,
`sn-2-5` 1, `sn-3` 5, `sn-3-1-2` 8, `sn-3-1-3` 10: 98 entries. Every file's batch was rebuilt, nothing refused.

**Tool change.** A step-2 batch built from the verdict files would have held step 1's rows again. A finding of steps
2–4 now carries `"step": N`, and `tools/work.py batch … --step N` writes only that step's rows (a finding without
`"step"` is step 1's; the per-file and Nikāya batches of step 1 are built as before and now also hold the later
steps' rows of their file). `AUTOPILOT.md` step 5 says so. The step's batch will be
`python3 tools/work.py batch step2 <files> --step 2` when the step is finished.

Confirmed (main file), all `"step": 2`:
- `sn-1` 49:3, 49:11, 49:19, 50:6 clause-added (the Nandana, Candana, Vasudatta and Subrahma suttas; de Zoysa's own
  text): the Pāli entry is only එකමන්තං ඨිතො ඛො … දෙවපුත්තො … and each sutta opens with සාවත්ථියං (the entry
  before, “සැවැත් නුවර–”), but the opening de Zoysa writes out puts it at Rājagaha in the Veḷuvana (“රජගහනුවර
  සමීපයෙහි කලන්‍දක නිවාප නම්වූ වේළුවනයෙහි …”, “සියලු වේළුවනය බබුළුවා”). The place is made Sāvatthi and the
  Jetavana in the words of 48:11 (copied by script). The owner may prefer the opening taken out altogether; the row
  changes only the place.
- `sn-3` 37:4 wrong-word (the Attadīpa sutta; de Zoysa's own text): අත්තදීපා … අත්තසරණා is “ධර්මය තමාට පහනක් කොට
  ගෙන ධර්මය තමාට පිහිට කොට ගෙන”, so the Dhamma stands in both sentences and oneself in neither. Made “තමා පහනක්
  කොට ගෙන, තමා පිහිට කොටගෙන”, the next entry's words for the same phrase (copied by script).
- `sn-3-1-3` 32:16 and its neighbour 32:13 (outside the list, the same sentence) clause-added: කල්ලන්නු තං
  සමනුපස්සිතුං “එතං මම …” is given with “එය තදින් අල්ලා නොගැනීමෙන්” (අනුපාදාය, from the suttas before it), which
  the Pāli of these two entries does not have; taken out (in 32:16 four times, once for each aggregate written out).
  A script search of the five `sn-3*` files found the phrase without අනුපාදාය in the Pāli only in these two entries.

Unsure: none.

Already reported in step 1 (same entries, nothing new): `mn-1-3` 36:0 (Pāli left in), `mn-2-4` 80:1 (the king's
report, which belongs to 80:0), `sn-3` 26:2.

Left alone:
- Most `length-long` entries are openings or repetitions that de Zoysa writes out where the Pāli has only
  සාවත්ථියං–, nothing, or -පෙ-: `sn-1` 4:3 – 59:14 (the visit of the deity told in full before එකමන්තං ඨිතා …;
  in 28:3 – 30:12 inside the verse entry, the Pāli having no opening at all), `sn-2-1-5` 51:8 – 52:19 (the ten
  Antarapeyyāla entries, each the whole first sutta with its own key word, and de Zoysa's note of the other ten
  suttas and the vagga), `sn-2-5` 14:0 (the Pāli entry begins in mid-sutta, පජාපතියාපි හෙතු), `sn-3` 26:3, 43:8,
  43:10, `sn-3-1-2` and `sn-3-1-3` (the question asked once per aggregate), `mn-3-2` 64:3, 64:4, `dn-2-7` 55:2.
  Written-out abbreviations: no row.
- `sn-1` 29:10 and 48:11, 51:16: the opening names Anāthapiṇḍika devaputta (29:10, where the Pāli names no one;
  the commentary's identification) or repeats the Sāvatthi opening of the entry before; additions that do not
  contradict the Pāli. 49:19 and its heading have “සුදත්ත” for BJT's වසුදත්තො: BJT's footnote records සුදත්තසුත්තං
  as a reading; a recorded variant, no row (as before). 28:10 puts “ශාස්වත උච්ඡේද ඇති” (the gloss of the two
  whirlpools) after the three stains: loose.
- `dn-1-6` 56:0 gives the one Pāli sentence (ඉමා ඛො චිත්ත ලොකසමඤ්ඤා …) three times, once each for “කාමභවයෙහි”,
  “රූපභවයෙහි” and “අරූප ආත්ම ලැබීම”, each ending “යයි කීසේක”: de Zoysa's expansion of ඉමා by the three
  acquisitions of self named just before (BJT's Sinhala also names the first, “ඕළාරිකො අත්තපටිලාභො යන ආදි”);
  a restatement, left, but a doubt for the owner.
- `dn-2-4` 41:2: the apz entry translates its Pāli (the fifth quality, gains and fame); BJT's own Sinhala beside it
  is that of the sixth quality (not our matter, noted only).
- `sn-2-1-5` 48:21 (a summary verse): “නිදාන වර්ගයෙහි අටවැනි” for අභිසමයෙ … අට්ඨමො, and a list of the eight
  vaggas added; uddāna, left as before.
- `mn-1-4` 41:1 අනච්ඡරියා as “ආශ්චර්‍ය්‍යවූ” (a reading; BJT අන්වාශ්චර්ය); `mn-3-4` 9:4, 11:2 no word for ආවුසො;
  `sn-3-1-2` 50:1 තථාගතො as “සත්ත්වයා” (BJT's Sinhala the same); `sn-3-1-3` 28:14 holds the answer නො හෙතං භන්තෙ
  that opens the Pāli of 28:15 (a different cut, nothing lost).

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 2: 204 of 302 entries (`sn-3-2` 22, `sn-3-7` 34, the other eight SN files 26, the Aṅguttara 122).
Next run: from `sn-3-2`.

## 2026-11-16 (fourth run) — step 2: the rest of the Saṃyutta and the Aṅguttara as far as `an-5-3` (113 entries); 2 confirmed rows

Commit e4db85e (pinned). Step 2 (`duplicate`, `length-long`, `moved`), each entry read in full against its Pāli:
`sn-3-2` 22, `sn-3-7` 34, `sn-4-1-12` 4, `sn-4-2` 5, `sn-4-8` 5, `sn-5-2` 1, `sn-5-3` 4, `sn-5-4` 1, `sn-5-11` 5,
`sn-5-12` 1 (the Saṃyutta is finished in step 2), and `an-2` 1, `an-3` 1, `an-3-2` 6, `an-3-3` 5, `an-4-3` 1,
`an-4-4` 1, `an-4-5` 12, `an-5-2` 1, `an-5-3` 3: 113 entries (most are short). Every file's batch was rebuilt,
nothing refused.

Confirmed (main file), both `"step": 2`:
- `sn-3-7` 1:10 clause-missing (Sāriputta saṃyutta, the second sutta): the Pāli abbreviates only the opening
  (අද්දසා ඛො ආයස්මා ආනන්දො -පෙ-) and writes out Ānanda's words විප්පසන්නානි ඛො තෙ ආවුසො සාරිපුත්ත, ඉන්ද්රියානි,
  පරිසුද්ධො මුඛවණ්ණො පරියොදාතො; the Sinhala puts “(පෙ)” over that sentence too and gives only the question after
  it. Put as 1:15 has the same Pāli entry (the whole entry copied by script). Step 1 (run 26) had read this entry
  and passed it; by the rule of `CLAUDE.md` (a passage the Pāli writes out and the Sinhala abbreviates) it is a row.
- `an-3-3` 42:13 wrong-word (the rāga peyyāla of the Threes; de Zoysa's own text): the entry writes out ඉමෙ තයො
  ධම්මා for each of the nine aims; the first four name the first concentration “සුඤ්ඤත සමාධිය”, the last five
  “සූනපක සමාධිය”, a garbled word that means nothing (the archive has it 85 times in `vagga_2827.xml`; text-apz
  only in this entry). Replaced by script in the five places. A doubt for the owner about scope, not about the
  reading: the names of the three concentrations stand in the Pāli of the entry before (42:12), this entry's Pāli
  has only ඉමෙ තයො ධම්මා; it is in the main file because the word is certainly wrong.

Unsure: none.

Already reported in step 1 (same entries, nothing new): `sn-3-2` 39:5 (the closing clause භගවතො සුත්වා භික්ඛූ
ධාරෙස්සන්ති), `sn-4-8` 50:3 (Pāli left in before its translation), `an-3` 33:4 (අට්ඨඞ්ග without the eight),
`an-4-5` 20:1 (five items added to the ten courses of action).

Left alone:
- Written-out abbreviations and repetitions, no row: `sn-3-2` 20:0 – 23:17 (the question once for each aggregate),
  `sn-4-1-12` 56:3 – 57:7 (the sentence three times, for past, future and present), `sn-5-3` 26:3, 31:5,
  `sn-5-11` 14:0, `an-4-5` 19:7, 20:2, 20:3 (the fourth kind of action written out; its third member reads “යම්
  කර්‍මයක් අකුශල්ද, අකුශල කුශල විපාකද” without “කුශල්ද”, and “සම් චේතනාවක්” for යම්: slips inside the
  written-out part, which the Pāli entry abbreviates).
- `sn-5-3` 27:2: the whole opening of the sutta before it for the Pāli's කණ්ටකීවනෙ, under de Zoysa's number
  “393. [1]” where the Pāli has 1206 (noted in step 1 as a wrong paragraph number, no row). `sn-5-2` 58:3 and
  `sn-5-3` 42:7: de Zoysa's instructions for the peyyāla runs, longer than the Pāli's one line; no row, as before.
- `sn-3-2` 23:17: නො චස්සං නො ච මෙ සියා … as “අතීතයෙහි නුවූයෙම්නම් දැන් නොවෙමි …” (de Zoysa's stock wording
  for the formula). `sn-5-3` 26:3: අභිජ්ඣාදොමනස්සං as “ලෝභයද, ක්‍රෝධයද” (the next sutta has “ද්වේෂයද”): word
  choices.
- Single words: `sn-4-2` 61:0, 61:2 no word for දෙවමනුස්සානං in the quoted formula; `sn-4-8` 41:2 none for
  අනුකම්පං උපාදාය beside “අනුකම්පා කරන්නා වූ”; `an-3-2` 84:4, 85:5 none for පාපං in අප්පමත්තකං පාපං කම්මං
  (the next entry has “පාප කර්මය”).
- `sn-5-11` 48:5 (verse): the comparison නජ්ජො යථා වාරිවහාව සාගරං has no “like” (“… පුන්‍ය ධාරාවෝ ගලා යන
  ගංගා සාගරයට පැමිණෙන්නාහ”), the “යම්සේ … එපරිද්දෙන්ම” of the two verses carries it: loose, no row.
- `an-3-2` 85:6 අප්පමාණවිහාරී as “රහත් භික්‍ෂුවක්” (the commentary's gloss); `an-4-4` 49:2 උපසම්පජ්ජ විහරෙය්යාථ
  as “නැවත පැමිණ වාසය කරව්”; `an-3-3` 43:3, 44:1 summary verses with BJT's explanations: no row.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 2: 91 of 302 entries, all in the Aṅguttara (`an-5-5` 12, `an-6` 7, `an-6-2` 4, `an-7` 5, `an-7-2` 13,
`an-8-2` 6, `an-9` 5, `an-10` 4, `an-10-2` 22, `an-10-3` 1, `an-10-4` 10, `an-10-5` 2). Next run: from `an-5-5`;
it should finish the step and build the step-2 batch.

## 2026-11-16 (fifth run) — step 2 finished: the rest of the Aṅguttara (91 entries); 2 confirmed rows; the step-2 batch built

Commit e4db85e (pinned). Step 2 (`duplicate`, `length-long`, `moved`), each entry read in full against its Pāli:
`an-5-5` 12, `an-6` 7, `an-6-2` 4, `an-7` 5, `an-7-2` 13, `an-8-2` 6, `an-9` 5, `an-10` 4, `an-10-2` 22, `an-10-3` 1,
`an-10-4` 10, `an-10-5` 2: 91 entries. Step 2 is finished (302 of 302). Every file's batch was rebuilt, nothing
refused; the step's batch is `batches/step2_e4db85e.tsv` (11 rows; the unsure file has none), with the issue text
`batches/step2_ISSUE.md`.

Confirmed (main file), both `"step": 2`, both de Zoysa's own text (not in step 1's list):
- `an-7` 8:7 list-item-missing: the seven persons (උභතොභාගවිමුත්තො … සද්ධානුසාරී) are six in the Sinhala,
  දිට්ඨප්පත්තො is not there, though the entry ends “යන සත්දෙනය”. Added in the words `an-2` 23:3 and 24:0 have
  for it (“මාර්‍ග දෘෂ්ටියට පැමිණි තැනැත්තේය”, in the form of the list's other members).
- `an-10-3` 26:6 clause-added (the Pubbaṅgama sutta of the Tens): the Pāli names only right view as the forerunner
  and foretoken of wholesome qualities and then gives the chain සම්මාදිට්ඨිස්ස සම්මාසඞ්කප්පො පහොති …; the Sinhala
  says “… කුශල ධර්‍මයන්ට එය පෙර ගමනයි. එය පෙර නිමිත්තයි” of each of the other nine factors too. The nine added
  sentences are taken out by script, nothing else changed. A doubt for the owner about scope, not about the reading:
  it is de Zoysa's expansion and takes nine sentences out; it is in the main file by the rule that an added clause
  is a row when it says something the Pāli does not (as `an-4-5` 20:1 in step 1), and the issue text says he may
  skip it.

Unsure: none.

Already reported in step 1 (same entries, nothing new): `an-5-5` 26:17, `an-6` 55:0, 74:4, `an-9` 8:3, 81:2,
`an-10` 75:2, 75:3, `an-10-2` 44:4, 73:0, 73:1, `an-10-4` 11:0, `an-10-5` 15:3.

Left alone:
- Written-out abbreviations and peyyālas, no row: `an-5-5` 25:3 – 27:3 (the jhānas and fruits one sentence each;
  the closing කතමෙ පඤ්ච has no “කවර පසක්ද”, as noted in run 40), 35:5; `an-9` 98:10 and 100:8 (the whole
  Sammappadhāna and Iddhipāda vaggas written out where the Pāli has one line of instruction); `an-10-4` 32:10,
  32:11; `an-7-2` 53:4.
- `an-10-2` 60:3, 62:1, 62:2, 63:0: no words for ඣායී සමාපත්තිකුසලො පරචිත්තකුසලො පරචිත්තපරියායකුසලො at their
  later occurrences (a dropped repeat, as in step 1); 87:4 ends with the sentence that opens the Pāli of 87:5;
  103:6 – 104:10 give නො ච ඛො තාව අනුප්පත්තසදත්ථා විහරන්ති as “යම්තාක් නොපැමිණි ස්වාර්ත්‍ථය ඇතිව වාසය කරත්ද,
  ඒතාක්ය” (loose; step 1 left it).
- `an-6-2` 21:1 ආයතිං ධම්මසමුප්පාදො as “නැවත ධර්මයන් ඇතිවීම”; 22:0 gives the second චෙතසා චෙතො පරිච්ච පජානාමි
  only as “අනික් කාලයක”; `an-10-5` 25:5 puts the four verbs once, in brackets, for lying and slander together;
  `an-10-4` 12:3 has the full stops of the four things to be known in the wrong places (noted in step 1);
  `an-6` 53:9 (verse) carries the commentary's glosses. Loose or condensed, no row.
- `an-7-2` 52:5 – 53:5: no word for ඉමෙහි in the closing sentences; 53:3 – 53:9 “භික්‍ෂුතෙම” where the Pāli has only
  විනයධරො: single words.

The add_repo tool was again not available; the repository was already cloned with push access.

Step 2 is finished; its batch is ready for the owner to read and post. Left: step 3 (`dropped`, 526 entries) and
step 4 (`pali-words`, 202 entries). Next run: step 3, from `dn-1`.

## 2026-11-16 (sixth run) — step 3 begun: the Dīgha (106 entries); no rows

Commit e4db85e (pinned). Step 3 (`dropped`: words of de Zoysa that are not in the entry, the Pāli entry having no
abbreviation mark), each entry read in full against its Pāli: `dn-1` 2, `dn-1-3` 5, `dn-1-6` 17, `dn-1-11` 15,
`dn-2` 4, `dn-2-3` 12, `dn-2-4` 2, `dn-2-7` 8, `dn-3` 12, `dn-3-5` 13, `dn-3-10` 16: 106 entries, the whole Dīgha
of the step. Every file's batch was rebuilt, nothing refused, no file changed.

Confirmed: none. Unsure: none. In every entry the words of de Zoysa that were dropped are his own additions
(glosses, “එනම්”, “යන මෙය”, a repeated subject, commentary explanations such as “දෘෂ්ටි ආශ්‍රවයෝය” in `dn-2-3`
8:4 and 8:5, which the Pāli does not have, or the story he tells after `dn-3` 5:1 and marks as not in the Pāli),
so the entries are the closer to the Pāli for it.

Already reported in step 1 (same entries, nothing new): `dn-1-6` 0:3 (the open question on සො ධම්මං දෙසෙති, also
in `dn-1-11` 34:4, not multiplied), `dn-2-7` 61:5 (the Pāli paragraph left in), `dn-3` 28:3 (තිංසමත්තෙහි
පරිබ්බාජකසතෙහි as three hundred).

Left alone:
- Shortened repetitions, no row: `dn-1-6` 2:2 and 2:4 give the second sentence of the Pāli (සො පුරත්ථිමාය දිසාය
  එකංසභාවිතෙ සමාධිම්හි …) together with the third, and 2:4 puts “...” twice where the Pāli repeats පියරූපානි
  කාමූපසංහිතානි රජනීයානි and පුරත්ථිමාය දිසාය එකංසභාවිතෙ සමාධිම්හි (words that stand earlier in the same
  entry; nothing of the sense is missing). `dn-2` 1:1 has එතස්ස භගවා කාලො, එතස්ස සුගත කාලො once.
- Pāli terms and quoted words, as step 1 left them: “අයමෙව උජුමග්ගො …” with its translation in brackets
  (`dn-1-11` 58:0, 59:2, 61:2); Pāli words in brackets after their Sinhala (`dn-2-3` 8:4 “(මහානිසංසො)”,
  “(චිත්තං)”); terms kept with a Sinhala gloss (`dn-2-7` 41:2 “සරාග (රාග සහිත) සිත” …, `dn-3-5` 63:8
  “පාණිස්සර (අත්තාලම්)”, 66:6 – 66:7 “අනුප්පියභාණී”, “අපායසහාය”); the bold Pāli heads of the Saṅgīti
  (`dn-3-10`). `dn-3-5` 63:8 translates සමජ්ජාභිචරණෙ in its first sentence (“නැටුම් පලවල්වල හැසිරීමෙහි”) and
  keeps it as “සමජ්ජාභිචරණයෙහි” in the last: a term in Sinhala form beside its translation, no row.
- Single words: `dn-1-6` 0:3 none for සක්යපුත්තො, 0:4 none for මහාවනං; `dn-1-11` 29:1 none for බලං (29:0 has
  it); `dn-2` 23:3 none for උපපජ්ජෙථ beside “උපදින්නාහුද … චුත වන්නාහුද”; `dn-3-10` 24:4 none for අප්පාතඞ්කො
  beside “ස්වල්ප ආබාධ ඇත්තේ”; `dn-3-10` 50:4 none for පරිනිබ්බානිකො, one of the three epithets ඔපසමිකො
  පරිනිබ්බානිකො සම්බොධගාමී (de Zoysa had it: “කෙලෙස් නැතිකිරීමෙන් පිරිනිවීම පිණිස පවත්නාවූ”).
- Loose, no row: `dn-1-11` 58:3, 59:5 තස්ස සහව්යතාය as “එය ලැබීම පිණිස”; 61:4 “දේශනා කරනු ඇත” with no word for
  තස්ස සහව්යතාය මග්ගං outside the quoted saying; `dn-2` 23:3 නාමරූපම්හා නාපරං ගච්ඡති as “නාමරූප දෙකින්
  වෙන්ව නොපවතියි”; `dn-2-4` 41:4 සත්ථාරං as “වෙන කෙනෙකු”; `dn-3` 5:1 අචෙලො as “නිගණ්ඨයා”, “නිවටා”;
  `dn-1-11` 29:0, 29:1 the barber's name “රොසික” (noted in step 1).
- Commentary glosses in brackets in the Saṅgīti (`dn-3-10` 6:10, 8:7): de Zoysa's, no row.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 3: 420 of 526 entries (MN 136, SN 150, AN 134). Next run: from `mn-1`. Step 4 (`pali-words`, 202
entries) follows.

## 2026-11-16 (seventh run) — step 3: the Majjhima (136 entries); 1 confirmed row, and 1 found in passing in `sn-4-1-12`

Commit e4db85e (pinned). Step 3 (`dropped`), each entry read in full against its Pāli: `mn-1` 15, `mn-1-2` 44,
`mn-1-3` 5, `mn-1-4` 2, `mn-1-5` 29, `mn-2` 3, `mn-2-2` 4, `mn-2-4` 9, `mn-2-5` 4, `mn-3` 3, `mn-3-2` 11,
`mn-3-3` 3, `mn-3-4` 2, `mn-3-5` 2: 136 entries, the whole Majjhima of the step (more than the usual hundred: most
entries are short, and the run stopped at the Nikāya's end). Every file's batch was rebuilt, nothing refused; only
`batches/mn-3-4_e4db85e.tsv` changed (the new row).

Confirmed (in the verdicts with `"step": 3`, so they go into the step-3 batch):
- `mn-3-4` 38:0 clause-missing (Mahākaccānabhaddekaratta, the monks' answer to Mahākaccāna; an entry that is 99% de
  Zoysa, so it was not on the step-1 list). Two things in one row: the clause සො චෙව පනෙතස්ස කාලො අහොසි is left out
  (de Zoysa had “… යන යමක් වේද, මෙය ඊට සුදුසු කාලයද වූයේය”; without it the monks seem to say they will ask the
  Blessed One), added in the words of 37:3; and අගරුං කරිත්වා is “බරක් වශයෙන්” with no negation (de Zoysa's own
  slip), written “බරක් වශයෙන් නොසලකා” as 9:1 of the same file has it. Of the fourteen entries in the four Nikāyas
  with this sentence, this is the only one without the clause.
- `sn-4-1-12` 7:3 clause-missing, **found in passing** while the parallels of the row above were compared; the entry is
  on no list of the steps (97% or more de Zoysa, no `dropped` row). Its last sentence, විභජතායස්මා ආනන්දො අගරුං
  කරිත්වාති, is not translated: the entry stops at “… විභාග කරන්ට සමර්ථ වේ.”, and the next entry (8:0) does not have
  it. Added in the words 3:2 of the same file has for the same sentence. A new file `verdicts/sn-4-1-12.json`; the
  row was built once as a test (nothing refused) and the test files removed; it comes out with the step-3 batch.
  The owner may prefer to send it with something else: the Saṃyutta's step-1 collection is already built.

Unsure: none.

Already reported in step 1 (same entries, nothing new): `mn-1-2` 66:0 (විඤ්ඤූනං සබ්රහ්මචාරීනං), `mn-2-4` 80:0 (the
text one entry late, `moved`), `mn-3-2` 23:4 (විහෙසවා missing from the unwholesome list).

Left alone:
- In almost every entry the dropped words of de Zoysa are his additions or a different wording of the same thing:
  “නැවත අනිකක්ද කියමි” for පුන චපරං, now “නැවතද” (the 28 entries of the Anumāna, `mn-1-2` 37:5 – 40:7, and of the
  Kosambiya, `mn-1-5` 46:4 – 50:5); “අර්හත් මාර්ග(ඥාන)” before විජ්ජං (`mn-1` 55:2 – 57:0, `mn-1-5` 14:9); “මාර්ග
  දෘෂ්ටියෙන් යුත් පුද්ගල තෙම” now “දෘෂ්ටි සම්පන්න පුද්ගලයා”; commentary glosses.
- Single words: `mn-1` 21:1 none for අකුසලං beside “භයානක අරමුණු”; `mn-1-2` 25:1 දායාදා only as “අප්‍රියවූවෝ”
  (32:4 has “අප්‍රිය වූ උරුමක්කාරයෝ”); `mn-1-3` 55:3 none for නචිරස්සෙව (54:2 has “නොබෝ කලකින්ම”) and විහරිස්සථ as
  “වාසය කරව්”; `mn-3-4` 38:0 none for අද්ධා.
- Shortened repetitions, the sense whole: `mn-1-2` 73:4 gives the second half of the simile's application once
  (“එවිට ඒ අකුසල කල්පනාවෝ පහවෙත් …”) and two of the carpenter's three verbs; `mn-1-2` 66:0 gives ඉමස්ස භගවතා
  සඞ්ඛිත්තෙන උද්දෙසස්ස උද්දිට්ඨස්ස … as “මේ දේශනාවේ අර්ථය විස්තර වශයෙන්” (the entry is in step 1's collection for
  another reason, unchanged there).
- Loose or the translator's reading, no row: `mn-1` 6:1 and 6:5 (noted in step 1: අභිජානාති as “හඟියි”);
  `mn-2-2` 15:3 තථාගතො as “සත්වයා” in the undeclared questions (the commentary's reading); `mn-2-5` 19:3 the
  closing නො ඛත්තියො නො වෙස්සො නො සුද්දො as “ක්ෂත්‍රියයෙක්, වෛශ්‍යයෙක්, ශුද්‍රයෙක් (එසේ) නොවේද?”; `mn-3-2` 18:0
  has “භේදයෙහි ඇළුනේ” twice for වග්ගාරාමො වග්ගරතො.
- `mn-3-2` 22:0 opens “මහණෙනි” inside a passage spoken to Sāriputta: the Pāli entry itself has භික්ඛවෙ there
  (the quoted heading), so it stands.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 3: 284 of 526 entries (SN 150, AN 134). Next run: from `sn-1`. Step 4 (`pali-words`, 202 entries)
follows.

## 2026-11-16 (eighth run) — step 3: the Saṃyutta (129 entries); 4 confirmed rows, and 1 found in passing in `sn-3-1-2`

Commit e4db85e (pinned). Step 3 (`dropped`), each entry read in full against its Pāli: `sn-1` 5, `sn-1-3` 14,
`sn-1-7` 3, `sn-2` 11, `sn-2-1-5` 4, `sn-2-2` 5, `sn-2-5` 5, `sn-3` 6, `sn-3-1-2` 10, `sn-3-1-3` 8, `sn-3-2` 5,
`sn-3-7` 9, `sn-4` 5, `sn-4-1-12` 8, `sn-4-2` 2, `sn-4-8` 3, `sn-5` 3, `sn-5-2` 1, `sn-5-3` 2, `sn-5-4` 1,
`sn-5-7` 3, `sn-5-11` 5, `sn-5-12` 11: 129 entries, the whole Saṃyutta of the step (36 of them are only a centred
number or a heading). The last log gave the Saṃyutta 150 and the Aṅguttara 134; the list itself gives 129 and 155
(284 either way). Every file's batch was rebuilt, nothing refused; `batches/sn-2`, `sn-3-1-2`, `sn-3-7`, `sn-4` and
`sn-4-1-12` changed (the new rows, and last run's `sn-4-1-12` 7:3).

Confirmed (in the verdicts with `"step": 3`, so they go into the step-3 batch):
- `sn-2` 11:3 list-item-missing (Moḷiyaphagguna, the cessation chain; 100% de Zoysa): from clinging straight to
  birth, “උපාදානය නැතිවීම හේතුකොට ගෙන ඉපදීම නැතිවේ”; the Pāli entry writes out උපාදානනිරොධා භවනිරොධො. භවනිරොධා
  ජාතිනිරොධො. The link of becoming added in the entry's own pattern, with “භවය” as 11:2 has.
- `sn-3-1-2` 68:1 pali-left-in (Channa): “කවරෙක් නු ඛො මට …”, the particles නු ඛො left in; taken out.
- `sn-3-1-2` 67:2 pali-left-in, **found in passing** beside 68:1 (the same sentence, where Channa first thinks it;
  the entry is on no list of the steps): the same two words taken out.
- `sn-3-7` 26:11 pali-left-in (the end of the Valāhaka saṃyutta): de Zoysa's closing line
  “සත්තපඤ්ඤාසසුත්තන්තං නිට්ඨිතං.” stands in Pāli at the head of the entry; taken out. The rest is kept: a list of
  the sutta names (it restates the uddāna of 26:13 and is not in this Pāli entry, which is only
  (විත්ථාරෙන සත්තපඤ්ඤාය සුත්තන්තා භවන්ති.)) ending with the count of fifty-seven, which is what the Pāli says.
  The reason says so, for the maintainer to cut further if he wishes.
- `sn-4` 74:2 other-entry-text (Dutiyadvaya): the entry opens with the last sentence of 74:1 (අනිච්චං ඛො පන
  භික්ඛවෙ පච්චයං පටිච්ච උප්පන්නං මනොවිඤ්ඤාණං කුතො නිච්චං භවිස්සති), which 74:1 already translates; taken out.

Unsure: none.

Already reported in step 1 or 2 (same entries, nothing new): `sn-2-5` 42:5 (ආභිචෙතසිකානං දිට්ඨධම්මසුඛවිහාරානං),
`sn-3-1-3` 32:16 (“තදින් අල්ලා නොගැනීමෙන්” added).

Left alone:
- Where the Pāli entry is abbreviated and the Sinhala writes the passage out: the openings of `sn-1` 44:6,
  `sn-2` 17:3, 18:5, 19:5; the question asked once per aggregate (`sn-3` 26:4, `sn-3-1-2` 46:6, 55:6, `sn-3-1-3`
  26:11 – 32:5, `sn-3-2` 21:10). Two things seen inside such written-out parts, **no row because the Pāli entry
  has only -පෙ- there**: `sn-2` 2:10 and 51:0 also go from clinging straight to birth (“උපාදානය නැතිවීමෙන් ජාතිය
  … නැතිවෙයි”, as 11:3 above, but the link is inside the -පෙ-); `sn-3` 26:2 says “එහෙයින් සත්වයන් සංස්කාරයන්හි
  ඇලෙත්” in the sentence on perception (සංඥාවෙහි is meant). The owner may wish to mention them to the maintainer.
- `sn-3-2` 43:12 (and 43:5, 43:9): රූපී අත්තා as “අරමුණ නිරෝගීවූ ආත්මය” (de Zoysa's reading by the commentary,
  the kasiṇa object; the next suttas have “ධ්‍යානය (අරූපි බව)”); `sn-3-1-2` 50:0 තථාගතො as “සත්ත්වයා”: the
  translator's readings, as before.
- `sn-3-7` 9:9 gives කායෙන ද්වයකාරී as “දෙපරිද්දකින් ක්‍රියා කරන්නේ වෙයිද...” (the three doors in short).
- `sn-2-2` 55:0, 55:2: පලුජ්ජන්ති ඛො තෙ ආවුසො නවප්පායා as “තොපගේ පිරිස බිඳෙන්නීය” (loose; the young ones are
  not named). `sn-1-3` 15:3 and 19:4: එකමන්තං නිසීදි and හන්ද not given; single words.
- `sn-5-11` 59:3 opens with de Zoysa's note “(මේ වර්ගයේ 1 වෙනි ඡේද සියල්ල පුඤ්ඤාභිසන්ද වර්ගයේ 1 වෙනි ඡේදය
  මෙනි.)”, and 22:3, 26:6 keep his marks “[1]”, “[2]”: editorial marks, no row (as before).
- `sn-2-1-5` 48:21 and the other uddānas stay as they are.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 3: 155 of 526 entries (the Aṅguttara). Next run: from `an-1`. The step-3 batch stands at 7 rows so
far (`mn-3-4` 38:0, `sn-4-1-12` 7:3 and the five above); it is built when the Aṅguttara is read. Step 4
(`pali-words`, 202 entries) follows.

## 2026-11-16 (ninth run) — step 3: the Aṅguttara, `an-1` to `an-7-2` (94 entries); 5 confirmed rows

Commit e4db85e (pinned). Step 3 (`dropped`), each entry read in full against its Pāli: `an-1` 5, `an-2` 3, `an-3` 2,
`an-3-2` 9, `an-3-3` 2, `an-4` 3, `an-4-3` 1, `an-4-5` 2, `an-5` 4, `an-5-2` 8, `an-5-3` 11, `an-5-4` 5, `an-5-5` 6,
`an-6` 10, `an-6-2` 7, `an-7` 3, `an-7-2` 13: 94 entries (five of them only a centred number or a heading). Every
file's batch was rebuilt, nothing refused; `batches/an-4`, `an-5-2`, `an-5-4`, `an-6` and `an-7-2` changed.

Confirmed (in the verdicts with `"step": 3`):
- `an-4` 43:16 list-item-missing (the samādhi that leads to the end of the āsavas; 100% de Zoysa): the fifth
  aggregate has only “මේ විඤ්ඤාණයාගේ ඉපදීමයි, මේ විඤ්ඤාණයාගේ නැතිවීමයි”; ඉති විඤ්ඤාණං itself is not
  translated, as it is for the other four. “මේ විඤ්ඤාණයයි” put in.
- `an-5-2` 27:0 clause-missing (the second monk of the Yodhājīva sutta; 100% de Zoysa): the monk's thought (තස්ස
  එවං හොති: යන්නූනාහං ආරාමං ගන්ත්වා භික්ඛූනං ආරොචෙය්යං …) is not translated; the Sinhala goes from “සිතින්ද දවයි”
  straight to his telling the monks. Put in, in the words of 29:0 (the same sentence in the fourth case), copied
  by script.
- `an-5-4` 42:1 negation (Doṇa, the brahmin equal to Brahmā): පජත්ථාව බ්රාහ්මණස්ස බ්රාහ්මණී හොති is given as a
  fourth denial, “දරුවන් පිණිස නොවන්නීය”, after the three (“කාමය පිණිස නොවන්නීය …”); “දරුවන් පිණිසම වන්නීය”.
  (43:4 and 44:1, of the later brahmins, have it rightly: “දරුවන් පිණිසද වන්නීය”.)
- `an-6` 49:11 phrase-missing (Nāgita, the opening): මහතා භික්ඛුසඞ්ඝෙන සද්ධිං is not translated; “මහත් භික්‍ෂු
  සංඝයා සමග” put in, copied by script from `an-3-2` 28:1.
- `an-7-2` 39:6 clause-missing (Sāriputta on the seven kinds of respect): in the second sentence “...” stands for
  ධම්මෙ සගාරවො සඞ්ඝෙ සගාරවො, which the Pāli entry writes out; written out in the words of the entry's first
  sentence, copied by script (as 32:5 – 33:1 of the same file were in step 1).

Unsure: none.

Already reported in step 1 (same entries, nothing new): `an-3-2` 33:0, 34:1, 35:2 (“[සම්පූර්ණ උපදෙස]”),
`an-7-2` 33:0, 33:1, 39:4.

Left alone:
- අමොඝං (රට්ඨපිණ්ඩං භුඤ්ජති) has no word in `an-1` 39:7: de Zoysa's stock sentence, as noted in the step-1 log
  (39:9, 42:9); no row.
- `an-3-2` 29:9, 31:1, 33:0, 34:1 repeat the Kesaputti sentences on doubt, which their Pāli entries do not have
  (step 1 dealt with them); `an-3-2` 34:1 also has two of the ten grounds twice (“න්‍යායට අනුකූලයයිද නොපිළිගනිව්.
  මේ කාරණය යහපතැයි කල්පනා කිරීමෙන්ද නොපිළිගත යුතුයි.” a second time): a repetition, nothing missing, no row.
- `an-3-3` 42:13 writes out the nine aims of the Pāli's one line, each with the three samādhis; in the last five
  the first samādhi is spelt “සූනපක සමාධිය” (for සුඤ්ඤත): a misprint inside text the Pāli entry does not have, no
  row. The owner may wish to mention it.
- `an-4-5` 27:5 gives the Pāli's two sentences (ඉධ … දෙසිතා. යථා යථා … දෙසිතා) as one; `an-6-2` 23:4 gives the
  second චෙතසා චෙතො පරිච්ච පජානාමි only as “අනික් කලෙක”: nothing of the sense is missing.
- One word dropped: වුසිතවා in `an-6` 63:10 and 64:1; නෙරයිකො in `an-6-2` 20:0 (twice); සාධු in `an-5-3` 35:7.
- `an-5-3` 17:9 පරිනතභොජී as “මුහුකුරා ගියාවූ භොග ඇත්තේ” (17:7, 17:14, 17:16 have the food); loose.
- `an-6` 26:15 has a stray “...” where nothing of the Pāli is left out.
- `an-7` 20:4 අත්තනා වොයොගං ආපජ්ජති as “වෙන්වීමකට පැමිණේද”: BJT's Sinhala reads it the same way.
- `an-7-2` 54:5: the seven names of the settlements (සම්මුඛා විනය …) stay as terms.
- Seen in passing, not on the step's list and not reported: `an-5-2` 27:1 names every simile of the sensual
  pleasures but gives the refrain (බහුදුක්ඛා බහූපායාසා, ආදීනවො එත්ථ භිය්යො) once, with “...” after each simile,
  where the Pāli entry writes it out eleven times.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 3: 61 of 526 entries (`an-8` 12, `an-8-2` 11, `an-9` 8, `an-10` 3, `an-10-2` 10, `an-10-3` 9,
`an-10-4` 3, `an-10-5` 3, `an-11` 2; they are long). Next run: from `an-8`; when they are read the step-3 batch
is built (12 rows so far). Step 4 (`pali-words`, 202 entries) follows.

## 2026-11-16 (tenth run) — step 3 finished (the last 61 Aṅguttara entries; 4 rows); the step-3 batch built (16 rows); step 4 begun (the Dīgha, 44 entries; 11 rows)

Commit e4db85e (pinned). Comparison rebuilt.

**Step 3 (`dropped`), the rest of the Aṅguttara**, each entry read in full against its Pāli: `an-8` 12, `an-8-2` 11,
`an-9` 8, `an-10` 3, `an-10-2` 10, `an-10-3` 9, `an-10-4` 3, `an-10-5` 3, `an-11` 2: 61 entries (three of them only a
centred number). Every file's batch was rebuilt, nothing refused; only `batches/an-10-2` changed.

Confirmed (in `verdicts/an-10-2.json` with `"step": 3`), all in the Kāmabhogī and Kiṃdiṭṭhika suttas:
- `an-10-2` 85:3 clause-missing (on the step's list; 100% de Zoysa): යං ඛො පන කිඤ්චි භූතං සංඛතං චෙතයිතං
  පටිච්චසමුප්පන්නං is not translated; the entry opens “එය අනිත්‍යය” with nothing for “එය” to stand for. Put in
  with the four words 85:2 uses for භූතා සඞ්ඛතා චෙතයිතා පටිච්චසමුප්පන්නා; the clause is newly written. (85:1 has
  the same collapse, “… උපන්නිය. එය අනිත්‍යය”, inside one entry, where “එය” has the view to stand for: left.)
- `an-10-2` 78:0, 78:1, 78:2, **found in passing** while reading 79:1 and 79:2 beside them (they are on no step's
  list: de Zoysa's own text, with no run of words dropped). The fifth, sixth and seventh of the ten kāmabhogī:
  - 78:0 negation: the man who seeks ධම්මාධම්මෙන … සාහසෙන පි අසාහසෙන පි and does not share is first given as
    “ධර්මයෙන් නොසැහැසිකමින් වස්තුව සොයයි. සොයා තමන් සුවපත් කරයි. පිනවයි. බෙදාදෙයි. පින්කරයි.”, then rightly.
    The wrong sentence taken out, the seeking put in the words of 77:2 (the same Pāli), copied by script.
  - 78:1 phrase-missing: the same opening, “ධර්මයෙන් නොසැහැසිකමින්” only, for ධම්මාධම්මෙන …; put as in 77:2.
  - 78:2 clause-added: a sentence that blames the man for seeking rightly (“ධර්මයෙන් නොසැහැසිකමින් වස්තුව සොයයි
    යන මේ එක් කරුණින් ගැරහිය යුතුය”) stands before the right sentence of praise; taken out. And න අත්තානං සුඛෙති
    පීනෙති as “සුවපත් නොකෙරෙයි. පිනවයි.”; made “නොපිනවයි”.
  The owner may leave these three out if he wants only the step's own entries; their reasons say they were found
  in passing.

Unsure: none.

Already reported in step 1 (same entries, nothing new): `an-8-2` 9:3 (the four outlets of the tank), `an-9` 20:2
(the sentence on mindfulness of the body).

Left alone:
- `an-10-2` 79:1 (as 79:2 in step 1) gives තෙ ච භොගෙ ගථිතො … පරිභුඤ්ජති once, as the ground of blame, where the
  Pāli has it twice; 5:6 gives the four questions (ලාභී නු ඛොම්හි …) twice, once in de Zoysa's words and once in
  newer ones: a repetition, nothing wrong; 14:0 has no words of its own for ද්වින්නං ඵලානං අඤ්ඤතරං ඵලං
  පාටිකඞ්ඛං (the two fruits follow with “හෝ”); 14:3 නිසීදි as “සිටි සේක”; 104:4 පටිඝසඤ්ඤානං as “ක්‍රොධ
  සංඥාවන්ගේ” (as before).
- `an-9` 98:10 and 100:8: the Pāli entry is only the instruction (දුතියසුත්තතො පට්ඨාය යාව නවමා … විත්ථාරෙතබ්බං);
  the Sinhala writes the eight suttas out. Nothing in the Pāli entry to hold it against; no row.
- `an-10` 17:5: න විචිකිච්ඡති අධිමුච්චති as “විනිශ්චය කට හැකි වේද, මිදේද”; `an-8` 76:2: ඵලං වෙ හොති සම්පදා as
  “සම්පූර්‍ණ ඵලයවූ චිත්ත සම්පදාව”: de Zoysa's readings, loose.
- `an-8` 54:3: පඤ්ඤාවිමුත්තො as “ශුෂ්කවිදර්‍ශකක්‍ෂීණාශ්‍රවය”, කායසක්ඛී glossed: the commentary's reading.
- `an-10-3` 24:6 – 25:5 write out the frame (ඉධ බ්රාහ්මණ අරියසාවකො ඉති පටිසඤ්චික්ඛති) that the Pāli gives once.

**The step-3 batch is ready for the owner to post:** `batches/step3_e4db85e.tsv`, 16 rows (5 clause-missing,
3 pali-left-in, 2 list-item-missing, 2 phrase-missing, 2 negation, 1 clause-added, 1 other-entry-text; MN 1, SN 6,
AN 9, DN none), `batches/step3_e4db85e_unsure.tsv` (no rows) and the issue text `batches/step3_ISSUE.md`. Built
with `--step 3` over all files, nothing refused. 526 entries were read in the step (DN 106, MN 136, SN 129,
AN 155). Five of the 16 rows are entries found in passing (`sn-3-1-2` 67:2, `sn-4-1-12` 7:3, `an-10-2` 78:0–78:2).

**Step 4 (`pali-words`) begun: the Dīgha**, all 44 entries of its nine files, each read in full against its Pāli.
17 of the 44 were already rows of the DN collection (step 1). Of the other 27:

Confirmed, 11 rows (in the verdicts with `"step": 4`, all pali-left-in; the Pāli is taken out and the translation
beside it kept, unless said otherwise):
- `dn-1-3` 20:7 (“පුන චපරං අම්බට්ඨ,” before “නැවතද”; the vocative kept as “අම්බට්ඨය”), 23:1 (“සො එවං සමාහිතෙ”),
  68:0 (“බීජගාමභූතගාමසමාරම්භා පටිවිරතො හොති.” before its translation).
- `dn-1-6` 12:5 (the Pāli question කථං ච ආවුසො, භික්ඛු ඉන්ද්රියෙසු ගුත්තද්වාරො හොති? before its translation).
- `dn-1-11` 63:2 (“එවමෙව ඛො වාසෙට්ඨ,” before “එසේම”; the vocative kept as “වාසෙට්ඨය”).
- `dn-2` 41:9: the six feelings stand in Pāli (චක්ඛුසම්ඵස්සජා වෙදනා … මනොසම්ඵස්සජා වෙදනා), the first with a
  bracketed translation, the other five with none; these forms stand nowhere else in the four Nikāyas. The first
  keeps its translation; the five are written in its pattern (“කනේ ස්පර්ශයෙන් හටගන්නා විඳීම” …, newly written).
- `dn-2` 53:2: the closing line මහානිදානසුත්තං නිට්ඨිතං දුතියං. with its translation in brackets; the bracketed
  translation alone (as 53:1 in step 1). The translation says “පසලොස් වෙනි” (the sutta's place in the Dīgha) where
  the Pāli has දුතියං; left as it stands and said in the reason.
- `dn-2-3` 7:7 (“(ආවි චෙව රහො ච)” after its translation).
- `dn-3` 52:5: the first of the six abbreviated kings (දුතියො පි ඛො භික්ඛවෙ රාජා චක්කවත්තී -පෙ-) is in Pāli, the
  other five translated; given in the entry's pattern for the third, with “දෙවැනි”.
- `dn-3-5` 28:3 (“තයිදං කිංසු තයිදං කථංසූ?”ති.” at the end; its translation is inside the sentence before it).
- `dn-3-5` 90:1: “උජ්ඣාපෙතබ්බං වික්කන්දිතබ්බං විරවිතබ්බං:” untranslated in the sentence; given in the words of
  81:1, the same sentence in the first telling, copied by script.

Unsure: none.

Left alone:
- `dn-3-10`, all 17 entries (5:16 – 57:1): the bold Pāli head of each set (“අපරාපි **තිස්සො ධාතුයො:**” …) kept
  before its list, as in every entry of the Saṅgīti and Dasuttara suttas (the step-1 run left them for the same
  reason: a quoted head, the form the whole file has). Six of them translate the head after it, eleven go straight
  to the list. If the maintainer wants these heads translated it is one decision for some hundreds of entries, not
  17 rows; the owner may wish to ask him. The lists themselves were read: nothing missing.
- `dn-1-3` 20:7 has no words for අවිතක්කං අවිචාරං and gives නාස්ස කිඤ්චි … අප්ඵුටං හොති positively (“සියලු
  ශරීරයෙහි … සැප පැතිරේ”); loose, as before.

Every DN file's batch was rebuilt, nothing refused (`dn-1-3`, `dn-1-6`, `dn-1-11`, `dn-2`, `dn-2-3`, `dn-3`,
`dn-3-5` changed). The step-4 batch (`python3 tools/work.py batch step4 <files> --step 4`) is built when the step
is finished.

The add_repo tool was again not available; the repository was already cloned with push access.

Left in step 4: 158 of 202 entries (MN 28, SN 86, AN 44). Next run: from `mn-1`.

## 2026-11-16 — step 4 finished (MN, SN, AN: 158 entries read); the step-4 batch built — **finished**

Commit e4db85e (pinned; `tools/setup.sh` printed it). Comparison rebuilt; `prompt-v2.md` read.

**Read:** the last 158 `pali-words` entries, each in full against its Pāli: MN 28 (10 files), SN 86 (17 files),
AN 44 (16 files). 60 of them were already rows of the step-1 collections (MN 18, SN 22, AN 20) and get no second row.

Confirmed, 45 rows (in the verdicts with `"step": 4`; pali-left-in unless said):
- `mn-1-3` 33:2 (“එවං මෙ සුතං:” before its translation), 34:2 and 37:0 (the Pāli sentence යන්නූන මයං … කප්පෙය්යාම
  at the head of the entry before its translation, as 36:0 in step 1).
- `mn-2-3` 60:0 (“එත්ථෙතෙ අකුසලා සීලා අපරිසෙසා නිරුජ්ඣන්ති.” before its translation).
- `mn-2-4` 41:0 (“උළාරාය ච මං පූජාය පූජෙසි.” untranslated; “උත්තමවූ පූජාවෙන් මා පිදුවේය.”, as mn-1-4 and mn-2-5).
- `mn-3-2` 16:2 (“එවං මෙ සුතං:” before its translation); `mn-3-5` 40:2 (“එවං මෙ සුතං:” with no translation:
  “මා විසින් මෙසේ අසන ලදී.”); `mn-3-5` 48:9 (the Nikāya's closing line in Pāli with its translation in brackets;
  the translation alone, as dn-2 53:1–53:2).
- `sn-2` 14:8 (“අථ ඛො භගවා (එකල්හි භාග්‍යවතුන් වහන්සේ)”), 16:0 and 17:6 (the two statements සො කරොති සො
  පටිසංවෙදියති / සා වෙදනා සො වෙදියති and their counterparts in Pāli, each with its translation in brackets; the
  translations kept in the quotation marks, as mn-1-2 0:4 in step 1).
- `sn-4-1-12` 37:5 (“අයං ඛො සා භික්ඛවෙ නිබ්බානසප්පායා පටිපදාති.” before its translation).
- `sn-5-11` 43:3 (“එකං සමයං භගවා සක්කෙසු විහරති” untranslated; “එක් කලෙක්හි භාග්‍යවතුන් වහන්සේ ශාක්‍යජනපදයෙහි”,
  the saṃyutta's most frequent form).
- `sn-5-12` 45:12, 46:2, 46:5, 46:8, 46:11, 46:14, 47:2, 47:5, 47:8, 47:11, 47:14, 47:17, 48:2, 48:17, 49:2, 49:5,
  49:8, 49:11, 49:14, 49:17, 50:2 (21 entries of the Āmakadhañña peyyāla): each ends “-පෙ- යොගො කරණීයොති.”;
  “-පෙ- වීර්යය කළ යුතුය.”, as 46:17 in step 1 (45:6 and 45:9 have it so). The destinations (from where, to where,
  few and many) were read in each: all right.
- `an-1` 33:8 (“එවමෙව ඛො භික්ඛවෙ” untranslated; and no words for ලොකෙ උප්පන්නො: “ලෝකයෙහි උපන්” added).
- `an-3-2` 7:1, 7:2, 8:0 (Tikaṇṇa, the three knowledges): the opening sentence wholly (7:1) or half (7:2, 8:0) in
  Pāli; given in the words of 9:5, the same sentence in the next sutta (frame copied by script). 7:1 also has no
  thirty births (තිංසම්පි ජාතියො) and “...” for three items the Pāli writes out (copied from the entry's first
  life). 7:2 has “...” in four places where the Pāli entry writes the passage out: the list චවමානෙ … දුග්ගතෙ and
  the closing යථා තං අප්පමත්තස්ස … are copied by script from the entry and from 7:1; **the two sentences on the
  beings of bad and good conduct are newly written** (no entry of the four Nikāyas has them in this wording), with
  the Aṅguttara text's most frequent words. The owner may want to read this row before posting.
- `an-4-4` 27:0 (“තස්ස ච සඞ්ඝස්ස දුග්ගහීතන්ති.” untranslated; on the pattern of 26:6).
- `an-4-4` 27:2, 27:4, 28:1, 28:3, **wrong-person, found in passing** beside 27:0 (not on the step's list, never on
  a list before): in the second, third and fourth great references the Sinhala keeps the first's “මේ භික්‍ෂුව(ද)”
  where the Pāli has තස්ස ච සඞ්ඝස්ස, තෙසඤ්ච ථෙරානං, තස්ස ච ථෙරස්ස. BJT's own Sinhala has the Saṅgha and the
  elders. 28:5 is right (“ඒ තෙරුන්ද”).
- `an-6-2` 19:9 (“කිං නු ඛො” at the head of the question); `an-10` 18:4 (“තස්ස චිත්තං නමති ආතප්පාය...” before
  its translation).

Unsure: none.

Left alone:
- Sutta names in headings (`sn-3-1-3` 28:4, `sn-3-2` 42:5–44:5, `sn-3-7` 11:5–42:14, `sn-4-1-12` 52:7–56:9), summary
  verses (uddāna: `sn-1-7` 71:1, `sn-3-2` 45:8–50:1, `sn-4-1-12` 28:4, `sn-4-2` 37:14, `sn-5-3` 12:7, `sn-5-11` 14:3,
  `an-3-3` 43:5, 45:12, `an-5-3` 14:6, 32:6, 40:15, `an-10-2` 34:10), the instruction `sn-5-7` 29:4, and the entries
  flagged only for river or personal names or “සාධු” (`sn-5` 40:5–47:8, `sn-5-11` 48:3, `sn-5-12` 33:2, `an-7-2`
  24:6, `an-8` 41:0, 43:1, `an-8-2` 70:3, `an-10` 20:6, `an-7` 47:8, `mn-3-4` 5:0, `mn-3-5` 11:1): read, nothing wrong.
- `an-4-2` 14:1, 14:10, 14:17: the headings keep the Pāli heading in square brackets before the Sinhala title
  (“[රූප (ප්පමාණ) සුත්තං] - රූප්පමාණ සූත්‍රය”). Sutta names; said once in the issue text.
- `sn-5-11` 18:0: the ends of the abbreviated formulas stand in Pāli (“-පෙ- පච්චත්තං වේදිතබ්බෝ විඤ්ඤූහී”ති”,
  “සුපටිපන්නෝ භගවතෝ සාවකසංඝෝ -පෙ- අනුත්තරං පුඤ්ඤක්ඛෙත්තං ලෝකස්සා”ති”, “අඛණ්ඩේසු -පෙ- සමාධිසංවත්තනිකේසු”).
  The first two are quoted formulas; the third is the tail of the abbreviated virtue formula in the same style.
  Taken as formula words, no row. `sn-5-11` 29:5–30:2, 50:2, 50:5 (“ඉතිපි සො භගවා …”): quoted formula.
- `an-4` 40:5 (verse): කාමෙසනා භවෙසනා බ්‍රහ්මචරියෙසනා kept as the names of the three searches. `an-7-2` 57:7:
  “අන්තරා පරිනිබ්බායී” … kept as the names of the persons.
- `mn-2-3` 60:0 has five words for the six of ඨිතියා … භාවනාය පාරිපූරියා and “ස්වභාවයන්ගේ” without “අකුසල” in
  its last sentence; `mn-2-4` 41:0 has six for the seven of නිබ්බිදාය … නිබ්බානාය: single words of stock lists,
  de Zoysa's usual form, left alone. `mn-1-3` 36:0 (a row of step 1) gives the second herd's recalling of the first
  once: a repetition.
- `an-10` 18:4 gives the repeated sentence යස්ස චිත්තං නමති … once; `an-3-2` 9:5 (outside the step; the source of
  the copied frame) also lacks the thirty births, but its Pāli entry was not read in this run: not reported.

Batches: every file with a new finding rebuilt, nothing refused (`mn-1-3`, `mn-2-3`, `mn-2-4`, `mn-3-2`, `mn-3-5`,
`sn-2`, `sn-4-1-12`, `sn-5-11`, `sn-5-12`, `an-1`, `an-3-2`, `an-4-4`, `an-6-2`, `an-10`).

**The step-4 batch is ready for the owner to post:** `batches/step4_e4db85e.tsv`, 56 rows (52 pali-left-in,
4 wrong-person; DN 11, MN 8, SN 26, AN 11), `batches/step4_e4db85e_unsure.tsv` (no rows) and the issue text
`batches/step4_ISSUE.md`. Built with `--step 4` over all files, nothing refused. 202 entries were read in the step
(DN 44, MN 28, SN 86, AN 44); 77 of them were already rows of the step-1 collections.

The add_repo tool was again not needed; the repository was already cloned with push access.

**All four steps are finished.** Later runs do nothing. Next, as the maintainer asked (2026-11-13): the Khuddaka,
book by book, starting with the Dhammapada and the Udāna; `tools/work.py` has no step for it yet, so it needs
setting up in a conversation with the owner. The hourly task can be switched off until then.

## 2026-11-17, conversation with the owner: the maintainer's reply on #158, the pin moved to 6a14af6, step 6

Not an autopilot run. The owner gave the two posted issues (pathnirvana/tipitaka.lk #157 DN, #158 MN). #158 was read
(#157 could not be fetched); its closing comment by the maintainer (2026-11-14), read in paraphrase:
- all 128 main rows and the 6 unsure rows of #157 and #158 applied in commit **6a14af6**;
- the SN, AN and Khuddaka batches to be run against 6a14af6;
- the open question answered: a row for each entry where the two clauses of සො ධම්මං දෙසෙති … බ්රහ්මචරියං පකාසෙති
  are run together, split along the Pāli grouping.

**Checked.** text-apz at 6a14af6 differs from e4db85e in exactly the 134 DN and MN entries of our step-1 files, and
nowhere else: 132 as proposed; `dn-1-3` 36:4 and `dn-1-6` 0:3 (the two open-question rows) in his own split, with
සාත්ථං සබ්යඤ්ජනං on the Dhamma and කෙවලපරිපුණ්ණං පරිසුද්ධං on the holy life. No SN or AN file changed, and none of
the DN and MN entries of steps 2–4.

**Done.**
- `data/pin_commit.txt` now holds 6a14af6.
- Rebuilt against 6a14af6, nothing refused, the same rows as before (compared file against file; step 4 only in
  another order): `sn-step1_6a14af6.tsv` 87 rows, `an-step1_6a14af6.tsv` 146 rows and 1 unsure, `step2` 11,
  `step3` 16, `step4` 56. Their `_e4db85e` copies were removed and their issue texts now name 6a14af6. The posted
  `dn-step1` and `mn-step1` files stay as they were; their verdicts are applied upstream and must not be rebuilt.
- **Step 6, the run-together formula.** Every entry of the four Nikāyas whose Pāli has ධම්මං … ආදිකල්යාණං … with
  දෙසෙති in any person or tense: 60 entries (DN 19, MN 15, SN 9, AN 17), each read. 26 rows
  (`batches/step6_6a14af6.tsv`; DN 12, MN 7, SN 6, AN 1), split as the maintainer split dn-1-6 0:3, adding only
  “ධර්මය දේශනා …” in the verb form of the entry's own sentence. Said in the issue text: `dn-1-3` 0:4 and `mn-2-5`
  0:3 also had no words for the holy life; `dn-2` 34:1 also none for කෙවලපරිපුණ්ණං (words of 34:0).
  Unsure, 4 rows (`mn-2-5` 35:4, `an-3` 22:2, 22:3, 23:0): the Dhamma is named but the two clauses share one verb.
  No row: 30 entries already split, or with “ධර්මය දේශනා කරයි” before the list, or abbreviated as the Pāli is.
  Left alone in passing (single list words, not this question): `dn-2` 33:1 without “මැද යහපත්”, `mn-1-5` 0:4 and
  `mn-2` 53:2 without the end, `dn-3` 64:4 and `an-3` without පරිසුද්ධං in one place.
  The findings carry `"step": 6` and `"was"`; issue text `batches/step6_ISSUE.md`.
- `analyse.py` and `findings.py` were not rerun (nothing on the reading lists changed).

**For the owner to post, all against 6a14af6:** `sn-step1`, `an-step1`, `step2`, `step3`, `step4`, `step6` (each
with its `_unsure.tsv` and `_ISSUE.md`).

The four steps stay **finished**; the hourly task does nothing and can be switched off. Next: the Khuddaka, against
6a14af6, to be set up in a conversation.

## 2026-11-30, conversation with the owner: step 5, the Khuddaka, set up (open; 3,144 entries to read)

Not an autopilot run. The owner asked for the Khuddaka step to be set up.

- `tools/work.py` has step 5 (`list 5`, `show 5 <file>`, `done 5 …`, `batch <book>-step5 … --step 5`): per book the
  body entries under 90% de Zoysa's words and the entries listed as duplicate, length-long, moved, dropped or
  pali-words, without those flagged `ai` at 6a14af6. 3,144 entries in 31 files: Dhammapada 157, Udāna 305,
  Khuddakapāṭha 14, Itivuttaka 280, Suttanipāta 251, Vimānavatthu 92, Petavatthu 65, Theragāthā 270, Therīgāthā 95,
  Apadāna 610, Buddhavaṃsa 107, Jātaka 898.
- The flags: at 6a14af6 the Khuddaka files hold 574 `ai` flags (Apadāna 402, Jātaka 130), nearly all on entries under
  90%; the entries under 90% without a flag are 3,056. So the maintainer's flagging of our list (2026-11-12) did not
  reach the Khuddaka, and the flags there are his own: left out, as in step 1. Commit 974bd90 could not be fetched
  by its short id to confirm it.
- `AUTOPILOT.md` and `CLAUDE.md` ("The Khuddaka") say how a run goes on: one book is one collection, the owner is
  notified as each book's batch is ready.
- `analyse.py` and `findings.py` ran on the twelve books at 6a14af6 without change to either tool. `work.py show 5
  kn-dhp` was tried; nothing has been read or marked yet.

Steps 1–4 and 6 are complete and their batches wait for the owner to post (SN, AN, steps 2, 3, 4, 6). **Step 5 is
open: the next run starts with the Dhammapada.**

## 2026-11-30, the same conversation: the earlier batches were already posted and applied; the pin moved to c6c7fa8 (step 5 open)

The owner said he had already posted the waiting batches. This repository had no record of it, so it was checked
upstream (tipitaka.lk master at c6c7fa8, 2026-11-29):
- commit **56e57df** (2026-11-17), "Four Nikāyas (text-apz): 347 corrections from issues #159–#164". Every main row
  of `sn-step1` (87), `an-step1` (146), `step2` (11), `step3` (16), `step4` (56) and `step6` (26) stands upstream
  exactly as proposed; 342 main rows and 5 unsure rows make his 347. Nothing of the four Nikāyas is waiting.
- The Khuddaka: text-apz is entry for entry the same at c6c7fa8 as at 6a14af6 (31 files, no entry changed), but the
  BJT Pāli of all 31 files was corrected from the print on 2026-11-25/26 (3,239 Pāli entries changed). So
  `data/pin_commit.txt` now holds **c6c7fa8**: the rows apply to either commit, and the reading is against the
  corrected Pāli. The reading list is unchanged at 3,144 entries.

Step 5 is open; the next run starts with the Dhammapada.

## 2026-12-01 (step 5, first run) — the Dhammapada read (157 entries; 1 row); its batch built (step 5 open; 2,987 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** `kn-dhp`, all 157 entries of step 5 (155 verses of the 26 vaggas and the nine summary verses at the book's
end that are on the list), each in full against its Pāli verse, line by line. Near-twin verses compared with each
other (44–45, 47–48, 51–52, 127–128, 296–301, 356–359): none copied under its neighbour's number.

**Findings:**
- `kn-dhp` 51:4, wrong-number, sure: the vaggas' summary verse 2, මග්ගවග්ගෙන වීසති (twenty, counting on from the
  first verse's ten), given as “… යන වර්ග දසයකි”. Proposed: “… මග්ග යන වර්ගත් සමඟ වර්ග විස්සකි.” BJT's own Sinhala
  reads twenty too.
- Unsure: none.

**Read and left alone** (not rows by the brief): the verse number written “4.” for “4.(4)” (0:9), “7(152)” and
“2(180)” without the full stop; a single epithet not rendered (කුසලො in 44–45, “මල්කරුවෙකු”; කුහිඤ්චි in 180);
verse 302, where the text has “දුක්ඛයා විසින් අනුව යන ලද්දේ නොවන්නේය” and BJT's Pāli entry reads දුක්ඛානුපතිතො
සියා without the න (BJT's own Sinhala also negates); the many bracketed commentary glosses.

**Batch:** `batches/kn-dhp-step5_c6c7fa8.tsv` (1 row), `_unsure.tsv` (no rows), `kn-dhp-step5_ISSUE.md`; also the
file batch `kn-dhp_c6c7fa8.tsv` (the same row). Nothing refused. **The Dhammapada's collection is ready for the owner
to read and post.** No batch of the four Nikāyas was touched.

Left in step 5: 2,987 entries in 30 files. Next run: the Udāna (`kn-ud`, 305 entries, prose and verse).

## 2026-12-01 (step 5, second run) — the Udāna, first 100 entries (16 rows, 1 unsure) (step 5 open; 2,887 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** `kn-ud`, the first 100 entries of its 305 in step 5 (1:2 to 33:0: the Bodhivagga, the Mucalindavagga, the
Nandavagga and the opening of the Meghiyavagga; prose and verse), each in full against its Pāli entry.

**Findings** (`verdicts/kn-ud.json`, all `"step": 5`):
- 1:2, 1:8, 2:5, phrase-missing, sure: the place උරුවෙලායං is not in the three Bodhi suttas' openings (31:5 has it,
  “උරුවෙලාවෙහි”; the same word added).
- 3:5, pali-left-in, sure: the verse in Pāli, then its translation in brackets; the Pāli and the brackets taken out.
- 14:5, 17:10, 18:5, pali-left-in, sure: the opening left as “එවම්මෙ සුතං:”; “මා විසින් මෙසේ අසන ලදී:” as elsewhere.
- 10:0, clause-missing, sure: උපට්ඨානසාලායං and the list's eighth item මහානුභාවතරො not in the text.
- 9:13, list-item-missing, sure: the same eighth item missing in the first telling. **Not on the reading list** (seen
  while wording 10:0); a row all the same, since the two entries would otherwise disagree.
- 12:11, clause-missing, sure: the wanderer's second answer without දුතියම්පි ඛො සො පරිබ්බාජකො … එතදවොච.
- 23:5, 23:6, 24:0, negation, sure: පටිසම්මොදමානා (exchanging greetings with the resident monks) given as
  “සතුටු නොවන්නාහු”; BJT's Sinhala “පිළිසඳර විසින් සතුටු වෙමින්”. Only the negation taken out.
- 29:5, clause-missing, sure: the Pāli writes the monks' talk out, the text has “... (විස්තර වශයෙන් පෙර පරිදිමයි) ...”;
  written out in the words of 29:3, the -පෙ- kept where the Pāli has it (the rule of an-7-2 page 33).
- 29:3, list-item-missing, sure: smell (ඝානෙන ගන්ධෙ ඝායිතුං) missing from the first list of five senses. **Not on
  the reading list** (seen while wording 29:5).
- 30:7, clause-missing, sure: the twelve crafts given as the first and the last with “... (පෙර පරිදිමයි) ...” where the
  Pāli writes all twelve out; written out in the words of 30:5.
- 17:3, wrong-word, **unsure**: “ලොහෝ සැළියක” (a metal pot) for ලොහිතකුම්භියං (BJT's Sinhala “ලේසැළියෙක”); the text
  follows the variant BJT's footnote gives from the Burmese edition. Doubt: whether rendering a variant is an error.

**Read and left alone** (not rows by the brief): single epithets not rendered (බ්රාහ්මණො in 8:5, කුලපුත්තානං in
10:1, විසුද්ධාය in 28:5, one of four near-synonyms for the pain in 14:5); ගන්තුං beside මනසි කාතුං in 24:5;
“මෙයින් පිරිසිදු බව වේ” said twice in 5:5 and 5:6 (a restatement); “සිටියේය” for නිසීදි (15:0, 17:11);
“කාළිගොධාය පුත්ත” kept as part of the name (18:5–19:1); bracketed glosses.

**For the owner:** the two rows outside the reading list (9:13, 29:3) are in the main file because their twin entries
on the list have the same omission; say if rows should stay strictly inside the list. No batch yet: the Udāna's
collection is built when its last entry is read. No batch of the four Nikāyas was touched.

Left in step 5: 2,887 entries in 30 files; the Udāna has 205 to read (from 33:1). Next run: `kn-ud` goes on.

## 2026-12-01 (step 5, third run) — the Udāna, 114 more entries (19 rows, 1 unsure) (step 5 open; 2,773 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** `kn-ud`, 114 entries of step 5 (33:1 to 63:3: the rest of the Meghiyavagga, the Soṇavagga, and the
Jaccandhavagga's first two suttas, to the king's spies; prose and verse), each in full against its Pāli entry.

**Findings** (`verdicts/kn-ud.json`, all `"step": 5`; a trial batch of the file refused nothing and was deleted):
- 44:1, wrong-subject, sure: තුදන්ති වාචාය ජනා අසඤ්ඤතා (the unrestrained pierce with speech) given as “සංයමයක් නැති
  ජනයෝ … වචනයෙන් විදිනු ලබත්” (are pierced). Only the passive taken out.
- 61:0, negation, sure: in Māra's quotation පට්ඨපෙස්සන්ති alone stands without its negation (“පිහිටුවන්නාහුද” among
  “නොපනවන්නාහුද … විවෘත නොකරන්නාහුද”); the same row adds the missing quality යොගක්ඛෙමා.
- 61:1, list-item-missing, sure: යොගක්ඛෙමා not in the list of the disciples' qualities (worded as sn-5-7 has it).
- 55:1, 56:0, list-item-missing, sure: එකසෙය්යං (sleeping alone) missing from the second list in the elder's advice.
- 54:1, list-item-missing, sure: the bodies of three and four hundred yojanas given as “...”.
- 34:6, 35:2, wrong-word, sure: නිබ්බෙධිකාය (penetrating) given as “නිර්වේදය ඇති කරන්නා වූ” (producing
  disenchantment, the page's own word for නිබ්බිදාය); BJT's Sinhala නිර්වේධභාගික.
- 62:7, 63:0, wrong-word, sure: කච්ඡ in පරූළ්හකච්ඡනඛලොමා (armpits) given as “කකුල්” (legs).
- 43:0, 49:8, 51:1, 52:0, 53:0, 53:1, 54:0, 55:2, 56:2, clause-missing, sure: the Pāli writes a repeated passage out
  and the text gives “...” or “... (පෙර පරිදිම) ...” for it (the rule of an-7-2 page 33, as 29:5 and 30:7 in the run
  before). Each written out by script in the words the text itself has for the same passage just before (43:0 from
  42:3, 53:0 from 52:5, 56:2 from 56:1); nothing newly worded except “වහන්ස, ආර්ය මහාකච්චායනයන් වහන්සේ” in 55:2,
  taken from 56:2.
- 43:5, negation, **unsure**: සපන්ති (they swear) given as “(තමන් කළා නම් බොරුවට) නොදිවුරත්”. Doubt: the bracketed
  gloss may be meant to carry the sense (they would not swear falsely).

**Read and left alone** (not rows by the brief): “සිටියේය” for නිසීදි (46:3); “මසුන් මරත්” for මච්ඡකෙ බාධෙන්ති (49:2);
“ප්‍රපාත නම් පර්වතයෙහි” for පවත්තෙ පබ්බතෙ (54:7, a variant reading); the verse 59:9, where “සිත” and “සිහිය” change
places but nothing is lost; “ඔළාරික අවබෝධය” for ඔළාරිකෙ ඔභාසෙ (60:3); one of five near-synonyms (පුථුභූතං) in 62:0;
54:4, de Zoysa's long bracketed gloss of the verse; the two uddāna entries (45:3, 59:12); “වැඳ එකත් පසෙක හුන්නේය”
added in 55:2 where this Pāli entry has only උපසඞ්කමිත්වා (stock wording, nothing wrong said).

**For the owner:** nine of the nineteen rows are the “...” kind: the model followed BJT's Sinhala, which abbreviates
the repetitions of the ocean sutta (5.5) with “...”, where BJT's Pāli writes them out. They are in the main file by
the an-7-2 rule; if the maintainer would rather not have them, they are easy to take out by kind and reason. No batch
yet: the Udāna's collection is built when its last entry is read. No batch of the four Nikāyas was touched.

Left in step 5: 2,773 entries in 30 files; the Udāna has 91 to read (from 63:4). Next run: `kn-ud` should finish, and
its collection be built.

## 2026-12-01 (step 5, fourth run) — the Udāna read to its end (91 entries; 5 rows); its batch built: 40 rows, 2 unsure (step 5 open; 2,682 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** `kn-ud`, the last 91 entries of step 5 (63:4 to 93:13: the rest of the Jaccandhavagga, the Cūḷavagga and the
listed entries of the Pāṭaligāmiyavagga, with the book's closing verses; prose and verse), each in full against its
Pāli entry. The Udāna is read: 305 entries.

**Findings** (`verdicts/kn-ud.json`, all `"step": 5`):
- 64:2, pali-left-in, sure: the opening “එවං මෙ සුතං: එකං සමයං” left in Pāli; translated as in 68:12.
- 65:5, list-item-missing, sure: the brahmins of නානාතිත්ථියා සමණබ්රාහ්මණ පරිබ්බාජකා not in the list; added in the
  word 67:2 and 68:6 have.
- 70:3, clause-missing, sure: after the -පෙ- the Pāli writes the closing sentence out (quarrelling, piercing each other
  with verbal daggers, both halves of the saying); the text has only “‘ධර්මය එබඳුය, ධර්මය මෙබඳු නොවෙයි’ කියා ඩබර
  කරති”. Replaced by script with 70:1's sentence. (68:6 has the same Sinhala, but its Pāli ends in the saying alone
  after -පෙ-: no row.)
- 71:8, clause-missing, sure: the monks' report of the two gangs given with “...” where the Pāli writes it out; written
  out by script in 71:7's words (the rule of an-7-2 page 33).
- 79:5, clause-missing, sure: the verse line භබ්බරූපො’ව දිස්සති not translated; added in one short sentence after
  BJT's reading (“හේතු සම්පත් ඇත්තකු මෙන් පෙනෙයි”). The only newly worded Sinhala of this run.

**Read and left alone** (not rows by the brief): 75:7, where the second list of near-synonyms for the people's
attachment has five of the Pāli's eight (රත්තෙ, ගථිතෙ, අජ්ඣොපන්නෙ not rendered) and de Zoysa's bracketed commentary
story follows; 72:0, a second sentence glossing ආතුරස්සානුසික්ඛතො from the commentary; 77:0, “ලතාවක් නැත්තේද, පත්‍රයෝ
කොයින්ද” (the other reading, කුතො පණ්ණා); 78:2, “තෘණරොඩු ගොඩ ගසා ළිං වැසූහ” for filling the well to the brim with grass
and chaff; 93:4, “ගිනි නිවෙද්දීද” for ඩය්හමානස්ස; 90:5, “වදාළසේක” said of Nāgasamāla; the uddāna entries (73:9, 79:8,
93:10–13).

**The Udāna's collection is built** (`python3 tools/work.py batch kn-ud-step5 kn-ud --step 5`: 40 rows, 2 unsure,
0 refused; one excerpt, 71:8's, was first refused because it ran across a footnote mark and was shortened):
- `batches/kn-ud-step5_c6c7fa8.tsv`: 40 rows (clause-missing 16, list-item-missing 7, pali-left-in 5, negation 4,
  wrong-word 4, phrase-missing 3, wrong-subject 1);
- `batches/kn-ud-step5_c6c7fa8_unsure.tsv`: 2 rows (17:3, 43:5);
- `batches/kn-ud-step5_ISSUE.md`: the issue text, every row in one line.
(`batches/kn-ud_c6c7fa8*.tsv` are the per-file batch, the same rows.)

**For the owner:** the Udāna is ready to read and post. Twelve of the 40 rows are the “...” kind (the Pāli writes a
repetition out, the text abbreviates); the issue text says how to tell them. Two rows (9:13, 29:3) are outside the
reading list, beside listed twins with the same omission. No batch of the four Nikāyas was touched.

Left in step 5: 2,682 entries in 29 files (ten books). Next run: `kn-khp` (14 entries), then `kn-iti` (280).

## 2026-12-01 (step 5, fifth run) — the Khuddakapāṭha (14 entries; 1 row, 10 unsure) and the Itivuttaka (280 entries; 3 rows) read; both batches built (step 5 open; 2,388 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** `kn-khp`, all 14 listed entries (the ten precepts, Tirokuṭṭa verses 3 and 5, Nidhikaṇḍa 15, Metta 5), and
`kn-iti`, all 280 listed entries, each in full against its Pāli entry. The Itivuttaka's list is mostly the suttas'
three frame sentences: 194 of the 280 entries have the same text and the same Pāli (number, spacing and punctuation
aside) as an entry read before them, so 86 distinct texts were read, and the 194 were checked by script to be those
texts with the Pāli's own number. This is why both books fitted in one run.

**Findings** (`verdicts/kn-khp.json`, `verdicts/kn-iti.json`, all `"step": 5`):
- `kn-khp` 6:10, pali-left-in, sure: the departed relatives' words (“චිරං ජීවන්තු නො ඤාතී …”) in Pāli with the
  translation after them in brackets; the Pāli and the brackets taken out (as kn-ud 3:5).
- `kn-khp` 0:17–0:26, pali-left-in, **unsure** (ten rows, one question): each precept stands in Pāli with its translation
  in brackets, while the three refuges on the same page are in Sinhala only. The rule on Pāli with a bracketed
  translation would make them rows; the rule that quoted formulas stay would not. Not settled by the rules, so they are
  in the unsure file with the doubt said, and the issue text asks the maintainer once.
- `kn-iti` 29:10, clause-missing, sure: the Dukanipāta's summary verse lacks its first two lines (the first vagga's ten
  suttas), gives බාවීසති as twelve and විතක්කා as “තථාගත”. Uddāna verses are otherwise left as they stand; this one
  loses lines and a count (the precedent of `an-11` 45:7), and the issue text says it can be skipped. The ten key words
  added are newly written, in the manner of 20:10.
- `kn-iti` 59:4, pali-left-in, sure: the verse line ජලං’ව යසසා අට්ඨා දෙවදත්තො’ති විස්සුතො left in Pāli; put as
  “යසසින් බබළන්නාක් මෙන් සිටියේය” (vp-cv-5 157:2 has “යසසින් බබළමින්” for the same verse).
- `kn-iti` 80:2, wrong-word, sure: කුම්මග්ගං given as “කුමන්ත්‍රණයට” (a conspiracy); “වැරදි මාර්ගයට”.

**Read and left alone** (not rows by the brief): the other uddāna entries (4:11, 10:4, 15:4, 20:10, 34:18, 39:14, 48:11,
59:13, 69:8, 83:9, 83:10); 14:3, “උපදවන්නාවූ” for ඔපධිකානි in the first sentence (the simile's sentence has “උපධි
සම්පත්තිය පිණිස පවත්නාවූ”); 41:4, no “මහණෙනි” for භික්ඛවෙ; 55:1, the ordinal ඡට්ඨං after the closing sentence not
rendered; 68:5–69:0, “මෙය ඔහුගේ … විද්‍යාවයි” for අයමස්ස … විජ්ජා අධිගතා හොති; 80:2, මොහනෙය්යෙසු not rendered beside
“මුළාවූ” (one word, the row changes only the wrong one).

**Both collections are built** (`python3 tools/work.py batch <book>-step5 <book> --step 5`, nothing refused):
- `batches/kn-khp-step5_c6c7fa8.tsv` (1 row), `kn-khp-step5_c6c7fa8_unsure.tsv` (10 rows), `kn-khp-step5_ISSUE.md`;
- `batches/kn-iti-step5_c6c7fa8.tsv` (3 rows), `kn-iti-step5_c6c7fa8_unsure.tsv` (empty), `kn-iti-step5_ISSUE.md`.
(`batches/kn-khp_c6c7fa8*.tsv` and `kn-iti_c6c7fa8*.tsv` are the per-file batches, the same rows.)

**For the owner:** the Khuddakapāṭha and the Itivuttaka are ready to read and post (the Udāna, built in the run
before, too). The ten unsure precept rows are a question about the rule, not about the reading: say if such formulas
should be rows or left, and later books will follow. No batch of the four Nikāyas was touched.

Left in step 5: 2,388 entries in 27 files (eight books). Next run: the Suttanipāta, `kn-snp` (89 entries) first.

## 2026-12-01 (step 5, sixth run) — the Suttanipāta begun: `kn-snp` (89 entries; 2 rows), `kn-snp-2` (21 entries; 10 rows) and the first 83 entries of `kn-snp-3` (7 rows) read (step 5 open; 2,195 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** 193 entries of the Suttanipāta, each in full against its Pāli entry: `kn-snp`, all 89 listed entries (the
Khaggavisāṇa, the Vasala's and Metta's verses, the Hemavata, the Āḷavaka with its prose, the Uragavagga's summary
verse); `kn-snp-2`, all 21 (the Maṅgala, the prose openings and closings of the Cūḷavagga, its summary verse);
`kn-snp-3`, the first 83 of 122 (0:8 to 54:6: the Sundarikabhāradvāja, Māgha, Sabhiya, Sela and Vāseṭṭha, the Kokālika
with its prose, the Dvayatānupassanā to verse 742). Many of these are short verses or the stock closing formula, which
is why more than 150 fitted.

**Findings** (all `"step": 5`, all sure; no unsure rows):
- `kn-snp` 6:1 (verse 43), negation: දුස්සඞ්ගහා (hard to support) given as “සංග්‍රහකොට හැක්කේය” (can be supported).
- `kn-snp` 23:4 (159), wrong-word: මුසා ච සො න භණති given as “නපුරු බස් නොකියන්නේය”; the question in 23:3 has
  “මුසාව නොකියාද”, and that word is used.
- `kn-snp-2` 6:4–6:10, 7:0–7:2 (Maṅgala sutta, verses 261–270), pali-left-in, ten rows of one kind: the refrain stands
  as “එතං මංගල මුත්තමං (එය උතුම් මඟුල්ය)”; the Pāli and the brackets taken out, the translation kept (the rule on
  Pāli with its translation in brackets; the same as `kn-khp` 6:10). It is a line of the verse itself, not a formula
  quoted inside the text, so it is in the main file and not with the precepts' question.
- `kn-snp-3` 10:7, clause-missing: the sentence අථ ඛො සුන්දරිකභාරද්වාජො බ්රාහ්මණො භගවන්තං එතදවොච is not
  translated; added in 14:6's words for the formula, and the closing quotation mark moved so that the narrator's last
  sentences are no longer inside the brahmin's speech.
- `kn-snp-3` 15:3, clause-missing: in Sabhiya's reflection අසම්පායන්තා කොපඤ්ච දොසඤ්ච අප්පච්චයඤ්ච පාතුකරොන්ති is
  written out in the Pāli and not in the text; added by script in the entry's own words from a few lines above.
- `kn-snp-3` 16:0, wrong-person: අපි ච මඤ්ඤෙවෙත්ථ පටිපුච්ඡන්ති (they question me in return) given as “නැවත අන්
  කෙනෙකුගෙන් අසත්ද”; put in 15:3's words.
- `kn-snp-3` 37:5 and 37:6 (verses 642–643), wrong-word: අනාගාරො පරිබ්බජෙ given as “ගෙයක් නැතිව පිරිනිවියේද”
  (attained final Nibbāna); 642 also has 643's “තණ්හාවද භවයද” for කාමභව-. Put as `kn-dhp` 50:1–2 have the same two
  verses. 37:5 is outside the reading list (de Zoysa's own text), beside its listed twin.
- `kn-snp-3` 42:3 (662), phrase-missing: the line සබ්බස්සාපි සහාපි අත්තනා not translated; added in the words of
  `an-10-2` 71:0.
- `kn-snp-3` 42:4 (663), wrong-number: පඤ්ච ච අබ්බුදානි given as “පන් දහසක්”, the thirty-six put with the abbudas;
  put as `sn-1-3` 70:8 and `an-10-2` 71:1 have the same verse.

**Read and left alone** (not rows by the brief): the Khaggavisāṇa's refrain, which has no word for එකො in most verses
(“කගවේනාගේ අඟ හා සමානව හැසිරෙන්නේය”; several have “අසහායව” or “හුදකලාවූයේ”), and its glosses from the commentary
(“පසේබුදු වීමි”); `kn-snp` 5:6 “උයන්හි” for අරඤ්ඤම්හි; 28:4 “දමනය” for ධම්මො (the other reading); the speaker marks
in brackets inside the Māgha's verses (ඉති මාඝො මාණවො), not rendered; `kn-snp-3` 15:2, which ends with the first
clause of 15:3's Pāli (අථ ඛො සභියො … උග්ගහෙත්වා: translated, one entry early); 15:3 and 16:0, where the teachers'
stock epithets (සඞ්ඝිනො ගණිනො … සාධුසම්මතා බහුජනස්ස) are written out in the Pāli of the reflections and given only as
“පිරිස් ඇත්තාහ” or not at all (epithets, the sense unchanged); the formula “ඉතිපි සො භගවා …” in Pāli or half Pāli
in 24:3 and 32:5 (a quoted formula); the summary verses (`kn-snp` 32:10, `kn-snp-2` 26:8).

**For the owner:** nothing to post yet. The Suttanipāta's suttas close with their line in Pāli throughout
(“මඞ්ගලසුත්තං නිට්ඨිතං.”, 59 such centred lines in the five files; `kn-snp-2` 9:8 was on the list): sutta names in
headings, left as they stand, to be said once in the book's issue text. The per-file batches `batches/kn-snp_c6c7fa8.tsv`
(2 rows) and `batches/kn-snp-2_c6c7fa8.tsv` (10 rows) are built, nothing refused; `kn-snp-3`'s seven rows were test-built
(nothing refused) and its batch is written when the file is finished. No batch of the four Nikāyas was touched.

Left in step 5: 2,195 entries in 25 files (eight books); the Suttanipāta has 58 to read (`kn-snp-3` 39 from 54:7,
`kn-snp-4` 10, `kn-snp-5` 9). Next run: the Suttanipāta should finish and its collection (`kn-snp-step5`, five files)
be built.

## 2026-12-01 (step 5, seventh run) — the Suttanipāta read to its end (58 entries; 4 rows) and its batch built: 23 rows, none unsure; the Vimānavatthu read whole (92 entries; 7 rows) and its batch built (step 5 open; 2,045 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** 150 entries, each in full against its Pāli entry: `kn-snp-3`, the last 39 (54:7 to 59:10: the
Dvayatānupassanā from its eighth round, the Mahāvagga's summary verses); `kn-snp-4`, all 10; `kn-snp-5`, all 9;
`kn-vv`, all 92.

**Findings** (all `"step": 5`, all sure; no unsure rows):
- `kn-snp-3` 58:1, clause-missing: in the last round the Pāli writes the question out (සම්මා ද්වයතානුපස්සනාති, ඉති චෙ
  භික්ඛවෙ පුච්ඡිතාරො අස්සු, සියාතිස්සු වචනීයා) and the text has “...පෙ...”; written out in 52:3's words (the rule on
  a passage written out in the Pāli and abbreviated in the text).
- `kn-snp-4` 17:9 (verse 879), wrong-word: යක්ඛස්ස සුද්ධිං given as “සත්වයාගේ ශ්‍රේෂ්ඨ භූමිය”; verse 880 has
  “ශ්‍රේෂ්ඨ ශුද්ධිය”, and that word is used.
- `kn-snp-5` 14:2 (1089), pali-left-in: the last line නාහං තත්ථ අභිරමිං stands in Pāli; its translation stands at the
  head of 14:3. `kn-snp-5` 14:3 (1090), belongs-to-another-entry: that sentence taken out there. 14:3 is outside the
  reading list, beside 14:2.
- `kn-vv` 19:4, negation: අනච්ඡරියං given as “එය පුදුම සහගතය”.
- `kn-vv` 26:8 (264), wrong-word: සංවිභාගා given as “සීලය වෙන් වෙන්ව සිතීමෙන්”, සීලෙසු සංවුතා not said; put as 13:2
  has the same verse. The last clause (“මාගේ ගෙයි වාසය කෙළෙමි” for විමානං ආවසාමහං) is left: BJT's own Sinhala
  reads “ගෙහි විසීමි” there.
- `kn-vv` 35:7 (382-389), wrong-person: “I saw monks and nuns on the road” given with the monks and nuns as seers.
- `kn-vv` 53:7 (787) and 57:0 (822), clause-added: after the verse the text goes on with the translation of another
  verse (කෙන ත්වං විමලොභාසා …), which is in neither entry's Pāli nor in those vimānas; taken out.
- `kn-vv` 84:2 (1076), wrong-word: the first line දෙවිද්ධිපත්තොසි මහානුභාවො given in the other form of the verse
  (“… ඔබ විචාරමි”); put in 81:11's words.
- `kn-vv` 92:1 (1143), wrong-person: සො දෙවපුත්තො given as “ඒ දෙවතාතොමෝ”; put as 84:3 and 96:3.

**Read and left alone** (not rows by the brief): `kn-snp-3` 58:0 “දත යුත්තාහ” for විදුං and 56:3's “(නිවන) සේවනය
කරන්නේ” for සඞ්ඛාය සෙවි (loose); `kn-snp-3` 58:1, where BJT's Pāli has ඉදං දුක්ඛන්ති for the first ඉදං සුඛන්ති (the
text reads “සැපය”, rightly); the speaker marks in brackets, not rendered (`kn-snp-4` 12:0, 12:2, `kn-snp-5` 14:2);
`kn-snp-5` 22:5 without a word for මෙ; `kn-vv` 33:0 without තිමිරතම්බක්ඛි and the stock answer verse without භික්ඛු
(an epithet, a vocative); 17:10 “ඉතා දරුණු පුණ්ඩරිකා” where BJT's Sinhala has two names; 36:1's list of gifts
(24 items for 24, some names loose); 85:6's imperatives for අච්ඡසි පිවසි ඛාදසි; 101:5–7, de Zoysa's expanded
telling of the merchants' verses; 53:9 (outside the list), without a word for සඞ්ඝස්ස.

**For the owner:** two collections are ready to read and post:
- the Suttanipāta: `batches/kn-snp-step5_c6c7fa8.tsv` (23 rows), `kn-snp-step5_c6c7fa8_unsure.tsv` (empty),
  `kn-snp-step5_ISSUE.md`;
- the Vimānavatthu: `batches/kn-vv-step5_c6c7fa8.tsv` (7 rows), `kn-vv-step5_c6c7fa8_unsure.tsv` (empty),
  `kn-vv-step5_ISSUE.md`.
The per-file batches of `kn-snp-3`, `-4`, `-5` and `kn-vv` are built, nothing refused. No batch of the four Nikāyas
was touched.

Left in step 5: 2,045 entries in 22 files (seven books). Next run: the Petavatthu, `kn-pv` (65 entries), then the
Theragāthā.

## 2026-12-01 (step 5, eighth run) — the Petavatthu read whole (65 entries; 5 rows) and its batch built; `kn-thag`, the Theragāthā's first file, read whole (131 entries; 38 rows, 3 unsure) (step 5 open; 1,849 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** 196 listed entries, each in full against its Pāli entry: `kn-pv`, all 65; `kn-thag`, all 131 (the
Ekakanipāta to the Dasakanipāta). More than 150 fitted because 78 of the Theragāthā's entries are the one-line closing
sentence of a thera's verses (ඉත්ථං සුදං ආයස්මා … ථෙරො ගාථං අභාසිත්ථා) and 27 are summary verses of names and counts.

**Findings** (all `"step": 5`):
- `kn-pv` 40:2 (verse 429), clause-added: the clothes that appear are described in the words of verse 425's food
  (“පවිත්‍රවූ ප්‍රණීතවූ මිහිරිවූ නොයෙක් රසමසවුලෙන් යුක්තවූ”); taken out. 40:2 is outside the reading list (de Zoysa's
  own text), beside 40:3.
- `kn-pv` 40:3 (430), clause-added: the entry opens with the first line of verse 110 (“රියනක් පමණ රෙදිකඬේ …”), which is
  not in this verse or its story; taken out.
- `kn-pv` 75:10 (777), 76:3 (785), 79:7 (818), pali-left-in: the last words ඉදං දුක්ඛං නිගච්ඡසි stand in Pāli;
  translated “මේ දුකට පැමිණියෙහිද?” (821 has “මෙබඳු දුකට පැමිණියෙමි” for the answer).
- `kn-thag`, 37 rows of one kind, pali-left-in: the closing sentence stands as “ඉත්ථං සුදං ආයස්මා … තෙරණුවෝ මේ ගාථාව
  වදාළහ” (17:3 to 24:14, the Ekakanipāta's vaggas 9–12, but for 17:11 and 19:15 and 20:6, which are translated); the
  three Pāli words put as “මෙසේ ආයුෂ්මත්”, as the translated lines of the same file have them. It is narration, not a
  quoted formula or a name.
- `kn-thag` 31:8 (164), wrong-number: ඡසහස්සානි සත්තධා given as “හයදහස් හත්සියයක්”; put “හයදහසක් සත් ආකාරයකින්”
  (`kn-jat` 66:0 has “සදහසක් … සප්තප්‍රකාරව” for the same verse).
- `kn-thag` 58:12, 58:13, 58:14 (382–384), **unsure**: the exhortation (අනුස්සර … හොහිසි) is told as the elder's own
  past (“… සිහිකර … සාපිපාසා දෙකින් නොමඩනා ලදුව විසුවෙමි”), with hunger and thirst, which the verse does not have.
  Unsure because all six of Tekicchakāni's verses (381–386) are de Zoysa's free telling in the first person; 381, 385
  and 386 are his own text and outside the reading list (in 385 Māra's words “you dwell in the open … go into the
  dwelling” are told as what the elder did). For the maintainer to decide whether he wants the six rewritten.

**Read and left alone** (not rows by the brief): `kn-pv` 13:2 without a word of its own for ඛිපිතං; 34:10 “මෙය
ඡන්නයක් නොවේ” for නෙතං ඡන්නං (an old word kept, with “සුදුසු නොවේ” beside it); 46:10 and 48:6 (outside the list),
“ප්‍රේතලෝකයට ගියේද” for ඉදං දුක්ඛං නිගච්ඡසි (loose); 48:1's third-person prohibitions; the vocatives භන්තෙ and තාතා
not rendered (40:3, 60:8); 61:3–4, loose on the mansion's parts. `kn-thag`: the summary verses without the epithets
(තමොනුදො, මහායසො) and with names in other spellings (6:22 “උභය”, 45:7 “පස්සික”); 13:14 and 15:22, de Zoysa's long
glosses from the commentary; 29:13 and 29:18 “ගාථාව” for ගාථායො; 31:7 “පුරුකක් ඝනකම” for -පබ්බෙධො; 56:6 “සෝණ” for
සොණො කුටිකණ්ණ-.

**For the owner:** one collection is ready to read and post, the Petavatthu: `batches/kn-pv-step5_c6c7fa8.tsv`
(5 rows), `kn-pv-step5_c6c7fa8_unsure.tsv` (empty), `kn-pv-step5_ISSUE.md` (notified during the run). The Suttanipāta's
and the Vimānavatthu's collections of the seventh run are waiting too. The per-file batch `batches/kn-thag_c6c7fa8.tsv`
(38 rows, 3 unsure) is built, nothing refused; the Theragāthā's collection is built when `kn-thag-11` is read. No batch
of the four Nikāyas was touched.

Left in step 5: 1,849 entries in 20 files (six books). Next run: `kn-thag-11` (139 entries), which should end the
Theragāthā, and its collection (`kn-thag-step5`, two files).

## 2026-12-01 (step 5, ninth run) — `kn-thag-11` read whole (139 entries; 10 rows), so the Theragāthā is read; its batch built: 48 rows, 3 unsure (step 5 open; 1,710 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 139 listed entries of `kn-thag-11` (the Ekādasaka- to the Mahānipāta), each in full against its Pāli
entry; 27 of them are the one-line closing sentence of a thera's verses and 12 are summary verses of names and counts.
Seven entries outside the list were read beside 53:9 and 53:11 (below).

**Findings** (all `"step": 5`, all sure):
- `kn-thag-11` 53:0, 53:2, 53:4, 53:6, 53:8, 53:12, 54:0 (verses 1200, 1202, 1204, 1206, 1208, 1212, 1214), negation:
  the refrain තාදිසං භික්ඛුමාසජ්ජ කණ්හ දුක්ඛං නිගච්ඡසි stands as “එබඳු භික්ෂුවකට ගටා දුකට පත්නොවන්නේය” (will not come
  to suffering; third person, no address to Māra); put “මාරය, එබඳු භික්ෂුවකට ගටා දුකට පැමිණෙන්නෙහිය”, as text-apz has
  the same verse in `mn-1-5` 62:3. These seven are de Zoysa's own text, **outside the reading list**; they stand
  between the listed 53:9 and 53:11 and the reversal is plain, so they are rows (as `kn-pv` 40:2 was).
- `kn-thag-11` 49:4, 49:5 (1153, 1154), wrong-word: උඤ්ඡාපත්තාගතෙ රතා given as “පඤ්චචරියාවෙහි ඇලුනාවූද” (the five
  conducts; the archive has the same word, probably a slip for උඤ්ඡාචරියා); put “පිඬු සිඟීමෙහි ඇලුනාවූද”, as 49:3 has.
- `kn-thag-11` 53:11 (1211), clause-missing: සො’හං අජ්ජ කතං වජ්ජං අහං නිච්චොම්හි සස්සතො (“how could I say today …”)
  stands as “the views … arose from living long (but now I have given them up)”; that sentence replaced with the
  question.

**Read and left alone** (not rows by the brief): 2:9 without a word for පඤ්ජිලී and 2:10 with one of the two
vocatives; 9:2 (688) “සියලු සංයෝජනයන් නසා”, the commentary's gloss on the goal, not in brackets; 9:1 “භවයාගේ කෙළවර”
for භවනෙත්ති; 20:3 and 23:5, the person of the verb changed; 21:3, a restatement before the clause; 24:8 “මිනිසුන්
මරණ” and “කාමෝඝයෙන්”, de Zoysa's glosses; 53:9 with ඨිතො taken with Brahmā (a reading BJT's note has) and 53:11's
first sentence (loose); the summary verses with names in other forms (38:5 “සාරිපුත්ත” for උපතිස්සො).

**For the owner:** the Theragāthā's collection is ready to read and post: `batches/kn-thag-step5_c6c7fa8.tsv`
(48 rows: 38 of `kn-thag`, 10 of `kn-thag-11`), `kn-thag-step5_c6c7fa8_unsure.tsv` (3 rows, Tekicchakāni's verses
382–384) and `kn-thag-step5_ISSUE.md` (notified during the run). The collections of the Suttanipāta, Vimānavatthu and
Petavatthu are waiting too. Nothing was refused by `work.py batch`; no batch of the four Nikāyas was touched.

Left in step 5: 1,710 entries in 18 files (five books). Next run: `kn-thig` (95 entries), the whole Therīgāthā, and its
collection.

## 2026-12-01 (step 5, tenth run) — the Therīgāthā (`kn-thig`) read whole (95 entries; 3 rows, none unsure) and its batch built (step 5 open; 1,615 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 95 listed entries of `kn-thig`, each in full against its Pāli entry; 39 of them are the one-line closing
sentence of a therī's verses (all translated, none left in Pāli as the Theragāthā's were), one a heading and one the
book's summary verse (494 verses, 101 therīs, as the Pāli).

**Findings** (all `"step": 5`, all sure):
- `kn-thig` 29:11 (261), wrong-subject: තං ජරාය ඛලිතං තහිං තහිං (her speech falters here and there) stands as “ඒ ඒ
  තැන දත් වැටුනේය” (teeth fell out), the commentary's cause in place of the verse; put “දැන් ඒ කථාව ජරාවෙන් ඒ ඒ තැන
  පැකිළෙයි”.
- `kn-thig` 32:14 (294), clause-wrong: කොධ නාලාය වච්ඡති (who will live here in Nālā?) read as anger, “ක්‍රෝධය (මා හා)
  නාලා ගමට නොඑන්නේය”, and පක්කමිස්සං given as a past “නික්ම පැවිදිවීමි”; both sentences replaced.
- `kn-thig` 33:4 (299), negation: න මං ත්වං බාධයිස්සසි stands as “නුඹ මා පෙළන්නෙහිය (නමුත් මා බැඳිය නොහැක)”; put “නුඹ
  මා නොපෙළන්නෙහිය”.

**Read and left alone** (not rows by the brief): 1:6 “අඤ්ඤතරා තිස්සා” where BJT's Pāli closing line has only තිස්සා
(the therī's own heading); 4:2 “ජරාවෙන් ලෙඩ වූ” for ආතුරං; 22:10 an added “මෘදුවූ”; 29:10 “සෙලැවී” for ඛණ්ඩිතා;
32:4 without නො; 32:6 without the epithet තාදිනං; 32:12 “කාමයෙහි අතිශයින් මත්වූවෙකැයි” for සුමුත්තං (BJT's own
Sinhala reads the same); 15:6 “කුණ්ඩලකෙසී”.

**For the owner:** the Therīgāthā's collection is ready to read and post: `batches/kn-thig-step5_c6c7fa8.tsv` (3 rows),
`kn-thig-step5_c6c7fa8_unsure.tsv` (empty) and `kn-thig-step5_ISSUE.md` (notified during the run). The collections of
the Suttanipāta, Vimānavatthu, Petavatthu and Theragāthā are waiting too. Nothing was refused by `work.py batch`; no
batch of the four Nikāyas was touched.

Left in step 5: 1,615 entries in 17 files (three books: Apadāna 610, Buddhavaṃsa 107, Jātaka 898). Next run: `kn-ap`
(68 entries), then `kn-ap-1-5` (76).

## 2026-12-01 (step 5, eleventh run) — the Apadāna begun: `kn-ap` (68 entries; no rows) and `kn-ap-1-5` (76 entries; 4 rows, none unsure) read (step 5 open; 1,471 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 68 listed entries of `kn-ap` and the 76 of `kn-ap-1-5` (144 entries, nearly all single verses, with four
vagga summary verses and three closing sentences), each in full against its Pāli entry.

**Findings** (all `"step": 5`, all sure; all in `kn-ap-1-5`):
- 12:12 (1288), wrong-number: අට්ඨවීසෙ කප්පසතෙ (the 2,800th aeon) stands as “දෙදහස් අසූවන කපෙහි” (2,080th); put
  “දෙදහස් අටසියවන”.
- 31:8 (1519), phrase-missing: හිමවන්තම්හි (in the Himalaya) is not translated; “හිමවතෙහි” added before “රමණීය
  අසපුවක”.
- 42:12 (1647), phrase-missing: the second line's බුද්ධස්ස … දිපදින්දස්ස තාදිනො, the one the fan is offered to, is
  not translated (“… බැඳ (මා විසින්) පිළිගැන්වීමි”); “තාදී ගුණ ඇති, ද්විපදෝත්තමවූ බුදුරජාණන් වහන්සේට” added, as
  verse 1258 of the same file words it.
- 56:5 (1814), wrong-subject: සත්තා’සුං පදවික්කමා (there were seven strides at his birth) stands as “(සත්ත්වයෝ)
  පියවර සතක් තැබූහු ද” (beings took seven steps); put “පියවර සතක් වූයේ ද”.

**Read and left alone** (not rows by the brief): `kn-ap` 2:5 (28) “දිව්‍ය වස්ත්‍ර වැනි” for දිබ්බචක්ඛුසමා (the other
editions' reading, දිබ්බවත්ථ; a variant, no row, as before); 50:11 (710) “අනතුරක් නොකෙළෙමි” for අන්තරායමකාස’හං
(BJT's own Sinhala reads the negative too); 42:8 (598) “(නව) භවයෝ” without සබ්බෙ; 8:5 without උළාරං and 78:6
without ලොකනාථම්හි (single epithets); 75:7 without තාවදෙ. `kn-ap-1-5` 12:10 (1286) “සත්බුමු” for සතභූමං (BJT's
own Sinhala has the same word); 26:1 without චක්කවත්තී (“සිව් රජ කෙනෙක්”); 19:4 “කාරණය (ප්‍රඥාව)” for ඤාණං; 53:2
and 57:9, where text-apz has the Pāli's number (15,000; five) and BJT's Sinhala does not.

The per-file batches `kn-ap_c6c7fa8` (0 rows) and `kn-ap-1-5_c6c7fa8` (4 rows) were built; one finding was refused
at first because its Pāli excerpt held the footnote mark (56:5), and passed once the excerpt was copied from the entry
without it. No batch of the four Nikāyas was touched. No collection is finished in this run, so nothing new for the
owner to post; the collections of the Suttanipāta, Vimānavatthu, Petavatthu, Theragāthā and Therīgāthā are waiting.

Left in step 5: 1,471 entries in 15 files (three books: Apadāna 466 in six files, Buddhavaṃsa 107, Jātaka 898). Next
run: `kn-ap-1-19` (43 entries), then `kn-ap-1-33` (64) and the first part of `kn-ap-1-41`.

## 2026-12-01 (step 5, twelfth run) — the Apadāna continued: `kn-ap-1-19` (43 entries; 2 rows), `kn-ap-1-33` (64 entries; 8 rows) and `kn-ap-1-41` (60 entries; 4 rows) read, none unsure (step 5 open; 1,304 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 43 listed entries of `kn-ap-1-19`, the 64 of `kn-ap-1-33` and the 60 of `kn-ap-1-41` (167 entries: single
verses, with six vagga summary verses and eight closing sentences), each in full against its Pāli entry. About twenty
of `kn-ap-1-41`'s are the stock verse කිලෙසා ඣාපිතා මය්හං …, each checked against its own Pāli's second half.

**Findings** (all `"step": 5`, all sure):
- `kn-ap-1-19` 39:16 (2571), wrong-number: එකනවුතෙ (91st aeon) stands as “සිව්අනූවන” (94th); put “එක්අනූවන”.
- `kn-ap-1-19` 58:11 (2755), phrase-missing: සීමාය, where the building work is done, is not translated; “සීමාවෙහි” added.
- `kn-ap-1-33` 4:8 (2881), wrong-word: සතිමා, the third of the four qualities, stands as “ගතිමත්” a second time; put
  “ස්මෘතිමත්” (de Zoysa's own text, listed for its length).
- `kn-ap-1-33` 29:9, pali-left-in: the closing sentence ends “ථෙරො ඉමා ගාථායො අභාසිත්ථාති.”; put “තෙරුන් වහන්සේ මේ
  ගාථාවන් වදාළ සේක.”
- `kn-ap-1-33` 38:5 (summary verse), wrong-number: එකූනසට්ඨිකා (59 verses) stands as “එක් සැටක්” (61); put “පනස් නවයක්”.
- `kn-ap-1-33` 62:12 (3607), wrong-subject: විචරං … පුරක්ඛතො is the speaker, walking about with his pupils; the
  sentence gives it to Keṇiya; “මම” added.
- `kn-ap-1-33` 66:4 (3655), clause-missing, and 66:5 (3656), moved: 3655 has no word for භොගා ච අමිතා මම and පතිට්ඨා
  හොමි සබ්බෙසං, and ends with “පතනු ලබන නිවාසයෙහිම වසමි”, which is 3656's ආවාසෙ පත්ථිතෙ වසෙ; the two clauses
  written in, the sentence moved to 3656 (66:5 is **outside the reading list**, the other half of the same error).
- `kn-ap-1-33` 66:10 (3661), pali-left-in: “විමලො හොමි සාසනෙ (සසුනෙහි නිර්මල වෙමි)”; the Pāli taken out.
- `kn-ap-1-33` 79:13 (3830), wrong-word: නානාදිජ (birds of many kinds) stands as “නොයෙක් මෘග සමූහයා”; put “පක්‍ෂි”.
- `kn-ap-1-41` 3:5 (3932), 5:4 (3959), 7:5 (3988), clause-wrong: these three Pāli entries have the stock verse with
  සබ්බාසවා පරික්ඛීණා (and 3988 with නත්ථිදානි පුනබ්භවො), not නාගොව බන්ධනං ඡෙත්වා; the text gives the elephant
  verse in all three. Found by a search of every Apadāna file for the elephant sentence over a Pāli entry without
  බන්ධනං: only these three. 7:5 is de Zoysa's own text, **outside the reading list**. (BJT's own Sinhala does not
  read the elephant line in any of the three, so this is not a variant followed.)
- `kn-ap-1-41` 15:6 (4100), pali-left-in: the particle “අථො” stands in the sentence; put “එසේම”.

**Read and left alone** (not rows by the brief): `kn-ap-1-19` 45:13 (2628) with ten fruits for the Pāli's nine (BJT's
own Sinhala has the same ten); 45:14 numbered 2829 as its Pāli entry is; 59:16 “කීර්තිමත් කරන ලද්දාහුය” for කිත්තිතා
(loose). `kn-ap-1-33` 18:5 without සයං; 44:11 (3351) “භයජනක ඍෂිවරයෙක්” where BJT bolds **භීමො** as the seer's name (a
reading; not reported); 54:11 with “බුදුරජුන් කෙරෙහි හා” added as BJT's Sinhala has it; 62:12 without ඛාරි; 73:4
“එකල්හි” for තතො. `kn-ap-1-41` 18:1 without සුසඤ්ඤා (one epithet); 29:3 “දුනු ගත් ඇත් ඇති”, a misprint for අත් (a
spelling, not a row); 38:14 (4413), where the text follows the Pāli's නාගොව line and BJT's Sinhala does not.

The per-file batches `kn-ap-1-19_c6c7fa8` (2 rows), `kn-ap-1-33_c6c7fa8` (8 rows) and `kn-ap-1-41_c6c7fa8` (4 rows)
were built; nothing was refused. No batch of the four Nikāyas was touched. No collection is finished in this run, so
nothing new for the owner to post; the collections of the Suttanipāta, Vimānavatthu, Petavatthu, Theragāthā and
Therīgāthā are waiting.

Left in step 5: 1,304 entries in 12 files (three books: Apadāna 299 in three files, Buddhavaṃsa 107, Jātaka 898). Next
run: `kn-ap-1-45` (108 entries), then the first part of `kn-ap-1-53`.

## 2026-12-01 (step 5, thirteenth run) — the Apadāna continued: `kn-ap-1-45` (108 entries; 3 rows) and `kn-ap-1-53` (85 entries; 3 rows) read, none unsure (step 5 open; 1,111 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 108 listed entries of `kn-ap-1-45` and the 85 of `kn-ap-1-53` (193 entries: single verses, with six vagga
summary verses and five closing sentences), each against its Pāli entry. 54 of them are the stock verse පටිසම්භිදා
චතස්සො … in the one stock rendering: the first twenty were read one by one, the other 34 were set aside by a script
only where the Pāli entry is that verse letter for letter, the text is the stock sentence and the verse numbers agree;
every other entry was read in full.

**Findings** (all `"step": 5`, all sure):
- `kn-ap-1-45` 39:1 (5167), clause-missing: මා වො පමත්තා අහුවත්ථ (do not be heedless) is not translated; “ප්‍රමාද
  නොවව්.” added (de Zoysa's own text, listed by the comparison).
- `kn-ap-1-45` 54:1 (summary verse), wrong-number: සතං එකං ච ගාථානං නවකඤ්ච තදුත්තරිං is 109 (the vagga's verses are
  5249–5357); the text says “එක්සිය එකක් සහ තවත් නවයකි”; put “එක්සිය නවයකි”. The Pāli particle “අථ” (කොරණ්ඩමථ),
  left in the list of names, is taken out in the same row.
- `kn-ap-1-45` 56:12 (5391), wrong-word: පටිසම්භිදා stands as “ප්‍රතිපදා”; put “ප්‍රතිසම්භිදා”.
- `kn-ap-1-53` 9:0 (5638), negation-reversed: දයාසයො (an abode of compassion) stands as “දයාගුණ නැත්තෙක”, and
  අච්ඡෙරසත්තො and අකුහො are not translated; put “දයාවට වාසස්ථානයක් වූ කෙනෙක. ආශ්චර්යවත් සත්ත්‍වයෙක. කුහක බැව්
  නැත්තෙක.” (de Zoysa's own text; the variants in the footnotes, දයාලයො and අච්ඡෙරමන්තො, do not explain it).
- `kn-ap-1-53` 16:1, pali-left-in: the Vakkali's closing sentence ends “ථෙරො ඉමං ගාථායො අභාසිත්ථාති”; put “තෙරුන්
  වහන්සේ මෙම ගාථාවන් වදාළ සේක.”, as the Bāhiya's closing sentence reads in the same file.
- `kn-ap-1-53` 46:11 (6118), wrong-number: සතසහස්සම්හි කප්පෙ stands as “දහස්වන කපෙහි” (beside its own “කල්ප
  ලක්ෂයකට පෙර”); put “සියක් දහස්වන කපෙහි”.

**Read and left alone** (not rows by the brief): the stock sentence “ඒකාන්තයෙන් බුද්ධශ්‍රේෂ්ඨයන් වහන්සේගේ සමීපයට
මාගේ පැමිණීමක් විය. පමුණුවන ලද ත්‍රිවිද්‍යා ඇත්තෝය.” for ස්වාගතං වත මෙ ආසි … (de Zoysa's own; 75 times in
`kn-ap-1-45`, 27 in `kn-ap-1-53`, once in `kn-ap-2`; ten of them on the list): it has no word for the “su” of
ස්වාගතං (a good coming) and its second sentence is clumsy, but it is loose wording, not a row; **the owner may
want to ask the maintainer whether he wants it replaced by script** with the other stock form (“… මාගේ පැමිණීම
ඒකාන්තයෙන් යහපත් විය. ත්‍රිවිද්‍යාවෝ ලබන ලදහ.”). `kn-ap-1-45` 44:10 (5244) with one “බුදුරජුන්” for මහාමුනිං …
ගොතමං; 54:3 “සම්මජ්ජක” for සකිංසම්මජ්ජකො (a name). `kn-ap-1-53` 14:10 (5709) without දීනමානසා (one epithet); 16:8
(5731) “සාරදර්ශීවූ ආචාර්‍ය්‍යවරයෙක්” for අක්ඛදස්සො (a word choice); 27:7 (5874) “බැහැර කරන ලද බාහිර වචන ඇති” for
බාහිතාගමං (a reading); 31:6 (5922) “මේඝ ගර්ජනයකට” for ගජගජ්ජිත and 32:10 (5940) “වැරදි මගට” for නරකම්මග්ග, both
as BJT's own Sinhala has them; 46:11 “ගක්‍ෂයකට”, a misprint for ලක්‍ෂයකට (a spelling).

The per-file batches `kn-ap-1-45_c6c7fa8` (3 rows) and `kn-ap-1-53_c6c7fa8` (3 rows) were built; nothing was refused.
No batch of the four Nikāyas was touched. No collection is finished in this run, so nothing new for the owner to
post; the collections of the Suttanipāta, Vimānavatthu, Petavatthu, Theragāthā and Therīgāthā are waiting.

Left in step 5: 1,111 entries in 10 files (three books: Apadāna 106 in its last file, Buddhavaṃsa 107, Jātaka 898).
Next run: `kn-ap-2` (106 entries), which finishes the Apadāna: build `kn-ap-step5` over its eight files and write its
issue text.

## 2026-12-01 (step 5, fourteenth run) — `kn-ap-2` read (106 entries; 3 rows), so the Apadāna is read and its batch built: 27 rows, none unsure; the Buddhavaṃsa (`kn-bv`) read whole (107 entries; 2 rows) and its batch built (step 5 open; 898 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 106 listed entries of `kn-ap-2` (the Therīapadāna: single verses, four summary verses, one closing
sentence) and the 107 of `kn-bv` (single verses; about sixty are the four stock verses of each Buddha's prophecy,
written out where de Zoysa abbreviates), 213 entries, each in full against its Pāli entry.

**Findings** (all `"step": 5`, all sure):
- `kn-ap-2` 4:1 (42), clause-added: the Pāli entry is the stock verse written out with සබ්බාසවා පරික්ඛීණා නත්ථිදානි
  පුනබ්භවො; the text gives the elephant line (“ඇතින්නක් මෙන් බැඳුම් සිඳ, ආශ්‍රව රහිතව වෙසෙමි”) as well; taken out.
  A search of the file for that sentence over a Pāli entry without බන්ධනං found 30 more, all over an abbreviated
  Pāli (-පෙ-), which is not an error.
- `kn-ap-2` 46:11 (561) and 50:11 (612), list-item-missing: සුධම්මා, the sixth of the seven sisters, is left out
  (six names, the last called the seventh); “සුධම්මාද” added, as the same verse reads at 447, 657 and 708. Both are
  de Zoysa's own text, **outside the reading list**, found when the listed twin 58:9 (708) was compared with its
  four fellows.
- `kn-bv` 14:11 (Sumedha 68), wrong-subject: අනාසවා වීතරාගා සන්තචිත්තා සමාහිතා (plural, of the two chief women
  disciples) is joined to “ඒ භාග්‍යවත්හුගේ”, and වීතරාගා is not translated; made a sentence of its own with “රාගය
  පහ කළ”, as verse 66 has it.
- `kn-bv` 99:10 (Vessabhū 10), line-missing: the second of the verse's three lines, නිමන්තෙත්වා මහාවීරං දානං දත්වා
  මහාරහං, is not translated; “මහාවීරවූ බුදුරදුන්ට ආරාධනා කොට, ඉතා අගනා දානයක් දී,” added.

**Read and left alone** (not rows by the brief): `kn-ap-2` “භික්ඛුදායිකා” for භික්ඛුදාසිකා in five entries (37:6,
46:11, 50:11, 54:7, 58:9): the Pāli's own footnote gives භික්ඛුදායිකා as the reading of මඡසං and PTS, a name in a
variant reading; 22:0 (251) “බුදුරජතෙමේද වැඩ සිටිති” for ජිනො (BJT's Sinhala reads ජිනපුත්‍ර රාහුල; the text is the
literal reading); 62:12 (761) without the vocative භික්ඛවො and with එවං ධාරෙථ in brackets; 87:2 (1059) without
චක්ඛුම (one epithet); 84:10 (1030) without විනායකො (one epithet). `kn-bv` 9:1 “සාරාසංඛ්‍ය කල්ප ලක්‍ෂයකට” (clumsy for
four asaṅkheyyas and a hundred thousand aeons, as BJT's own Sinhala is); 28:0 (23) “මනස අවබෝධ කළ සේක” for අබුජ්ඣි
මානසං (loose); 35:9 (31) nine thousand years, as the Pāli has (BJT's Sinhala says ten thousand); 108:7 (19) “ඇතු
රුකයයි”, a misprint for ඇසතු (a spelling); the stock verse's පායාසං ආදාය as “කිරිපිඬු වළඳා” throughout, as BJT's
own Sinhala reads it.

**Batches.** `kn-ap-2_c6c7fa8` (3 rows) and `kn-bv_c6c7fa8` (2 rows) built, nothing refused. The collections
**`kn-ap-step5_c6c7fa8.tsv`** (27 rows over the Apadāna's eight files, unsure file empty, `kn-ap-step5_ISSUE.md`) and
**`kn-bv-step5_c6c7fa8.tsv`** (2 rows, unsure file empty, `kn-bv-step5_ISSUE.md`) are ready for the owner to read and
post; he was notified of each. The Apadāna's issue text carries the earlier run's question about the stock sentence
for ස්වාගතං වත මෙ ආසි. No batch of the four Nikāyas was touched. Still waiting to be posted from earlier runs: the
Suttanipāta, Vimānavatthu, Petavatthu, Theragāthā and Therīgāthā.

Left in step 5: 898 entries in 8 files, all the Jātaka (`kn-jat` 69, `kn-jat-5` 62, `kn-jat-11` 29, `kn-jat-15` 108,
`kn-jat-18` 30, `kn-jat-22` 223, `kn-jat-22-6` 330, `kn-jat-22-10` 47). Next run: `kn-jat` (69 entries), then
`kn-jat-5`.

## 2026-12-01 (step 5, fifteenth run) — the Jātaka begun: `kn-jat` (69 entries; 1 row), `kn-jat-5` (62; 3 rows) and `kn-jat-11` (29; 2 rows) read, none unsure (step 5 open; 738 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 69 listed entries of `kn-jat` (the Ekaka- to Catukkanipāta: single verses, 31 summary verses of jātaka and
vagga names, eight headings), the 62 of `kn-jat-5` (the Pañcaka- to Dasakanipāta) and the 29 of `kn-jat-11` (the
Ekādasaka- to Terasakanipāta), 160 entries, each in full against its Pāli entry.

**Findings** (all `"step": 5`, all sure):
- `kn-jat` 67:8 (415), wrong-subject: කොසියො ඉස්සරො කතො (the owl has been made lord) stands as “කවුඩු තෙම” (the
  crow, who is the speaker objecting); put “උලූක තෙම”, as verse 417 of the same jātaka has it. (“කවුඩු” is the crow
  in all 17 other places of the file.)
- `kn-jat-5` 12:11 (838), wrong-word: කපණො විය ඣායසි stands as “මා මෙන් සිතන්නෙහි”, the ending of the next verse
  (839, මම්පි ත්වඤ්ඤෙව ඣායසි); put “බැගෑපත්වූවෙකු මෙන්”, as the same words read at `kn-jat` 51:5. De Zoysa's own text.
- `kn-jat-5` 15:8 (865) and 16:0 (866), text of another entry and clause-missing, a pair: the translation of නහි
  අඤ්ඤතො සවං, “අනිකෙකු කෙරෙන් අසා නොම කියමි”, stands at the end of 865 and is missing from 866; moved in the same
  words. 15:8 is **outside the reading list**, found when 16:0 was read with its neighbour. De Zoysa's own text.
- `kn-jat-11` 12:1 (1650), wrong-word: නාදෙවසත්තො පුරිසො (a man not possessed by a spirit) stands as “දේවත්වයට පත්
  පුරුෂයෙක් වුවද” (even a man who has attained godhood); put “භූතයෙකු ආවේශ නොවූ පුරුෂයෙක්”.
- `kn-jat-11` 12:5 (1654), wrong-word: ජලජෙනෙව අස්සං (a horse, by means of water-weed) stands as “දියෙහි උපන්
  අශ්වයෙකු” (a horse born in the water); “සෙවෙලින්” added.

**Read and left alone** (not rows by the brief): the summary verses, which give the jātakas' usual names for the
uddāna's key words, as before; two of them stand wholly in Pāli (`kn-jat` 36:11, 39:10: key words, left as the earlier
runs left uddāna entries; **the owner may want to tell the maintainer of these two**). `kn-jat` 54:3 (313) “වට කරනු
ලැබේවා” for පරිවාරිතා (de Zoysa's gloss); 68:3 (420) “නොදකිමු” for මා … අද්දසාම, as BJT's own Sinhala.
`kn-jat-5` 24:7 (949) without සත්ථා (one epithet); 35:1 (1043) “ඉල්ලා ද” where the Pāli entry has න යාචති (BJT's own
Sinhala reads the same; the Pāli's හි); 74:0 (1386) without ඛරෙන (the saw); 84:3 (1470) without භාතරො, as BJT's own
Sinhala. `kn-jat-11` 12:1 “කුඩා සතුන් මෙන්” for ඛුද්දානං (loose); 12:7 (1656) “ඇතුන්” for නාගං, the Pāli entry's
reading (BJT's Sinhala reads a boat); 11:8, a summary verse that says “නවයකි” over eleven names, as the Pāli does.

**Batches.** The per-file batches `kn-jat_c6c7fa8` (1 row), `kn-jat-5_c6c7fa8` (3 rows) and `kn-jat-11_c6c7fa8`
(2 rows) were built; nothing was refused. No batch of the four Nikāyas was touched. No collection is finished in this
run, so nothing new for the owner to post; the collections of the Suttanipāta, Vimānavatthu, Petavatthu, Theragāthā,
Therīgāthā, Apadāna and Buddhavaṃsa are waiting.

Left in step 5: 738 entries in 5 files, all the Jātaka (`kn-jat-15` 108, `kn-jat-18` 30, `kn-jat-22` 223,
`kn-jat-22-6` 330, `kn-jat-22-10` 47). Next run: `kn-jat-15` (108 entries) and `kn-jat-18` (30).

## 2026-12-01 (step 5, sixteenth run) — the Jātaka continued: `kn-jat-15` (108 entries; 13 rows) and `kn-jat-18` (30; 2 rows) read, none unsure (step 5 open; 600 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the 108 listed entries of `kn-jat-15` (the Vīsati- to Cattālīsanipāta) and the 30 of `kn-jat-18` (the
Paṇṇāsa- to Asītinipāta), 138 entries, each in full against its Pāli entry. Most of the rows are in two runs of
model-written verses of `kn-jat-15` (de Zoysa 0.0): the Sirimanda (2411–2431), the Pañcapaṇḍita (2642–2663) and the
Dakarakkhasa (2935–2968). The same verses stand again in the Mahā-Ummagga (`kn-jat-22-6`), mostly in de Zoysa's own
words and right, so each correction is worded as the verse reads there.

**Findings** (all `"step": 5`, all sure):
- `kn-jat-15` 10:0 (2415), wrong-subject: ගොරිමන්දං stands as “සිරිමන්දයා”, and for the line on Sirī attending him
  the text has “people leave the luckless wise man and resort to the fortunate fool”. (This entry's Pāli is typed
  සිරිහීනං භජතෙ; at `kn-jat-22-6` 75:7 it is සිරී හි නං භජතෙ, and BJT's Sinhala reads Sirī in both.)
- 35:4 (2651), wrong-subject: ආණත්තො මෙ වධාය (ordered by me to death) stands as “the wise ones (Senaka and the
  others) ordered me to kill”.
- 35:5 (2652), wrong-person: අභිදොසගතො ඉදානි එසි stands as “you came here last evening”; භූරිපඤ්ඤ (Mahosadha) is
  addressed in the feminine, “නුවණැත්තිය”.
- 36:1 (2657), wrong-person: දෙවින්දස්ස ගතං … හත්ථං (it has come into Devinda's hand) stands as “it went out of the
  hand of the king of the gods (yours)”.
- 42:11 (summary verse), wrong-word: සත්තිගුම්බො stands as two names, “සන්ති ද ගුබ්බ ද”. (Otherwise the summary
  verses are left alone, as before.)
- 66:9 (2935), wrong-word: නාවං ගණ්හෙය්ය stands as “නමක් ගන්නේ නම්” (took a name).
- 66:11 (2937), wrong-meaning: වධා තං පරිමොචයි (she freed you from death) stands as a question, “how will you be
  freed by killing her”; ඡම්භී තයි පදුට්ඨස්මිං as “she is afraid when you are angry”.
- 67:5 (2943), wrong-subject: the king, given to pleasure, is asked by her for the sons' wealth that is not to be asked
  for; the text gives the qualities to her and leaves අයාචං out.
- 67:8 (2946) and 67:11 (2949), wrong-word: භාතරං (the brother) stands as “භාරත කුමරු”.
- 68:0 (2950), wrong-person: ධනුසෙඛවා (the friend) stands as “දුනු ශිල්පයෙහි හික්මුණු භාරත”.
- 68:5 (2955), wrong-word: රුදඤ්ඤූ stands as “who knows the spells called ruda”.
- 69:0 (2961), wrong-meaning: පියං දීඝං ජීවිතං ආහු (they say a long life is dear) stands as a wish, “may the life
  last long”.
- `kn-jat-18` 41:7 (3719), clause-missing: ඛත්තියා විපලායිංසු is not translated; in its place stands “ඔවුනොවුන්
  සිඳ ගණිත්”, the ending of 3720. De Zoysa's own text.
- `kn-jat-18` 80:7 (the Kuṇāla's prose), pali-left-in: “නෙලමණ්ඩල මහා වරාහ නාග කුල කණේරු සංඝයා” and “අමජ්ජ
  මඤ්ජරීධර වූ බ්‍රහත්වූ” translated after BJT's reading. The animal and bird names of the list are left as names.

**Read and left alone** (not rows by the brief): `kn-jat-15` 10:4 (2419) “සමුද්‍රයම ඍද්ධියෙන් වැඩිවෙයි” for
ඉද්ධිපරො හි ලොකෙ (BJT reads the world as devoted to the wealthy; the Pāli as typed is unclear, so no row); 10:5 (2420)
without අසඞ්ඛං and 11:0 (2422) without සන්ථානගතා (one word each); 34:7 (2643) without පඤ්ච; 35:3 (2650) “අසමු” where
BJT's Sinhala has “නො අසමු” (නෙතං read either way); 67:1 (2939) without the sense of අපිළන්ධනං; 67:3–4, 67:6 “උබ්බරී”
kept as a name (BJT: the chief queen); 67:7 and 67:9 (2945, 2947), loose; 67:10 (2948), where the brother's thought
is muddled but every word is there. `kn-jat-18` 0:2 (3326) with “වසඟ කරගෙන” added; 15:1 (3455), de Zoysa's long
gloss, as BJT's bracket; 80:7 “ඵණි මුවන්” for එණිමිග (a spelling).

**Batches.** The per-file batches `kn-jat-15_c6c7fa8` (13 rows) and `kn-jat-18_c6c7fa8` (2 rows) were built; nothing
was refused. No batch of the four Nikāyas was touched. No collection is finished in this run; the collections of the
Suttanipāta, Vimānavatthu, Petavatthu, Theragāthā, Therīgāthā, Apadāna and Buddhavaṃsa are waiting for the owner.

Left in step 5: 600 entries in 3 files, all the Jātaka (`kn-jat-22` 223, `kn-jat-22-6` 330, `kn-jat-22-10` 47).
Next run: `kn-jat-22` (the first 150 or so).

## 2026-12-01 (step 5, seventeenth run) — the Jātaka continued: `kn-jat-22` read whole (223 entries; 10 rows), none unsure (step 5 open; 377 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** all 223 listed entries of `kn-jat-22` (the Mahānipāta's Mūgapakkha, Mahājanaka, Sāma, Nimi and Candakumāra
jātakas, verses 4327–5083), each in full against its Pāli entry; BJT's Sinhala consulted where a word was in doubt.
More than half are the Candakumāra's verses (4914–5083), model-written throughout (de Zoysa 0.0) and mostly sound.

**Findings** (all `"step": 5`, all sure):
- 21:3 (4563), clause-missing: සත්තසතා (seven hundred) is not translated; the neighbouring verses 4562 and
  4564–4567 all have it.
- 57:2 (4915), clause-missing: සග්ගානං මග්ගං ආචික්ඛ; the word for the way is missing, so the text reads “tell me,
  who am going to heaven”.
- 57:9 (4922), wrong-word: the queen එරාවතී stands as “ඒ රාවතී” (that Rāvatī).
- 59:3 (4938), wrong-person: the father's verse (4935 තං තං පිතාපි අවච; the king answers “පියාණෙනි” in 4939) closes
  “මව කීය”, carried over from the same verse at 4933.
- 59:7, 59:8 (4942, 4943) and 61:0, 61:1 (4957, 4958), clause-missing: the first line මා නො දෙව අවධි දාසෙ නො දෙහි
  ඛණ්ඩහාලස්ස is not translated; only the second line is given. Worded as the same line in 4941 and 4956. 59:7 and
  61:0 are short entries outside the reading list (not flagged `ai`), read with their neighbours and given rows as
  the same sure omission.
- 67:7, 67:8 (5029, 5030), clause-missing: the same first line is missing, and in its place stands the second line of
  5028 (හත්ථි අස්සෙ ච පාලෙම), which is not in these verses.

**Read and left alone** (not rows by the brief): the Mahājanaka's paired verses (15:6, 15:8; 4492, 4494), where
de Zoysa gives the refrain හැර … පැවිදි වන්නෙම්ද in the first verse of the pair as well as the second (a
repetition), and 15:8 has සබ්බාලඞ්කාරභූසිතෙ under 4495; 27:9 (4626) after the commentary's reading of පටිවාමගතං;
name spellings “වාමහොත්ත” (57:7), “සිඟලා” (57:10), “තිසහ” for නිසභ (58:3), “වාසල” (62:8); 57:7 gives සූර and
වාමගොත්ත as one prince (BJT's Sinhala as two); 59:5 “කශීරට” for රට්ඨං; 60:0 and 62:10 without a word for කස්මා
(BJT's Sinhala likewise); 62:9 “පියා සනසව” for සමෙහි පිතරං; 68:6 and 69:0, slips in the added closing words
(“චන්දකුමරු වැළපුනාය”, “මට කීවාය”); 69:10 without බිලසතං (BJT's Sinhala likewise); 71:5 “සක්දෙව් රජ” for අමනුස්සො
(the commentary's identification). Seen outside the list and left: 21:1 (4561) “කාමසඤ්ඤො ජනයන්”, a spelling slip in
de Zoysa's own text.

**Batches.** The per-file batch `kn-jat-22_c6c7fa8` (10 rows) was built; nothing was refused. No batch of the four
Nikāyas was touched. No collection is finished in this run; the collections of the Suttanipāta, Vimānavatthu,
Petavatthu, Theragāthā, Therīgāthā, Apadāna and Buddhavaṃsa are waiting for the owner.

Left in step 5: 377 entries in 2 files, both the Jātaka (`kn-jat-22-6` 330, `kn-jat-22-10` 47). Next run:
`kn-jat-22-6` (the first 150 or so).

## 2026-12-01 (step 5, eighteenth run) — the Jātaka continued: `kn-jat-22-6` begun (178 of 330 entries read; 1 row), none unsure (step 5 open; 199 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the first 178 listed entries of `kn-jat-22-6` (pages 4–90:0: scattered verses of the Bhūridatta,
Mahānāradakassapa and Vidhura jātakas, then the Mahā-Ummagga's verses 5799–5958, model-written throughout,
de Zoysa 0.0), each in full against its Pāli entry; BJT's Sinhala consulted where a word was in doubt. The Ummagga's
verses are sound almost everywhere.

**Findings** (`"step": 5`, sure):
- 74:7 (5814), wrong-word: භොභුක්කස්ස (the dog) stands as “බළලාගේද” (the cat's); the verses before speak of the goat
  and the dog, and BJT's Sinhala has බල්ලාගේත් එළුවාගේත්.

**Read and left alone** (not rows by the brief): 77:3 (5832), where BJT's typed Pāli closes Senaka's verse with
Mahosadha's refrain (පඤ්ඤොව සෙය්යො) and both Sinhala texts give Senaka's; 79:3 (5845) without a word for යාවකං
(barley); 82:2 (5870) “රාත්‍රියෙහි කවරෙකුට කියන ලදද”, loose; 83:10 (5885) “සීයක්” for එකසතං (BJT's Sinhala
“එක්සියයක්”); 84:4 (5890) with “මෙනුවරින්ද එහි යත්වා” added; 84:10 (5896) “අල්ලාගනු කැමතිවේ” for කාරණත්ථං
(BJT: මරනු රිසි); the parrot's title spelt “සුච පණ්ඩිත” throughout (85:5 on), beside “ගිරා”; 86:2 (5911) “පළමු
භාර්‍ය්‍යාව” for දුතියා; 86:11 (5920), where තෙ අමිත්තානං (“for your enemies”) is turned into the two kings' enmity
(loose, the sense of the wish kept); 87:8 (5929) without the bracketed (වෙදෙහං මිථිලග්ගහං).

**Batches.** None built: `kn-jat-22-6` is not finished (its one finding builds without refusal, checked and the trial
files removed). No batch of the four Nikāyas was touched. No collection is finished in this run; the collections of the
Suttanipāta, Vimānavatthu, Petavatthu, Theragāthā, Therīgāthā, Apadāna and Buddhavaṃsa are waiting for the owner.

Left in step 5: 199 entries in 2 files, both the Jātaka (`kn-jat-22-6` 152, `kn-jat-22-10` 47). Next run: the rest of
`kn-jat-22-6`; the run after that should finish the Jātaka and build its collection.

## 2026-12-01 (step 5, nineteenth run) — the Jātaka continued: `kn-jat-22-6` finished (the last 152 of its 330 entries read; 3 more rows, 4 in the file), none unsure (step 5 open; 47 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** the last 152 listed entries of `kn-jat-22-6` (pages 90:1–102:10: the Mahā-Ummagga's verses 5959–6111, from
the counsellors in the tunnel house to the Dakarakkhasa questions and the identification; model-written throughout,
de Zoysa 0.0), each in full against its Pāli entry; BJT's Sinhala consulted where a word was in doubt.

**Findings** (`"step": 5`, sure):
- 90:11 (5969), wrong-word: න නො සක්කොති මොචෙතුං (“cannot free us”) stands as “නිදන්ට නොහැකිවේ” (cannot sleep);
  corrected to “මුදාගන්ට”, the file's own form.
- 93:10 (6008), wrong-number: තිංස මෙ පුරිසනාවුත්යො is thirty-nine thousand (BJT's Sinhala: තිස්නව දහසක්); the text
  has “තිස් දහසක්”, with nothing for නාවුත්යො.
- 100:9 (6089), wrong-word: තිඛිණමන්ති (“of keen wisdom”; “සියුම් ප්‍රඥා ඇති” two verses earlier, 6087) stands as
  “සියුම්වූ පිණ ඇත්තෙක්” (merit).

**Read and left alone** (not rows by the brief): 92:0 (5985) and 93:6 (6004) without a word for උට්ඨෙථ and සෙතා;
93:1 (5999) the name spelt “උපනාරී” for උපකාරිං; 94:6 (6017) “වෘෂ නම් දුන්න”; 94:7 (6018) “කථා කරන්නේය” in the
third person; 98:10 (6069) “අප මහෞෂධතෙම මිදුනේය” (a slip for මිදුයේය, the object kept; 6070 has මිදුයේද); 101:4
(6095) “වළක්වන ලද්දේද” for ලද්ධවාරො (loose; BJT: වාරය ලදුයෙමි), the sense of the charge (shameless, without
regard) kept; the commentary's additions in brackets or in the closing words throughout.

**Batches.** The per-file batch `kn-jat-22-6_c6c7fa8` (4 rows, none unsure) was built; nothing was refused. No batch of
the four Nikāyas was touched. No collection is finished in this run; the collections of the Suttanipāta, Vimānavatthu,
Petavatthu, Theragāthā, Therīgāthā, Apadāna and Buddhavaṃsa are waiting for the owner.

Left in step 5: 47 entries in 1 file (`kn-jat-22-10`). Next run: read it, then build the Jātaka's collection
(`kn-jat-step5`, all eight files), write its issue text, notify the owner and head the entry "finished".

## 2026-12-01 (step 5, twentieth run) — finished: `kn-jat-22-10` read (47 entries; 2 rows), the Jātaka's collection built (37 rows, none unsure); step 5, the Khuddaka, is complete (0 entries to read)

Upstream commit **c6c7fa8** (the pin; `tools/setup.sh` printed it). `analyse.py` and `findings.py` rerun for the twelve
Khuddaka books; the reading list is unchanged at 3,144 entries. `prompt-v2.md` read.

**Read:** all 47 listed entries of `kn-jat-22-10` (pages 4–64: scattered verses of the Vessantara jātaka, 6159–6882,
partly de Zoysa's and partly rewritten), each in full against its Pāli entry; BJT's Sinhala consulted where a word was
in doubt.

**Findings** (`"step": 5`, sure):
- 10:8 (6240), wrong-person: තෙන තෙන පධාවිස්සං is the first person (“I shall run here and there”; 6239 has
  “වන්නෙමි”); the text says “දුවන්නීය” (she runs), so the queen's lament reads as a description of the bird.
- 10:10 (6242), wrong-person: the queen says of herself කිසා පණ්ඩු භවිස්සාමි; the text has “ඒ ඔබ … වන්නෙමි” (6241:
  “ඒ මම”), and carries over “හිස්වූ මේ නුවරට පැමිණ” from 6241, which this verse does not have.

**Read and left alone** (not rows by the brief): 6:7 (6191) “නටන” for අලඞ්කතෙ and “යම් දවසක” (de Zoysa's own,
loose); 13:6 (6275) without a word for සම්පතන්ති (“fall down”; the beggars “become” drunk and weary); 21:3 (6367)
“නැවත නැවත කීවාහුය” for අනුසාසිංසු; 55:6 (6775) “අමාරු වැඩක්” for දුක්කතං (BJT: අයුක්තියක්; de Zoysa's reading);
64:5 (6882) the ornaments' names උග්ගත්ථන and ගිඞ්ගමක kept as names; 11:9–11:10 (6253, 6254) follow the Pāli's order
of the two trees (BJT's Sinhala has them the other way round).

**Batches.** The per-file batch `kn-jat-22-10_c6c7fa8` (2 rows) and the Jātaka's collection **`kn-jat-step5_c6c7fa8.tsv`**
(all eight files, 898 entries read; 37 rows: wrong-word 12, clause-missing 10, wrong-person 6, wrong-subject 4,
wrong-meaning 2, text-of-another-entry 1, pali-left-in 1, wrong-number 1; `_unsure.tsv` empty) were built; nothing was
refused. `batches/kn-jat-step5_ISSUE.md` written (every row listed with its reason). No batch of the four Nikāyas was
touched.

**Step 5 is complete:** `python3 tools/work.py list 5` shows 3,144 entries, 0 to read. All twelve Khuddaka books have
their collection and issue text in `batches/` (`kn-dhp`, `kn-ud`, `kn-khp`, `kn-iti`, `kn-snp`, `kn-vv`, `kn-pv`,
`kn-thag`, `kn-thig`, `kn-ap`, `kn-bv`, `kn-jat`, each `-step5_c6c7fa8.tsv`, `_unsure.tsv` and `_ISSUE.md`). Waiting
for the owner to read and post: the Jātaka, and the collections earlier entries name as waiting (Suttanipāta,
Vimānavatthu, Petavatthu, Theragāthā, Therīgāthā, Apadāna, Buddhavaṃsa). Later runs have nothing to do: the scheduled
task can be switched off.
