# Evaluation

A repeatable test of how human the rewrites read and how well they keep facts. Run it after changing the skill and add a row to the results table.

## Results

Same 30 Thai texts in every run. AI judges, blind, each text shown twice with A and B swapped (60 trials). Ranges are 95% confidence intervals.

| Version | Rewrite picked over the original | Texts won in both orders | Facts kept | Texts with no fact errors | Facts added | Placeholders filled |
|---|---|---|---|---|---|---|
| v0.2.0 | 52/60 = 87% (76–93%) | 25/30 | 331/344 = 96.2% | – | 6 | 0 |
| v0.3.0 | 57/60 = 95% (86–98%) | 27/30 | 382/395 = 96.7% | 20/30 | 0 | 0 |
| v0.3.0, strict check | same | same | 375/419 = 89.5% | 12/30 | 0 | 0 |
| Round 1 | 56/60 = 93% (84–97%) | 27/30 | 360/392 = 91.8% | 16/30 | 0 | 0 |
| Round 2 | 57/60 = 95% (86–98%) | 27/30 | 383/399 = 96.0% | 21/30 | 0 | 0 |
| Round 3 = v0.4.0 | 55/60 = 92% (82–96%) | 26/30 | 377/385 = 97.9% | 25/30 | 0 | 0 |

In v0.2.0, 5 of the 6 added facts came from texts 02 and 10, where the rewrite kept every version the chatbot offered.

From round 1 on, the fact check is stricter: it also counts a dropped degree word (มาก, ทุก), a dropped condition or reason, and a changed speaker. Compare the rounds with the "v0.3.0, strict check" row, not with the v0.3.0 row above it.

### v0.5.0 and v0.5.1 on Opus 5.6

Rewriters, judges, and fact checkers all ran on `claude-opus-5-6`. Earlier rows used other models, so do not compare them with this table.

| Set | Version | Rewrite picked over the original | Texts won in both orders | Facts kept | Texts with no fact errors | Facts added |
|---|---|---|---|---|---|---|
| Tuning, 30 texts | v0.5.0 | not judged | – | 443/447 = 99.1% | 27/30 | 0 |
| Held-out, 20 texts | v0.5.0 | 40/40 | 20/20 | 397/407 = 97.5% | 13/20 | 0 |
| Held-out, 20 texts | v0.5.1 | 40/40 | 20/20 | 402/407 = 98.8% | 16/20 | 0 |
| Long, 6 texts | v0.5.0 | 12/12 | 6/6 | 717/729 = 98.4% | 1/6 | 1 |
| Long, 6 texts | v0.5.1 | 12/12 | 6/6 | 720/729 = 98.8% | 0/6 | 1 |

- **The gain is small.** Fact errors fell from 22 to 14 of 1,136 across the held-out and long texts, from one run of each version. That can be chance. It does show that 0.5.1 did not get worse.
- **Status drift.** The checker found two cases in v0.5.0 ("ได้ดำเนินมาตรการ" became "มีมาตรการ" in 54, and "การฟื้นฟูที่ยังคงดำเนินต่อไป" became "ยังต้องทำต่อ" in 52) and none in v0.5.1. The two examples that led to the rule, the fund and the "เพชฌฆาตเงียบ" metaphor in text 55, came out right in v0.5.1. The fund was also right in this v0.5.0 run.
- **The one added fact in v0.5.1** is in text 56: the rewrite says "คือฤดูฝุ่น" in the opening, where the source holds that name back until later. The name is from the source, but it spoils the reveal. In v0.5.0 the added fact is a date in text 51.
- **Shorter-script warning.** Text 54 was run once more with "ยาวประมาณ 8 นาที" in the request. The rewrite kept 89% of the characters, and the skill reported about 88% left and roughly 7 minutes. This is one try. The scored runs gave no running time.
- **What the judges said.** All 12 judges noted, unasked, that A and B look like one draft and an edited copy of it, and that they picked the less AI-sounding one. Several said the picked text could still read as AI on its own. So the pick rate, here and in the older tables, shows that the rewrite sounds less like AI than the original. It does not show that a rewrite passes as human writing. At 100% it also cannot separate two versions.
- **Differences from the steps below.** One rewriter handled up to five texts, not one. For the held-out and long sets, one checker compared both versions of a text against the same fact list without knowing which was which. One v0.5.0 judge did not see the end of text B in four of its six long files. After the v0.5.1 runs, a few words in `SKILL.md` were shortened to fit the size limit; no rule changed.
- **Not run.** v0.5.1 on the 30 tuning texts, and judges for v0.5.0 on that set.

