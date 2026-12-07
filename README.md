# pulse-ci-runner

This public repository only runs checks. It holds **no company code**: just one workflow file (`.github/workflows/shards.yml`), this README and `SECURITY.md`. The checks themselves (the type check and the test suite) live in a separate private repository, which each job checks out for the length of the job with a read-only token.

Public repositories get free GitHub Actions minutes and up to 20 jobs at a time, so the test suite runs split into up to 20 parts side by side.

## What a run does

1. **start**: checks the inputs and marks the commit "pending" (status `ci/public-runner`) on the private repository.
2. **typecheck** and **test** (one job per shard, up to 20): check out the private repository at the given commit, install packages, and run the checks in **quiet mode**: everything the tests print stays in a file on the job machine and is thrown away with it. The public log shows only counts (passed, failed, skipped, time) and the paths of failed files.
3. **gather**: adds the counts of all shards and posts **one** status on the private commit: success, failure or error, for example "15,234 tests passed, 3 failed in 3 files, 16 shards, typecheck ok, 5m". It links back to the run page here.

## Start a run from the phone (GitHub mobile app)

1. Open this repository in the GitHub app, tap **Actions**, then the workflow **Pulse checks**.
2. Tap **Run workflow** (the three dots or the button at the top).
3. Fill in:
   - **sha**: the full 40-character commit id from the private repository (on the commit page, copy the full id).
   - **mode**: `full` (the whole suite) or `changed` (only tests that depend on files changed since `base`).
   - **base**: only for `changed`, usually `origin/main`.
   - **shards**: 16 is a good default; 20 is the most.
4. Tap **Run**. The result shows up as the `ci/public-runner` check on the commit (and on its pull request) in the private repository.

From the owner's computer the same is `npm run ci:remote` in the private repository (guide there: `docs/team/CI_PUBLIC_RUNNER.md`).

## Revoke the access (any time, takes a minute)

- **Main account** (owner of the private repository): Settings > Developer settings > Personal access tokens > Fine-grained tokens > the token used for `PRIVATE_REPO_TOKEN` > **Delete**. From that moment no run here can read the private code or post a status.
- **This repository**: Settings > Secrets and variables > Actions > `PRIVATE_REPO_TOKEN` > **Remove**.
- To stop everything: Settings > Actions > General > **Disable actions**, or delete this repository.

Rules for this repository: `SECURITY.md`.
