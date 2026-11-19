Use these commands to troubleshoot a failure or verify a change during senior review. Students should try their own change locally; running this whole list is not a requirement for opening a PR.

```bash
npm run lint
npm run typecheck
npm run format:check
NEXT_PUBLIC_API_URL=https://api.example.invalid npm run build
npx playwright install chromium   # first run, or after a browser version change
npm run e2e
```

The HTTPS URL above is a compile-only placeholder, not a working backend. The Playwright suite uses a mock-enabled dev server and tests desktop Chromium at 1440 × 900. Exercise a changed screen in Greek and English; check keyboard focus, error text and disabled controls, not just the happy path.

| Symptom | What to do |
| --- | --- |
| Local build rejects `http://localhost:3001` | Use the HTTPS build placeholder above. Keep the local demo settings for `npm run dev`. |
| Demo setup is unavailable | Check `.env.local` for `NEXT_PUBLIC_MOCK_ONBOARDING=1`, then restart the dev server. Mocks intentionally do not run in production. |
| You already have a mock-enabled dev server | Use `PLAYWRIGHT_BASE_URL=http://127.0.0.1:3000 npm run e2e -- --config=playwright.local.config.ts`. |
| The commit succeeds but GitHub won’t merge | Open the PR’s **Checks** and **Review** sections. Students should address feedback on their branch and leave the merge to Giorgos. GitHub does not allow authors to approve their own PRs. |
| Required `verify` never starts | Check [Actions](https://github.com/gtaras7/frontend-repo/actions) and that the workflow is present on the PR branch. Do not disable branch protection. |

The `verify` job checks lint, types, formatting, dependency audit, mock configuration, the Next.js/NestJS boundary, and the production build. Playwright is a separate local check for the affected flow. Use only synthetic data in traces and screenshots.