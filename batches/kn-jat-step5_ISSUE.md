# text-apz, Jātaka (kn-jat, eight files): 37 confirmed errors against the Pāli, none unsure

Run against commit **c6c7fa8** of pathnirvana/tipitaka.lk. The Khuddaka's text-apz is entry for entry the same there as
at 6a14af6 (the commit asked for in #158), so the rows apply to either; c6c7fa8 has the BJT Pāli as corrected from the
print on 2026-11-25/26, and the reading was against that Pāli.

**What was read.** 898 entries of `public/static/text-apz/kn-jat*.json` (`kn-jat` 69, `kn-jat-5` 62, `kn-jat-11` 29,
`kn-jat-15` 108, `kn-jat-18` 30, `kn-jat-22` 223, `kn-jat-22-6` 330, `kn-jat-22-10` 47): the entries in which under 90%
of the words are de Zoysa's (as archived), together with the entries a comparison with the archived de Zoysa lists as
duplicated, long, moved, with words dropped or with Pāli words, and without the entries flagged `ai`. Most are verses
of the Mahānipāta that de Zoysa does not have and text-apz writes anew (the Candakumāra, the Mahā-Ummagga, parts of
the Vessantara); each was read in full against its own Pāli entry. Two rows (`kn-jat-22` 59:7 and 61:0) are short
entries outside that list, read with their neighbours and given rows for the same sure omission. A row is given only
where something in the Pāli entry is missing, wrong or reversed, or where Pāli is left in the text; restatements, loose
wording, word choice, the commentary's glosses in brackets, spelling and style are left alone.

**Attached: `kn-jat-step5_c6c7fa8.tsv`, 37 rows** (`file  page_idx  entry_idx  kind  current_text  proposed_text  pali_excerpt  reason`). `current_text` is the
whole entry as it stands at c6c7fa8, copied by script; `proposed_text` changes only what is wrong.

| kind | rows |
|---|---|
| wrong-word | 12 |
| clause-missing | 10 |
| wrong-person | 6 |
| wrong-subject | 4 |
| wrong-meaning | 2 |
| text-of-another-entry | 1 |
| pali-left-in | 1 |
| wrong-number | 1 |

**`kn-jat`** (1)
- 67:8 (verse 415), wrong-subject: කොසියො is the owl (the උලූක of verse 417, whom the birds have made their lord); the text says “කවුඩු” (the crow), who is the speaker objecting to it. Put “උලූක”, as verse 417 of the same jātaka has it.

**`kn-jat-5`** (3)
- 12:11 (verse 838), wrong-word: කපණො විය ඣායසි (you brood like a wretch) stands as “මා මෙන් සිතන්නෙහි” (like me), which is the ending of the next verse, 839 (මම්පි ත්වඤ්ඤෙව ඣායසි); the woman speaking here has not yet been told of her own loss. Put “බැගෑපත්වූවෙකු මෙන්”, as the same words read in kn-jat.
- 15:8 (verse 865), text-of-another-entry: The last sentence, “අනිකෙකු කෙරෙන් අසා නොම කියමි”, translates නහි අඤ්ඤතො සවං of the next verse, 866 (page 16 entry 0), where it is missing; verse 865 ends with දුක්ඛමෙව කෙවලං. Taken out here and put in 866 (the row for 16:0).
- 16:0 (verse 866), clause-missing: නහි අඤ්ඤතො සවං (not from hearing it of another) is not translated here; its translation, “අනිකෙකු කෙරෙන් අසා නොම කියමි”, stands at the end of verse 865 (page 15 entry 8). Moved here in the same words.

**`kn-jat-11`** (2)
- 12:1 (verse 1650), wrong-word: නාදෙවසත්තො (න අදෙවසත්තො) is a man not possessed by a spirit: no man in his right mind ought to trust them. The text says “even a man who has attained godhood” (දේවත්වයට පත් පුරුෂයෙක් වුවද), which the Pāli does not say.
- 12:5 (verse 1654), wrong-word: ජලජෙන is instrumental, the means by which the Kambojas lead the horse (water-weed), not a quality of the horse; the text says “a horse born in the water”. “සෙවෙලින්” added.

**`kn-jat-15`** (13)
- 10:0 (verse 2415), wrong-subject: The man named is ගොරිමන්ද, not “සිරිමන්ද”, and the line says fortune (Sirī) attends him; the text has instead “people leave the wise man without fortune and resort to the fortunate fool”, which is not in the verse. Wording as the same verse reads at kn-jat-22-6 75:7 (5821, where the Pāli is සිරී හි නං; this entry's Pāli is typed සිරිහීනං, BJT's Sinhala reads Sirī here too).
- 35:4 (verse 2651), wrong-subject: ආණත්තො මෙ: the king says he himself ordered the wise Mahosadha's death. The text says the wise ones (Senaka and the others) ordered the king to kill. Compare the same verse at kn-jat-22-6 82:0 (5868).
- 35:5 (verse 2652), wrong-person: අභිදොසගතො ඉදානි එසි: having gone last evening, you come (only) now; the text says “you came here last evening” and leaves ඉදානි out. භූරිපඤ්ඤ is the king's address to Mahosadha (masculine); the text has the feminine “නුවණැත්තිය”. Wording as kn-jat-22-6 82:1 (5869).
- 36:1 (verse 2657), wrong-person: The jewel has today come into the hand of Devinda (the pandit, who then told his mother). The text says it went out of the hand of “the king of the gods (yours)”. Wording as the same verse at kn-jat-22-6.
- 42:11, wrong-word: The summary verse names the one jātaka සත්තිගුම්බ (so named in this file at 19:4); the text makes two names of it, “සන්ති” and “ගුබ්බ”.
- 66:9 (verse 2935), wrong-word: නාවං ගණ්හෙය්ය: if a demon seized the ship. The text has “නමක් ගන්නේ නම්” (took a name). Wording as kn-jat-22-6 99:7 (6076).
- 66:11 (verse 2937), wrong-meaning: වධා තං පරිමොචයි: she freed you from death by putting another in your place, when Chambhī was hostile to you. The text turns it into a question, “how will you be freed by killing her, making another a simile”, and has “she is afraid when you are angry”. Wording after kn-jat-22-6 99:9 (6078) and BJT's reading.
- 67:5 (verse 2943), wrong-subject: The accusatives ඛිඩ්ඩාරතිසමාපන්නං අනත්ථවසමාගතං go with මං: it is the king who is given to pleasure and under its sway, and she asks him for the sons' wealth, which is not to be asked for (අයාචං). The text gives those qualities to her, has her ask for the king's wealth for her sons, and leaves අයාචං out. Compare kn-jat-22-6 100:4 (6084).
- 67:8 (verse 2946), wrong-word: භාතරං is the brother (the third of the six, “සොහොයුරා” at 66:10); the text has “භාරත කුමරු” (Prince Bhārata), a name the verse does not have. kn-jat-22-6 100:7 (6087) has “සහෝදරයා”.
- 67:11 (verse 2949), wrong-word: භාතරං is the brother; the text has “භාරත කුමරු” (Prince Bhārata). kn-jat-22-6 100:10 (6090) has “සහෝදරයා”.
- 68:0 (verse 2950), wrong-person: The verse is about the friend, Dhanusekha; the text names him “භාරත”, the name it wrongly gave the brother in the verses before. Wording as kn-jat-22-6 101:0 (6091).
- 68:5 (verse 2955), wrong-word: රුදඤ්ඤූ: one who knows the cries of animals. The text has “who knows the spells called ruda”. Wording as kn-jat-22-6 101:5 (6096) and BJT.
- 69:0 (verse 2961), wrong-meaning: පියං දීඝං ජීවිතං ආහු: they say that a long life is dear to those who are happy (the ground of the question in the next verse). The text makes it a wish, “may the life dear to the happy last long”, and leaves ආහු out. Wording as kn-jat-22-6 102:0 (6102).

**`kn-jat-18`** (2)
- 41:7 (verse 3719), clause-missing: ඛත්තියා විපලායිංසු (the kings fled) is not translated; in its place stands “ඔවුනොවුන් සිඳ ගණිත්”, the ending of the next verse (3720, අඤ්ඤමඤ්ඤස්ස ඡින්දන්ති), where it also stands.
- 80:7, pali-left-in: Two compounds are left in Pāli: “නෙලමණ්ඩල මහා වරාහ නාග කුල කණේරු සංඝයා” (herds of elephant calves, great elephants, the elephants and she-elephants of the elephant clans) and “අමජ්ජ මඤ්ජරීධර වූ බ්‍රහත්වූ” (bearing buds and flower clusters, in full flower). Translated following BJT's reading.

**`kn-jat-22`** (10)
- 21:3 (verse 4563), clause-missing: සත්තසතා (seven hundred) is not translated here; the neighbouring verses 4562 and 4564–4567 all have “ඒ සත් සියයක් ස්ත්‍රීහු”.
- 57:2 (verse 4915), clause-missing: සග්ගානං මග්ගං ආචික්ඛ: tell (me) the way to the heavens. The word for the way is missing, so the text reads “tell me, who am going to heaven”.
- 57:9 (verse 4922), wrong-word: The queen's name is එරාවතී (BJT's Sinhala: එරාවතී); the text divides it into “ඒ රාවතී” (that Rāvatī).
- 59:3 (verse 4938), wrong-person: This verse is spoken by the king's father, Vasavatti (4935 තං තං පිතාපි අවච; the king answers him “පියාණෙනි” in 4939); the closing words say the mother spoke, carried over from the same verse at 4933.
- 59:7 (verse 4942), clause-missing: The verse's first line is not translated; only the second line is given. Wording as the same line in 4941. (A short entry outside the reading list, read with its neighbour.)
- 59:8 (verse 4943), clause-missing: The verse's first line is not translated; only the second line is given. Wording as the same line in 4941.
- 61:0 (verse 4957), clause-missing: The verse's first line is not translated; only the second line is given. Wording as the same line in 4956. (A short entry outside the reading list, read with its neighbour.)
- 61:1 (verse 4958), clause-missing: The verse's first line is not translated; only the second line is given. Wording as the same line in 4956.
- 67:7 (verse 5029), clause-missing: The verse's first line is not translated; in its place stands the second line of the verse before (5028, හත්ථි අස්සෙ ච පාලෙම), which is not in this verse. Wording as the same line in 5028.
- 67:8 (verse 5030), clause-missing: The verse's first line is not translated; in its place stands the second line of 5028 (හත්ථි අස්සෙ ච පාලෙම), which is not in this verse. Wording as the same line in 5028.

