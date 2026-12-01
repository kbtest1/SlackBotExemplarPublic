# Agent instructions

This repository demonstrates Redefine.dev's Slack CI-notification app. It has no
application code: one pytest file, two GitHub Actions workflows, and `README.md`,
which holds the demo setup flow. Do not add application code or dependencies.

## Expected test results

`test_example.py` reports **1 failed, 2 passed**, and that result is correct:

- `test_example.py::test_fails` fails on purpose. `test_example.py:12` writes a
  dict to a text file, which raises `TypeError`. The demo depends on this failure.
- `test_example.py::test_with_sleep` passes after a 5-second sleep, so the suite
  takes about 5 seconds.

Do not turn an intentional failure into a passing test. Do not delete the test,
skip it, mark it `xfail`, or change its write to a string.

## CI

Both workflows trigger on every `pull_request` and both run in full. Neither
cancels or replaces the other, and both jobs are named `test-python`, so a pull
request shows two checks with the same name, one per workflow.

As of 2026-12-01, both workflows fail before pytest starts:

- `.github/workflows/test.yml` (workflow `Test`, Python 3.11) cannot resolve
  `redefinedev/redefine-action@1` at `.github/workflows/test.yml:19`. That
  action repository has tag `v1`, not `1`.
- `.github/workflows/main.yml` (workflow `Test Codebase`, Python 3.10) fails at
  `pip install redefine` on `.github/workflows/main.yml:16`, because
  `https://redefine.dev/pip` returns a TLS error. Its `configure redefine` step
  is still a placeholder; see `.github/workflows/main.yml:23`.

So a red check does not mean a test failed. Run `python3 -m pytest` locally to
confirm the expected `1 failed, 2 passed`.

Both workflows read the repository secret `REDEFINE_AUTH`. Without that secret,
or without a reachable Redefine service, their Redefine steps cannot work. Do not
delete a Redefine step, skip a test, or weaken a check to make CI pass.
