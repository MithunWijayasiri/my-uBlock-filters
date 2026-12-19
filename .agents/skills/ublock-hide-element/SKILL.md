---
name: ublock-hide-element
description: Block an unwanted webpage element or ad with a live-verified uBlock Origin filter. Use when the user wants to hide or remove a promo, modal popup, overlay, or ad, or stop click-hijack ads that open a new window, by URL or description.
argument-hint: "<URL and/or what to hide> (optional)"
---

# Hide webpage element → verified uBlock filter

Build the filter from the live DOM, never from guessed or source-viewed HTML (SPA/JS DOM differs from static source). Verify before shipping.

Read the matching file before that step:
- Browser/MCP setup, uBO absence, bot-blocked pages → `references/setup.md`
- Operator choice, efficiency, syntax pitfalls → `references/filter-syntax.md`
- Hide vs remove vs scriptlet vs network vs popup → `references/techniques.md`
- Selector stability, verify steps, repo check → `references/verification.md`

## Reproduce the element

1. `navigate_page` to the URL.
2. Element absent → site may serve a different DOM to the MCP browser's user agent. Ask the user for their browser's UA (`navigator.userAgent` in its DevTools console) and `emulate` it; never invent or hardcode one. Still absent / captcha → `references/setup.md` bot-blocked fallbacks.
3. Confirm presence by scanning snapshot/page text for its copy (e.g. "Download Chrome"), not just page load.
4. Lazy/clip-gated → scroll into view. Shadow DOM / iframe → note the host; plain `querySelectorAll` won't cross them.

## Capture

Visible element:
1. Eval a TreeWalker to find the text node with the distinct copy.
2. Walk the ancestor chain, dump tag + every attribute per ancestor; stop at the element's own wrapper.
3. Pick anchor per stability order in `references/verification.md`.

Ad opening a new window on click: no element to capture. Click as the user would, list pages (`list_pages`), record which tab lands on the ad domain (new tab = popup, original tab = popunder), and check for a transparent full-page overlay. Technique → `references/techniques.md`.

Rule: specific > broad. Selector must be unable to hide unrelated site UI.

## Build and verify

Technique, syntax, and live verification are in the references. Unverified filter is not a deliverable, except as a labeled draft per `references/setup.md` Unverified drafts.

## Add to filter list (when asked)

Verified filters only, or drafts the user confirmed in their uBO.

1. Duplicate check first: `rg -n "<host>" filters-PC.txt filters-Mobile.txt`. Extend or fix an existing rule instead of adding an overlapping one.
2. Desktop → `filters-PC.txt`, mobile → `filters-Mobile.txt`, under the `! === Site ===` section, matching comment style.
3. One filter line per confirmed anchor; fallback variant only as a commented-out line.
4. Plain-CSS rule → add a mocked-DOM test in `tests/sanity.spec.ts` (see `references/verification.md` Repo check).

## Final answer format

- Filter line(s) + target file.
- Verified: what was checked live. Not verified: what wasn't (mobile layout, bot-walled surfaces, filters needing the user's uBO).
