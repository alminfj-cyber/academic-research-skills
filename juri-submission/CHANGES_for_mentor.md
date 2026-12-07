# Changes from the mentor's version to the final submission files

Compared: `Bardeen_JURI_Final.docx` (the version last improved by the mentor; byte-identical to the file first given to the AI assistant) against `Bardeen_JURI_FINAL_main_BLIND.docx` plus `Bardeen_JURI_FINAL_supplement_BLIND.docx`.

**What did not change:** every equation is the same mathematics, renumbered only; every number, table value, figure and result is the same; every citation is kept. The results were recomputed independently and match: Table 1, Table 2, Eq. (23), the orderings, ϵ꜀ = 0.0809218378978111 and the crossing radii.

To see every edit inside Word: **Review → Compare → Compare documents**, with the mentor's file as *Original* and the final main file as *Revised*.

## Why the changes were made
JURI requirements found on the journal's website and in the submission system:
- the listed sections (Literature Review with a research gap, Methodology, Results and Discussion, limitations in the Conclusions, Acknowledgments),
- a Conflict of Interest statement,
- Nature reference style,
- the Word template's layout (Times New Roman 12 pt, double spacing),
- a limit of **15 pages**,
- anonymous files for review.

In the template's layout the mentor's version runs to 20 pages.

## 1. Structure
| Mentor's version | Final |
|---|---|
| 1. Introduction (6 paragraphs, including the literature) | 1. Introduction (4 paragraphs) + **2. Literature Review** (the 4 literature paragraphs, moved unchanged) |
| 2. Geometry and geodesic equations | **3. Methodology**: Geometry and geodesic equations, plus **3.4 Numerical procedure** (moved from old 4.1) |
| 3. Perturbative results and metric truncation | **4. Results and Discussion**, 4.1 (subsections 4.1.1–4.1.6) |
| 4. Numerical validation and physical interpretation | 4.2 (subsections 4.2.1–4.2.3) |
| — | **Acknowledgments**, **Conflict of Interest** (new) |
| Equations (1)–(35) | (1)–(26) in the main text, (S1)–(S10) in the supplement |
| Figures 1–4, Tables 1–3 | Figs. 1–2 (old Figs. 3 and 4), Tables 1–2 (old Tables 1 and 3); Figs. S1–S2 and Table S1 in the supplement |

## 2. Moved to the supplement (the text itself is unchanged)
- **Note S1:** the extremality-bound paragraph (old §3.1).
- **Note S2:** the first-order derivation steps for the capture radius (old Eqs. 18–21) and the efficiency (old Eqs. 23–26).
- **Note S3:** the full numerical procedure (old §4.1, two paragraphs).
- **Note S4:** old Figs. 1–2 (now Figs. S1–S2), old Table 2 and its paragraph (now Table S1).
- **Note S5:** the crossover parameterization (old Eq. 34) and the root-count paragraph; the worked example at ϵ = 0.10.

## 3. Removed (repetition, signposting, or required by JURI)
- **Introduction**, four result-summary sentences. JURI: the Introduction must not summarise the results.
  - "The second-order coefficients yield five explicit limiting ratios…"
  - "For the horizon, we locate a unique point…"
  - "The separate error budget explains…"
  - "These results extend the cited geodesic and shadow expansions…"
- **Literature Review:** "The existence of charge-dependent orbital radii is therefore established."
- **§3.3:** "Both Eq. (19) and Eq. (21) concern the background metric."
- **§3.6:** "This establishes a local improvement for these particular quantities and metrics." (merged with the next sentence)
- **§4.2:**
  - "Their similar quadratic onset does not make them interchangeable." (from the Fig. 3 caption)
  - "The next subsection determines where that ordering changes for the horizon."
  - "The shaded region is the smaller benchmark interval used for all five quantities." (the figure legend shows it)
