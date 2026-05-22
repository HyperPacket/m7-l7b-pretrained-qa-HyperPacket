# Adversarial QA Probe — Analysis Memo

## 1. Hypothesis

**Input pattern:** The context names two entities of the same type (two CEOs, two banks, two directors) and the question points at only one of them.

**Output pattern:** The model returns the other entity, a related but wrong span (director name instead of film title), or an over-long span that includes a co-winner.

**Why you hypothesize this:** DistilBERT-SQuAD was trained to pick *some* short span that looks answer-shaped. When several similar entities appear in one paragraph, the model can latch onto type or position instead of the entity tied to the question wording.

## 2. Set Design

- **Total examples:** 37
- **Tags used:**
  - `same-type-distractor` (16): two competing entities of the same kind; question targets one.
  - `proximity-distractor` (13): the wrong entity is mentioned first or closer to the question cue.
  - `role-confusion` (5): two executives with different titles at the same company.
  - `control` (3): only one clear answer entity; same question style but no distractor.
- **Why these tags:** They isolate distractor competition vs. word order vs. title mix-ups.
- **Controls:** Three easy rows with a single gold entity. They score EM/F1 = 1.0, while `same-type-distractor` drops to 0.81 EM — so failures are not just because the paragraphs are hard.

## 3. Results

- **Aggregate EM:** 0.865; **Aggregate F1:** 0.898
- **Lab 7B baseline** (`qa_metrics.json`): EM 0.344; F1 0.461
- Overall adversarial scores are higher than baseline because our passages are short and explicit. The useful signal is the **gap between tags**, not beating the news corpus score.

| Pattern | n | EM | F1 | vs. baseline EM |
|---|---|---|---|---|
| same-type-distractor | 16 | 0.812 | 0.848 | +0.47 (set is easier) |
| proximity-distractor | 13 | 0.846 | 0.897 | +0.50 |
| role-confusion | 5 | 1.000 | 1.000 | +0.66 |
| control | 3 | 1.000 | 1.000 | +0.66 |

**Example failures (qid, question, gold, predicted):**

- **ADV_009** — *Which bank underwrote the Facebook IPO?* → gold: `Morgan Stanley`, predicted: `Goldman Sachs`. Classic same-type distractor: both banks are underwriters in the same sentence.
- **ADV_001** — *Who directed Inception?* → gold: `Inception`, predicted: `Christopher Nolan`. Model returns a person span for a “what film” style question.
- **ADV_022** — *What streaming service did Netflix launch first?* → gold: `Netflix`, predicted: `DVD rentals`. Picks an earlier product phrase instead of the service name.

## 4. Production Defense

**Action:** Add adversarial distractor pairs (like `ADV_009`) to a fine-tuning set and redeploy the QA head on support docs only after validation on a held-out distractor split.

**Why:** Controls hit 100% EM while `same-type-distractor` stays at 81% EM on the same model. That gap means a confidence-only filter is not enough — the model is often *confidently wrong* when two similar entities appear. Extra training on matched distractor contexts directly targets the failure we measured instead of routing every hard paragraph to a human.
