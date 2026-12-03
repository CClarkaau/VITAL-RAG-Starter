# Lab: Who Tests the Tests? Mutation Testing with mutmut

CSCI3364, Software Testing, Quality and Security, Boston College

Your four retrieval tests pass and probably cover (almost) every line and branch of `rag.py`. Today you'll find out how much of that code they actually **check**.

## Setup (5 min)

> **Windows users:** mutmut needs `fork()`, so run it inside **WSL**. macOS and Linux work directly.

```bash
cd VITAL-RAG-Starter
source .venv/bin/activate
pip install mutmut pytest-cov
```

Make sure your fork is up to date (**Sync fork → Update branch**, then `git pull`). The course repo's `pyproject.toml` already has the settings mutmut needs:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]          # keeps pytest out of mutmut's mutants/ folder

[tool.mutmut]
source_paths = ["rag.py"]
also_copy = ["knowledge_base/"]   # rag.py reads these files at run time
pytest_add_cli_args = ["--ignore=tests/test_generation_eval.py"]   # skip the Class 1 LLM evals
```

`mutants/` is already in `.gitignore`.

**Your tests must all pass before mutmut will run.** If one fails, fix it first: mutmut needs a green suite to compare against. (The Class 1 eval suite is excluded from mutation runs, because it calls the model and has an intentional failure.)

## Step 1: Coverage first (3 min)

```bash
pytest -q --cov=rag --cov-branch --cov-report=term-missing
```

Write down the coverage number. Remember it.

## Step 2: Run mutmut (5 min)

```bash
mutmut run          # creates mutants/, then tests about 50 modified copies of rag.py
mutmut results      # lists the survivors
mutmut show <name>  # shows the diff for one mutant
mutmut browse       # interactive view; press r to re-test a mutant
```

**Mutation score = killed / total.** Record yours.

## Step 3: Classify every survivor (15 min)

| Mutant | What changed | Why did no test notice? | Kill it, or is it equivalent? |
| --- | --- | --- | --- |

An **equivalent mutant** changes the code but not its behavior, for example `"utf-8"` changed to `"UTF-8"`. No test can kill it. Be careful, though: some mutants are equivalent only *on your machine*.

## Step 4: Kill them (15 min)

Write new tests in `tests/test_retrieval_mutants.py`. Above each test, add a comment naming the mutant it kills. Rerun `mutmut run` after every few tests.

Useful moves:
- **A tiny toy corpus** (`documents=[("a.txt", "..."), ...]`) lets you control exactly what should rank first.
- **Boundary values** for `k`: 0, 1, 2.
- **Assert the whole output** when the format is the specification, for example the exact `build_context` string.

## Submit

Your before and after mutation scores, the survivor table, and one paragraph answering: *Your tests had high coverage. What was coverage not telling you?*

## Going further: your Assignment 3 PHPUnit tests

PHP has its own mutation tool, **Infection** (`composer require --dev infection/infection`). It needs a coverage driver such as Xdebug or PCOV. Try it on the unit your team tested in Assignment 3, and compare its MSI to your coverage number.
