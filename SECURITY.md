# Security Policy

We at [Mozilla AI](https://www.mozilla.ai/) take the security of our projects seriously, and we appreciate your efforts to disclose vulnerabilities responsibly.

This policy applies to every repository in the [mozilla-ai](https://github.com/mozilla-ai) organization that doesn't have its own `SECURITY.md`. If a repository has one, follow that one instead.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions or pull requests.**

Report it privately in one of these ways:

- **GitHub (preferred):** open the repository's **Security** tab and click **Report a vulnerability**. This opens a private security advisory that only you and the maintainers can see.
- **Email:** [security@mozilla.ai](mailto:security@mozilla.ai).

Please include:

1. **Repository and version:** which repository is affected (for example `mozilla-ai/any-llm`), and which versions or commits.
2. **Description:** a clear and concise description of the vulnerability.
3. **Steps to reproduce:** detailed steps, including any code, configuration or environment details needed.
4. **Impact:** what an attacker could do with it, for example access data, run code or escalate privileges.
5. **Proof of concept (optional but recommended):** code or a demonstration that helps us verify the issue. If it lives in a repository, keep it private; we can arrange access for specific Mozilla AI employees.
6. **Contact details (optional):** your name or handle, if you'd like to be credited.

Test only against your own installations. Do not run scans or send exploit traffic against any infrastructure operated by Mozilla AI.

## Supported versions

Unless a repository says otherwise, only the latest release, or the default branch for projects without releases, receives security fixes. Please check that the issue still occurs there before reporting it.

## Our commitment

- We will acknowledge your report within 2 business days.
- We will investigate promptly and give you an initial assessment within 5 business days.
- We will keep you informed of our progress until the issue is resolved.
- Once a fix is available, we will let you know and, with your permission, credit you in the release notes or security advisory.

## Disclosure

We follow coordinated disclosure: we aim to have a fix available before the vulnerability is made public. Please don't disclose it publicly until we have confirmed a fix and agreed on a timeline with you.
