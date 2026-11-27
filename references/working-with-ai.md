# Building an app with an AI coding agent

## The routine that worked
1. **Plan in writing** for anything bigger than a small fix: a short plan file (`docs/plans/<feature>-PLAN.md`) with goal, screens, server changes, costs, open questions. The owner approves it.
2. **One small change at a time**, each verifiable.
3. **Verify**: `npx tsc --noEmit`, `npx expo lint`, run it on a device/simulator, look at the real result (screenshot, DB row, log).
4. **Log the decision** in a short notes file: date, what, why, what's next.
5. Repeat.

## Guard-rails to give the agent (put them in its project instructions)
- Read the current docs before using any SDK; don't trust memory (Expo changes every release).
- Never edit `ios/` or `android/` by hand; use `app.json` and config plugins.
- Never ask for or print secrets; use server secrets and `.env` files.
- Ask before: store submissions, production deploys, price changes, deleting data, publishing anything public, buying anything.
- Don't deploy server changes meant for an unreleased app version.
- Demo/review accounts: only add data, never delete or change what reviewers rely on.
- Run type-check + lint before saying "done"; report failures honestly.
- Keep replies simple and in the owner's language.

## Good briefs
- Describe the user moment, not the code: "When a hijabi user picks 'wedding', every look must include a hijab that matches the outfit."
- Give real examples and screenshots of what's wrong.
- Say what must NOT change.
- Ask for options with costs when money is involved (AI model choice, plans).

## Where agents help most
- Boilerplate screens, i18n strings in 5 languages, migrations + RLS, edge functions, store listing text, review replies and appeals, screenshots and marketing designs rendered from HTML, security audits, cost comparisons between models.

## Where to stay hands-on
- Final say on product, prices, store submissions, public posts.
- Anything with passwords, payments, legal identity (trader status, tax, banking) — do these yourself.
- Testing on your own phone: you will notice what a tool won't.
