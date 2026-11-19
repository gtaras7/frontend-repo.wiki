**Edit a component → stage it → commit.** Work on a feature branch, not `main`. For example, for a ticket that changes the shared Button:

```bash
git switch main
git pull --ff-only
git switch -c fix/button-contrast
# Edit the component and any related tests.
git diff
git add components/ui/01-actions/Button.tsx
git diff --staged
git commit -m "fix: improve button contrast"
git push -u origin HEAD
```

Stage related test or translation files explicitly too. `git diff --staged` shows what will actually go into the commit.

**On your laptop:** Git starts the hook installed by Husky. The hook calls `lint-staged`. For staged TypeScript files it runs ESLint to catch configured code issues and apply available fixes, then Prettier to format the code. If the commit stops, fix the reported problem, stage your fix and commit again. The hook does not run the build or Playwright.

**On GitHub:** Open a PR against `main`. Describe what changed, how you tested it and, for a UI change, include synthetic screenshots in Greek and English. Run the [pre-PR checks](https://github.com/gtaras7/frontend-repo/wiki/Testing-and-troubleshooting) and request the team’s AI review plus a human review. GitHub requires an up-to-date branch, a passing `verify` check, resolved conversations and one approving review from someone other than the author. New changes can dismiss an old approval.

Husky gives fast local feedback. CI checks the PR, and branch protection enforces the merge rules. A successful commit alone does not mean the PR can merge. See [CONTRIBUTING.md](https://github.com/gtaras7/frontend-repo/blob/main/CONTRIBUTING.md).