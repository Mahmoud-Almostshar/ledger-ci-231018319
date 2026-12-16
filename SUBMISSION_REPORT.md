# Submission Report

Student ID: **231018319**  
Maintainer ID: **231018319**  
GitHub user: `Mahmoud-Almostshar`  
Repository: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319  
High-value limit: **950** (`500 + 9 × 50`)  
Date: **2026-12-16**

## 1. Configuration summary

| Item | Value |
|---|---|
| Student ID | `231018319` |
| Maintainer ID | `231018319` |
| GitHub username | `Mahmoud-Almostshar` |
| Repository | `ledger-ci-231018319` |
| Visibility | Public |
| Default branch | `main` |
| Required status check | `ledger-ci-gate` |
| High-value threshold | `950` |
| Checkout action | `actions/checkout@v7` |
| Upload action | `actions/upload-artifact@v7` |
| Artifact | `payment-ledger-report` |

## 2. Deliverables checklist

| Requirement | Status | Evidence |
|---|---|---|
| Public GitHub repository | Complete | https://github.com/Mahmoud-Almostshar/ledger-ci-231018319 |
| Dummy CI workflow with first successful run | Complete | [Initial run](https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49803283860/job/153440716729) |
| Active `Protect Main` ruleset | Complete | [Ruleset 29697851](https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/rules/29697851) |
| Report generator script | Complete | `scripts/generate_ledger.sh` (`100755`) |
| Five-phase quality gate | Complete | `scripts/check_ledger.sh` (`100755`) |
| Production CSV fixtures | Complete | `batches/batch1.csv`, `batches/batch2.csv` |
| Deterministic sample fixture and expected output | Complete | `tests/sample_batches/sample.csv`, `tests/expected_output.txt` |
| Full GitHub Actions workflow | Complete | `.github/workflows/ci.yml` |
| Local tests | Complete | Section 8 |
| PR #1 implemented and merged | Complete | https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/pull/1 |
| PR #2 intentional bugs, RED, blocked, fixed, GREEN, merged | Complete | https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/pull/2 |
| `@v7` action versions | Complete | https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/pull/3 |
| Final documentation | Complete | `README.md`, this report |

## 3. Initial dummy CI verification

A minimal workflow was pushed first to register the required check name. It completed successfully before any implementation work.

- Job: `ledger-ci-gate`
- Conclusion: `success`
- Run: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49803283860
- Job URL: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49803283860/job/153440716729

## 4. Branch protection

Ruleset **Protect Main** is active on the default branch.

- Ruleset ID: `29697851`
- URL: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/rules/29697851
- Enforcement: `active`
- Target: `branch`
- Applies to: `~DEFAULT_BRANCH`

Active rules:

- `pull_request` — pull request required, `0` required approving reviews
- `required_status_checks` — `ledger-ci-gate`, strict/up-to-date policy enabled
- `non_fast_forward`
- `bypass_actors` — empty (`current_user_can_bypass: never`)

The final pipeline commit on `main` passed the required check, confirming the protection requirement is satisfiable.

## 5. Pull request history

### PR #1 — implementation

- URL: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/pull/1
- State: merged
- Merge method: normal merge
- Merge commit: `32a85026ab3b35d42ecdcfa242cae40f0ba57c56`
- GREEN job: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49805343937/job/153447865427
- Artifact: `payment-ledger-report`, ID `17004362415`, not expired

An earlier PR #1 head failed only because the two Bash scripts were committed without the executable bit. After `git update-index --chmod=+x`, the rerun passed. The final PR #1 head was GREEN before merge.

### PR #2 — RED → GREEN branch-protection demonstration

- URL: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/pull/2
- State: merged
- Merge method: normal merge
- Merge commit: `6a583fac6d5b7e29222cec03a3441fa19b6a6a8b`
- Commits retained in PR history:
  - `bec85faa108ea6d71e1e070a22677ca497f44ac4` — intentional defects
  - `fdace9e11ae103b20751cf6547b44174e4f3e08e` — fix and TX2006

#### Intentional defects

The RED commit added both required defects:

```bash
CARD_NUMBER=4111-2222-3333-4444
```

and:

```csv
TX9999,travel,INVALID_STATUS,NOT_A_NUM
```

#### Actual RED result

- Check conclusion: `failure`
- Job: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49806202425/job/153450861683
- Log evidence:
  - `scripts/generate_ledger.sh:5:CARD_NUMBER=4111-2222-3333-4444`
  - `FAIL: secret-like pattern detected`
  - `FAIL: batches/batch2.csv:6 invalid STATUS: INVALID_STATUS`
  - `FAIL: batches/batch2.csv:6 invalid AMOUNT: NOT_A_NUM`
  - `RESULT: 3 CHECK(S) FAILED!`

