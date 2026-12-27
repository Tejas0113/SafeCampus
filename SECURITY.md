# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in **SafeCampus**, please report it responsibly instead of opening a public issue.

1. Use **GitHub Security Advisories** ("Report a vulnerability" in the **Security** tab) on this repository, or reach out privately via [LinkedIn](https://www.linkedin.com/in/tejas-namde-976036268/).
2. Include a clear description, reproduction steps, and potential impact.
3. Expect an acknowledgment within **48 hours** and a remediation timeline after triage.

## Scope & Best Practices

- Never commit `.env` files, API keys, database URLs, or personal user data.
- Keep dependencies updated (`npm audit` / Dependabot).
- Report authentication, injection, SSRF, XSS, or secret-exposure findings immediately.
