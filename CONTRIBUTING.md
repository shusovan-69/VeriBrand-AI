# Contributing to VeriBrand AI

## Reproduce a problem

Use the [local setup](README.md) with sample data. For a rule engine issue, include the approved fact, the draft, the expected finding and the actual result. Use invented examples and remove customer data, credentials and tokens.

For example, try an approved battery limit of 12 hours against a draft promising 24 hours. Also check a draft that correctly states the limit so the rule does not flag both.

## Check a change

From the repository root with the Python environment activated, run

```sh
python -m pip install -r backend/requirements.txt
python -m pytest -q backend/tests/test_rule_engine.py
python -m pytest -q backend/tests
```

For a UI change, start the frontend and backend as described in the README. Check the draft and review flow with separate local accounts.

## Submit a pull request

Keep each change focused. Include the problem, what changed, and the checks you ran. Mention anything you could not test. Add a regression case for bug fixes and a redacted screenshot for visible UI changes.

Keep local environment files, database exports and generated dependencies out of commits.