#### Blocked merge

A real merge attempt against the protected branch was rejected by GitHub:

```text
HTTP 405
Repository rule violations found

Required status check "ledger-ci-gate" is failing.
```

#### Fix and GREEN result

The fix removed the leaked fake credential pattern, removed the malformed CSV row, and added:

```csv
TX2006,software,APPROVED,990
```

- Fixed head: `fdace9e11ae103b20751cf6547b44174e4f3e08e`
- Check conclusion: `success`
- Job: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49806516228/job/153451934004
- Artifact: `payment-ledger-report`, ID `17003683714`, size `371` bytes
- Local gate result: `RESULT: ALL CHECKS PASSED!`

The RED commit was not deleted from the PR history. PR #2 was merged normally only after the GREEN check.

### PR #3 — action version alignment

- URL: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/pull/3
- State: merged
- Merge method: normal merge
- Merge commit: `6f9245701cddde1a5bdf7b055e5eb46e8a8cbeee`
- Change: `actions/checkout@v4` → `actions/checkout@v7`, `actions/upload-artifact@v4` → `actions/upload-artifact@v7`
- GREEN job: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49807104959/job/153454008563
- Log resolution confirmed:
  - `actions/checkout@v7` → `3d3c42e5aac5ba805825da76410c181273ba90b1`
  - `actions/upload-artifact@v7` → `cf430e030ddbb5b0abf93d22962f4752f3646cd9`

## 6. Final `main` verification

Final verified pipeline commit before documentation delivery: `6f9245701cddde1a5bdf7b055e5eb46e8a8cbeee`.

| Check | Result |
|---|---|
| Repository visibility | Public |
| Default branch | `main` |
| `ledger-ci-gate` check | `success` |
| Normal PR merges | PR #1, PR #2, PR #3 |
| Branch protection ruleset | Active, no bypass actors |
| Script modes | `100755` for both scripts |
| `TX2006` in `batches/batch2.csv` | Present |
| Fake credential pattern in final files | Absent |
| Job summary report | Present in job log and `$GITHUB_STEP_SUMMARY` |
| Artifact | `payment-ledger-report` |

- Final run: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49807213950
- Final job: https://github.com/Mahmoud-Almostshar/ledger-ci-231018319/actions/runs/49807213950/job/153454388108
- Final artifact ID: `17002654570`
- Final artifact size: `371` bytes
- Final artifact digest: `sha256:6466de235771814c4e54ffb1f687d1ea0ff372a31bdf9c04e81c95a51ce70bd4`
- Expired: `false`

The job log contains the rendered Markdown report, including `- Maintainer ID: 231018319` and `- High-Value Transactions (>950): 3`.

## 7. Final production report

Generated from the final `main` batch files:

```markdown
# Payment Ledger Audit Report
- Maintainer ID: 231018319
- Total Transactions: 11
- Approved Volume: $4215
- Flagged or Declined: 4
- High-Value Transactions (>950): 3

## Breakdown by Category
- electronics: 3 transactions ($1500 approved, 1 issues) [REVIEW]
- food: 3 transactions ($205 approved, 1 issues) [REVIEW]
- software: 3 transactions ($1670 approved, 1 issues) [REVIEW]
- travel: 2 transactions ($840 approved, 1 issues) [REVIEW]
```

## 8. Local test results

The following were executed locally with Git Bash:

- `bash -n scripts/generate_ledger.sh` — passed
- `bash -n scripts/check_ledger.sh` — passed
- `./scripts/check_ledger.sh` — `RESULT: ALL CHECKS PASSED!`
- `diff -u <(./scripts/generate_ledger.sh tests/sample_batches) tests/expected_output.txt` — no differences
- Missing directory input — exit code `1`
- Directory with no CSV files — exit code `1`
- Malformed temporary fixture with `INVALID_STATUS` and `NOT_A_NUM` — gate exit code `1`
- Secret scan over final `batches/` and `scripts/` — no matches
- Git index mode — `100755` for both shell scripts

## 9. Integrity notes

- The branch protection ruleset was never disabled, weakened, or bypassed.
- All PR merges used the normal `merge` method.
- GitHub itself blocked the RED PR merge with HTTP 405 while the required check was failing.
- The RED commit remains in PR #2 history.
- During pre-merge repair of the PR #2 branch, `git push --force-with-lease` was used before the final fix commit; the intentional RED commit was retained and the final GREEN state was independently verified in GitHub Actions.
- No required check result was manually created, altered, or marked successful.
