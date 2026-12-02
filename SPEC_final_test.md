# CallCleaner listening test: final version (v4), spec for running it

**Owner:** Michael builds the form and runs the study. Morris scores it.
**Goal:** 10–15 listeners, each rating the full test (~17 min).

## The test (ready)
- **Page:** `outputs/listening_test_final/` (`index.html` + `audio/`, static). Build: `uv run scripts/build_listening_test_final.py --submit-url <Qualtrics link>`.
- **Design:** 12 trials (6 at −5 dB, 6 at 0 dB SNR; same clips as v3). Each trial has the clean reference plus 5 blinded versions labeled A–E: the noisy input, Biodenoising, SAM-Audio with VAD spans, the smoothed VAD gate, and CallCleaner. All versions are loudness-matched to the reference (~17 min).
- **Ratings:** two 5-point scales per version (P.835-style). **Call** is how well the call is preserved compared with the reference. **Background** is how noticeable the noise is, judged on its own.
- At the end the page shows a results block (JSON) and asks the listener to paste it into the form.

## 1. Qualtrics form (UM account)
- **One question:** a large text field, "Paste your results here." No other questions: no names, emails, initials or demographics.
- **Anonymous:** Survey options → **Anonymize responses** ON (no IP or location recorded).
- **Don't capture the Prolific ID.** No `PROLIFIC_PID` URL parameter or embedded data. (We told UM's Human Subject Research Office that IDs are used only by Prolific for payment and are not stored with the ratings.)
- **End of survey:** show the Prolific completion code and redirect to `https://app.prolific.com/submissions/complete?cc=<CODE>`. Volunteers can ignore it.
- Then rebuild the page with `--submit-url <form link>` and host it.

## 2. Hosting
- Put `outputs/listening_test_final/` on any static host. **Check with Morris first** about where the audio can be public. The page works offline too: listeners could open `index.html` from a zip.
- **Don't publish** `results/listening/listening_test_key.json`. It un-blinds the versions.

## 3. Prolific (if we use it; still being decided vs. volunteers)
- **Only after:** UM HSRO confirms paid participants are OK (asked Nov 17) and funding is settled (Gašper or Morris's startup).
- **Study:** link to the hosted page; "~20 min, headphones required."
- **Screeners:** fluent English; headphones/earbuds; desktop or laptop (no phones).
- **Pay:** at least Prolific's minimum hourly rate for 20–25 min. ~$100 total with fees.
- **Recruiting:** 2 pilot listeners first, then check their results reach the form and score correctly. Then launch the rest.
- **Exclude:** Morris's students.

## 4. Data back to Morris
- Export the form responses (the pasted JSON blocks) and send them to Morris. They go in `results/listening/raw/`.
- Morris scores with `uv run scripts/score_listening_test.py results/listening/raw/*.json`. It un-blinds, gives the mean per system with 95% CIs, and runs paired tests: CallCleaner vs. Biodenoising, vs. the gate, and vs. SAM-Audio.
- Results from earlier links (v1–v3) are debugging only. Don't mix them in.
