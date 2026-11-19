## Run the demo

Use Node.js 22 and npm. To run the demo, clone the repo below. To contribute without write access, fork the repo on GitHub and clone your fork instead; open your PR against `gtaras7/frontend-repo:main`.

```bash
git clone https://github.com/gtaras7/frontend-repo.git
cd frontend-repo
npm ci
cp .env.example .env.local
npm run dev
```

Copy the env file once on a fresh clone; don’t overwrite an existing local configuration. Open `http://localhost:3000/en/onboarding` or `http://localhost:3000/el/onboarding`. For a first smoke test, continue to Welcome and then Consent. The continue button on Consent should stay disabled until you check both statements.

The example env file opts into synthetic onboarding with `NEXT_PUBLIC_MOCK_ONBOARDING=1`. Restart the dev server after changing it. Variables prefixed `NEXT_PUBLIC_` can reach browser code; never put a secret there. Don’t commit `.env.local`. Mocks are disabled in production.

Next: [make your first commit](https://github.com/gtaras7/frontend-repo/wiki/Commit-and-PR-workflow). See the [example configuration](https://github.com/gtaras7/frontend-repo/blob/main/.env.example) for the actual variable names.