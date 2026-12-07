# Manual Designer steps

Everything the Webflow MCP can't do, for a person to do in the Designer.
Claude adds a row the moment it hits a limit, with *why* the API can't;
the person marks it done; Claude then reads the result back (or checks it on
the canvas when the API can't read it) and says so.

Common reasons, so they don't need re-explaining (see the skill's
`lessons/mcp.md`):
- a value mixing a variable with `calc()`, a gradient or a shadow;
- conditional visibility on a CMS field; a list sourced from a
  multi-reference or multi-image field; "exclude current item";
- a link to the current CMS item, in a list or a component prop;
- tag styles that have never been set; reserved class names;
- placeholders, slot names, variant props exposed from nested instances.

How to enter a value with variables: select the class, switch to the
breakpoint, type `calc(` in the field and insert variables with the
variable picker. Gradients: Backgrounds → gradient, pick each stop from the
variables.

Letters run A, B, C… then AA, AB… and are never reused, so a letter
mentioned in GOTCHAS or a commit stays unambiguous. The next free letter is
also kept in `REVIEW.md` once the review phase starts.

Rows that change something visible on a page also get a marker there, so
the step is found on the canvas and nobody mistakes the unfinished state
for the design: a small Caption next to the element (on the style guide,
next to its specimen) with the attribute `data-manual-todo="<letter>"` and
the text "Manual step <letter>: <what>". When the row is done, Claude
removes the marker in the same batch that ticks the row. Before the build
handoff and before launch, no `data-manual-todo` may be left on any
published page (search the published HTML for it).

Categories to expect on every build. Go through them at the start and
again at each gate, so the steps are found early and not at the end:

1. **Values with variables in a calc, gradient or shadow** (negative
   section padding, nav height + padding, gradient stops).
2. **Reserved class names** (Label, Form) and **tag styles** never set
   before (All H1–H6 Headings, All Paragraphs, All Links): one property
   set by hand, then the API can do the rest.
3. **CMS bindings:** lists from a multi-reference or multi-image field,
   "exclude current item", links to the current item, conditional
   visibility, decimal number formats, date bindings.
4. **Component wiring:** slots made and named, variant props exposed from
   a nested instance, variant styles on an element with a combo class,
   conditional classes (typed text: check the published class list).
5. **Forms:** field names (type a value that differs from the one shown),
   placeholders, the notification address, the success and error states.
6. **Page settings:** sitemap and search exclusion, the 404 and password
   pages (the API can't reach utility pages), Open Graph images for CMS
   templates.
7. **Site settings:** fonts uploaded, head and footer code pasted, the
   staging password.

| ID | Where (page › element or class) | Breakpoint | Set | Why the API can't | Done |
| --- | --- | --- | --- | --- | --- |
| A | Site settings › Backups | — | Done 2026-11-23 (confirmed by the person). Make a backup named `2026-11-20 before wf-template` (rollback point, webflow-audit › 4) | Backups aren't in the API | ☑ |
| B | GitHub › brandvm/wf-bonustrack › Settings | — | Branch protection on `master`; Collaborators and teams › `developers` (Write). (Pages › Source: GitHub Actions was turned on 2026-11-20; staging bundles deploy.) | Repo admin settings, a person's call | ☐ |
| C | Claude Code in `Bonus Track/` › `/mcp` | — | Approve `webflow-bonustrack`, sign in, tick **only** Bonus Track (not the workspace box) | OAuth sign-in is a person's | ☐ |
| D | Portfolios Template and Blog Posts Template › footer "BONUS / TRACK" (class Heading 12) | — | Replace the H1 with a Text Block, class Heading 12, same text and line break (as on Liner Notes) | The API can't turn a Heading into a non-heading | ☐ |
| E | Newsletter title "Join the P&C Mailing list and Subscribe to Cherry Picked": Global \| Navigation (The Drop Form Header 3); Home, Portfolios, Blog Posts, Liner Notes, Contact, Services (The Drop Form Header); Shop Home and Cherry Pickeds Template (H3, Heading 18) | — | Replace each heading with a Text Block, same classes; add a space before the line break ("and Subscribe") | Same | ☐ |
| F | Contact › mobile form container › "Reach out" (H1, Heading Medium + red) | — | Replace with a Text Block, same classes (the desktop copy stays H1) | Same | ☐ |
| G | Shop Home › Secondary Hero Content Wrapper › "Serving The" + "Cherry on Top" (two H1, Text Light 2) | — | One H1 holding both lines (line break between them, "Cherry" span kept) | Restructure: the API can't merge or wrap headings | ☐ |
| H | Services › service hero › Div Block 19 › "Our Services" / "And" / "Capabilities" (Services Heading divs) | — | Wrap them in one H1 (or replace with an H1 holding the three lines, line breaks, same class) | Same | ☐ |
| I | Blog Posts Template › Page settings › Open Graph image | — | Bind to the CMS field **Thumbnail Image** (today: Image 1, empty on most posts; BT-04) | `update_page_settings` only accepts an http(s) URL or null for `openGraph.imageUrl`; a `{{wf …}}` field token is rejected (400) | ☐ |