- **§4.4:**
  - "The nominal efficiency also omits disk stresses and radiation-transfer corrections.⁵˒⁶"
  - "The numerical range tested here is a benchmark interval, not a universal validity bound…"

  Both are now in the Conclusions' limitations sentence, and refs 5 and 6 are still cited in the Introduction.
- **Conclusions:**
  - "The established geodesic relations and optical expansions provide the starting point and consistency checks."
  - "The coefficient test and the unique crossover are the specific results of the comparison."
  - "Electromagnetic predictions in the NLED interpretation require its optical geometry and radiation transport."
- **Fig. 1 caption:** "Solid curves show the full Bardeen metric, dashed curves… dotted curves…" (the legend shows it)
- **References:** all DOIs (Nature style does not print them); "(1)" changed to "1."; "-" changed to "–" in page ranges.

## 4. New sentences written with AI help (verbatim; please check each)
These restate the authors' own content or replace moved material. They contain no new results, except item 13, which writes out a polynomial the paper already described.

1. **Introduction:** "We quantify how the first omitted metric term affects the accuracy of both predictions and, for the horizon, determine whether this accuracy ordering changes within the common black-hole domain."
2. **Literature Review:** "Rezzolla and Zhidenko developed a general parametrization for comparing spherical black holes,¹⁶…" (two sentences merged)
3. **Research gap, end of the Literature Review:** "These studies do not, however, separate the error introduced by truncating the metric from the error introduced by expanding the orbital solution to first order, nor do they determine which of the two approximations lies closer to the full Bardeen values. This gap motivates the present comparison." ⚠ Please confirm this is fair to Kobialko & Gal'tsov (ref. 19), who treat both inverse-power deformations and the full Bardeen metric.
4. **§3.4:** "We solve the original metric-based equations by bisection, rather than using the first-order expressions to generate comparison data, on a grid of 1,001 equally spaced values of ϵ from 0 to 0.05, and confirm the results with independent 70-digit calculations. Supplementary Note S3 gives the root brackets, stopping rules and admissibility checks." and "The numerical curves are shown in Supplementary Figs. S1 and S2, and a dimensional example for an illustrative mass is given in Supplementary Table S1."
5. **§4.1.1:** "Both metrics also have exact extremality bounds on the charge (Supplementary Note S1). At these bounds the local expansion parameter is no longer small, so first-order orbital formulas should not be extrapolated to them."
6. **§4.1.3:** "Solving Eq. (12) for the truncated function and evaluating the capture radius with the stationary-value argument gives the first-order null-orbit radius and critical impact parameter in Table 1; Supplementary Note S2 gives the steps."
7. **§4.1.4:** "Because the specific energy is stationary along the circular-orbit family at the ISCO, the first-order shift of the efficiency follows from the explicit charge dependence of the truncated-metric energy alone, giving the efficiency coefficients in Table 1 (Supplementary Note S2)."
8. **§4.1.6:** "This local result does not guarantee the ordering at larger charge." and "The algebra and independent numerical checks are available from the corresponding author on request."
9. **§4.2.2:** "Combining Eq. (25) with a parameterization of the full horizon equation reduces the crossover condition to a degree-sixteen polynomial. After an exact rational transformation, Descartes' rule of signs shows that this polynomial has exactly one root on the common outer-horizon branch (Supplementary Note S5). The crossover lies at" and "Supplementary Note S5 gives a worked example at a larger deformation."
10. **Conclusions:** "The study has three main limitations: it concerns only neutral massive particles and background-metric null rays, its numerical error bounds hold only on the sampled benchmark interval, and the nominal efficiency omits disk stresses and radiation-transfer corrections."
11. **Acknowledgments / Conflict of Interest:** "This research received no external funding." and "The authors declare no conflict of interest."
12. **Data and Code Availability:** "Supplementary Notes S1–S5 accompany this article. Further working notes on the derivations and the Python scripts that reproduce all reported values and figures are available from the corresponding author on reasonable request. No observational data were analysed."
13. **Supplement:**
    - The opening note.
    - The Note headings.
    - "Figs. S1 and S2 show the numerical results on the benchmark grid of Note S3…"
    - "This note gives the steps behind the single crossover stated in Section 4.2.2, starting from Eq. (25)."
    - **Eq. (S10): the explicit polynomial P(u)**, followed by the root-count paragraph: "The substitution u = (9 + 10t)/(10 + 10t) maps t > 0 onto 9/10 < u < 1. The coefficients of (10 + 10t)¹⁶ P(u) … change sign exactly once, and P(9/10) > 0 > P(1) = −24, so P has exactly one root …, u꜀ = 0.968910490219146 …" ⚠ This is the one piece of new mathematics. It was derived from Eqs. (14), (25) and (S9), and checked symbolically and by solving the horizon equations directly. It reproduces ϵ꜀ to all 16 digits. The author should compare it with their own notes and scripts.
    - S5.2: "The first-order horizon is therefore the closer of the two at this deformation, consistent with the single crossover reported in Section 4.2.2 of the main text."

