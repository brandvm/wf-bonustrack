# Batch 1 plan: BT-01 to BT-05 (SEO and accessibility basics)

Status (2026-11-23): **Data API part applied and on staging**; Designer steps D–I and the alt-text review outstanding; live not published. Order: staging publish first, verify, then the live domain only
when the person types "publish" (webflow-audit › 6).

Facts come from `AUDIT.md` and a read-only pass through `webflow-bonustrack`
(2026-11-20).

## Before anything is written

1. **Who published staging today?** wf-bonus-track.webflow.io was published
   2026-11-20 20:16 UTC; the live domains on 2026-10-09. A live publish sends
   everything pending in the Designer. [Person] finds out what changed.
2. **Webflow backup** `2026-11-20 before wf-template` (MANUAL-TODO A).
3. ~~Read the element ids~~ done 2026-11-20 (below). CMS scan: no `"` or `\` in Blog Posts name/post-summary/seo-title or Portfolios name/meta-description, so bound JSON-LD is safe.

## The five changes

### BT-01: Organization + WebSite schema; page-level schema

- **Site head** (Site settings › Custom code): add one `<script type="application/ld+json">`
  at the end. The API action (`set_site_freeform_code`) **replaces the whole
  block**, so the new block is the current code from `ROLLBACK.md` word for
  word plus the JSON-LD. Diff checked before the write.
  - `Organization`: name Bonus Track, url, logo (the current OG logo PNG),
    email info@thisisbonustrack.com, address Toronto, ON, CA, sameAs
    Instagram and TikTok (the profiles the footer links to).
  - `WebSite`: name, url, publisher → the Organization (`@id`).
- **Blog Posts template** page head: `BlogPosting` bound to the item:
  headline = name, description = post-summary, datePublished = date-posted,
  image = thumbnail-image, author and publisher = the Organization.
- **Portfolios template** page head: `CreativeWork` (name, description =
  meta-description, image = thumbnail, creator = the Organization).
- Not in this batch: `Product` on Cherry Picked (prices are text like
  "$38.00" and some items are "Coming Soon", so a valid Offer needs a field
  change first).
- **Risk:** a `"` in a bound CMS field breaks the JSON. Before the write,
  every item's bound fields are scanned for `"`; after the staging publish,
  `wf:seo` parses the JSON-LD on every page.
- Visitors see nothing.

### BT-02: One H1 per page (49 of 61 wrong)

| Where | Now | Change | Visible? |
| --- | --- | --- | --- |
| Footer used on posts and portfolios ("BONUS / TRACK", class `heading-12`) | H1 | Not a heading (the same element as a text block, same class) | no |
| Portfolios template: The Ask, The work, The result, The Cherry on Top | H1 ×4 | H2 | no |
| /contact: "Reach out" (desktop and mobile copies both in the DOM) | H1 ×2 | the mobile copy becomes a text block, same class | no |
| /cherry-picked: "Serving The" / "Cherry on Top" | H1 ×2 | one H1 holding both lines (line break kept) | no |
| /services: "Our Services / And / Capabilities" (3 divs) | none | one H1 holding the three lines, same classes | no |
| /liner-notes | none, no visible title | **needs a decision**: add a visible title (e.g. "Liner Notes"), copy for the client | yes |

Result: 60 of 61 pages with exactly one H1; /liner-notes after the decision.

### BT-03: Footer newsletter title out of the outline

"Join the P&C Mailing list and Subscribe to Cherry Picked" (H5,
`the-drop-form-header`, and H3 on the shop footer) becomes a text block with
the same classes, in the component, so every page changes at once. Also
fixes the missing space at its line break ("andSubscribe"). Visitors see
no change.

### BT-04: og:image on 32 pages

- **Blog Posts template:** Open Graph image is bound to `image-1`, which is
  empty on most posts → bind it to `thumbnail-image` (set on all 43). Fixes
  the 31 posts.
- **/cherry-picked:** no OG image → the same logo image as the other static
  pages (or a shop image the client prefers).
- Also /trend-report and /thank-you (not in the sitemap, same gap).
- Data API (`update_page_settings`). Visible only in link previews.

### BT-05: alt attributes

- Today every image has `alt=""`: all 103 assets have no alt text, and every
  CMS image (Blog 77, Portfolios 29+, Cherry Picked 9) has `alt: null`.
