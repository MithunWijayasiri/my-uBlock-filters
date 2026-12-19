# Setup: browser for chrome-devtools MCP

Works in opencode and Claude Code. Chrome missing → MCP launch fails on `channel: stable`; point it at any installed Chromium-channel browser.

## MCP server

Command: `npx -y chrome-devtools-mcp@1.12.0 --executablePath "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"`

- opencode: server `chrome-devtools` in `%USERPROFILE%\.config\opencode\opencode.json` (or `~/.config/opencode/opencode.json`). Edit picked up without restart; MCP re-spawned with new args.
- Claude Code: `claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@1.12.0 --executablePath "<browser path>"`. Native Windows → put `cmd /c` before `npx` (`-- cmd /c npx -y ...`); bare `npx` server fails to start ("Connection closed").
- Browser may restart mid-task, invalidating pageId/uid → re-run `list_pages`, re-navigate; found facts stay valid.

## uBO is not in the MCP browser

MCP-launched browser = fresh profile, no uBO. Consequences:
- Plain-CSS filters: verify by injecting `sel { display:none !important }` + `querySelectorAll`. Injected style is lost on reload → re-inject after every reload.
- Procedural, action, scriptlet, network, `$popup`/`$popunder` filters: cannot run here → verify only where full uBO applies the filter (attached browser below, or the user's own); else unverified draft (below).

Full uBO only: Chrome removed Manifest V2, so full uBO no longer runs in Chrome; uBO Lite lacks full uBO's My filters / Element Picker checks. uBO-dependent checks need a browser still running full uBO (e.g. Firefox).

## Bot-blocked pages

Page serves captcha/block page to the MCP browser → do not spoof harder. Fallbacks, in order:
1. Attach to a browser the user launches on their own IP: `--remote-debugging-port=9222 --user-data-dir=C:\chrome-debug` (any non-default dir; Chrome 136+ ignores the port on the default profile). Dedicated profile starts empty, no session or extensions from the real one → user signs in / passes captcha there and installs full uBO if that browser still supports it (else uBO checks stay unverified). MCP attaches with `--browserUrl http://127.0.0.1:9222` (confirm flag via `npx chrome-devtools-mcp@1.12.0 --help`).
2. User pastes the page's outer HTML or the target element's DOM; build the selector from that → unverified draft.

## Unverified drafts

Agent can't verify the filter (no full uBO reachable, bot wall, pasted DOM) → deliver it as a draft: filter line + labeled unverified + the exact check (`references/verification.md` step 5) for the user to run in their full uBO. Add to `filters-*.txt` only after the user confirms that check passed.
