# Gotchas

A running log of things that cost time on this project. Agents read it at
the start of every session and add to it when they hit something new (see
the Session protocol in `AGENTS.md`). Never delete an entry — update its
`Status` instead.

Lessons from earlier builds are in the skill, not here:
`.claude/skills/webflow-build/lessons/` (one file per area). Read the file
for the area you work in. Entries tagged `Scope: template-candidate` are
collected from client repos into those files.

## Entry format

```md
### YYYY-MM-DD · Short title
- Area: designer | css | loader | release | mcp | ci | js | perf
- Scope: project | template-candidate
- Symptom: what was observed
- Cause: why it happened
- Fix: what was done, or the workaround
- Status: open | fixed <sha> | upstreamed wf-template <sha>
- Found by: claude | codex | human
```

## This project

<!-- Add new entries here, newest first. -->

### 2026-11-23 · API can't bind a template's Open Graph image to a CMS field
- Area: mcp
- Scope: template-candidate
- Symptom: `update_page_settings` with `openGraph.imageUrl` set to a `{{wf {"path":"thumbnail-image","type":"ImageRef"} }}` token returns 400 (`should match pattern "^https?://"`), although reading the page returns the binding in that same form.
- Cause: the Data API's write schema takes only a URL, null or an asset id for the OG image.
- Fix: bind the field in the Designer (Page settings › Open Graph image), MANUAL-TODO I.
- Status: open
- Found by: claude

### 2026-11-23 · A Heading can't become a text block through the API
- Area: mcp
- Scope: template-candidate
- Symptom: `set_tag` on a Heading accepts only h1–h6; `set_heading_level` 1–6. Taking a footer or newsletter title out of the outline isn't possible through the API.
- Cause: the element type is fixed; only DOM elements take any tag.
- Fix: replace the element in the Designer (Text Block, same classes), MANUAL-TODO D–H.
- Status: open
- Found by: claude

### 2026-11-23 · Changing a heading's level changes its look when the class leaves properties to the tag
- Area: designer
- Scope: template-candidate
- Symptom: Portfolio H1 → H2 (same class) moved the page by ~7px per heading; `wf:baseline compare` showed 3–8% of pixels changed at every width.
- Cause: the site's All H1 and All H2 tag styles differ (line-height 1 vs 1.1, H1 margins 20/10px, H2 none). The classes set font-size but not line-height or margins, so they inherited the new tag's values.
- Fix: before a level change, diff the two tag styles and set the differing properties on the class (here line-height 1 and the H1 margins), then compare against the baseline: 0.0% after.
- Status: fixed (Webflow styles, 2026-11-23)
- Found by: claude