- **Decorative images stay empty** (arrows, footer carousel icons, the
  disco-ball cursor): empty alt is correct for them.
- **Content images get alt text:**
  - static assets: through `update_asset` (Data API); images that use
    "alt from asset" pick it up;
  - CMS images: the alt on each image field value (CMS item update);
  - the `alt-text-for-blog-image` field is empty on all 43 posts and is
    unused; leave it.
- **Wording is content:** Claude drafts every alt text into
  `docs/handoff/alt-text.csv` (image, page, draft) for review, and writes
  only the approved rows.
- The Meta Pixel `<noscript><img>` in the site head has no alt; `alt=""`
  is added in the same head-code write as BT-01.

## How it goes

1. Read the element ids (read only) and finish this file.
2. Apply in Webflow after the go-ahead: head code and page settings (Data
   API), then heading changes on the canvas (element tools), then alt text.
   Anything the API can't do goes to `MANUAL-TODO.md`.
3. Publish to **staging only**.
4. Verify on staging, four widths: `wf:seo --canonical` (JSON-LD parses, H1
   count, og:image), `wf:outline` on every key page, `wf:a11y --all-widths`,
   `wf:baseline compare` (inside the noise floor in `AUDIT.md`), `wf:html`
   and the console.
5. The person checks what else is pending in the Designer.
6. The person types **publish** → live publish.
7. Verify live with the same checks; record before and after in `AUDIT.md`.
8. Tick `STATUS.md`, the Figma tracker (BT-01…BT-05) and a `Step BT-3` card.

## Decisions needed (one at a time)

1. /liner-notes: add a visible H1 (wording for the client), or leave it
   for the redesign (BT-15/17 area)?
2. Alt text: approve the drafted list before it is written?
3. Organization schema: name Pomp & Circumstance as the parent company
   (the footer says "A Pomp & Circumstance company")?

## Element ids (read 2026-11-20) and who does what

The API (`set_heading_level`, `set_tag`) only moves a Heading between H1 and
H6. Turning a heading into plain text means replacing the element in the
Designer, so those rows are **[Person]** steps in `MANUAL-TODO.md` (D–H).

| Change | Page / component | Element id | By |
| --- | --- | --- | --- |
| Portfolio "The Ask" H1 → H2 | Portfolios Template `64b84b0e2e330d5af94d4ece` | `9fcc2687-e99c-6c87-6b84-ee3717235bd4` | Claude (API) |
| Portfolio "The work" H1 → H2 | same | `705bf347-398d-8293-cce3-c8c009733996` | Claude (API) |
| Portfolio "The result" H1 → H2 | same | `8a04e105-01b5-4602-12f1-1f1fc673ca6d` | Claude (API) |
| Portfolio "THE CHERRY ON TOP" H1 → H2 | same | `38b3736a-d1cb-fcbf-210f-5fb025756bdb` | Claude (API) |
| Footer "BONUS TRACK" H1 → text block (as Liner Notes already has) | Portfolios Template; Blog Posts Template `64b84b0e2e330d5af94d4ecf` | `35b6fe80-…-0ae864c400e5`; `ce4065c8-…-d16163fc5061` | Person (D) |
| Newsletter title H5 → text block | Global \| Navigation `7facaee8-…`; Home, Portfolios, Blog Posts, Liner Notes, Contact, Services (one copy per page) | see `out/batch1-ids.md` | Person (E) |
| Shop newsletter H3 → text block | Shop Home, Cherry Pickeds Template | `b66d9f00-…-1144e19b9`, `fe5ee99c-…-c6c0dd` | Person (E) |
| Contact: mobile "Reach out" H1 → text block | Contact `64b84b0e2e330d5af94d4eb3` | `58d36c76-5803-23b9-4b64-28b1254a7c3e` (in mobile form container) | Person (F) |
| Shop: "Serving The" + "Cherry on Top" → one H1 | Shop Home `64b84b0e2e330d5af94d4eae` | `43b4b36b-…-1352674`, `3ec0db32-…-a663798dfd4e` | Person (G) |
| Services: three divs → one H1 | Services `64b84b0e2e330d5af94d4f18` | `a3e4230e-…`, `957c6b5a-…`, `ab35fda4-…` | Person (H) |

Home's H1 (`cbd20a92-…`, "BONUS TRACK") stays: it is the page's visible title.
Its wording is a client question (headings.md › The H1).
