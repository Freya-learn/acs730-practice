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

### Experiment 1: (name)
- Prediction:
- What I saw:
- Why:

### Experiment 2: (name)
- Prediction:
- What I saw:
- Why:
