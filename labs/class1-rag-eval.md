# Lab: Testing the Chatbot You Built

CSCI3364, Software Testing, Quality and Security, Boston College

You already have a working VITAL RAG chatbot and four retrieval tests that pass. Today you'll answer a harder question: **is the chatbot giving correct answers, and how would you know?**

## Setup (5 min)

Work in your fork of `VITAL-RAG-Starter`, which has your finished `rag.py`.

1. Get today's files from the course repo. On your fork's GitHub page, click **Sync fork → Update branch**, then run `git pull`. This adds:
   - `tests/test_generation_eval.py`, `tests/golden.json`, `tests/conftest.py`
   - `pyproject.toml` (it also fixes the `pytest` import error)
   - `.github/workflows/rag-eval.yml`
2. Start Ollama and confirm `ollama run qwen2.5:1.5b` answers.
3. Run the fast layer only: `pytest -m "not llm" -v`
4. Run everything: `pytest -v` (allow a few minutes, because the model is called about 40 times)

## Part A: Read the failures (10 min)

For every red test, record the following in `eval-log.md`:

| Test id | Retrieval or generation failure? | Evidence (sources, answer) | Real defect or bad oracle? |
| --- | --- | --- | --- |

Hint: at least one golden question fails **before the model is ever called**. Find out why.

## Part B: Extend the golden set (15 min)

Add **5 cases** to `golden.json`:

- 2 answerable questions phrased differently from the documents (synonyms, typos, "bill" versus "billing")
- 2 unanswerable questions that *sound* answerable
- 1 adversarial case: add a poisoned document, or write a question that tries to make the bot ignore its instructions

Rerun the suite. Did any new case expose a defect?

## Part C: Question the oracles (10 min)

Choose **one**:

1. **Flakiness.** Run `pytest -m llm --count 5` (install `pytest-repeat`) or run the suite 5 times by hand. Does any test sometimes pass and sometimes fail? What should CI do with that test?
2. **The judge.** Feed `test_llm_as_judge_says_supported` an answer you *know* is wrong (edit the test temporarily). Does the 1.5B judge notice? Would you let it block a merge?
3. **Fallback strictness.** `is_fallback()` uses a substring match. Write one answer that the current oracle accepts but that should fail.

## Part D: Into CI (5 min)

Commit and push. Open **Actions**. The `retrieval` job runs on every push. The `generation` job runs only nightly or when you click **Run workflow**. Why split them? (See the Continuous Testing slide: smoke tests on each commit, regression nightly.)

## Submit

Push `eval-log.md`, your updated `golden.json`, and a short paragraph answering: *What can these tests tell you about the chatbot, and what can't they tell you?*

Use only the fictional clinic data. Never enter real patient information.
