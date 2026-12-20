# Validation scripts

## Overview

Two scripts check the AI generation path without touching a real project. `sampleSites.ts` generates a fixed set of sites for visual review. `roundTrip.ts` checks that generated HTML imports into the editor and exports back without losing content. Both are run by hand from the API repo.

## Key files

| File | Owns |
|---|---|
| `sampleSites.ts` | Six prompts on each of the first two default models, saved through the same steps as a real create |
| `roundTrip.ts` | Imports and exports sample HTML, and checks the shared block in both `siteStyles.ts` copies |

## Commands

```bash
npx playwright install chromium   # once, both scripts need it
npm run samples                   # uses 12 free daily model requests
npm run roundtrip                 # uses the sibling Ai-Website repo
```

## Conventions

- `sampleSites.ts` points `DATABASE_URL` at `postgres://sample:sample@127.0.0.1:1/sample` on purpose, so a sample can never reach a real project.
- Each sample runs in a child process so a crash in one model does not stop the set.
- `roundTrip.ts` runs its web half with the web repo's `tsconfig.json`, so the two repos must sit side by side.
- Both `siteStyles.ts` files are hand kept copies. `roundTrip.ts` fails when the `spec 0013 shared block` differs byte for byte.

## Gotchas

- A sample run spends 12 free requests, and a rate limited model leaves gaps in the output set.
- Chromium must be installed before either script. A missing browser shows up as a launch failure, not a generation failure.
- The sample pass bar checks section count, section text length, and a desktop and phone screenshot. It does not prove the site is good looking.

## Related specs

- [0012](../../docs/specs/0012-better-first-result.md)
- [0013](../../docs/specs/0013-generic-element-import/index.md)

_Drafted by /audit from the repo, worth a quick human pass. Edit freely: once a line stops matching this draft, later runs treat it as curated and will flag rather than overwrite it._
