# family-tracker - guide for Claude

Shai's family expenses and income app (React + Vite, one inlined page, Firestore). Live: https://shaitura.github.io/family-tracker/

## Publishing
- **Merging to `main` publishes** (`.github/workflows/deploy.yml`): tests + build, GitHub Pages, then a check that the live page is that build.
- Work on a NEW `claude/*` branch from the latest `main`, run `npm test` and `npm run build`, open a PR, and tell Shai in plain Hebrew what
  changes on screen. **Shai merges, never you.** Never push to `main`.
- **Never push to an old `claude/*` branch:** those from before 30/12/2026 still carry the removed auto-merge workflow, and it would run.
- `firestore.rules` is not published by a merge (the "rules-notice" check fails on purpose): it waits for the computer.
- Undo: revert the PR and merge the revert.

## Facts
- Real family money data. Never write to live Firestore in order to test; use the seeded harness (`harness/README.md`).
- Green tests are not enough here: totals and period filters broke before with every test passing. Check the changed screen in the harness,
  every tab that shows the same number, at 375px wide and right-to-left.
- Old records may lack newer fields: give every new field a default wherever it is read.
- `index.html` is generated from `template.html` by the build; edit the template.
- `xlsx` is installed from `vendor/` (cloud sessions block the SheetJS site); the file is the official one, sha512 in `package-lock.json`.
