# Glossary

The words we use in CACTUS, in plain language. Terms are grouped by the week that introduces them. If a word in a session is new to you, look here first.

## Weeks 1 to 4: the foundations

These four weeks share most of their words, so they are in one list, grouped by topic.

### Working in a notebook

- **Colab / notebook:** Google Colab is a free website where you write and run Python in a notebook. A notebook is a page made of cells, and nothing needs installing.
- **Cell:** one box in a notebook. A code cell runs Python, and a text cell holds notes. Run cells one at a time, from the top.
- **Runtime:** the computer that runs your notebook. If it restarts, it forgets everything, so you run the cells again from the top.
- **Output:** what a cell prints when it runs. Predict it before you run the cell, then compare.
- **Error message:** what Python prints when a line fails. Read the last line first: it names the problem.

### Python basics

- **Variable:** a name for a value, so you can use it again. `country = "sg"`.
- **String:** a piece of text in quotes, such as `"hello"`.
- **List:** several values in order, in square brackets. `["sg", "my", "id"]`.
- **Dictionary:** values stored under names (keys), in curly brackets. `{"country": "sg", "lang": "en"}`.
- **Nested:** a list or dictionary inside another one. You reach one value by writing the path to it, such as `results["organic_results"][0]["title"]`.
- **Function:** a named piece of code that does one job. You call it by name and give it inputs.
- **Parameter:** an input to a function, such as the query, country and language of a search.
- **Loop:** code that repeats the same steps for each item in a list.
- **Library / import:** code that other people wrote, such as pandas. `import` loads it into your notebook.

### Getting data from the web

- **API:** a way for your code to ask a website for data and get a structured answer back, without clicking through pages.
- **API key:** your personal password for an API. Keep it in Colab Secrets, and never put it in a cell, a chat or a repository.
- **Request / response:** what your code sends to an API, and what comes back.
- **JSON:** the format most APIs answer in. In Python it reads as nested dictionaries and lists.
- **Quota / rate limit:** how many requests you are allowed, in total or per minute. Your code pauses between requests so it stays under the limit.
- **Pagination / page size:** results come in pages of a fixed size, so you ask for one page after another to get them all.
- **Export:** a file of data that a platform or tool gives you to download.

### Tables and cleaning

- **Table / data frame:** data in rows and columns. In pandas, the Python library for tables, a table is called a data frame.
- **Row / column:** a row is one case, such as one comment. A column is one thing you know about every case. Always be able to say what one row is.
- **CSV:** a plain text file that holds a table, with commas between the columns.
- **Type:** the kind of value in a column: number, text or date. A number stored as text cannot be averaged.
- **Missing value:** an empty cell. Decide what to do with missing values, and say what you did.
- **Duplicate:** the same row more than once. Counting it twice inflates your numbers.
- **Parse:** turn text into something structured, such as the text "5 Oct 2024" into a date, or raw JSON into a table.
- **Group by:** split a table into groups (by country, say) and compute a number for each group.
- **Row count:** how many rows a table has (`len()`). Check it before and after every cleaning step, and explain each row you lost.

### Working with AI

- **Prompt:** what you type to an AI assistant. A good prompt gives context: the column names, a few sample rows, and the output you want.
- **Verify:** check that code does what you meant. Three checks: row counts before and after, a hand count of a few rows, and a second method that should give the same answer.
- **Verification log:** your short record of what the AI suggested, what you checked, and what you kept or changed.
- **Silent error:** code that runs without any error message and still gives a wrong answer. These are the mistakes to hunt for.
- **Bug:** a mistake in code.

### Statistics

- **Descriptive statistics:** numbers that summarize data, such as the mean, the median and the spread.
- **Mean / median:** the mean is the average. The median is the middle value, and a few extreme values move it less.
- **Estimate:** the number your data gives you for something you cannot see directly, such as the true size of an effect.
- **Effect:** how much an outcome changes when something else changes.
- **Regression / coefficient:** a regression is a model of how an outcome changes with one or more predictors. A coefficient is its estimate of the change for one predictor.
- **Uncertainty / confidence interval:** how much an estimate would move if you ran the study again. A confidence interval is a range that expresses this variation. It is not the probability that the effect is real.
- **Sample size / noise:** a small sample gives a noisy estimate: run the study again and the number jumps around.
- **Confounder:** a third thing that affects both the cause and the outcome. Ignore it and your estimate is biased.
- **Naive / adjusted estimate:** the estimate before and after you account for a confounder.
- **Experiment / observational data:** in an experiment, people are assigned to groups at random, which avoids confounders. Observational data, such as a survey or social media posts, has no such protection.
- **Simulated data / known answer:** data you make up with an effect you chose. Run your code on it: if it cannot recover the answer you planted, do not trust it on real data.
- **Random seed:** a number that makes random results repeat exactly, so someone else gets the same numbers.

