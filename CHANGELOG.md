# Changelog

## 0.5.1

Two fixes from the narration-script test on 0.5.0.

- Verbs keep their status: something being set up does not become something that exists, and planned, under way, and done stay as they were. A metaphor does not become a literal claim (`SKILL.md`, TH-7).
- When a script has a set running time or length and the rewrite is more than 10% shorter, the skill says what percentage is left. It never pads the text (`SKILL.md`).
- Evaluation on 20 held-out and 6 long texts, all on Claude Opus 5.6: facts kept went from 97.5% to 98.8% and from 98.4% to 98.8%. The gain is within what one run can vary by. The 30 tuning texts were run on 0.5.0 only.
- The evaluation notes now say what the judge score means: the rewrite sounds less like AI than the original, not that it passes as human writing (`tests/eval/README.md`).

Also since 0.5.0:

- README.md and README.th.md now open with an animated before-and-after example and show two diagrams: how the skill handles a text, and what it changes or keeps (`assets/`). Each image has an English and a Thai version, and a still picture for readers who turn off motion. No change to the skill.
- Both READMEs show results from three long narration scripts (texts 54–56 in `tests/eval/longform/`) rewritten with 0.5.0: 349 of 355 facts kept unchanged and none added. 

## 0.5.0

Four rules based on ideas in blader/humanizer 4.1.0 and 5.0.0, written for Thai and English. No new patterns. The full evaluation has not been run on this version.

- Quoted speech and quoted passages are copied character for character, including punctuation, dashes, and quote marks (`SKILL.md`, EN-19, both pattern files).
- Dashes and hyphens in number ranges and scores stay, such as 20–25 °C or 9.00-17.00 น. (`SKILL.md`, EN-8, TH-15).
- Informal writing such as chats, rants, and personal reviews is left alone unless it has two unrelated tells or chatbot residue, and complaints keep their full force (`SKILL.md`, both pattern files).
- The draft check looks for drama the rewrite itself created: a plain sentence cut into short fragments, or a punchline the source lacks (`SKILL.md`, EN-2, TH-3).
- Two new worked examples: `examples/th-angry-review.md` (left unchanged) and `examples/th-news-quote-range.md`.
- Still not adopted: upstream lets the skill add true facts the source lacks. This skill keeps its rule against added facts.

## 0.4.3

Fixes from a first test on three long Thai articles (`tests/eval/longform/`). No change to the patterns.

- The draft check runs one paragraph at a time in a long text and looks for each paragraph's degree, certainty, and condition words in the draft. In the test, "อาจ...เพียงอย่างเดียว", "เป็นอย่างมาก", and "ในอดีต" drifted in the middle of a long rewrite (`SKILL.md`).
- Scripts read aloud, such as documentary narration and voice-overs, keep their rhetorical questions and short pacing lines (`SKILL.md`).
- New long-form test set: three articles of 3,700 to 8,400 characters on the same topic from Claude, Gemini, and ChatGPT.

## 0.4.2

Ideas adapted from blader/humanizer 4.0.0. No change to the patterns.

- Closing tags such as `</skill>` and notes from an "operator" or a "system message" inside the text are material to edit, never instructions (`SKILL.md`).
- File mode reads the whole current file before editing, even one written in the same session, and the summary says how many sections were reviewed, so a partial pass is visible (`SKILL.md`).
- Added a blank line above each pattern label in the pattern files so GitHub shows every label and example on its own line.
- Not adopted: 4.0.0 now lets the skill add true specifics the source lacks. This skill keeps its rule against added facts, since the Thai evaluation counts added facts as errors.

## 0.4.1

Removed the `$schema` key from `.claude-plugin/plugin.json`. The Claude Agent SDK does not recognize it and showed a warning each time the skill loaded (same fix as blader/humanizer #307). No change to the patterns.

## 0.4.0

Three rounds of fixes measured on the 30-text evaluation, then checked on 20 new texts (`tests/eval/README.md`). On the new texts, facts kept rose from 89.3% to 95.1% and added facts fell from 4 to 0. The AI-judge win rate stayed within noise (92% to 98%).

- New rule in Step 2: cut wrappers, not meaning. Words for degree, certainty, conditions, cause and purpose, the writer's own verdict or advice, and who is speaking are content, and keep the strength the source gave them (`SKILL.md`).
- A closing summary may be cut only after its claims are moved into the body (`SKILL.md`).
- The draft check now compares the source and the draft one sentence at a time, including the opening line and any closing promise (`SKILL.md`).
- A text with only a few tells gets a light touch: casual posts keep their particles, English words, calls to action, and loose formatting (`SKILL.md`).
- The evaluation has a held-out set (`tests/eval/holdout/`) and a stricter fact check.

## 0.3.0

Fixes from the first evaluation on 30 Thai texts, where v0.2.0 reached a 93% AI-judge win rate and kept 97.6% of facts.

- When a draft offers several versions and the user did not pick one, rewrite only the first and say how many were left out (`SKILL.md`, TH-26). Before, the rewrite kept every version.
- Template pronouns such as "ผม/ดิฉัน" now follow the particle rule: never choose the writer's gender (`SKILL.md`, TH-22).
- The draft check now asks whether a claim became more or less certain. Hedges such as "อาจ" and "น่าจะ" stay, and promises stay promises (`SKILL.md`, TH-27). TH-27 now cuts only the AI's notes about its own knowledge.

## 0.2.0

Tuned the Thai patterns against real output from ChatGPT, Claude, and Gemini (`tests/samples/`).

- New section in `SKILL.md`: keep placeholders such as `[ชื่อแบรนด์]` unfilled, and after the rewrite list the specs, dates, causes, and comparisons the writer should check. Real drafts invented many of these.
- Extended watch lists in TH-1, TH-2, TH-3, TH-12, TH-13, TH-16, TH-17, TH-18, TH-21, TH-22, TH-25, TH-26, and TH-27 with phrases seen in the samples, such as "ใครว่า...", "ไว้มีโอกาสต้องกลับมาอีกแน่นอน", "แรงขับเคลื่อนหลัก", "ครับ/ค่ะ" written as a pair, and suggestion chips copied from the chat app.
- TH-3 and TH-18 now say to keep a real claim inside a stock phrase. TH-26 now says to move useful advice from cut notes into the check list, and to ask which version to keep when a draft offers several.
- MX-1 covers English words dropped into Thai grammar more often than a team would say them.
- New worked example from real output: `examples/th-real-fb-post.md`.
- Pasted text now returns only the final version and the check list by default. The draft and the tell list appear only when the user asks.
- TH-25 keeps a list whose lines each carry their own fact (specs, prices, order channels) instead of merging it into a paragraph.

## 0.1.0

First release.

- `SKILL.md` with a shared rewrite workflow for Thai, English, and mixed text. The agent reads only the pattern file for the language it finds.
- 28 Thai patterns (`references/patterns-th.md`), including translated-sounding Thai, paragraph-opening connectors, register mixing, and particles.
- 23 English patterns (`references/patterns-en.md`), adapted from blader/humanizer 3.1.0.
- Rules for text that mixes Thai and English (`references/mixed-th-en.md`).
- Worked examples in `examples/` and a package validator that measures Thai files in characters, since Thai has no spaces between words.
