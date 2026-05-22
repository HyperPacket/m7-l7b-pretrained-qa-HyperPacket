# QA Evaluation Report — Module 7 Week B

## Dataset description

The evaluation set is about 1,000 extractive question–answer pairs from CNN tech and entertainment news. The data comes from a curated slice of [glnmario/news-qa-summarization](https://huggingface.co/datasets/glnmario/news-qa-summarization). Each gold answer is a substring of its context paragraph.

## Model

**distilbert-base-cased-distilled-squad** — [Hugging Face model card](https://huggingface.co/distilbert-base-cased-distilled-squad)

DistilBERT fine-tuned on SQuAD for extractive span QA.

## Aggregate metrics

| Metric | Score |
|--------|-------|
| Exact Match (EM) | 0.34 |
| Token F1 | 0.46 |

F1 is about 12 points higher than EM. That means many predictions share some words with the gold answer but are not an exact match after normalization. The model often gets part of the right span (a name, number, or phrase) while missing extra words, punctuation, or the full quoted span.

## Failure-mode taxonomy

### 1. Wrong entity (distractor in context)

The model picks a different person or title that appears in the same paragraph but does not answer the question.

**Example:** `NEWS_0783_Q5` — Question: *Name of the person who wrote the classic novel?*  
Gold: `J.D. Salinger` | Predicted: `Silverman`

### 2. Truncated span (drops modifiers)

The predicted span is too short. It hits the core token (a number or noun) but drops units or descriptors that are part of the gold answer.

**Example:** `NEWS_0481_Q3` — Question: *which is the age of the player*  
Gold: `34-year-old,` | Predicted: `34`

### 3. Semantically wrong span

The model returns a real substring from the context that fits the question type poorly — wrong film, wrong dollar amount, or an unrelated phrase.

**Example:** `NEWS_0521_Q4` — Question: *The 2008 report lists dozens of jobs paying at least what?*  
Gold: `$80,000 a year.` | Predicted: `sciences`

## Domain judgment

For **customer support documentation** (help articles, FAQs, product guides), I would not ship this model as-is. It has no built-in “no answer” handling, so it will still return some span even when the doc does not contain the answer. Latency on CPU for ~1,000 questions was on the order of 15–20 minutes in our run, which is too slow for live chat unless you add caching or a GPU. Faithfulness also matters: a wrong entity or truncated span could mislead a user who trusts the extracted text as official policy.
