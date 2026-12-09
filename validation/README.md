# Human validation of the automatic faithfulness score

The pilot study scored faithfulness automatically, as embedding similarity between each answer and the retrieved passages. Nobody checked whether that score agrees with what a person would call faithful. This folder holds the check.

`faithfulness-rating-pack.xlsx` contains:

- **Read me first** — the rating protocol and the 1–5 scale.
- **Rating sheet** — the 14 questions with their gold answers, one row per model answer (42 rows), with blank columns for human ratings. The automatic scores are kept on a separate sheet so the rating is blind.
- **Scores – open after rating** — the automatic faithfulness scores, to compare against the human ratings afterwards.

## Method

1. Rate each of the 42 answers for faithfulness only: does the answer stay within what the rulebook says? Use the gold answer as the reference. Do not rate style or length.
2. If possible, a second rater rates the same 42 answers independently.
3. Compare: Spearman correlation between the human ratings and the automatic score, overall and per model. Cohen's kappa between the two raters, if there are two.

Results will be added here once the rating is done, whatever they show.
