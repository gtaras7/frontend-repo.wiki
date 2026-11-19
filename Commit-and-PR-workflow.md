## Students: open a pull request

1. Make your change on a branch and try it locally. If you don’t have write access, use a branch in your own fork.
2. Open a pull request to `gtaras7/frontend-repo:main`. Say what changed and how you tested it. Ask Giorgos (`@gtaras7`) for review.
3. Push any requested fixes to the same branch. Giorgos approves and merges; students do not merge PRs.

Example PR description: “I fixed the focus ring on the Welcome button. I opened the Greek and English demo pages and tabbed to the button on both.”

## Review and merge: Giorgos

Giorgos (`@gtaras7`) is the sole senior reviewer and merger. He reviews student PRs and merges them after `verify` passes. Check the student's test notes, review the change against the ticket, and resolve feedback. If the change affects a screen, run the relevant Playwright tests. If CI fails, help the student diagnose it rather than bypassing the check.

Formatting runs on commit. The commands in [Testing and troubleshooting](https://github.com/gtaras7/frontend-repo/wiki/Testing-and-troubleshooting) are a reference, not a checklist for opening a PR. For the hook and formatter details, see [Tooling files explained](https://github.com/gtaras7/frontend-repo/wiki/Tooling-files-explained).
