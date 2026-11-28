# Consulting Skills Atlas

A static, searchable website built from `consulting-skills-pack.zip` (v4.0.0, 16 July 2026).

## What's included

- `index.html` — responsive knowledge-base interface with phase navigation, full-text search, file browser, table of contents and print support.
- `data/content.json` — all 45 Markdown/JSON source documents extracted from the root archive and its 21 nested skill ZIPs.
- `data/skills.json` — skill metadata and the six-phase engagement map.\n- `SUPPLEMENTARY-ONLINE-CONTEXT.md` — separately labeled web research on the companion guide and the publisher's newer v7 release.
- `downloads/skills/` — the 21 original, individually uploadable skill ZIPs.
- `downloads/consulting-skills-pack-original.zip` — the original uploaded archive.

The website preserves the source documents rather than silently rewriting them. Each skill's `SKILL.md` and its `references/decision-controls.md` are available in full.

## View locally

Extract this package and open `index.html` in a modern browser. For best compatibility, serve the folder with a local static server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish as a GitHub Pages website

**Important:** upload the contents of this folder, not the ZIP itself. `index.html` must be directly in the repository root alongside `downloads/`. This revision embeds its content directly in `index.html`, so it does not need runtime JSON fetches or a CDN to display the library.

1. Create a new GitHub repository (for example, `consulting-skills-atlas`).
2. Upload the **contents** of this folder to the repository root (so `index.html` is at the root).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment. GitHub will show the public URL in the Pages settings.

For a public repository, GitHub Pages is generally available on GitHub Free. If you use a private repository, check your plan's Pages availability before relying on it.

## Notes

- The Markdown renderer is loaded from jsDelivr when the site is online. If the CDN is unavailable, the source text remains accessible as plain text.
- The content is client-side and static; no server, login, database or API key is required.
- The source README references a separate “Consultant's Guide to Claude” with 25 prompts. That companion guide was **not present** in the uploaded ZIP, so it has not been fabricated or merged into this site.
- The source pack says its methods are educational/professional working methods, not legal, financial or regulatory advice; use professional judgment.
