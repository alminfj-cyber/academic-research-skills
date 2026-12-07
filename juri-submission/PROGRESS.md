# JURI check progress

Keys: ⬜ not started · 🔄 in progress · ✅ done/pass · ❌ fails, fix needed · ⚠️ warning, decide · N/A (with a reason)

**Paper file:** `paper/Bardeen_JURI_v1.docx` (local only, not committed)
**Current version:** REVISION 1 (reviewer comments, 2026-11-22): `paper/revision1/` → highlighted + clean combined manuscript, Response_to_Reviewers.docx, Supplementary_Code_S1_verification.py. Built by `paper/revise_r1.py` + `paper/revise_r1_edits.py` + `paper/make_response_r1.py`. Previous: FINAL. Upload: `paper/Bardeen_JURI_FINAL_main_BLIND.docx` (15 pp) + `paper/Bardeen_JURI_FINAL_supplement_BLIND.docx` (5 pp). Named copies: `..._main_named.docx`, `..._supplement_named.docx`. Built by `paper/final_build.py` from v6 + `paper/blind_v5.py` + `paper/supp_versions.py`
**Next step:** user: open both files in Word (≤15 pages), decide W3–W5, Turnitin ≤15%, form step 3 AUTHORS, upload main + supplement, check generated PDF, submit.

## Stages
| Stage | Status | Version | Date | Notes |
|---|---|---|---|---|
| 0 Intake | 🔄 | v1 | 2026-11-07 | answered: authors, funding, acknowledgments, prior submission, supp. Pending: AI use, figures, Turnitin, mentor dept, COI, supplementary decision |
| 1 Format check (`check_juri.py`) | ✅ | v1 | 2026-11-07 | 11 FAIL, 5 WARN, report reports/stage1_v1.md |
| 2 References (`/ars-citation-check` + R4) | ✅ | v1 | 2026-11-07 | 18/18 DOIs verified; 4 non-DOI classics for you to confirm |
| 3 Content review (guided `/ars-reviewer`) | ✅ | FINAL | 2026-11-07 | quick mode; all numbers recomputed and matching; W1 (methodology lacked numerical procedure) and W2 fixed; W3–W5 author decisions; report reports/stage3_review.md |
| 4 Your declarations | ⬜ | | | |
| 5 Turnitin (PL1) | ⬜ | | | |
| 6 Fix loop | 🔄 | v2 | 2026-11-07 | mechanical/compliance fixes done; author-only items marked as Word comments |
| 7 Final gate | ⬜ | | | |

