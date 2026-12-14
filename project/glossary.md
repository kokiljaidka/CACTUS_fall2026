# Glossary

The words we use in CACTUS, in plain language. Terms are grouped by the week that introduces them. If a word in a session is new to you, look here first.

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