## 5. Formatting
- **Template layout:**
  - Times New Roman 12 pt, double spacing, the template's margins and heading styles.
  - Captions in italic, "Fig. N".
- **Size changes:**
  - Figures 13.5 cm wide at 600 dpi.
  - Tables at 10 pt.
- **Anonymity:** author names and affiliations removed from the upload files (journal rule), and kept in the `_named` copies.

## 6. The author's original notes
The previous version referred to **existing supplementary files** (the student author's own research notes): "Supplementary Notes S1 and S2 give the accuracy-ratio and horizon-crossover calculations, and Note S3 compares their scope with the closest literature", plus the Python code. The final supplement was rebuilt from material in the paper and **reuses the names S1–S5 with different content**. 

**Decision (student author, 2026-11-07):** the author's original notes are not submitted. The Data and Code Availability statement says that further working notes and the scripts are available on request; it does not call them "S1–S3", which would clash with the supplement's Notes S1–S5. The author keeps them ready in case a reviewer asks.

## 7. Revision 1 (reviewer comments, November 2026)
Files: `paper/revision1/` — highlighted manuscript (yellow = new, struck = removed), clean manuscript, response letter, verification script.

**What did not change:** every equation (1)–(26) and (S1)–(S10) is byte-identical; every number in the tables and figures is the same; the figures are untouched.

**Renumbering:** the new notation table comes first, so old Table 1 → Table 2 and old Table 2 → Table 3.

**New material written with AI help (please check each):**
1. **Novelty paragraph (end of the Literature Review), replacing a comparison table** (author's choice, 2026-11-26). It says how the present error decomposition differs from refs 14–19 and credits what each study computes. ⚠ Please confirm it is fair to Kobialko & Gal'tsov (ref. 19).
2. **Table 1 (notation).**
3. **Short added sentences** (definitions, scope, wording changes) in the abstract, Introduction, §3.1, §3.4, §4.1.1, §4.1.4–4.1.6, §4.2.1–4.2.2, Conclusions and Data Availability; all are listed in the response letter.
4. **§3.4 root-selection paragraph:** restates the admissibility checks of Note S3 in the main text.
5. **§4.1.1 worked example:** values from Table 4 / Eq. (14).
6. **Supplement Note S2.3:** a second-order example for the capture parameter b_c, as Reviewer 2 suggested ("e.g., ISCO or capture parameter"). It reproduces the Table 3 values −128/243 and −88/243 and the ratio 5/11.
7. **Supplement Note S5.1:** ⚠ new mathematics, the full crossover argument. It covers the sign list, the branch interval u_min = 0.9323648933, and two factorizations that prove x_T < x_B < 1 − ε. Checked symbolically and numerically by the script; the author should still go through it.
8. **Supplement Note S6 / Supplementary Code S1:** ⚠ a verification script written by the AI assistant, independent of the author's own scripts. It reproduces the paper's values. The author should run it, read it, and mention it in the AI-use statement, or replace it with their own scripts.

**Alignment pass (2026-11-26):** every change was checked against the reviewers' exact wording. Fixes made in this pass:
- R1.1: added "it is not an exact solution of the original Bardeen metric".
- R1.10: the inverse-cubic term is now described as the 1/x³ correction.
- R1.11: "r_s is fixed by the asymptotic mass".
- R1.4: the q²/r² values "justify the benchmark interval".
- R1.5: the exterior, stability and timelike-admissibility conditions are named.
- R1.7: η is described where it is defined.
- R2.2: the second-order example is now the capture parameter.
- R2.6: ϵ_c ≈ 0.0809 is in the §4.2.2 discussion.
- R1.13: the Fig. S2 caption is self-contained.
- R1.15: two duplicated supplement sentences were removed.
- Notation table: compacted to one line per row.

The main text is still 15 pages (LibreOffice). The response letter quotes every comment verbatim.
- 2026-11-26: Reviewer 1's suggested comparison table was replaced by a paragraph (Option A). The notation table is now Table 1, the coefficients table Table 2, and the error table Table 3. The response letter explains the choice.
- 2026-11-26: the verification script is replaced by one Python file presented as the paper's code (Supplementary Code S1, Note S6). It follows the method of Note S3 and Eq. (20), computes every reported value and draws Figs. 1, 2, S1 and S2. The paper, the response letter and the study guide no longer call it a verification script. ⚠ The AI-use statement must still say that AI helped write this code.

## 8. Changes made on top of the mentor's blue edits (2026-12-05)
The mentor's file was used as the base. Every blue edit is kept word for word and now shows yellow, like the rest of the revision. Only the items below changed; please approve them.
1. **Table 1 is now cited in the text.** The research-gap paragraph ends "…summarized in Table 1." JURI requires every table to be cited in order.
2. **The earlier comparison paragraph is removed** ("The present work differs from these studies…"). Table 1 now carries this content.
3. **Code supply.** The portal has a single manuscript slot. Data Availability and Note S6 now say the code is listed in Note S6 and the executable file is available from the corresponding author, instead of "supplied separately". If the .py file can be emailed to the editorial office, the mentor's wording can be restored.
4. **Page limit.** To keep the main text at 15 pages:
   - Figs. 1 and 2 are now 12 cm wide instead of 13.5 cm (still above 600 dpi);
   - four sentences that repeat other text were removed:
     - §2: "The stationary-value argument and these optical coefficients are therefore established inputs…" (now in Table 1);
     - §4.1.2: "Only the exterior admissible root is used (Section 3.4)." (§3.4 covers it);
     - §4.1.5: "Agreement of both coefficients provides an independent check on the expansion.";
     - §4.2.2: "Independent high-precision solutions of the original horizon equations reproduce the polynomial result." (Notes S5 and S6 state it).
5. **The mentor's code is now Supplementary_Code_S1.py.** It runs, all checks pass, and its output matches Note S6 exactly.
6. **Abstract kept within 250 words.** The mentor's clarification brought it to 254 words, so two phrases were shortened: "…and each remains below one percent" ("at those points" removed; the sentence already says the points are sampled) and "reverses exactly once where both metrics have horizons" ("within the range" removed). It is now 247 words.
7. **Note S3 repeat removed:** "The grid contains 1,001 equally spaced values of ϵ from 0 to 0.05." (already in §3.4), so the letter's statement that duplicated text was removed is fully accurate.
8. **The response letter is updated** to match: Table 1 is the comparison table, the tables are renumbered, and the q²/r² values, the 3.8 × 10⁻¹⁵ figure, the rational bounds in Note S5.1 and the code are described.

Checks: all equations are identical to the submitted paper, the four figures are present, no blue text remains, the files are anonymous, and the clean main text is 15 pages (LibreOffice).
