# Playwright 1.61 + Node 22.15 repro

Minimal repro for: `TypeError: context.conditions?.includes is not a function`

## Run locally (needs Node 22.15.x)

```bash
npm ci
npx playwright test
```

## CI

See `.github/workflows/repro-node2215.yml` — runs on Node 22.15.0.

Import order: CJS (`helper.cjs`) then local TS (`local.ts`) triggers Playwright 1.61 sync loader resolve hook where Node 22.15 may pass `context.conditions` as a Set.