**`kn-jat-22-6`** (4)
- 74:7 (verse 5814), wrong-word: භොභුක්ක is the dog (BJT's Sinhala: බල්ලාගේත් එළුවාගේත්; the verses before speak of the goat and the dog); the text says “බළලාගේද” (the cat's).
- 90:11 (verse 5969), wrong-word: මොචෙතුං is “to free (us)”: Mahosadha cannot free us easily; the text says “නිදන්ට” (to sleep).
- 93:10 (verse 6008), wrong-number: තිංස … නාවුත්යො is thirty-nine thousand (thirty thousand and ninety hundreds; BJT's Sinhala: තිස්නව දහසක්); the text says thirty thousand, with nothing for නාවුත්යො.
- 100:9 (verse 6089), wrong-word: තිඛිණමන්ති is “of keen wisdom” (the same word is “සියුම් ප්‍රඥා ඇති” in 6087); the text says “පිණ” (merit).

**`kn-jat-22-10`** (2)
- 10:8 (verse 6240), wrong-person: පධාවිස්සං is the first person (“I shall run here and there”), as භවිස්සාමි in 6239 (“වන්නෙමි”); the text says “දුවන්නීය” (she runs).
- 10:10 (verse 6242), wrong-person: The speaker says of herself “I shall become thin and pale” (භවිස්සාමි; 6241 has “ඒ මම”); the text says “ඒ ඔබ” (you), and carries over “හිස්වූ මේ නුවරට පැමිණ” from 6241 (සුඤ්ඤං ආගම්මිමං පුරං), which this verse does not have.

**Unsure: `kn-jat-step5_c6c7fa8_unsure.tsv`**, empty (attached for completeness).
