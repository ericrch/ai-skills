# Example Input: Test Failure Analysis

## Context
Our authentication test suite is showing 15% flakiness. We see intermittent failures in the token refresh flow tests, but only in CI/CD environments, not locally.

## Test Results
```
FAIL: test_token_refresh_within_ttl
FAIL: test_token_refresh_boundary
PASS: test_token_initialization
```

## Question
Why are these tests failing intermittently in CI but not locally? Should we skip them or fix something?

## Artifacts
- Last 50 test runs (see log-file.txt)
- Test code snippet (see auth-test.js)
- CI environment configuration (see ci-config.yml)
