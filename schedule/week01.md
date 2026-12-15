# Week 1: Define your problem, and how code thinks

**Theme:** AI as explainer. Students leave with a finished project card and a first feel for how code works. No debugging this week.
**Format:** Zoom. The learning session is a lecture and guided activity; the coding session is breakout rooms with no lecture.

## Objectives

By the end of the week, students can:
1. State a case study, one main research question, and two or three sub-questions, and say what one row of their data is.
2. Explain, in plain words, variables, lists, dictionaries, functions with parameters, and loops.
3. Read a nested response (a dictionary of lists of dictionaries) and write the path to one value.
4. Run a Colab notebook cell by cell, predict the output first, and compare.
5. Call SerpAPI (or use saved results) and change the query, country, and language.
6. Ask an AI assistant to explain code, and test one of its claims.
7. Keep an API key secret (Colab Secrets, never in a chat, notebook, or repo).

**New words?** The words used in Weeks 1 to 4 are explained in the [Glossary](../project/glossary.md#weeks-1-to-4-the-foundations).

<!-- facilitator:start -->
## Materials

| What | Where |
|---|---|
| Project guide and card | [project/designing_your_project.md](../project/designing_your_project.md) |
| Puzzle page: Cactus Code Garden (16 puzzles, then a Colab task) | `practice/week01_cactus_code_garden.html` (published as a private Artifact; share the link from its Share menu). Source in `practice/src/week01/` |
| Lecture slides (Session 1, 16 slides) | `slides/week01_define_your_problem.html` and `.pdf` for students; `slides/week01_define_your_problem_presenter.html` (press N for the script) and `..._handout.pdf` for the facilitator team. Source and notes: `slides/src/week01/` (`notes.json`). A copy of the deck is also kept as a private Artifact |
| Notebook | `notebooks/week01_first_api_calls.ipynb` |
| Saved searches (no key needed) | `data/week01/serp_cache.zip` (made by `scripts/cache_week1.py`) |
<!-- facilitator:end -->

## Required reading

From *Computational Analysis of Communication* ([cssbook.net](https://cssbook.net)), the Python version. Required, not graded.

- **Before Session 1:** [Chapter 1, Introduction](https://cssbook.net/content/chapter01.html), section 1.1 (the role of computational analysis).
- **Before Session 2:** [Chapter 3, Programming concepts for data analysis](https://cssbook.net/content/chapter03.html), sections 3.1 to 3.3. Read for the ideas (objects, loops and conditions, functions). You will not type this code yourself: an AI will help, and you use the book to check it.

**Optional Python reference:** *Think Python*, [Ch 2](https://allendowney.github.io/ThinkPython/chap02.html), sections 2.1, 2.4, 2.6 and 2.7; [Ch 3](https://allendowney.github.io/ThinkPython/chap03.html), sections 3.1 to 3.4 and 3.7; [Ch 9](https://allendowney.github.io/ThinkPython/chap09.html), sections 9.1 and 9.7; [Ch 10](https://allendowney.github.io/ThinkPython/chap10.html), sections 10.1, 10.2 and 10.6. See the [Python reference](../project/python_reference.md) page for what each one explains.

<!-- facilitator:start -->
Section titles were checked against the chapter pages on cssbook.net (Nov 2026), but the chapter contents have not been reviewed for this course. Skim them before the week. The book predates AI coding assistants and assumes you type the code yourself.
<!-- facilitator:end -->

## Optional video lectures (for Session 2)

If the Python ideas are new to you, these short videos cover the same topics as the puzzle page. **Optional**, not graded. Watch the ones you need, before Session 2.

| Topic | Video |
|---|---|
| Variables and data types | [Watch](https://www.youtube.com/watch?v=7IoQ5BGkTJo) |
| Dictionaries | [Watch](https://www.youtube.com/watch?v=MZZSMaEAC2g) |
| Functions | [Watch](https://www.youtube.com/watch?v=89cGQjB5R4M) |
| For loops | [Watch](https://www.youtube.com/watch?v=KWgYha0clzw) |
| While loops | [Watch](https://www.youtube.com/watch?v=rRTjPnVooxE) |
| Reading nested data | [Watch](https://www.youtube.com/watch?v=ygDNNF1LEhI) |

<!-- facilitator:start -->
Video list supplied by Kokil (Nov 2026). Not yet watched or checked by the build team: please watch each, and confirm it matches the topic and the Python used in this course. The videos assume you type the code yourself, which this course does not, so students use them for the ideas only.
<!-- facilitator:end -->

## Before the first session

- Create a Google account (for Colab) and have a chat AI assistant ready.
- **Optional:** create a free SerpAPI account and add the key to Colab Secrets as `SERPAPI_KEY`. Everyone can finish Week 1 with the saved searches, so this is not required.
- Bring a topic you care about. A rough idea is enough.
- **Data for your project:** do you already have data (for example an export from Twitter/X, Instagram, Facebook, Reddit, or Bluesky)? If not, **talk to the facilitators offline this week**. They can help with each of these platforms. You should have your data by Week 3.

<!-- facilitator:start -->
## Prep (Kokil and facilitators)

- Run `python3 scripts/cache_week1.py` with a key (6 API calls) and give students `data/week01/serp_cache.zip`. Everyone uses it for Step 3 and Step 3b.
- Run the notebook top to bottom in Colab once. The helper code was tested only against mocked responses, so confirm the real results parse (the cache script warns if a search returns nothing).
- Do the puzzle page once, including the Colab task, so you know where students will pause. Levels 6, 11 and 12 to 14 are the ones most students find tricky.
- Decide the fallback data for students with no dataset: `data/starbucks_sea_comments.csv` or `data/lululemon_instagram.csv`.
- Facilitators: read `instructor/facilitator_guide.md` (Week 1 section).
<!-- facilitator:end -->

---

## Session 1 (about 2 h): Learning session. Define your problem

Kokil leads. Facilitators watch the chat and, in the pair activity, visit rooms.

| Time | Activity |
|---|---|
| 0:00 | **Welcome, and "AI writes, you decide."** The 8-week arc, how sessions run, the verification log. One live example of an AI answer that sounds right and is wrong. |
| 0:20 | **What is a researchable problem?** Case study, main question, sub-questions, with two worked examples. |
| 0:45 | **Structures and the doable check.** Pick a structure for your question; then check data, what one row is, what you would measure, and which week teaches the tool. |
| 1:05 | **Hands-on in pairs (breakout rooms).** Draft the project card. Use AI to sharpen it and log what you accepted and rejected. |
| 1:40 | **Sign-off and share-out.** Facilitators check each card against the criteria below. Two or three volunteers read theirs. |
| 1:50 | **What is an API?** Ten minutes: the restaurant analogy (order, kitchen, dish). Preview Session 2. |

<!-- facilitator:start -->
### Lecture plan (slides)

| # | Slide | Notes |
|---|---|---|
| 1 | Title, welcome | Who is here, what the series is, no credit, weekly work builds up |
| 2 | The 8-week arc | One line per week from the README table; Week 1 is today |
| 3 | AI writes, you decide | The four ways AI code goes wrong (silent data loss, invented names, does something else, confident wrong explanations). Show one live example. Then the cycle: describe, read, test, record |
| 4 | How a week works | Learning session, puzzle or coding session, notebook, verification log |
| 5 | What is a case study? | "Social media" is too broad; "How Singapore, Hong Kong and Taiwan users talk about AI chatbots on Reddit" is a case study |
| 6 | One main question, two or three sub-questions | The mental-health example from the guide |
| 7 | Structures | The six templates (predictors, mechanism, comparative, debate, multi-level, problem-cause-intervention). Say they are starting points, not a checklist |
| 8 | A worked example, steps 1 to 3 | The Starbucks comments: a case study (topic, place, period), a main question that goes beyond describing (is talking about the boycott linked to how people talk about Starbucks, and does that depend on country and kind of site?), three sub-questions that move from describe to link to context, and a predictors, consequences, moderators structure. 3 minutes |
| 9 | The same data, a deeper question | Starbucks as a political symbol: a main question that could be wrong, three sub-questions (what changes, how it works, where it holds), a mechanism structure, and three tests of depth. 3 minutes |
| 10 | The doable check | Data, size, measure, method, ethics, scope. Too big versus better. 7 minutes |
| 11 | A worked example, step 4 | The same Starbucks project run through the checks: one row is one comment; a measure for each sub-question, with the keyword flag checked against 100 hand-labelled comments (Week 6); uneven groups (Thailand 1,595 comments, Hong Kong 13) and machine-translated text are flagged. 5 minutes |
| 12 | Use AI to sharpen, not decide | The prompt from the guide. Log accepted and rejected suggestions |
| 13 | Your task now | The card template; what "finalized" means; time (35 min) |
| 14 | What is an API? | Restaurant analogy; parameters, response, JSON. One slide, no code |
| 15 | Next session | Puzzle page, then the notebook. Optional: SerpAPI key. Bring your card |
<!-- facilitator:end -->

### Sign-off criteria ("finalized")

A card is finished when it has:
- a case study (topic, place, period),
- one main question and two or three sub-questions,
- what one row of the data is, and a data source (the fallback corpus counts),
- one thing to measure for each sub-question.

The question may still change. The point is that every student has something specific to build on.

---

## Session 2 (about 2 h): Coding session. How code thinks

Breakout rooms, pairs (or 3s), no lecture. Facilitators visit rooms; the main room stays open for key and account problems.

| Time | Activity |
|---|---|
| 0:00–0:05 | Setup: open the puzzle page and the notebook; pair up; read the stuck protocol. |
| 0:05–0:40 | **Puzzle page, levels 1 to 16.** Predict first, then run. Behind schedule at 0:40? Do level 16 and skip the rest. |
| 0:40–0:55 | **Notebook Steps 2 and 3:** helper cell, the first search from the saved results, the raw response, the table. |
| 0:55–1:15 | **Step 3b (the Colab bridge):** your project row, the first result's title as a path into the response, and the second result's link written with an AI's help. |
| 1:15–1:35 | **Step 4:** change one thing at a time and record what changed. |
| 1:35–1:50 | **Step 6:** ask an AI to explain the helper code and test one claim. |
| 1:50–2:00 | Fill in the verification log. Optional share-out. |

Post a time check in the main chat at each boundary. Step 1 (the key) is optional today; Step 5 (compare three places) and Step 7 (save results) are homework.

### Stuck protocol (printed in the notebook)

Five minutes max: read the last line of the error, re-read the step, ask the partner, ask an AI. Then click **Ask for help** in Zoom or message the facilitators.

---

## Homework (45 minutes or less)

- Finish the project card if sign-off is pending.
- Notebook Step 5: compare Singapore, Hong Kong and Taiwan, then Step 7 to save `week01_results.csv`.
- Run one search on a topic from your own research in two places and add the results to your CSV.

## Hand-off to Week 2

Students leave with a finished project card, a first search saved to CSV, and a verification log. Week 2 builds on the same habits (prompt with context, check output) using a different dataset.