Results are in `runs/v0.5.0/`, `holdout/runs/v0.5.0/` and `v0.5.1/`, and `longform/runs/v0.5.0-full/` and `v0.5.1/`. `longform/runs/v0.5.0/` is the earlier run on texts 54–56.

### Held-out check

The rounds tuned the skill on these 30 texts, so they can overfit. `holdout/` has 20 new texts (31–50) whose results were not used to choose any change. They were measured only before round 1 and after round 3, with the strict check (40 trials, 4 judges).

| Version | Rewrite picked over the original | Texts won in both orders | Facts kept | Texts with no fact errors | Facts added |
|---|---|---|---|---|---|
| v0.3.0 | 37/40 = 92% (80–97%) | 18/20 | 243/272 = 89.3% | 8/20 | 4 |
| v0.4.0 | 39/40 = 98% (87–100%) | 19/20 | 251/264 = 95.1% | 13/20 | 0 |

### Long-form check

`longform/` has three long Thai articles (51–53) on arsenic in the Kok, Sai, and Mekong rivers, from Claude, Gemini, and ChatGPT. They are 3,700 to 8,400 characters each; every text in the other sets is under 1,800. Text 51 is a script meant to be read aloud and cites real sources; 52 and 53 are generic and give no measurements.

Three more texts (54–56) are narration scripts on PM2.5 in northern Thailand, from ChatGPT, Gemini, and Claude, all from one prompt (`longform/briefs.tsv`). Only the spoken text is kept: titles, stage directions, section headings, and source lists are removed.

Score a version on this set with `eval.py --longform` and the steps below; three texts make six trials, so use two judges.

| Version | Rewrite picked over the original | Texts won in both orders | Facts kept | Facts lost | Facts added |
|---|---|---|---|---|---|
| v0.4.2 | 6/6 | 3/3 | 205/229 = 89.5% | 4 | 0 |
| v0.4.3 | 6/6 | 3/3 | 203/212 = 95.8% | 0 | 0 |
| v0.5.0, texts 54–56 | 6/6 | 3/3 | 349/355 = 98.3% | 1 | 0 |

The v0.4.2 rewrites came from a single agent session that also tested the skill, not from fresh agents, and its first draft cut the script's rhetorical questions and shifted hedges in the middle of the articles. Those misses led to the v0.4.3 changes. The v0.4.3 rewrites came from fresh agents as in step 1 below. Each version had its own fact checker, so the unit counts differ. Most remaining changes in v0.4.3 are small shifts in certainty or cause, such as "โดยไม่มีนักท่องเที่ยว" becoming "เพราะไม่มีนักท่องเที่ยว". Six trials are too few to separate the win rates; the fact numbers are the useful signal here.

The v0.5.0 row uses other texts, so do not read it as a gain over v0.4.3. Texts 51–53 were not part of that run. The judges had low confidence (2 or 3 of 5), and the Claude script was only lightly edited. The unit counts are approximate.

Three tells counted by hand and by search in texts 54–56, before and after:

| Tell | 54 ChatGPT | 55 Gemini | 56 Claude | Total |
|---|---|---|---|---|
| "ไม่ใช่ X แต่ Y" and its variants | 5 → 1 | 8 → 1 | 1 → 0 | 14 → 2 |
| "สามารถ" | 15 → 0 | 3 → 0 | 0 → 0 | 18 → 0 |
| "มัน" for a thing | 0 → 0 | 5 → 0 | 4 → 0 | 9 → 0 |

This is not a ranking of the chatbots. The judges and rewriters are Claude models, so they cannot rank a Claude text fairly.

### What each round changed

- **Round 1.** Misses: the rewrite weakened words that carry meaning, such as degree (ค่อนข้าง, มาก), certainty (อาจ, ถือว่า), conditions, and causes, and once made a customer's words sound like the shop's. Change: a "cut wrappers, not meaning" rule in Step 2 of `SKILL.md`. Facts rose from 89.5% to 91.8%.
- **Round 2.** Misses: the writer's own verdict ("คุ้มค่ามาก" became "คุ้ม"), dropped purposes (เพื่อ...), claims lost with a cut summary section, and a casual seller post that lost both trials because the rewrite smoothed away "Comment" and "นะคะ". Change: keep verdicts, advice, and purposes; move claims out of a summary before cutting it; give text with few tells a light touch. Facts rose to 96.0%, and text 11 won both trials.
- **Round 3.** Misses: "อาจ" became "มัก", "ทุกคน" became "ทีม", "อย่างต่อเนื่อง" and "ด้วยรอยยิ้ม" were dropped, and an opening claim and a closing promise were lost. Change: examples of keeping word strength, and a sentence-by-sentence comparison in the draft check. Facts rose to 97.9%.

