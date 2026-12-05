# Security Policy

## Supported Versions

Ninja Duel is currently distributed from the repository's default branch. Only the latest deployed version is supported with security fixes.

| Version/source | Supported |
| --- | --- |
| Latest `main` branch | Yes |
| Older commits or local builds | No |

## Reporting a Vulnerability

Please do not report security vulnerabilities in a public issue or pull request.

Report a vulnerability privately by:

1. Opening the repository's **Security** tab.
2. Selecting **Advisories** and choosing **Report a vulnerability**, if private vulnerability reporting is enabled.
3. If private reporting is unavailable, contact [DeveloperPuneet](https://github.com/DeveloperPuneet) through GitHub and ask for a private reporting channel.

Include:

- affected file, URL, or feature
- impact and reproduction steps
- proof of concept, if safe to provide
- suggested fix, if known

Please remove secrets and personal data from reports and proof-of-concept files.

## Response Expectations

The maintainer will acknowledge a good-faith report when possible and coordinate a fix before public disclosure. Response times may vary because this is a community project. We ask reporters not to exploit, modify, or delete unrelated data and not to perform testing that disrupts users.

## Security Scope

Relevant areas include browser storage handling, service-worker caching, cross-site content, PWA configuration, third-party assets, and supply-chain changes.

The game is local-first and does not intentionally transmit match data or AI learning data to a server.
