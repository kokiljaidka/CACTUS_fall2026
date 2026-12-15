# Text analysis: what to do first

You have your texts. Now there are many possible steps (cleaning, tokenizing, stopwords, counting, sentiment) and it is not obvious which comes first. Use this page to decide.

**The one rule to remember: the first steps are the same for everyone, and the cleaning depends on your method.** Removing stopwords helps when you count words. It damages a sentiment score.

## The flowchart

```mermaid
flowchart TD
    A["1. Save the raw file, untouched"] --> B["2. Read 30 texts yourself"]
    B --> C["3. Remove what is not content:<br/>duplicates, boilerplate, automated posts.<br/>Write down how many rows you removed"]
    C --> D{"4. More than one<br/>language or script?"}
    D -- "Yes" --> E["Tag each text, then<br/>analyze each language separately"]
    D -- "No" --> F{"5. What does your<br/>question need?"}
    E --> F
    F -- "Count or compare words" --> G["Tokenize, normalize,<br/>remove stopwords"]
    F -- "Find groups of texts" --> H["Tokenize, normalize,<br/>remove stopwords, then cluster"]
    F -- "Sentiment with a dictionary" --> I["Use the original text.<br/>Do not lowercase or<br/>remove stopwords"]
    F -- "Labels from an AI" --> J["Use the original text,<br/>de-identified"]
    G --> K["6. Check: read examples<br/>next to the output"]
    H --> K
    I --> K
    J --> K
    K --> L["7. Write down every choice<br/>in your log"]
```

## The same steps, in words

### Steps 1 to 4: the same for every project

| Step | What you do | How you check it |
|---|---|---|
| **1. Save the raw file** | Keep one copy exactly as you received it. Work on a copy. (Week 4) | The raw file still has its original row count |
| **2. Read 30 texts** | Read them yourself before you run anything. Note the languages, the junk, and anything that surprises you | You can say what one row is |
| **3. Remove what is not content** | Drop exact duplicates. Remove boilerplate ("subscribe", "sign in"). Flag automated or copy-paste posts so they are not counted as many voices | Row counts before and after, and a reason for every row removed (Week 2) |
| **4. Tag the language or script** | If your texts are in more than one language, tag each text and analyze each language separately | Hand-check 20 tags. Language tools fail most on mixed text |

### Step 5: the cleaning depends on your method

| Your question needs | Tokenize | Lowercase and normalize | Remove stopwords | Why |
|---|---|---|---|---|
| **Counting or comparing words** (top words, distinctive terms) | Yes. Use a segmenter such as jieba if the language has no spaces | Yes, but protect short terms you need, such as "US" and "AI" | Yes. Read the stopword list first: it may delete a word you want | Raw counts are dominated by words like "the" |
| **Finding groups of texts** (clustering) | Yes | Yes | Yes | Otherwise the clusters form around common words and boilerplate |
| **Sentiment with a dictionary** (VADER) | No. Give it the original text | **No** | **No** | VADER reads "not", capital letters and "!". Cleaning removes them and changes the score |
| **Labels from an AI** (Week 6) | No | No | No | The AI needs the full sentence. Remove names, handles and links first |

If you do two of these, **make two versions of the text from the same raw file**: a cleaned one for counting, and the original for sentiment. Do not run sentiment on the cleaned version.

### Steps 6 and 7: the same for every project

| Step | What you do |
|---|---|
| **6. Check** | Read the top 20 words, not the top 5. Read five examples from each cluster before you name it. Read ten texts next to their sentiment scores. Ask what the cleaning deleted that you wanted |
| **7. Write it down** | In your log: each step, in order, the row count after it, and the reason. Someone else should be able to repeat it |

## If you are stuck on where to start

Do steps 1 to 3 today. They do not depend on your method, and they are where most wrong numbers come from.

New words on this page are in the [Glossary](glossary.md#week-5-analyze-text).