### Collecting data responsibly

- **Raw data:** the data exactly as you received it. Save it untouched before you change anything.
- **Terms of service:** a platform's rules about what you may collect, store and share.
- **Consent / ethics approval:** permission from the people in your data, and from your institution, for what you plan to do.
- **Anonymize / pseudonymize:** remove what identifies people. Pseudonymizing replaces a username with an ID that means nothing outside your project.
- **Re-identification:** working out who someone is from a combination of details, even with the names removed.
- **Data card:** a short record of your data: what it is, when and how it was collected, with which query, and which terms and ethics apply.
- **Silent loss:** rows that disappear between collecting, saving and parsing with no error. Compare the three counts to catch it.

### Sharing your work

- **GitHub / repository:** GitHub is a website that stores code and its history. A repository is one project's folder there.
- **Public / private:** who can see a repository. Check for keys and personal data before you make anything public.

## Week 5: Analyze text

### The basics

- **Corpus:** your collection of texts, such as all the posts or articles you are analyzing.
- **Token:** the unit you count, such as a word, a character or a piece of a word.
- **Tokenize / tokenizer:** to split text into tokens, and the tool that does it. "I love AI" becomes `["I", "love", "AI"]`. It sounds trivial, but the rule you pick changes every number afterward. Splitting on spaces keeps "isn't" as one token, while jieba cuts it into `isn`, `'`, `t`. Chinese has no spaces, so you need a tool like jieba to find word boundaries.
- **Subword:** a piece of a word ("un" + "happy"). It is the kind of token large language models use.

### Cleaning

- **Normalize:** make different spellings of the same thing identical, so they are counted together. Lowercasing is the simplest case: "The", "the" and "THE" become one word. For Arabic and Urdu it also means unifying letter variants, so two different keyboard characters for the same letter do not split one word into two counts. The risk is merging things you wanted kept apart, like "US" (the country) and "us" (the pronoun).
- **Lowercase:** a kind of normalizing that makes every letter small.
- **Stopwords:** very common little words ("the", "in", "of", "and") that tell you about the language, not your topic. Removing them is a choice, and it can delete a word you wanted ("us").
- **Raw counts:** counts before any cleaning. They are dominated by stopwords.
- **Boilerplate:** repeated page furniture that is not content, like "Subscribe", "sign in" and "newsletter".
- **Stemming / lemmatizing:** cutting words down to a base form so "running" and "runs" count as "run". We mentioned this for Indonesian with Sastrawi. Stemming chops endings crudely, and lemmatizing uses the dictionary form.

### Counting and comparing

- **Distinctive terms:** words that tell groups apart, as opposed to words that are just common. "the" appears everywhere, while "tutor" is rarer but separates group A from group B.
- **Share in group:** a word's count divided by all words in that group, which makes groups of different sizes comparable.
- **TF-IDF and log ratio:** two weighting methods that score how distinctive a word is, so you do not compare shares by hand. Both still depend on your earlier cleaning choices.
- **N-gram / bigram:** a sequence of n tokens in a row, such as "artificial intelligence" as a two-word unit. We mentioned it for multiword terms like "الذكاء الاصطناعي".

### Sentiment

- **Dictionary sentiment:** each word has a score (great = +3, bad = −2), and you add up the scores in a text.
- **Negation:** words like "not" that flip the meaning of the next word. A plain dictionary misses this ("not good" scores positive), so tools add rules.
- **VADER:** a ready-made English sentiment dictionary built for social media. It handles negation, capitals and "!".
- **Compound score:** VADER's single overall score from −1 (very negative) to +1 (very positive).

### Clustering

- **Clustering:** an algorithm that groups texts that use similar words, without being told the groups in advance.
- **Cluster:** one of those groups.
- **Top words (of a cluster):** the most characteristic words of that group. They are a summary, not evidence, so read examples before naming it.
- **Coherent / too mixed:** whether a cluster's examples share one topic (coherent), or are unrelated (too mixed, do not name it).
