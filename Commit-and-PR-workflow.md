## Students: open a pull request

1. Work on your own branch and try the change locally.
2. Push the branch and open a pull request to `main`. Say what changed and how you tested it. Request a senior review.
3. If the senior asks for changes, push your fixes to the same branch. Leave the merge to the senior.

Example PR description: “I fixed the focus ring on the Welcome button. I opened the Greek and English demo pages and tabbed to the button on both.”

## Seniors: review and merge

A senior reviews the diff, requests fixes if needed, and merges into `main` after approval and a passing `verify` check. The author cannot approve their own PR. Check the student's test notes, review the change against the ticket, and resolve feedback. If the change affects a screen, run the relevant Playwright tests. If CI fails, help the student diagnose it rather than bypassing the check.

Formatting runs on commit. The commands in [Testing and troubleshooting](https://github.com/gtaras7/frontend-repo/wiki/Testing-and-troubleshooting) are a reference, not a checklist for opening a PR. For the hook and formatter details, see [Tooling files explained](https://github.com/gtaras7/frontend-repo/wiki/Tooling-files-explained).
