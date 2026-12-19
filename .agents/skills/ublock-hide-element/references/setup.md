# Setup: browser for chrome-devtools MCP

Works in opencode and Claude Code. Chrome missing → MCP launch fails on `channel: stable`; point it at any installed Chromium-channel browser.

## MCP server

Command: `npx -y chrome-devtools-mcp@<pinned-version> --executablePath "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"`

- opencode: server `chrome-devtools` in `%USERPROFILE%\.config\opencode\opencode.json` (or `~/.config/opencode/opencode.json`). Edit picked up without restart; MCP re-spawned with new args.
- Claude Code: `claude mcp add chrome-devtools -- <command above>`.
- Browser may restart mid-task, invalidating pageId/uid → re-run `list_pages`, re-navigate; found facts stay valid.

## uBO is not in the MCP browser

MCP-launched browser = fresh profile, no uBO. Consequences:
- Plain-CSS filters: verify by injecting `sel { display:none !important }` + `querySelectorAll`.
- Procedural, action, scriptlet, network, `$popup` filters: cannot run here → hand the line to the user to paste in their uBO (Dashboard → My filters) and report it as unverified by agent.

## Bot-blocked pages

Page serves captcha/block page to the MCP browser → do not spoof harder. Fallbacks, in order:
1. User starts own Chrome with `--remote-debugging-port=9222` (real profile, real IP, uBO installed) and MCP attaches (`--browserUrl http://127.0.0.1:9222`; confirm flag via `npx chrome-devtools-mcp@<version> --help`).
2. User pastes the page's outer HTML or the target element's DOM; build the selector from that and mark it unverified live.
