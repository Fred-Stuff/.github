# Security Policy

## Reporting a vulnerability

Please do **not** open a public issue for a security problem.

Report it privately instead:

1. Open the **Security** tab of the affected repository.
2. Choose **Report a vulnerability** (a private security advisory).

If that option is not available, contact the organization owner directly through GitHub and give no technical detail until a private channel is agreed.

Include, as far as you know them:

- the repository and the file, tool or version affected
- what you found and what it allows
- the steps to reproduce it

You will get an acknowledgement as soon as the owner can read it. A fix is prepared in a private branch and released before the details are published.

## Leaked secrets

If you find a password, token, key or connection string in a repository, its history, an issue or an attachment:

1. **Revoke or rotate it first.** Treat it as compromised even if the repository is private.
2. Report it as described above, naming where it appeared (never paste the value).
3. Do not rely on deleting the file: the value stays in the Git history until the history is cleaned.

## What is covered

All repositories in the Fred-Stuff organization. Only the latest version on `main` is supported.

## What we do to prevent problems

Every repository created from repo-template runs a leak audit on commit and again on every pull request, and merges only with the owner's approval.
