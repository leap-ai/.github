# Security Policy

## Reporting a vulnerability

Do not open a public GitHub issue for a security vulnerability.

Use [GitHub private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) on the affected repository, or contact `support@mail.tryleap.ai` with:

- The affected repository, endpoint, or package
- Steps to reproduce the issue
- Any relevant impact details

## Handling Leap API keys

- Never commit `LEAP_API_KEY` or any access token to git history, issues, logs, or screenshots.
- Keep API keys strictly on the server or in local environment variables. Never embed keys in browser or mobile client bundles.
- When downloading signed output URLs returned by Leap, do not forward `x-api-key` or `Authorization` headers.
- Failed Leap generations cost `$0`. Always review quotes before paid runs.
