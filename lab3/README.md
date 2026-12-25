# Lab 3 - Terraform Basics and Your First Pipeline

## What this lab does

## Credentials

A real AWS account should use OIDC instead of stored keys, because GitHub gets a short-lived token from AWS for each run, so there is no long-term secret saved in GitHub that can leak or needs to be rotated.

This course uses session credentials because AWS Academy does not allow the IAM changes that OIDC needs; if they leak, the damage is limited because they expire when the lab session ends, they only have LabRole permissions, and the account is a sandbox with a budget limit.
