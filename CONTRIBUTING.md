# Contributing to ARA 2856 — Archaeologist · Inventions

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** field notes stay on the user's device. No accounts, trackers, analytics, or server dependencies without discussion.
- **Material evidence:** claims about inventions need context, provenance, manufacturing traces, and dating ranges — not false precision.
- **Ethics:** respect excavation permits, descendant communities, and repatriation. Never encourage looting or cleaning finds before documentation.
- **i18n parity:** every user-facing string and document section exists in English, Português (pt-BR), and Español with the same facts.
- **Accessibility:** keyboard navigation, ordered headings, contrast, alt text with scale and material.

## Development
1. Open `index.html` directly — no build step.
2. Keep the single-page, offline-friendly design.
3. Run tests before committing:

```bash
node tests/run.mjs
```

4. Check all three languages and mobile width.
5. Update `CHANGELOG.md`, `docs/guide.md`, and `examples/scenarios.md` (EN/PT/ES) when behaviour changes.

## Pull requests
Clear title, sources for content changes, small topical commits, `node tests/run.mjs` passing, CI green.
