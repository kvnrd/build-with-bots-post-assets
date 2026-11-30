# 01 model retirements — Round 1 report
Built 27 Nov 2026, ~6:15 AM MT. Backup: `designs/2026-11-27/01-model-retirements/backup-2026-11-27-pre-r1/`. Cover and animation were not touched (`slide-01.png` still equals `animated/cover-still.png`, and matches the pre-r1 backup).

## What changed
- **S10 body** is now: "Keep every model ID in one file. Next retirement, it's a one-line edit." (replaced the inverted tip). Quiet slate line unchanged. Fit ok at 46px; footer gap still exactly 61px.
- **S2 tag** is now exactly `FROM ANTHROPIC · Sonnet 4.5 and deprecations pages`. It fits on one line at 26px (measured; text height equals one line-height). Fit ok at 38px; footer gap 142px.
- **S6 tag** is now exactly `OUR EXAMPLE · not official · run on a demo file we made`. It fits on one line at 24px. The **REAL OUTPUT** chip remains on the output panel only (the bash command panel does not have it). Grep command and the two output lines are unchanged and still match `evidence/01-model-retirements/demo-run/grep-output.txt`. Fit ok at 46px; footer gap 135px.
- **Alts only (no re-render):** cover full and Canva alts rewritten to match the built cover (Canva 242). S7 full alt now names the card's "ID swap" and "Illustrative" labels. S2, S6 and S10 alts updated with the tag/body changes.

## Checks
- Fit ok on S2, S6 and S10 (and the untouched slides were not rebuilt). Body text still ≥36px on every slide.
- Footer gaps, all 10 content slides: S2 142, S3 124, S4 106, S5 91, S6 135, S7 98, S8 218, S9 345, S10 61. All ≥61px. No wrapped code lines. S2 and S6 tags do not wrap.
- `verify_text.py 01`: 49 copy lines checked, 0 missing.
- `verify_quotes.py 01`: 10 quotes checked; the one "not found" on S3 is the same title-`"retired"` parser artifact Copywriter already signed off. The rendered quotes still match the evidence.
- `post.md` regenerated from the updated copy: Caption v2 verbatim (unchanged), 5 hashtags. Every full and Canva alt matches the copy. Longest Canva alt is the cover at 242 characters (none over 250).
- Contact sheet rebuilt: `designs/2026-11-27/01-model-retirements/contact-sheet.png`.

## Flags
- None blocking.
- S5 and S7 remain at the 36px body floor.
- S10's quiet slate line is still exactly at the 61px footer limit.
- Deprecation pages were rechecked live by Copywriter at 6:11 AM MT, 27 Nov 2026, and matched the 6:00 AM capture.
