# Agent instructions

This repository demonstrates Redefine.dev's Slack CI-notification app. It has no
application code. Its files are `README.md`, the pytest file `test_example.py`,
and the workflows in `.github/workflows/`. `README.md` holds the demo setup flow.
Do not add application code or dependencies.

## Expected test results

Run `python3 -m pytest`. The demo expects **1 failed, 2 passed**:

- `test_example.py::test_fails` must fail. The demo needs a red run, because that
  failure is the notification the Slack app reports.
- The other tests pass. `test_example.py::test_with_sleep` sleeps 5 seconds, so a
  run takes about 5 seconds.

If `test_example.py::test_fails` passes, the demo is broken. Restore a failing
write in that test, for example a dict written to a text file, which raises the
`TypeError` the demo needs.

Do not turn an intentional failure into a passing test: do not delete the test,
exclude it from every job, mark it `xfail`, or change its write to a string.

## CI

Every workflow triggers on `pull_request`. Read the workflow files in
`.github/workflows/` before you change anything. Their number, names, and job
names can differ from what you remember or from an older run.

A check reports a job, not a test result. A workflow can fail before pytest
starts:

- an action `uses:` ref that does not exist, such as
  `redefinedev/redefine-action@1`; that action repository has tag `v1`, not `1`;
- `pip install redefine --index-url https://redefine.dev/pip`, which returns a
  TLS error;
- a `configure redefine` step with a placeholder body.

A job can also carry `continue-on-error: true`, which keeps the run green while
`pytest .` fails inside it.

Read the failing step in the run log first. If the failing step is not `pytest`,
the test result is unknown; run `python3 -m pytest` locally.

The Redefine integration step needs the repository secret `REDEFINE_AUTH`, which
it reads through `env:` or `with: auth:`. Do not delete that step, and do not
weaken a check, to make CI pass.

## If an instruction here is wrong

If a command in this file fails, or a path it names does not exist, and the working tree is at the commit the instruction was written for, report it.
When your session has the `report_instruction_issue` tool, call it with `instruction_type` `repo_instruction_file`, `source` `AGENTS.md`, and `repo_id` `github.com/kbtest1/slackbotexemplarpublic`; include the file path, the line, the command that failed, and the observed output.
If your session has no such tool, tell the user instead. File one report per wrong instruction. Do not rewrite `AGENTS.md` unless the task asks for it.
