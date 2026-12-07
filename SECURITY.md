# Security rules

Everything in a public repository's Actions tab (logs and uploaded files) can be read by anyone. These rules keep the private code and its test data out of it.

## The workflow

- **Started by hand only** (`workflow_dispatch`). No `push`, `pull_request`, `pull_request_target`, `schedule` or other trigger. Only people with write access to this repository can start it; a fork or a stranger's pull request cannot.
- **Read-only token for this repository**: `permissions: contents: read`. Settings > Actions > General > Workflow permissions: **Read repository contents and packages permissions**, and "Allow GitHub Actions to create and approve pull requests" **off**.
- **Forks**: Settings > Actions > General > "Approval for running fork pull request workflows from contributors": **Require approval for all outside collaborators**. (No workflow here runs on pull requests anyway; this is a second lock.)
- **Quiet mode on every check** (`--quiet` and `PULSE_CI_QUIET=1`): the log shows counts and file paths only. File paths are printed only if they contain nothing but letters, digits and `/ . _ - [ ]`.
- **Uploads**: only `results/*.json`, the count files (about 1 KB each, kept 1 day).
- **No step prints an environment variable, a token or an input value**; inputs reach the scripts only through `env:` and are checked in the first job (commit id: 40 hex characters; shards: 1 to 20; base: a plain branch or commit name).
- **Never re-run a job with debug logging** and never add the `ACTIONS_STEP_DEBUG` or `ACTIONS_RUNNER_DEBUG` secret or variable: debug logs print far more than the steps do.
- Each checkout uses `persist-credentials: false`, so the token is not left in the job's git settings while the tests run.
- Actions are used at their major version (`@v4`) like the private repository's own workflows. Pinning each to a full commit id is a further step if wanted.

## The secret

- Name: **`PRIVATE_REPO_TOKEN`** (Settings > Secrets and variables > Actions > Repository secrets). It is the only secret.
- What it is: a **fine-grained personal access token of the main account** (the owner of the private repository), with:
  - Resource owner: the owner of the private repository; Repository access: **only that one repository**.
  - Permissions: **Contents: Read-only** and **Commit statuses: Read and write**. Nothing else (Metadata: Read-only is added by GitHub automatically).
  - **Expiry: 90 days.** Make a new one before it ends and replace the secret; then delete the old token.
- Paste it only into the secret field on GitHub. Never into chat, an issue, a file or a commit.
- GitHub hides secret values in logs, and the workflow never prints it; if it ever shows anywhere, delete the token at once (README: "Revoke the access").

## If something leaks

Delete the token on the main account first (it cuts all access at once), then remove the secret here, then delete the run's logs (the run page > the three dots > Delete all logs).
