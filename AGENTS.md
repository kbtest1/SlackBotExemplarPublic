# Agent instructions

This repository demonstrates Redefine.dev's Slack CI-notification app. It has no
application code. Its files are `README.md`, the pytest file `test_example.py`,
and the workflows in `.github/workflows/`. `README.md` holds the demo setup flow.
Do not add application code or dependencies.

## Expected test results

Read `test_example.py` before you judge a test run. This repository demonstrates a
CI failure, so a red check can be the product: `test_fails` is the test the demo
is built around.

- A failure in any other test is a real regression. Fix it.
- A failure in `test_fails` is the demo. Leave it as it is.
- If `test_fails` passes, the demo has no red check to report. Say so; do not add
  one by hand.

`test_with_sleep` waits 5 seconds, so a run takes about that long.

Never edit `test_example.py`, skip a test, exclude it from every job, or mark it
`xfail`, to turn a red check green.

## CI

Every workflow triggers on `pull_request`. Read the workflow files in
`.github/workflows/` before you change anything. Their number, names, and job
names can differ from what you remember or from an older run.

A check reports a job, not a test result. The demo failure makes a check red, not
necessarily the whole run: a job with `continue-on-error: true` fails while the
run stays green.

In the older two-workflow layout, where `.github/workflows/main.yml` exists or
`test.yml` still pins `redefinedev/redefine-action@1`, a workflow can also fail
before pytest starts:

- an action `uses:` ref that does not exist, such as
  `redefinedev/redefine-action@1`; that action repository has tag `v1`, not `1`;
- `pip install redefine --index-url https://redefine.dev/pip`, which returns a
  TLS error;
- a `configure redefine` step with a placeholder body.

Those steps are gone once `main.yml` is gone and the action is pinned by commit
SHA. Read the workflow files to see which layout is in place.

Read the failing step in the run log first. If the failing step is not `pytest`,
the test result is unknown; run `python3 -m pytest` locally.

The Redefine integration step needs the repository secret `REDEFINE_AUTH`, which
it reads through `env:` or `with: auth:`. Do not delete that step, and do not
weaken a check, to make CI pass.

## If an instruction here is wrong

If a command in this file fails, or a path it names does not exist, and the working tree is at the commit the instruction was written for, report it.
When your session has the `report_instruction_issue` tool, call it with `instruction_type` `repo_instruction_file`, `source` `AGENTS.md`, and `repo_id` `github.com/kbtest1/slackbotexemplarpublic`; include the file path, the line, the command that failed, and the observed output.
If your session has no such tool, tell the user instead. File one report per wrong instruction. Do not rewrite `AGENTS.md` unless the task asks for it.
