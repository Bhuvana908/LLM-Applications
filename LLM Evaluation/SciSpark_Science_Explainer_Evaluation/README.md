# SciSpark: Evaluating an AI Science Explainer for Kids

Builds a Gemini-powered science explainer for children aged 8 to 12 and evaluates its answers in two ways: a custom LLM-as-a-Judge rubric and the DeepEval framework.

## Features
- Two personas: **Friendly** explainer and **Academic** educator

The notebook retries automatically when Gemini is busy.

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
| Explainer | `gemini-3.6-flash` |
| Judge | `gemini-3.5-flash-lite` |

## Example
The default question is "Why is the sky blue?" with the Friendly persona. Change `question` and `personality` to try others.

## How to run
1. Upload `SciSpark_Science_Explainer_Evaluation.ipynb` to Google Colab.
2. Add `GEMINI_API_KEY` under **Secrets** and turn on notebook access.
3. Run the cells in order.

A `503 UNAVAILABLE` error means Gemini is busy. Wait and run the cell again.

## Limitations
- Evaluates one question at a time.
- Judge scores can vary and should be checked by a person, especially for factual accuracy.
