# Repository Guidelines

uBlock Origin filter lists removing clutter on Google, YouTube (desktop, mobile), YouTube Music, Gemini, Reddit. Subscribers consume raw GitHub URLs from `main`, so pushing to `main` is production.

## Layout

| Path | Contents |
|---|---|
| `filters/pc.txt` | Desktop rules (`ytd-*`) |
| `filters/mobile.txt` | Mobile rules (`ytm-*`, compact feed carousels) |
| `tests/sanity.spec.ts` | All tests |
| `tests/playwright.config.ts` | Chromium project, YouTube consent cookie (`SOCS`), timeouts |
| `.github/workflows/` | `ci.yml`, `deploy.yml` |
| `.agents/skills/ublock-hide-element/` | Skill for authoring and verifying cosmetic filters on live DOM (Chrome DevTools) |

## Commands

```bash
pnpm install --frozen-lockfile
pnpm run lint        # biome check .
pnpm run lint:fix
pnpm run test
pnpm run test sanity.spec.ts --project=chromium
gh workflow run deploy.yml --ref <branch>          # release
gh workflow run deploy.yml --ref main -f force=true
```

## Release flow

- Feature branch → PR to `main`. CI (Biome, Playwright) runs on PRs to and pushes to `main`.
- `deploy.yml` is manual only (`workflow_dispatch`, any branch, default `main`, optional `force`).
  - Releases if `force`, branch is `main` (re-stamps headers), or filter files differ from `origin/main`.
  - Runs Playwright on selected branch, merges it into `main` (`--no-ff`, no PR), stamps `! Version:` and `! Last modified:` in both lists, pushes as `FilterBot`.

## Filter conventions

- Line 1 must be `[Adblock Plus 2.0]`.
- Header (mobile Description says `(Mobile)`):
  ```adblock
  [Adblock Plus 2.0]
  ! Title: Custom Filters by Mithun Wijayasiri
  ! Description: Personal rules for uBlock Origin, and Brave Shields (Desktop).
  ! Version: YYYYMMDDHHMM
  ! Last modified: YYYY-MM-DDTHH:MM:SSZ
  ! Expires: 1 day
  ! Homepage: https://github.com/MithunWijayasiri/my-uBlock-filters
  ```
- Domain-scope cosmetic rules: `example.com##selector`, exception `example.com#@#selector`. Network rules (`||example.com/...`) only when a request rebuilds the DOM.
- Prefer native CSS (`:has()`, `:not()`, `:is()`, `:where()`). uBO procedural operators (`:has-text()`, `:upward()`, `:matches-attr()`, `:matches-path()`, `:remove()`, ...) only when CSS cannot isolate the element.
- Target stable custom element tags, container IDs or data attributes (`ytd-rich-item-renderer:has(...)`, `G-BOTTOM-SHEET[role="dialog"]`), not generic ones (`div:has-text(...)`) that break easily.
- Section comments `! === Section Name ===`, explaining the targeted element.

## Tooling

- Node 24, `pnpm@10.24.0`, Biome 2.6.3, Playwright 1.57.0.
- Chromium only; do not install WebKit or Firefox.
- LF line endings (`.gitattributes`), else Biome fails on Windows with `core.autocrlf=true`.

## Tests

| Type | IDs | Checks |
|---|---|---|
| Syntax | `SYNTAX_TEST01-02` | Header, balanced brackets, domain scoping, allowed procedural operators |
| Live pages | `YT_TEST01-03`, `GOOG_TEST01`, `M_YT_TEST01` | Search, results, player, mobile top bar stay visible with filters injected |
| Mocked DOM | `YT_TEST04`, `GOOG_TEST02-03`, `M_GOOG_TEST01`, `M_YT_TEST02` | Targets get `display: none`, siblings stay visible |

Live tests allow up to 30s for video renderer hydration. CI keeps `playwright-report/` and `test-results/` for 7 days.
