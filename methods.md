Methods
The question

This tracker measures what commenters said about the SEC's semiannual reporting proposal (File No. S7-2026-15). For each comment letter, it records the commenter's stance, the type of commenter, and the arguments they made. The docket has about 217,000 letters, too many for anyone to read in full, so a classified sample is the practical way to see who supports or opposes the proposal and what reasons they give.

The letters

The letters are public comments filed on SEC File No. S7-2026-15. The instructor drew a sample of 500 letters, with weights so that shares describe the whole docket of about 217,000 letters. We classified 499 of the 500. Letter S472 failed during classification and is missing from our data. [Team to confirm: the missing letter was dropped, and the instructor's weights were not recalculated.]

The shares on the Results page are weighted to the whole docket. They do not describe only our 499 letters. Because the weights come from a sample of 500, every share carries sampling error, and small categories are the least reliable.

The codebook

The codebook has three parts:

Stance: the commenter's position on the proposal.
Commenter type: what kind of person or organization is writing.
Argument codes: the reasons the letter gives. A letter can receive more than one code.

[Team to add one line per part naming the actual categories, for example the stance options and the main commenter types.] The full definitions are in codebook v2.

How the letters were classified

Every letter was classified by an AI model, Claude Haiku 5.5, called through the API. A Python script written by Claude Code sent each letter to the model along with the tracker's codebook and recorded its stance, commenter type, and argument codes. The whole run cost about $0.30 and took about 25 minutes. The prompt is here: classification prompt. [Team to confirm whether any letters were also coded by hand, and say so here.]

How we checked the results

The one check we can report is agreement with the instructor's tracker, Professor Zach's, on all 499 letters:

Measure	Agreement
Stance	93%
Commenter type	70%
Argument codes (exact match)	29%

This is agreement with another classification, not with a verified truth, so it shows where the two trackers diverge rather than which one is right. Exact argument-code agreement is the strictest of the three measures, because it requires the full set of codes on a letter to match. It is the least reliable of the three.

[Team to fill in each of these, or state that the check was not done. Do not leave them implied.]

Agreement between partners: [percent agreement and Cohen's kappa, or "not done"].
Agreement between people and the AI: [percent agreement and Cohen's kappa, or "not done"].
What we changed after each check, including the move to codebook v2 if it came from a check.
What to watch out for
Argument codes are the weakest part. Only 29% of letters matched the instructor's tracker exactly, so treat argument shares as rough. Stance (93%) is the most trustworthy result. Commenter type (70%) is usable, but about three in ten letters were classified differently by the two trackers.
One letter is missing. S472 failed and is not in the data.
Weighted shares carry sampling error. The sample of 500 stands in for about 217,000 letters.
The AI was never checked against a verified answer key. Our only full-sample comparison is with another tracker.
[Team to add: categories that were hard to apply, and letters that did not fit the codebook. These should come from your own review of the disagreements.]
AI disclosure

We used Claude Haiku 5.5 to classify the letters, and Claude Code to write the Python script that ran the classification. [Team to add any other uses, such as drafting or editing this page.] The prompt log is here: prompt log.
