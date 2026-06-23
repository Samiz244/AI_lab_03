# TakeMeter — NBA Discourse Classifier

**Submitted by:** Samuel Alemu

## About this Project

TakeMeter is a fine-tuned text classification model designed to evaluate different types of discourse in NBA communities. The goal was to distinguish between evidence-based basketball analysis, unsupported hot takes, and emotional reactions.

This project explores an important challenge in online communities: the difference between thoughtful discussion and opinion-driven commentary. While these distinctions seem obvious to human readers, teaching a machine learning model to recognize them consistently is significantly more difficult.

The project compares a fine-tuned DistilBERT model against a zero-shot large language model baseline using Groq's Llama 3.3 70B model.

---

# Community Choice

I selected NBA discussion communities because they contain a wide range of discourse styles, including detailed basketball analysis, emotional reactions to games, and strong opinions about players, coaches, and trades.

This makes NBA discussions a strong environment for studying classification boundaries between different types of takes.

---

# Label Taxonomy

## Analysis

A post that supports its claim with evidence, statistics, comparisons, basketball strategy, or clear reasoning.

### Examples

- "The Celtics have the best defense because they switch effectively and rank near the top in opponent field goal percentage."
- "Jokic impacts winning more than most stars because of his efficiency, rebounding, and playmaking."

---

## Hot Take

A strong opinion expressed with little or no meaningful supporting evidence.

### Examples

- "LeBron is the most overrated player ever."
- "The Lakers are guaranteed to win the championship."

---

## Reaction

An emotional or immediate response to an event rather than an argument.

### Examples

- "WHAT A SHOT!"
- "I can't believe they traded him."

---

# Data Collection

## Source

The dataset consists of 200 NBA discussion examples inspired by Reddit-style NBA conversations. AI-assisted generation was used to create an initial dataset based on the label taxonomy. Examples were reviewed and labeled according to the definitions established in `planning.md`.

## Labeling Process

Examples were labeled using the taxonomy defined in `planning.md`.

Decision rules:

- Specific evidence, statistics, comparisons, or basketball reasoning → Analysis
- Strong opinion with weak or vague support → Hot Take
- Primarily emotional response → Reaction

## Label Distribution

| Label | Count |
|---------|---------|
| Analysis | 70 |
| Hot Take | 70 |
| Reaction | 60 |
| Total | 200 |

---

# Difficult-to-Label Examples

## Example 1

> "The Lakers are cooked. Their defense has been terrible all season."

Possible labels:

- Analysis
- Hot Take

Final label:

- Hot Take

Reason:

The support is vague and does not provide specific evidence.

---

## Example 2

> "Giannis has 1 playoff series win over the last 5 years. This trade will be a disaster for Miami."

Possible labels:

- Analysis
- Hot Take

Final label:

- Hot Take

Reason:

Although a statistic is included, the conclusion is much stronger than the evidence supports.

---

## Example 3

> "I genuinely cannot watch this team right now. Worst decision in franchise history."

Possible labels:

- Hot Take
- Reaction

Final label:

- Reaction

Reason:

The primary purpose is emotional frustration rather than argumentation.

---

# Fine-Tuning Approach

## Base Model

`distilbert-base-uncased`

## Training Environment

Google Colab (T4 GPU)

## Libraries

- Transformers
- Datasets
- Scikit-learn

## Training Configuration

- Epochs: 3
- Learning Rate: 2e-5
- Batch Size: 16

These were the default notebook settings and provided a simple baseline for fine-tuning.

---

# Baseline Model

## Model

Groq Llama 3.3 70B Versatile

## Prompt Strategy

The model received:

- Community description
- Label definitions
- Example posts
- Decision rules

The model was instructed to output only:

- Analysis
- Hot Take
- Reaction

### Prompt Used

```text
You are classifying NBA discussion posts and comments.

Assign each post to exactly one of these labels:

Analysis: A post that supports its claim with specific evidence, statistics, comparisons, basketball strategy, or clear basketball reasoning.

Hot Take: A strong opinion expressed with little or no meaningful supporting evidence.

Reaction: An emotional or immediate response to an event rather than an argument.

Decision rules:
- If the post includes specific evidence, statistics, comparisons, or clear basketball reasoning, label it Analysis.
- If the post gives only vague support, label it Hot Take.
- If the main purpose is emotion, excitement, disbelief, or frustration, label it Reaction.

Respond with ONLY one label name exactly as written:
Analysis
Hot Take
Reaction
```

---

# Evaluation Report

## Overall Accuracy

| Model | Accuracy |
|---------|---------|
| Groq Zero-Shot Baseline | 0.800 |
| Fine-Tuned DistilBERT | 0.300 |

Fine-tuning underperformed the baseline by 50 percentage points.

---

## Baseline Per-Class Metrics

```text
              precision    recall  f1-score   support

    Analysis       0.65      1.00      0.79        11
    Hot Take       1.00      0.70      0.82        10
    Reaction       1.00      0.67      0.80         9

    accuracy                           0.80        30
   macro avg       0.88      0.79      0.80        30
weighted avg       0.87      0.80      0.80        30
```