## Rule status (IDs from JURI_CHECKLIST.md)
| ID | Status | Note |
|---|---|---|
| R1 | ✅ | 34 superscript citation numbers |
| R2 | ✅ | numbered in order of first citation |
| R3 | ✅ | 22 refs, all cited, none missing |
| R4 | ✅ | v6: DOIs removed (Nature style); endings '(year).' verified |
| R5 | ⚠️ | 18/18 DOIs resolve and match (Crossref). Refs 1, 2, 3, 11 are books/proceedings with no DOI → YOU confirm details (esp. ref 11 page 174, ref 3 pages 343–450) |
| R6 | ⬜ | |
| R7 | ✅ | no long direct quotes |
| R8 | ⬜ | |
| S1 | ⬜ | |
| S2 | ✅ | 195 words |
| S3 | ⬜ | |
| S4 | ✅ | 6 keywords |
| S5 | ✅ | v6: result summary removed from the Introduction (JURI: Introduction must not summarise results) |
| S6 | ✅ | v3: tracked AI edit adds the research-gap paragraph at the end of the Literature Review (restates the author's own claim from the Introduction, bounded to the cited studies) → YOU accept/reject; check it matches your comparison with Kobialko & Gal'tsov |
| S7 | ✅ | numerical procedure now in Methodology §3.4 (Stage 3 W1) |
| S8 | ✅ | Stage 3: results recomputed independently (Tables 1–2, Eq. 23, crossover) and match |
| S9 | ✅ | v3: tracked AI edit states three limitations explicitly (taken from §4.2.4) |
| S10 | ✅ | v2: ACKNOWLEDGMENTS section added |
| S11 | ✅ | v2: all sections present, in order |
| F1 | ✅ | all 4 figures made by the author with own scripts (user, 2026-11-07) |
| F2 | ✅ | 4 images, 584–600 dpi |
| F3 | ⚠️ | Fig. 2 caption 43 words (optional) |
| F4 | ✅ | v2: captions "Fig. N." |
| F5 | ✅ | 3 table titles, all above their tables |
| F6 | ✅ | Tables 1–3 in order |
| F7 | ✅ | v2: in-text "Fig. N" |
| F8 | ✅ | all figures and tables referred to, in order |
| F9 | ✅ | 35 editable equations, none images |
| F10 | ✅ | FINAL main equations renumbered (1)–(26); every "Eq. (n)" reference checked |
| F11 | ✅ | no non-SI units found |
| F12 | ✅ | figures embedded |
| F13 | ⬜ | |
| F14 | ✅ | author made the figures and can explain them (user) |
| P1 | ✅ | English |
| P2 | ✅ | .docx |
| P3 | ⚠️ | v4: all template paragraph styles matched (Normal TNR 12 double, 12 pt before; Title Arial 14; headings Arial bold, H2/H3 italic; captions italic 12 single, 12 pt after; references 12 single); 20 paragraphs with an undefined "BodyText" style set to Normal; equations kept 12 pt like the template; 11 tracked changes to accept |
| P4 | ✅ | FINAL main: 15 pages double-spaced in the template format (measured with equations rendered) |
| P5 | ✅ | supplement: Notes S1–S5, Eqs. (S1)–(S10) incl. the explicit crossover polynomial (verified symbolically and numerically) |
| P6 | ⬜ | |
| P7 | ⬜ | |
| P8 | ✅ | not submitted elsewhere (user) |
| A1 | ✅ | names NOT in the file (mutual anonymity); enter both authors in form step 3 AUTHORS (still grey in the user's screenshot) |
| A2 | 🔄 | set Fajer Almindeel as corresponding author in form step 3 |
| A3 | 🔄 | add the mentor in form step 3 (role: mentor if the form offers it) |
| A4 | ✅ | two authors only (user) |
| A5 | ✅ | no minor contributors (user, 2026-11-07) |
| A6 | ⬜ | |
| E1 | ✅ | v2: "The authors declare no conflict of interest." (user: no conflicts) |
| E2 | ✅ | v2: "This research received no external funding." |
| E3 | ⬜ | |
| E4 | ⬜ | |
| E5 | ⬜ | |
| E6 | ⬜ | |
| E7 | ✅ | no prior submission/publication (user) |
| I1 | ⚠️ | user states AI use for organizing; v3 AI edits are tracked and limited to organization/language of the author's own content → keep a record, inform mentor |
| I2 | ⬜ | |
| I3 | ⬜ | |
| I4 | ⬜ | |
| I5 | ⬜ | |
| PL1 | ⬜ | |
| SUB1 | ⬜ | |
| SUB2 | ✅ | FINAL main and supplement BLIND files: nothing identifying in text, footnotes or file properties (verified) |
| SUB3 | ⬜ | |
| SUB4 | ⬜ | |
| SUB5 | 🔄 | form: steps 1, 2, 4–8 done; step 3 AUTHORS not done; step 9 upload the BLIND file; step 10 create PDF and check it; step 11 submit |
| Q1 | ⬜ | keywords 4–8 |
| Q2 | ✅ | followed the Guide for Authors: "Fig. N" |
| Q3 | ⬜ | equation alignment |
| Q4 | ✅ | submission system: one anonymous manuscript-body file |

## Run log
_(each stage appends one line: date · stage · version · result summary)_
- 2026-11-07 · Stage 1 · v1 · format check: 11 FAIL / 5 WARN; checker false results fixed after manual verification (abstract heading level, '*' in 'Sagittarius A*', 'fundamental' ≠ funding, 'Figs. 1 and 2')
- 2026-11-07 · Stage 2 · v1 · Crossref: 18/18 DOIs match; refs 1, 2, 3, 11 unindexed books/proceedings
- 2026-11-07 · Stage 0 · v1 · intake partly answered (no funding, no acknowledgments, not submitted elsewhere, no supp files preferred); personal details kept in local paper/intake.md
- 2026-11-07 · Stage 6 · v2 · compliance edits (structure, author block, statements, typography, Fig./ref formats); wording unchanged except headings/cross-refs (verified by word diff); 229 equations byte-identical; checker 11 → 4 FAIL
- 2026-11-07 · Stage 6 · v3 · fixed v2 bugs (body font Arial→Times New Roman per template; Methodology subsections misnumbered 4.1.x→3.x); tracked AI edits: gap paragraph, limitations, supplementary references; equations byte-identical
- 2026-11-07 · P4 · page counts re-measured with the equation module installed (earlier counts drew equations as blank): v1 12, v3 18, exact template spacing 19
- 2026-11-07 · Stage 6 · v4 · template styles matched; undefined BodyText style fixed; text and equations unchanged (verified); 20 pages strict template; JURI sample template = 16 pages
- 2026-11-07 · P4 · clarified: double spacing is inferred from the template file, not stated on the website; spacing variants measured (13/14/16/20 pages)
- 2026-11-07 · SUB2 · submission screenshots: mutual anonymity, one file; v5 BLIND files built (no names, changes accepted, metadata scrubbed); checker gains --blind
- 2026-11-07 · P4 · v6 length cuts (tracked); equations identical in symbols and structure (only table symbols 10 pt); 20 → 17 pages double-spaced
- 2026-11-07 · FINAL · main 15 pp + supplement 5 pp; content moved, not deleted; equations renumbered and every reference verified; anonymity verified for both files
- 2026-11-07 · Stage 3 · FINAL · quick review; polynomial P(u) added as Eq. (S10); numerical procedure moved to §3.4; main 15 pp, supplement 5 pp
- 2026-11-07 · P5 · author decision: the author's own original Notes S1–S3 not submitted; Data and Code Availability says they are available on request (described by content); main still 15 pp; anonymous check clean
- 2026-11-07 · P5 · Data and Code Availability simplified: further working notes (the author's own) and scripts available on request
- 2026-11-07 · P4 · Word showed 19 pages with gaps: removed 79 keep-with-next chains (kept headings, figure→caption, table title→table) and set body double spacing to exact 24 pt so inline Cambria Math lines are not taller; LibreOffice now 13 pp main, 4 pp supplement; no clipping
- 2026-11-07 · SUB · system PDF checked: latest main paper, 15 system pages (header/footer/line numbers added), anonymous, equations and figures fine; supplement has no upload slot → email to the editorial office. ABSTRACT heading changed to the main-heading style (bold, not italic)
- 2026-11-07 · F · website re-checked: no changes to any JURI page; figures meet the existing rules (own work, 600 dpi, captions below, Fig. N). Tables 1, 2, S1: exact 14 pt line height in every cell so labels and numbers share a baseline; header row one weight
- 2026-11-07 · F · tables looked off in the website's PDF: Table 1, Table 2 and Table S1 cells converted from equation objects to formatted text (italic letters, upright numbers, subscripts, √); all 78 cells verified identical; main 13 pp, supplement 4 pp (LibreOffice)
- 2026-11-07 · FINAL · website PDF checked page by page: figures were clipped by the exact 24 pt line height (assistant's error) → picture paragraphs single-spaced; plain ϵ in §3.4 → maths object; two lost paragraph gaps restored; 3 paragraphs justified; Note S5.1 paragraph rebuilt (U+A700/U+209B/superscript-digit characters replaced by real sub/superscripts). Main 13 pp, supplement 4 pp. (Not yet committed/pushed.)
- 2026-11-07 · F · user reported missing graphs: figure data and links verified intact; images had transparent backgrounds (RGBA) → flattened to RGB on white in all four files; figures render; main 13 pp
- 2026-11-07 · FINAL · website PDF (Pdfshow-finaaal) checked page by page: text, 26 equations, both tables, both figures, references, anonymity all correct; 13 manuscript pages. Only issue: orphaned heading 4.1.6 → heading styles set to keep with next
- 2026-11-08 · SUB · journal asked for one file with the supplement after the references: combined file built from the final main + supplement (text identical to the author's attached files; includes the heading fix); 36 equations, 4 figures byte-identical, anonymous; 17 pages (13 main + 4 supplement); neutral file name JURI_Manuscript_with_Supplement.docx
- 2026-11-08 · SUB · website PDF of the combined file (Last_one) checked: text, (1)-(26), (S1)-(S10), 4 figures, tables, anonymity all correct; Eq. (S10) overflowed into its label → split over three lines (polynomial re-verified); combined file rebuilt, 17 pages
- 2026-11-22 · REV1 · journal decision: accept pending minor changes (2 reviewers, 21 comments). Verification script written and run: reproduces Table 1→3 coefficients, Eq. (23) ratios, Table 2→4 to 4 decimals, 70-digit checks (max rel. diff 2.9e-15), q²/r² at ε=0.05, P(u), sign pattern (one change), ε_c to 20 digits, ordering factorizations
- 2026-11-22 · REV1 · 66 highlighted edits: new Table 1 (comparison) and Table 2 (notation), old Tables 1–2 → 3–4; root selection, worked example, q²/r², tolerances, error-reference note, scope wording; supplement Notes S2.3, S5.1 (full proof), S6 (script + output). Equations (1)–(26), (S1)–(S10) byte-identical; 4 figures; anonymous; abstract 246 words; main 15 pp (LibreOffice, page 15 full), supplement 9 pp; checker: only known false R3/R4 + F3 caption length (Fig. 2, 62 words, kept for R1.13)
- 2026-11-26 · REV1 · alignment pass against the reviewers' exact wording: 10 fixes (R1.1, R1.4, R1.5, R1.7, R1.10, R1.11, R1.13, R1.15, R2.2 → capture-parameter example, R2.6 rounding in §4.2.2); response letter quotes every comment verbatim; equations byte-identical, 4 figures, anonymous, abstract 246 words, main 15 pp
- 2026-11-26 · REV1 · R1.8: comparison table replaced by a novelty paragraph (author's choice); tables renumbered (notation 1, coefficients 2, errors 3) in text, captions, script output and letter; main 15 pp; equations byte-identical; anonymous
- 2026-11-26 · REPRO · author's original scripts lost: independent blind reproduction built in paper/reproduction (physics derived from the line element; Note S3 bisection; Eq. (20) and stationary-value expansions; two-route crossover); blind results hashed before comparison; 102/102 printed values reproduced; all 29 published curves within the printed line width (median offset 0.4–3.2 px); bundle paper/Bardeen_Reproduction.zip
- 2026-11-26 · REV1 · external notes checked: no doubled words, missing spaces or repeated sentences in the clean text (struck text in the highlighted copy is intended); B_min eps^2 term verified; Note S5.1 duplicated sign-analysis summary removed; main 15 pp; equations byte-identical
- 2026-11-26 · REV1 · Note S6 now lists one Python file (Supplementary Code S1) that computes every reported value and draws all four figures with the paper's own method; verification-script wording removed from the paper and the letter; main 15 pp; equations byte-identical
- 2026-12-05 · REV1 · mentor's blue edits adopted as the base (1,021 runs → yellow); Table 1 (comparison) cited; comparison paragraph removed; code-supply wording fits the single upload slot; Figs. 1–2 at 12 cm and 4 redundant sentences removed to keep 15 pp; mentor's code verified (all checks pass, output identical); response letter updated
- 2026-12-05 · REV1 · abstract trimmed from 254 to 247 words (two redundant phrases); main 15 pp
- 2026-12-07 · REV1 · final files rebuilt from the mentor's file on a new machine with the same edits, plus removal of the repeated Note S3 grid sentence; letter checked phrase by phrase against the manuscript (all quotes, numbers and tables match); abstract 247 words; main 15 pp; code output identical to Note S6
- 2026-12-07 · REV1 · Note S3 grid sentence kept as in the mentor's version; letter's comment-15 answer softened to match
