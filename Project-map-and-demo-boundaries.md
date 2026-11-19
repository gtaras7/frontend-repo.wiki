
Where | What belongs here
-- | --
app/[locale]/ | Page routes and layouts. (auth) holds the onboarding demo. (app) holds the sidebar and main screen routes.
components/features/ | Screen-specific composition and interaction, including onboarding forms and the app shell.
components/ui/ | 42 shared design-system primitives in seven sections. Check here before building a button, input, callout or card.
design-tokens/tokens.ts | Shared colour, spacing, typography and radius values. Use inline styles with these tokens, not Tailwind or new CSS classes.
i18n/ | Greek and English strings and locale-aware navigation. Add the same key to el.json and en.json; use @/i18n/navigation for links and routing.
lib/api/ | The boundary for NestJS requests and the opt-in demo fixtures. types/ is reserved for generated backend types, not guessed contracts.
e2e/ | Playwright specs for onboarding, app navigation and shared primitives.


<p><strong>What’s built:</strong> Splash, Welcome, Consent, demo account setup, baseline questions, optional permissions, preparation, summary and the first-run dashboard. Look at the <a href="https://github.com/gtaras7/frontend-repo/blob/main/docs/onboarding-desktop-handoff.md">route handoff</a> before starting a screen ticket.</p>
<p><strong>Two dashboards, different jobs:</strong> <code>/en/onboarding/dashboard</code> is the implemented first-run demo. <code>/en/dashboard</code> is the main Health route; its shell works but its body is a placeholder. Chat, Reminders and Settings are shell placeholders too. The same routes exist under <code>/el</code>.</p>
<p><strong>What not to assume:</strong> the shell is not authenticated. Demo accounts and the consent flag grant no access rights. Real registration, durable consent, patient data and AI streaming belong to NestJS. Don’t add a Next.js API route, server action or database client to fill that gap. Use TanStack Query for server data; reserve Zustand for UI-only state. See the <a href="https://github.com/gtaras7/frontend-repo/blob/main/docs/security-hardening.md">security notes</a>.</p>
