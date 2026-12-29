# SciSpark: Evaluating an AI Science Explainer for Kids

Builds a Gemini-powered science explainer for children aged 8 to 12 and evaluates its answers using LLM-as-a-Judge.

## Features
- Two personas: **Friendly** explainer and **Academic** educator
- Manual judge with a 1 to 5 rubric
- Six DeepEval metrics: answer relevancy, accuracy, clarity, use of analogy, follow-up question, persona consistency (pass threshold 0.7)
- Automatic retries when Gemini is busy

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
