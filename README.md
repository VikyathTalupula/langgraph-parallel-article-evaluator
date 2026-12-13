# Parallel Workflow in LangGraph: AI Article Evaluator

An article is scored by **three LLM evaluators running in parallel**, and their results are combined into a
final verdict.

```
                ┌──▶ evaluate_language  ──┐
START ──────────┼──▶ evaluate_knowledge ──┼──▶ final_evaluation ──▶ END
                └──▶ evaluate_clarity   ──┘
```

## How it works
- **Input:** an essay, *"India in the Age of AI"*.
- **Structured output:** a Pydantic class `EvalClass(feedback: str, score: float)` with
  `llm.with_structured_output(...)`, so every evaluator returns clean, typed feedback and a score from 0 to 10
  instead of free text.
- **State:** `EvalState` holds the article plus feedback and score for each criterion.
- **Parallel branches:** three edges leave `START` at the same time (language, depth of knowledge, clarity).
  LangGraph runs them in parallel and waits for all three before `final_evaluation`.
- **Final node:** combines the three feedbacks into an overall summary and computes the average score.
- Compares models: Groq `gpt-oss-120b` / `gpt-oss-20b` and OpenAI `gpt-4o-mini`.

## Run it
Open `parallel_workflow.ipynb` in Google Colab and run the cells top to bottom.

> **API keys:** the notebook asks for your keys at runtime (`getpass`), so no keys are stored in this repo. Get a free Groq key at <https://console.groq.com>. You'll also need an OpenAI key for the `gpt-4o-mini` cells.

## Tools
LangGraph · LangChain · Groq · OpenAI · Pydantic · Python

## Author
**T S S V Vikyath**
