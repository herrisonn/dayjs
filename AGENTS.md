# AGENTS.md

## Project
- Day.js: immutable date library with a moment-compatible API. Core budget: `dayjs.min.js` <= 2.99 KB gzipped (`size-limit`).
- Work targets branch `dev`; releases run from `master` via semantic-release. CI is Linux (ubuntu, Node lts).

## Architecture
- `src/index.js` core (`Dayjs` class, `dayjs()`, parsing); `src/constant.js` units/regex; `src/utils.js` helpers.
- `src/plugin/<name>/index.js` (37 plugins), `src/locale/<code>.js` (144 locales).
- `types/` hand-written typings: `index.d.ts`, `plugin/<name>.d.ts`, `locale/`.
- `test/**/*.test.js` (Jest 22); `test/__mocks__/dayjs.js` maps `import 'dayjs'` to `src`.
- `build/index.js` rollup UMD builds; `build/esm.js` post-processes `esm/`.

## Commands
Windows: npm runs scripts through cmd.exe (`script-shell` unset) even when called from Git Bash.
Use these instead of the broken scripts (work from PowerShell and Git Bash):
- Tests: `npx jest --coverage=false` (plain `npx jest` always writes `coverage/`).
- One file: `npx jest test/plugin/timezone.test --coverage=false`
- Coverage gate as CI: `npx jest --coverage --coverageThreshold='{\"global\":{\"lines\":100}}'` (single-quoted for PowerShell; verified to enforce the threshold).
- Lint: `npx eslint --rule "linebreak-style: off" src/* test/* build/*` (only if checkout is CRLF, see Guardrails). It requires absolute imports (`moment`) before relative ones (`../../src`) and does not lint `types/`.
- Build (PowerShell): `$env:NODE_OPTIONS="--openssl-legacy-provider"; npm run build`
  (needed on Node >= 17 for `npm run size`; the rollup warning about `ku.js` named/default exports is harmless).
- ESM build: `npm run babel` works from Git Bash only; from PowerShell/cmd `build/esm.js` crashes
  (`process.env.PWD` undefined) and leaves `esm/` half-processed.

Linux only (broken on Windows from any shell, because they run in cmd.exe):
- `npm test`: its scripts call `date`, which in cmd.exe prompts for a new date (hangs, or fails with no stdin).
- `npm run lint` (also the `pre-commit` hook): `./node_modules/.bin/eslint` is not valid in cmd.exe.
- Timezone matrix: `TZ=Europe/London npx jest test/plugin/timezone.test --coverage=false`.
  On Windows Node honors only `TZ=UTC`; other IANA names are silently ignored, whatever the shell.

## Conventions
- Plugin signature: `export default (o, c, d) => {}` (option, Dayjs class, dayjs factory); add methods on `c.prototype`.
- To override, keep the original: `const oldFormat = proto.format`, then `oldFormat.bind(this)(...)`.
- Internal fields are `$`-prefixed (`$d`, `$y`, `$M`, `$L`, `$u`, `$x`, `$offset`); `Utils` exposes one-letter helpers. Keep names short for the size budget.
- Every plugin needs `types/plugin/<name>.d.ts` (enforced by `test/plugin/declarations.test.js`).
- Locale files: first line `// Language Name [code]` (parsed by `test/locale/keys.test.js` and `build/index.js`),
  `import dayjs from 'dayjs'`, `dayjs.locale(locale, null, true)`, `export default locale`.
- Style: no semicolons, no trailing commas, single quotes, 2 spaces, LF, imports without extensions.
- Tests: `MockDate.set(new Date())` in `beforeEach`, `MockDate.reset()` in `afterEach`; compare against
  `moment` 2.29.2 / `moment-timezone` 0.5.31 (pinned). Regressions go in `test/issues/issueNNNN.*.test.js`.
- 100% line coverage is required.
- Commits: semantic (`fix:`, `fix(plugin):`, `chore:`, `docs:`), drives versioning and `CHANGELOG.md`.

## Guardrails
- Do not edit build output: `dayjs.min.js`, root `index.d.ts`, `locale/`, `plugin/`, `esm/`, `locale.json`, `coverage/`.
- Do not edit `CHANGELOG.md` (semantic-release) or `test/browser.spec.js` (marked do-not-modify).
- No `.gitattributes`: with `core.autocrlf=true` files check out as CRLF and ESLint `linebreak-style` fails;
  the `pre-commit` hook runs `npm run lint`, so commits on Windows are likely blocked.
- Host timezone leaks into tests: on UTC-3, `dayOfYear` "DayOfYear set" and `localizedFormat`
  "square brackets" fail; they pass with `TZ=UTC`.
- `test/plugin/timezone.test.js` "fall-back overlap" fails when New York is on standard time (Nov-Mar),
  because `d.tz` resolves ambiguous times with the zone's offset at the current date.
- Do not run `npm run prettier` casually: it rewrites many `docs/**/*.md` files.
