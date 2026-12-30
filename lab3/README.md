# Lab 3 - Terraform Basics and Your First Pipeline

## What this lab does

## Credentials

A real AWS account should use OIDC instead of stored keys, because GitHub gets a short-lived token from AWS for each run, so there is no long-term secret saved in GitHub that can leak or needs to be rotated.

This course uses session credentials because AWS Academy does not allow the IAM changes that OIDC needs; if they leak, the damage is limited because they expire when the lab session ends, they only have LabRole permissions, and the account is a sandbox with a budget limit.
## Troubleshooting

- **ExpiredToken on a deploy:** the lab session ended. Start a new session, run `scripts/refresh-gha-creds.sh` again, then re-run the job. Nothing in the repository needs to change.

- **"Input required and not supplied: aws-region":** the AWS_REGION variable does not exist. This is not a credential problem. Run the refresh script, or run `gh variable set AWS_REGION --body us-east-1`.

## Terraform version

Terraform v1.10.3

## Experiments

### Experiment 1: Let the credentials die
- Prediction: After the lab session ends, the deploy job will fail because the session credentials in GitHub secrets are expired.
- What I saw: I re-ran lab3-deploy before refreshing the secrets. It failed at the "Configure AWS session credentials" step with an ExpiredToken error. After I ran scripts/refresh-gha-creds.sh and re-ran the job, it passed again.
- Why: Learner Lab session credentials only last for one session. GitHub cannot renew them, so I have to refresh them by hand. With OIDC, GitHub would get new short-lived credentials on every run, so this would not happen.

### Experiment 2: Remove the backend
- Prediction: Without the S3 backend, Terraform will use a local state file on the runner, so it will not know what it already built.
- What I saw: I commented out the backend block and pushed to a branch. The plan showed "1 to add" for the SSM parameter, even though the parameter already existed in AWS. If this was applied, it would fail with ParameterAlreadyExists. I put the backend block back.
- Why: The state file is how Terraform remembers what it built. The GitHub runner is deleted after every run, so a local state file is lost each time. In CI/CD the state must be in a remote place like S3, so every run uses the same state.

### Experiment 3: Give the apply step a pull request
- Prediction: If I change the apply condition to always(), terraform apply will run on a pull request before anyone reviews or merges it.
- What I saw: I changed the apply step to if: always() and opened a PR. The apply step ran on the pull_request event and changed real AWS resources. I closed the PR without merging and changed the condition back.
- Why: The normal flow is plan on the PR, review, merge, then apply on main. With always(), anyone who opens a PR can change real infrastructure without review, and the cloud no longer matches the code on main.

### Experiment 4: Race two applies
- Prediction: With cancel-in-progress set to true, the second run will cancel the first run, maybe in the middle of terraform apply.
- What I saw: I set cancel-in-progress to true and merged two PRs quickly. The first run was cancelled when the second run started. When a run is stopped during apply, the lock file can stay in S3, and the next run fails with "Error acquiring the state lock". With cancel-in-progress set back to false, the second run waited until the first run finished, and both passed.
- Why: The concurrency group stops two deploys from running at the same time, and the S3 lock file stops two runs from writing the state at the same time. Cancelling is fine for tests, but an apply should never be stopped halfway, so deploys should use cancel-in-progress: false.