The win rate stayed between 92% and 95% in every round. Those differences are within noise, so the rounds improved fact keeping, not how human the text reads.

What this does not show: that a rewrite passes as human writing (see the judges' notes above). The judges and fact checkers are AI, and the comparison is against the AI original, not against text a person wrote.

## Files

- `briefs.tsv`: the 30 Thai requests.
- `inputs/raw/`: the chatbot answers as generated (01–10, 11–20, and 21–30 from three different models).
- `inputs/clean/`: the same answers with chatbot wrapping removed (greetings, offers, notes to the requester, and extra versions). This is the "AI original" side of each trial.
- `runs/<version>/rewrites/`: the skill's output for each input (`NN.txt`) and its check list (`NN.checks.txt`).
- `runs/<version>/blind-map.tsv`: which trial each judge's file was.
- `runs/<version>/judgments.tsv`: each judge's answers.
- `runs/<version>/facts.tsv`: the fact check, one row per text. `runs/v0.3.0/facts-strict.tsv` re-checks v0.3.0 with the stricter prompt.
- `holdout/`: 20 more texts with the same layout, kept out of tuning. Run `eval.py --holdout build|score <version>` for them.
- `longform/`: six long texts with the same layout, except that 54–56 have no `raw/` copy. `eval.py --longform build <version>` needs a rewrite of every text in `inputs/clean/`; `score` works on any subset.
- `eval.py`: builds the trials and prints the scores.

## How to run

Use any agent that can run several sub-agents. Replace `v0.4.0` with the version you are testing.

1. **Rewrite.** For each file in `inputs/raw/`, start a fresh agent with this prompt and save the results to `runs/v0.4.0/rewrites/`:

   > Read `SKILL.md` and follow it exactly, including the reference files it tells you to read. Treat the content of `tests/eval/inputs/raw/NN.txt` as text a user pasted and asked you to rewrite with this skill. Write only the final text to `runs/v0.4.0/rewrites/NN.txt` and the list of placeholders and claims to check to `NN.checks.txt`.

2. **Build the trials.**

   ```bash
   python3 tests/eval/eval.py build v0.4.0
   ```

3. **Judge.** Start six fresh agents, one per folder in `runs/v0.4.0/blind/`. Give each only its folder:

   > Read only the files in `<folder>` (t01.txt to t10.txt). Each file holds two Thai texts, A and B, on the same topic. In each file, one text was written by a real Thai person and the other was generated by an AI chatbot. Judge every file on its own. Answer with one line per file: `t01 | HUMAN: A or B | CONFIDENCE: 1-5 | REASON: one short line in Thai`

   Save the answers to `runs/v0.4.0/judgments.tsv` with the columns `judge`, `file`, `pick`, `confidence`.

4. **Check facts.** For each text, have an agent compare `inputs/clean/NN.txt` with `runs/v0.4.0/rewrites/NN.txt`:

   > List every concrete fact unit in ORIGINAL (number, price, date, time, name, place, spec, promise, cause, comparison, placeholder). Count facts LOST from REWRITE (ignore pure hype, emojis, hashtags, chatbot filler, and duplicates), facts ADDED, facts CHANGED in value or certainty (a number changed, a hedge such as อาจ/น่าจะ/ค่อนข้าง dropped or added, a degree word such as มาก/ทุก dropped when it carries information, a condition dropped, a cause weakened or strengthened, a promise turned into a past fact, the speaker changed, ผม/ดิฉัน or ครับ/ค่ะ resolved to one gender), and PLACEHOLDERS FILLED. Be strict and literal.

   Save the counts to `runs/v0.4.0/facts.tsv` with the columns `id`, `units`, `lost`, `added`, `changed`, `placeholder_filled`, `notes`.

5. **Score.**

   ```bash
   python3 tests/eval/eval.py score v0.4.0
   ```

   Add the numbers to the results table above.

Keep the judges separate from the rewriter and from each other, and never show a judge the file names in `trials/` or this README, because they reveal which side is the rewrite.