---

## Fine-Tuned DistilBERT Per-Class Metrics

```text
              precision    recall  f1-score   support

    Analysis       0.25      0.27      0.26        11
    Hot Take       0.33      0.50      0.40        10
    Reaction       0.33      0.11      0.17         9

    accuracy                           0.30        30
   macro avg       0.31      0.29      0.28        30
weighted avg       0.30      0.30      0.28        30
```

---

## Confusion Matrix
![Confusion Matrix](confusion_matrix.png)
The confusion matrix image is included in this repository as `confusion_matrix.png`.

| True \ Predicted | Analysis | Hot Take | Reaction |
|-----------------|----------|----------|----------|
| Analysis | 3 | 7 | 1 |
| Hot Take | 4 | 5 | 1 |
| Reaction | 5 | 3 | 1 |

---

## Wrong Prediction Analysis

### Failure #1

**Text:**  
"It is not out of the realm of possibility that Sengun wins Finals MVP this season. In fact I'd put money on it — I bet the odds are juicy."

**True Label:** Hot Take  
**Predicted Label:** Reaction  
**Confidence:** 0.34

The model likely interpreted speculative language as emotional commentary rather than recognizing it as a strong unsupported opinion.

---

### Failure #2

**Text:**  
"Bucks W/O Giannis last year: 15-31 for a sub 30 win pace. Heat W/O Herro: 29-20 for a near 50 win pace."

**True Label:** Analysis  
**Predicted Label:** Hot Take  
**Confidence:** 0.34

This post contains clear statistical evidence, but the model failed to recognize it as evidence-based reasoning.

---

### Failure #3

**Text:**  
"Anthony Edwards says that Michael Jordan was the only player with real skill back in the day."

**True Label:** Hot Take  
**Predicted Label:** Analysis  
**Confidence:** 0.34

The model appears to associate basketball discussion with Analysis, even when the statement is largely opinion-based.

---

# Sample Classifications

| Post (Truncated) | Predicted Label | Confidence |
|----------|----------|----------|
| It is not out of the realm of possibility that Sengun wins Finals MVP this season... | Analysis | 0.36 |
| Anthony Edwards says that Michael Jordan was the only player with real skill back in the day. | Analysis | 0.36 |
| Hearing Tyrese joke about wanting one too is not going to help the Clippers' case... | Hot Take | 0.36 |
| I hope the kid never finds this subreddit and keeps living his fun life without toxicity. | Analysis | 0.35 |
| The Heat are sending unprotected first-rounders in 2031 and 2033 along with No. 13... | Analysis | 0.38 |

## Example Correct Prediction

One correct prediction involved a post containing multiple statistics, comparisons, and basketball reasoning. The model correctly classified it as **Analysis** because the text included evidence-based arguments rather than emotional reactions or unsupported opinions.

## Example Incorrect Prediction

> "It is not out of the realm of possibility that Sengun wins Finals MVP this season. In fact I'd put money on it — I bet the odds are juicy."

**True Label:** Hot Take  
**Predicted Label:** Reaction  
**Confidence:** 0.34

Although the statement sounds somewhat analytical, it is fundamentally a speculative opinion without supporting evidence. According to the project taxonomy, it should be classified as a Hot Take.

---

# Reflection: What the Model Learned vs. What I Intended

My goal was for the model to learn the distinction between evidence-based reasoning, unsupported opinions, and emotional reactions.

However, the confusion matrix shows substantial confusion across all three labels. While the Groq baseline achieved 80% accuracy, the fine-tuned DistilBERT model achieved only 30% accuracy.

This suggests that the small dataset size and synthetic nature of many examples limited the model's ability to learn robust decision boundaries. Rather than learning the quality of reasoning, the model often relied on superficial language patterns and struggled to generalize to unseen examples.

This demonstrates the difference between the intended label boundary and the boundary actually learned by the model.

---

# Spec Reflection

## How the Spec Helped

The requirement to define a label taxonomy before training helped establish clear decision boundaries and made annotation more consistent.

## How My Implementation Diverged

The project originally emphasized collecting real community discourse. I used AI-assisted example generation to accelerate dataset creation, which likely made the classification task cleaner and less representative of real-world NBA discussions.

---

# AI Usage

## Example 1 — Dataset Generation

I used Claude to generate an initial set of NBA-style discussion examples using my label definitions. I reviewed the generated examples and verified that they matched the taxonomy before training.

## Example 2 — Label Stress Testing

I used AI assistance to generate edge-case examples that sat between Analysis and Hot Take. These examples helped refine my labeling rules and clarify decision boundaries.

---

# Demo Video

https://www.loom.com/share/e2642f19dd7c4b59b4420eb8118f6d20

### Demo Requirements Covered

- 3–5 posts classified by the fine-tuned model
- One correct prediction explained
- One incorrect prediction analyzed
- Evaluation report walkthrough

---

# Repository Contents

- `planning.md`
- `README.md`
- `nba_classification_dataset.csv`
- `evaluation_results.json`
- `confusion_matrix.png`
- Demo video link