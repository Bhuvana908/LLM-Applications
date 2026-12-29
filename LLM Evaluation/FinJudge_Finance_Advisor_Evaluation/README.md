# FinJudge: Evaluating an AI Personal Finance Advisor

Builds a finance advisor chatbot with Gemini and checks the quality of its answers using LLM-as-a-Judge.

## Features
- Two personas: **Friendly** advisor and **Academic** consultant
- Manual judge with a 1 to 5 rubric: accuracy, clarity, relevance, analogies, follow-up question, persona consistency
- Automated evaluation with DeepEval (pass threshold 0.7)

## Tech stack
Python, Google Gen AI SDK, DeepEval, Google Colab

| Role | Model |
| --- | --- |
| Advisor | `gemini-3.6-flash` |
| Judge | `gemini-3.5-flash-lite` |

## Sample results
Question: "How should I start investing with a small salary?" (Friendly persona)

| Metric | Score |
| --- | --- |
| Answer Relevancy | 1.00 |
| Accuracy | 1.00 |
| Use of Analogy | 1.00 |
| Follow-up Question | 1.00 |
| Persona Consistency | 1.00 |
| Clarity | Not yet scored (503 error) |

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
