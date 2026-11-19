<p>Run these from the repo root before asking for review (macOS/Linux shell):</p>
<pre><code class="language-bash">npm run lint
npm run typecheck
npm run format:check
NEXT_PUBLIC_API_URL=https://api.example.invalid npm run build
npx playwright install chromium   # first run, or after a browser version change
npm run e2e
</code></pre>
<p>The HTTPS URL above is a compile-only placeholder, not a working backend. The Playwright suite uses a mock-enabled dev server and tests desktop Chromium at 1440 × 900. Exercise a changed screen in Greek and English; check keyboard focus, error text and disabled controls, not just the happy path.</p>

Symptom | What to do
-- | --
Local build rejects http://localhost:3001 | Use the HTTPS build placeholder above. Keep the local demo settings for npm run dev.
Demo setup is unavailable | Check .env.local for NEXT_PUBLIC_MOCK_ONBOARDING=1, then restart the dev server. Mocks intentionally do not run in production.
You already have a mock-enabled dev server | Use PLAYWRIGHT_BASE_URL=http://127.0.0.1:3000 npm run e2e -- --config=playwright.local.config.ts.
The commit succeeds but GitHub won’t merge | Open the PR’s Checks and Review sections. Local hooks do not substitute for CI or an independent approval.
Required verify never starts | Check Actions and whether the CI workflow PR is merged into main. Do not disable branch protection.


<p>The <code>verify</code> job checks lint, types, formatting, dependency audit, mock configuration, the Next.js/NestJS boundary, and the production build. Playwright is a separate local pre-PR check. Use only synthetic data in traces and screenshots.</p>
<!-- notionvc: 3834a93d-494c-4eaa-bca6-73b13b4878b6 -->Run these from the repo root before asking for review (macOS/Linux shell):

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
| The commit succeeds but GitHub won’t merge | Open the PR’s **Checks** and **Review** sections. Local hooks do not substitute for CI or an independent approval. |
| Required `verify` never starts | Check [Actions](https://github.com/gtaras7/frontend-repo/actions) and whether the [CI workflow PR](https://github.com/gtaras7/frontend-repo/pull/6) is merged into `main`. Do not disable branch protection. |

The `verify` job checks lint, types, formatting, dependency audit, mock configuration, the Next.js/NestJS boundary, and the production build. Playwright is a separate local pre-PR check. Use only synthetic data in traces and screenshots.