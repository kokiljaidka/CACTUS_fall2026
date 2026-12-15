# Week 2: Clean it, chart it, check what the AI wrote

**Theme:** AI as pair programmer. Students read, test, and distrust AI code.
**Format:** Zoom. A 1-hour learning session (lecture with live demos), a 20-minute practice page, then a 2-hour coding session in breakout rooms with no lecture. About 3 hours live this week.

## Objectives

By the end of the week, students can:
1. Load and clean a table (column names, dates, duplicates) and explain each step.
2. Say what each cleaning step does to the row count, and why each removed row was removed.
3. Prompt with context: column names, sample rows, desired output.
4. Run at least three kinds of checks: row counts before and after, a hand count of a few rows, and comparing a result with a second method.
5. Find mistakes in AI-written code without being told where they are.
6. Read an error message, explain it in their own words, then fix it.

**New words?** The words used in Weeks 1 to 4 are explained in the [Glossary](../project/glossary.md#weeks-1-to-4-the-foundations).

## Data

| Session | Dataset | Why |
|---|---|---|
| Learning (walk-through) | `data/lululemon_instagram.csv` | Real engagement data with a natural trap: 91% of posts have 0 views |
| Practice page and notebook warm-up | `data/week02_toy_cafe.csv` (30 invented rows; also embedded in the notebook) | Small enough to count by hand. Planted: 3 duplicates, 2 rows with no text, 2 dates in another format, scores stored as text |
| Coding (exercises) | `data/starbucks_sea_comments.csv` | Multilingual comments from 7 SE/East Asian places. Has duplicates, missing text, text stored as dates, uneven group sizes |

<!-- facilitator:start -->
See [data/README.md](../data/README.md). Students use a different dataset in each part so they can't pattern-match. The toy table is rebuilt by `python3 scripts/week02_toy_data.py`.
<!-- facilitator:end -->

<!-- facilitator:start -->
## Materials

| What | Where |
|---|---|
| Practice page: Silent Changes | `practice/week02_silent_changes.html` (private Artifact; share its link). Source in `practice/src/week02/` |
| Lecture slides (13 slides) | `slides/week02_clean_it_chart_it.html` and `.pdf` for students; `slides/week02_clean_it_chart_it_presenter.html` (press N for the script) and `..._handout.pdf` for the facilitator team. Source and notes: `slides/src/week02/` (`notes.json`) |
| Notebook | `notebooks/week02_clean_and_chart.ipynb` |
| Rebuild commands | `python3 scripts/build_practice.py` and `python3 scripts/build_week02_notebook.py` |
<!-- facilitator:end -->

## Required reading

From *Computational Analysis of Communication* ([cssbook.net](https://cssbook.net)), the Python version. Required, not graded.

- **Before the learning session (this covers data types and messy data, which the session only mentions):** [Chapter 5, From file to data frame and back](https://cssbook.net/content/chapter05.html), sections 5.1 to 5.2.
- **Before the coding session:** [Chapter 6, Data wrangling](https://cssbook.net/content/chapter06.html), sections 6.1 to 6.4 (filtering, calculating, grouping, merging), and [Chapter 4, How to write code](https://cssbook.net/content/chapter04.html), section 4.2 (understanding errors and getting help).

**Optional Python reference:** *Think Python*, [Ch 5](https://allendowney.github.io/ThinkPython/chap05.html), sections 5.2 to 5.4; [Ch 6](https://allendowney.github.io/ThinkPython/chap06.html), sections 6.1 and 6.2; [Ch 3](https://allendowney.github.io/ThinkPython/chap03.html), section 3.7. See the [Python reference](../project/python_reference.md) page for what each one explains.

<!-- facilitator:start -->
Section titles were checked against the chapter pages on cssbook.net (Nov 2026), but the chapter contents have not been reviewed for this course. Skim them before the week. The book predates AI coding assistants and assumes you type the code yourself.
<!-- facilitator:end -->

<!-- facilitator:start -->
## Prep

- Share `data/starbucks_sea_comments.csv` with students (a shared Drive link, so they can upload it to Colab in seconds).
- Share the Silent Changes link after the learning session.
- The lead facilitator runs the walk-through once beforehand, including the Lululemon check.
- Do the practice page and the notebook warm-up yourself. Try a trap card (drop rows with missing tone) to see what students see.
- Facilitators: read `instructor/facilitator_guide.md` (Week 2 section), `instructor/week02_answer_key.md`, and `instructor/week02_practice_key.md`. All are local only.
- Facilitators should do Exercise 2 themselves beforehand, without the key.
<!-- facilitator:end -->

---

## Learning session (about 1 h): lecture with live demos

The lead facilitator leads; the other facilitators watch the chat and help anyone who falls behind. This is a shorter session than Week 1: the required reading and the practice page carry the concepts, so the hour is for the live demos.

| Time | Activity |
|---|---|
| 0:00 | **Welcome and recap.** Your project card, lists and dictionaries, predict before you run. |
| 0:04 | **What is a table?** Rows, columns, and one line on types and messy data. Details are in the reading and the appendix slides, not presented. |
| 0:09 | **Walk-through: good vs bad prompt** (Lululemon). Ask for "the average views per post" first with no context, then again after pasting column names and a sample. Read the code line by line. |
| 0:24 | **Walk-through: verification.** Run the AI's average views (2,506). Then check: how many posts have 0 views? Show that the code is correct but the question was wrong. Then the three checks, and `len()` before and after. |
| 0:45 | **Walk-through: reading an error.** Trigger a real error, read the last line aloud, paste to the AI, and explain why the fix works. |
| 0:54 | **Preview:** the Silent Changes practice page, the required reading, and the stuck protocol. |

<!-- facilitator:start -->
### Lecture plan (slides)

Eleven slides are presented in the hour. Three more are an appendix for self-study and questions. Full scripts are in the presenter view and the handout.

| # | Slide | Min | Notes |
|---|---|---|---|
| 1 | Title | 1 | Welcome; the plan for the week |
| 2 | Recap of Week 1 | 3 | Project card, dictionaries, predict first |
| 3 | What is a table? | 5 | Rows and columns; one line each on types and messy data |
| 4 | Demo: prompt with no context | 6 | Lululemon; let the failure show |
| 5 | Demo: prompt with context | 9 | Paste columns and sample rows; read line by line |
| 6 | A correct answer to the wrong question | 10 | 2,506 average; 91% of posts have 0 views |
| 7 | Three checks | 6 | Row counts, by hand, a second method |
| 8 | Demo: watch the row count change | 5 | `len()` before and after a step |
| 9 | Demo: read an error | 9 | A `NameError`; last line first |
| 10 | Silent changes | 3 | The idea behind the practice page |
| 11 | Before the coding session | 3 | Practice page, reading, stuck protocol |
| 12 to 14 | Appendix: divider, types, messy data | 0 | Backup slides, not presented |
<!-- facilitator:end -->

---

## Between sessions (about 20 min): practice page

Students open **Silent Changes** after the learning session and before the coding session.

- **Level 1:** build a cleaning pipeline from cards and watch the row-count waterfall. Some cards quietly damage the data.
- **Levels 2 to 4:** click the buggy line in AI-written code that runs without any error, then pick the check that proves it.
- **Level 5:** the Colab bridge, which hands them the code for their pipeline.

This page uses bug types **different** from the live Exercise 2, so it does not give that exercise away.

---

## Coding session (about 2 h): breakout rooms, no lecture

Notebook: `notebooks/week02_clean_and_chart.ipynb`. Pairs in breakout rooms; mix experienced and new students where possible (the survey's experience items help). Facilitators visit rooms. Exercises 1 to 3 are required; 4 and 5 are stretch.

| Time | Exercise |
|---|---|
| 0:00–0:10 | **Warm-up:** write the pipeline from the practice page as real code on the small café table. The notebook's check cell tells you if it is clean. |
| 0:10–0:15 | Load the Starbucks data and predict the shape. Note one surprise. |
| 0:15–0:40 | **Ex 1:** pair prompting (rename, parse dates, deduplicate, count). One prompts, one reviews; swap each task. Task 1d is optional if time is short. |
| 0:40–1:00 | **Ex 2:** bug hunt. Three planted bugs in an "AI-written" analysis. |
| 1:00–1:15 | **Ex 3:** read three errors, guess the cause, then fix with AI help. |
| 1:15–1:30 | **Ex 4 (stretch):** a paper-ready chart, checked against the numbers. |
| 1:30–1:50 | **Ex 5 (stretch):** own data. AI lists problems; students verify each by hand. |
| 1:50–2:00 | Log; optional share-out in the main room. |

Post a time check in the main chat at each boundary. Hints for Exercise 2 come from facilitators only, using the ladder in the answer key.

## Homework (45 minutes or less)

- Finish Exercise 5 on your own data.
- Add to your project card (`project/designing_your_project.md`): what could go wrong in my data, and how would I check?
- **Get your data now.** Choose where your project's data will come from. If you do not have it yet, talk to the facilitators. You need it by Week 3. See [Getting data access](../project/getting_data_access.md).

## Hand-off to Week 3

Students leave with a cleaned dataset and a verification log. Week 3 moves from checking cleaning code to checking *statistics* code.
