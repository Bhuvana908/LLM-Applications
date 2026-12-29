# FinJudge: Evaluating an AI Personal Finance Advisor

Builds a finance advisor chatbot with Gemini and evaluates its answers in two ways: a custom LLM-as-a-Judge rubric and the DeepEval framework.

## Features
- Two personas: **Friendly** advisor and **Academic** consultant

## Evaluation methods

### 1. Manual LLM-as-a-Judge
A custom prompt asks Gemini to score the answer from 1 to 5 on accuracy, clarity, relevance, analogies, follow-up question and persona consistency.

### 2. DeepEval
Six metrics scored from 0 to 1, with a pass threshold of 0.7:
- `AnswerRelevancyMetric` for answer relevancy
- `GEval` custom metrics for accuracy, clarity, use of analogy, follow-up question and persona consistency

DeepEval also uses an LLM as the judge, here through `GeminiModel`.

## Tech stack
Python, Google Gen AI SDK, DeepEval, Google Colab

| Role | Model |
| --- | --- |
| Advisor | `gemini-3.6-flash` |
| Judge | `gemini-3.5-flash-lite` |

## Sample DeepEval results
Question: "How should I start investing with a small salary?" (Friendly persona)

| Metric | Score |
| --- | --- |
| Answer Relevancy | 1.00 |
| Accuracy | 1.00 |
| Use of Analogy | 1.00 |
| Follow-up Question | 1.00 |
| Persona Consistency | 1.00 |
| Clarity | 1.00 |

## How to run
1. Upload `FinJudge_Finance_Advisor_Evaluation.ipynb` to Google Colab.
2. Add `GEMINI_API_KEY` under **Secrets** and turn on notebook access.
3. Run the cells in order.

A `503 UNAVAILABLE` error means Gemini is busy. Wait and run the cell again.

## Limitations
- One test question and only the Friendly persona were evaluated.
- LLM judges can miss problems: the answer called index funds and ETFs "low-risk", yet Accuracy scored 1.00.
- The advice mentions US products such as the 401(k).
- This is a learning project, not financial advice.
