# Autopilot: standing instruction for one run

Each run is a fresh session. Read `CLAUDE.md` first, all of it: the brief, the format and the reading rules.

**Where the scheduled task's stored prompt and this file differ, this file is right** (2026-11-30). The prompt was
written on 2026-11-13 and may still name commit e4db85e and speak of four steps: the pinned commit is **c6c7fa8**
(`data/pin_commit.txt`), which is what `tools/setup.sh` must print, and the work now is **step 5, the Khuddaka**. A run
has work to do as long as `python3 tools/work.py list 5` shows entries to read; the log's older entries headed
"finished" are about steps 1–4 only.

1. Check out the branch `autopilot` (create it from `main` if it does not exist). Run `bash tools/setup.sh`, export the
   `APZ_SRC` it prints and note `COMMIT` (it must be the commit in `data/pin_commit.txt`, c6c7fa8 since 2026-11-30: the Khuddaka's text-apz
   is the same there as at 6a14af6, which the maintainer asked for, and its Pāli is the corrected one; if it is anything else, stop and tell the owner). Run `python3 tools/analyse.py` and then
   `python3 tools/findings.py`, each with the twelve Khuddaka books `kn-dhp kn-ud kn-khp kn-iti kn-snp kn-vv kn-pv
   kn-thag kn-thig kn-ap kn-bv kn-jat` (a few seconds; the four Nikāyas are done and need no rebuild). Read `$APZ_SRC/tipitaka.lk/dev/apz-trans/prompt-v2.md`.
2. Steps 1–4 and 6 (the four Nikāyas) are complete, posted (#157–#164) and applied upstream: never rebuild their batches. The work is **step 5, the
   Khuddaka** (set up 2026-11-30): `python3 tools/work.py list 5`. Work on the first file with entries to read, in
   the order it gives (Dhammapada, Udāna, Khuddakapāṭha, Itivuttaka, Suttanipāta, Vimānavatthu, Petavatthu,
   Theragāthā, Therīgāthā, Apadāna, Buddhavaṃsa, Jātaka). Use step number 5 in `show` and `done`
   (`python3 tools/work.py show 5 kn-dhp 0 12`), and give every finding `"step": 5`. Verses are short: read about
   150 entries in a run where they are verses, about 100 where they are prose. Read `CLAUDE.md`, "The Khuddaka".
3. Read entries with `python3 tools/work.py show <step> <file> 0 12`, twelve at a time, each in full against its Pāli
   as `CLAUDE.md` says. After each twelve: add any findings to `verdicts/<file>.json` (edits, not retyped text; mark
   `"unsure": true` only when you doubt the reading; a sure omission, error, reversal or left-in Pāli goes in the main
   file even if the sense can be pieced together from nearby text, and a restatement or loose wording is no finding:
   `CLAUDE.md`, "Added 2026-11-13"), then `python3 tools/work.py done <step> <file> <pi>:<ei> …` for all twelve.
   Read about 100 entries in a run, fewer if they are long; stop at a file's end when near that number.
4. When a file is finished in the step, run `python3 tools/work.py batch <file> <file>`; it must refuse nothing. Fix a
   refused finding by reading the entry again, never by forcing it.
   In step 5 a **book** is the collection: when a book's last file is read, run
   `python3 tools/work.py batch <book>-step5 <all its files> --step 5` (`kn-dhp-step5`; the Suttanipāta's five
   files, the Apadāna's eight, and so on, as `list 5` names them), write `batches/<book>-step5_ISSUE.md` (the commit,
   the entries read, the rows by kind, the unsure file attached separately) and notify the owner at once, naming the
   book. A book with no rows still gets its issue text saying so, and a notification.
5. (Steps 1–4, complete.) When a whole Nikāya is finished in step 1 (DN, then MN, SN, AN), also build its batch for the owner:
   `python3 tools/work.py batch <nik>-step1 <all its files>`, and write `batches/<nik>-step1_ISSUE.md`: a short issue
   text for pathnirvana/tipitaka.lk naming the commit, the number of entries read, the number of rows by kind, and that
   the unsure file is attached separately (the DN issue text also asks the one open question on සො ධම්මං දෙසෙති,
   `CLAUDE.md`). The maintainer wants each collection as soon as it finishes: notify the owner at once. Steps 2–4 are one batch each over the four Nikāyas, built the same way, with `--step N`
   (`python3 tools/work.py batch step2 <every file of the step> --step 2`): a finding of step 2–4 carries `"step": N` in
   its verdict, so that the batch holds only that step's rows and not step 1's again; write `batches/stepN_ISSUE.md`.
6. Add a dated entry to `AUTOPILOT_LOG.md`: the commit, the files and number of entries read, the findings (file,
   page:entry, kind, sure or unsure), and anything the owner should know (an entry that changed upstream after it was
   read, a doubt about the rules). Commit everything with a plain-English message and push the branch `autopilot`.
   Never push to `main`. Never post, comment or open anything on pathnirvana/tipitaka.lk.
7. When the last book of step 5 (the Jātaka) is read and its batch built, stop: head the log entry "finished", do
   nothing more in later runs, and tell the owner. Until then no log entry's heading may say "finished".

The owner is not watching: do not ask questions. Where the rules do not settle a case, leave the entry out of the main
file (unsure, with the doubt said in the reason) and note it in the log. Notify the owner only when a book's batch is
ready to post, when step 5 is complete, or when a run could not do its work.
