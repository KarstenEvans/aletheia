---
title: "Aletheia GoWalkabout — HTML page contract"
date: "2026-10-20"
status: "Source committed; live Pages, cross-browser and AI-host acceptance tests pending"
---

# GoWalkabout launcher — implementation and QA

[Aletheia Protocol](https://github.com/KarstenEvans/aletheia-protocol) — provenance, uncertainty, correction and human decision rights.  
[Thalia Protocol](https://github.com/KarstenEvans/thalia-protocol/blob/main/THALIA_PROTOCOL.md) — optional humour cognition and humanity, never a source of factual evidence.

## Ownership
- Repository: `KarstenEvans/aletheia`.
- Markdown engine: `aletheia-go/aletheia-gowalkabout.md`.
- Static launcher: `aletheia-go/go-walkabout.htm`.
- Public route: `https://karstenevans.github.io/aletheia/aletheia-go/go-walkabout.htm`.
- Original portable source: owner Library `aletheia-gowalkabout(4).md`, 18 September 2026. Its engine is preserved under the 20 October START wrapper; do not claim it was invented from scratch.
- Entry points: `aletheia-go/index.html`; `articles/the-ai-mirror.html`.

## Functional contract
1. Explain Aletheia, Thalia and GoWalkabout without confusing the protocols or claiming autonomous AI execution.
2. Ask only for a seed and optional previous AI output, not a mandatory questionnaire.
3. Choose ChatGPT, Claude, Gemini, Copilot, DeepSeek or Grok. Addresses are external destinations, subject to provider changes. No account or paid API is required to use the launcher.
4. START / GO WALKABOUT includes the complete markdown engine, not merely a URL or a prompt to "read this file". The receiving AI must treat the user's seed as a task and perform one bounded exploration. When no seed is provided, the Markdown asks for a harmless clearly labelled sample rather than doing nothing.
5. NEXT AI / HANDOFF includes the previous answer as unverified input and demands a distinct critical contribution; repeated agreement does not count as progress.
6. Copy the full START pack, open the selected provider, explain the user must paste and send. Browser security rules mean automatic paste into another provider is unsupported. The packet remains selectable and downloadable as .md for clipboard failures or limited-bandwidth/offline use.
7. Preserve user consent and privacy: pasted personal/proprietary content stays in browser memory until the user chooses to copy it to another provider. No external uploads from the page, no API keys, no automatic agent actions.
8. No unverified research claims; record SOURCES/FACTS, branches, objections, Wake Filter, survivors, unknowns and handoff.
9. User-facing source links and both protocols are included; original writing remains original.

## Source synchronization and tests
The HTML contains a snapshot of the full Markdown engine so a single user click can copy all instructions without fragile network-dependent fetching. When editing either file, reconcile the inline HTML snapshot deliberately; never assume changing the MD updates the HTML automatically.

- [x] Current repository files and the recovered original engine inspected.
- [x] Both files committed and GitHub connector readback verified.
- [x] Public Aletheia Go index linked to launcher.
- [ ] Independent desktop/mobile/Safari/keyboard/clipboard/popup fallback test.
- [ ] Test real AI receiver with START with seed, START without seed, HANDOFF, THALIA, and contradictory source content.
- [ ] Live Pages URL checked from an ordinary browser; automated web fetch cannot access the github.io host in this environment.
- [ ] Confirm links remain current as providers change.

## Relationship to other projects
This launcher exposes an existing portable capability, not a new autonomous agent or a duplicate replacement for the larger Grand GoWalkabout. The same engine may be used in Aletheia Learn, Writing Vibe, Improve and Aletheia Go research with their own human approval/evidence boundaries.

## 2026-12-08 — three-mode selector (owner-approved source change)

The existing `go-walkabout.htm` route is preserved. Select Go Walkabout (retrieval-led), Go Walkabout Metaphor or Go Wander (equivalent imagination-led Dream Walk). The latter generates a simile, metaphor or limerick **instead of searching** at each creative hop, harvests new seed words, normally repeats two or three times, and stops at ten transformations by default or earlier on useful discovery. Factual verification is separate after waking. The selected source is embedded as a portable snapshot for offline copy/download and handoff; historical references cannot override the active mode. The original full engine remains separately linked and unchanged. Existing provider choices, seed, previous response, Thalia and challenge toggles, clipboard fallback, new-tab launch and Markdown download preserved. World Tree uses the existing SVG. No new burger menu or Improve integration was required for this scoped change; existing navigation preserved.

Snapshot sources: [aletheia-go-walkabout.md](https://github.com/KarstenEvans/aletheia-app/blob/main/shared/aletheia-go-walkabout.md) blob `e8c29fcdd8961b05bcbff5ff9a93597352f77d70`; [aletheia-go-walkabout-metaphor.md](https://github.com/KarstenEvans/aletheia-app/blob/main/shared/aletheia-go-walkabout-metaphor.md) blob `3119244b8a73fddd6583b466552aa362d6f1672a`; [aletheia-go-wander.md](https://github.com/KarstenEvans/aletheia-app/blob/main/shared/aletheia-go-wander.md) blob `df424a30077ea388da9acb46544750a2d037b720`; original engine blob `14e47a5077aee916861ad7ca7a1de5f00482c23a`.

- [x] Source-level selected-mode and control-presence checks.
- [ ] Live GitHub Pages deployment and desktop/mobile/Safari, keyboard, clipboard, popup and actual AI host execution tests.
- [ ] Review future source synchronization whenever shared methods change.

Previous HTML blob `8561872e72858bdb04eb7dd30d6b3b6b21edb7a6` retained in Git history. No private journals or other applications changed.
