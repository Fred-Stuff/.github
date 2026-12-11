# Contributing

Thank you for helping. Every Fred-Stuff repository works the same way: nothing reaches `main` without an issue, a branch, a pull request and a passing check.

## The flow

1. **Open an issue.** Use one of the issue forms (bug, feature or task) so the issue has context and acceptance criteria. One issue covers one piece of work.
2. **Create the branch from the issue**, so the issue number is in the branch name:

   ```
   gh issue develop <N> --checkout
   ```

3. **Enable the repository hooks** once per clone:

   ```
   git config core.hooksPath .githooks
   ```

   The hooks add `Refs: #N` to every commit and scan staged content for secrets.
4. **Commit in small steps.** Each commit carries `Refs: #N` (the hook adds it from the branch name). Never put `Closes #N` in a commit message or a title.
5. **Open a pull request.** Fill in the template. `Closes #N` goes in the pull request body, once for each issue the branch finishes.
6. **Wait for the checks and the review.** Changes are merged only with the owner's approval.

## Rules of the house

- **One purpose per change.** A pull request does what its issue says and nothing else.
- **Document what you change.** Update the README or docs of the project when behavior, options or versions change.
- **Safe by default.** Tools preview before writing and offer undo where files are rewritten.
- **No secrets in repositories.** Not in code, history, issues or screenshots. If the leak audit flags a false positive, add it to `.leak-audit-allow`; never bypass the hook for a real finding.
- **Share code, don't copy it.** Reuse the shared modules of the project instead of duplicating them.

## Questions and bugs

Open an issue in the repository concerned. To report a security problem, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
