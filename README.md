# Mario Ullrich — academic website

A small, static multi-page personal website (plain HTML/CSS/JS, no build step).
Bilingual (English/German) with a language toggle, a regenerating random
point-set background, MathJax for inline formulas, and a scraping-safe email.

Live at <https://mario-ullrich.github.io/>, served by GitHub Pages from branch
`main`, folder `/ (root)`. Pushing to `main` publishes; a minute later the change
is online.

## Pages

All pages are flat in the repository root and link to each other with relative
paths, so they must stay together in the same folder:

- `index.html` — home (News + About + Contact, with an "At a glance" card)
- `research.html` — research topics and most important results
- `slides.html` — slides of selected talks
- `publications.html` — preprints, refereed papers (with an All / Selected
  switch), theses
- `lean.html` — the Lean 4 / Mathlib formalization projects and their entries in
  the Palomar registry
- `cv.html` — appointments, education, awards, grants & funding, talks
- `teaching.html` — teaching, incl. the new "Mathematics for Quantum Science 1–3"
- `service.html` — editorial boards, organization, committees, refereeing
- `press.html` — press and media
- `contact.html` — address and contact

The design and the behaviour are shared, not copied:

- `styles.css` — the whole stylesheet. Rules that apply to one page only sit
  at the bottom, scoped by the class its `<body>` carries (`p-home`,
  `p-research`, `p-slides`, `p-pubs`, `p-cv`, `p-lean`, `p-teaching`, `p-service`,
  `p-press`, `p-contact`).
- `site.js` — the language toggle, the fade-in observer, the e-mail
  assembly, the point-set background, the lazy MathJax loader, the visitor
  counter, the All / Selected switch of the publications page and the
  dependency-graph pictures of the Lean page. Each page
  defines its own `DE` translation table in a short inline script directly
  before loading it.

A change to the shared design is therefore a change in one file.

The full CV as a PDF lives in `docs/`, the slides of talks in `docs/talks/`, both
published alongside the pages.

## Editing notes

- **Preview.** Run `python -m http.server` in this folder and open
  <http://localhost:8000/>. Serving over `http(s)://` rather than opening the
  files via `file://` keeps the clipboard "Copy" button and the language
  preference (stored in `localStorage`) working.
- **Language.** English text lives in the HTML; German overrides are in the
  `DE = { … }` dictionary in the inline script at the foot of each page. Every
  translatable element carries a `data-i18n="key"` attribute. In those German
  strings, quotes and backslashes are escaped: `\"` for a quote, `\\(` for the
  opening MathJax delimiter. A key missing from a `DE` dictionary falls back
  to the English text; `nav.lean` relies on that, the label being a proper name
  that reads the same in both languages.
- **Formulas.** MathJax is loaded from a CDN, but only on pages that actually
  contain `\( … \)`, so math-free pages skip the ~1 MB download. Adding a formula
  to a page changes that.
- **Photo.** The home hero shows the round portrait `2026.jpg`, set in
  `index.html` inside `<div class="portrait hero-portrait">`. To swap it, drop a
  new image in the root and change the `src` there.
- **CV PDF.** `docs/CV-2026-05.pdf` is linked by the "Full CV (PDF)" button in
  the `cv.html` hero, the only place the file name appears. Since the name is
  dated, a newer PDF either keeps it or the `href` there has to be updated.
- **Email.** The address never appears in readable form in the source. It is
  stored Base64-encoded in `data-eml` on `a.email` elements and assembled at
  runtime by JavaScript. The Copy button decodes the same attribute on click.
- **Visitor statistics.** The pages are counted by GoatCounter, loaded at the
  top of `site.js`. The account name sits there in the single constant
  `GOATCOUNTER_CODE`; emptying that string removes the counter from every page.
  The figures are at <https://mario-ullrich.goatcounter.com/>. GoatCounter sets
  no cookies and keeps no personal data, so the site needs no consent banner,
  and its script ignores `localhost`, so a local preview is never counted.
- **Search engines.** Each page names its own address in a
  `<link rel="canonical">` in the `<head>`, so that the several addresses a page
  is reachable under (with and without `index.html`, with tracking parameters
  appended) count as one page. A new page needs that line too, pointing at
  itself.

  `sitemap.xml` lists every page and every PDF under `docs/` with the date it last
  changed and is generated
  from the git history, never edited by hand: the workflow
  `.github/workflows/sitemap.yml` rewrites and commits it whenever a page or the
  CV changes on `main`. To refresh it locally, run `python .github/make-sitemap.py`.
  `robots.txt` allows every crawler everything and points at the sitemap. Both
  files carry the site's address in full, so moving the site to another domain
  means changing `BASE` in the generator, the address in `robots.txt` and the
  canonical link in each page.

- **The Lean page.** `lean.html` opens with a table of contents and has one
  repeatable block per project.

  The *table of contents* in the hero is the caption `lean.toc.h` and the list
  `ul.bullets.toc`, one item per project linking to its id (`#snumbers`,
  `#discretization`), keys `lean.toc.*`. The intro
  card `#lean` holds three paragraphs, `lean.lead1` to `lean.lead3`: what Lean is,
  that the projects are hosted on GitHub with a blueprint and a dependency graph, and
  what Palomar is. The projects follow without a section heading.

  A *project* is one `section.project` with an id, holding a `div.feature`: an `h3`
  with the project name plus `a.repo` with the repository in brackets, then `p.proj-links`
  with the blueprint and dependency-graph links and, after a separator, `span.meta`
  with the size and the Lean version, then the prose paragraphs. Its keys are
  namespaced by project, `lean.snum.*` and `lean.disc.*`, so a further project takes
  its own prefix, its own id and its own item in the table of contents.

  After the links comes the *picture of the dependency graph*, an `a.depgraph` linking
  to the project's `dep_graph_document.html`, with an empty `span.depgraph-pic` and the
  caption `span.depgraph-cap` (key `lean.graph.cap`). The picture is drawn live: when
  it comes near the viewport, `site.js` fetches the linked page, takes the graph source
  from its ``.renderDot(`…`)`` call and lays it out with the Graphviz that the blueprint
  itself publishes in `js/`, so it always shows the current graph in the layout of the
  full page, with the labels hidden. The link carries `hidden` in the HTML and is shown
  by the script, so without JavaScript, or when the blueprint cannot be reached, the
  block simply has no picture. On wide screens it floats to the right of the prose; on
  narrow ones it stands on its own line, at most 260 px wide, so about the size it
  has beside the text.

  A project's *Palomar entries* are a `div.registry` at the foot of its block: the
  kicker `lean.reg.kicker` once, then one `div.entry` per registered result. An
  entry is a head line `div.entry-head` with the title of the theorem
  (`span.entry-title`, its own key such as `lean.maxdiff.h` or `lean.bss.h`) and the
  bare id as a small link `a.entry-id` to the permalink
  `https://palomar-registry.org/entry?id=<ID>&version=<N>`, followed by one
  `div.stmt` for each of its main advertised theorems (for ContMeasurements the
  first two of four): its Lean name in `code`, linking to the
  declaration in the repository at the commit the registry verified
  (`blob/<commit>/<file>#L<line>`), then the formula in `span.f`. Only the kicker, the
  titles and the toggle button are translated. On phones each formula moves under its
  Lean name and scrolls if it is wider than the card. A registry with several entries
  ends in a `button.btn.reg-more` (keys `lean.reg.more` and `lean.reg.less`,
  `aria-controls` the id of the `div.registry`); `site.js` then shows the first entry
  and puts the others behind that button, and without JavaScript all entries stay
  visible. A project without a registered result simply has no `div.registry`. Take the values from the registry record rather than the
  entry page, which is rendered by JavaScript and arrives empty:
  `https://data.palomar-registry.org/entries/<ID>-v<N>.json`; the line of a
  declaration at that commit comes from `git grep -n "theorem <name>" <commit>`.

- **The Slides page.** `slides.html` shows the slides of selected talks as one
  `ul.timeline` with one `li.tl` per talk, each talk in its most recent version. An
  entry has the year in `span.yr`, the title in `strong` (English in both
  languages), the event and place in `span.sub` and the link `a.res-ref` to the PDF
  (key `slides.pdf`, shared by all links). The lead ends with the link "All talks"
  to the list of talks in the CV (`cv.html#talks`), and that list links back here.
  The PDFs live in `docs/talks/` and are named `<YYYY-MM>-<topic>.pdf`.
- **The list of talks in the CV.** Each entry gives the event in `strong`, then the
  place, then the kind of talk (plenary talk, keynote, invited talk, …) in
  `span.note`, which alone carries the translation key `talk.<n>`.
- **Publication numbering.** The grouped lists on `publications.html` count
  downwards (`counter-increment: pub -1`), so after adding or removing an entry
  the `counter-reset` value — in the CSS *and* in the inline `style` on the `<ol>`
  — must be the number of entries plus one.
- **Selected publications.** In the list of refereed papers the selected ones
  carry `class="sel"` on their `<li>`; marking or unmarking a paper is the whole
  change. The switch `div.seg-toggle` next to the heading names the list in
  `data-target` (its id, `journals`) and looks like the language switch. It is
  `hidden` in the HTML and shown by `site.js`, which puts the class `only-sel`
  on the list for "Selected"; without JavaScript the full list shows. The other
  entries are then hidden without leaving the count, so each selected paper keeps
  its number from the full list. Labels: `pubs.all`, `pubs.sel`.
- **News.** The list on `index.html` uses `class="course-list news"`. The `news`
  variant only narrows the left column, which holds a year there, while the press
  page reuses plain `course-list` for its wider source labels.
- **Fading in.** Elements with `class="reveal"` fade in once their top edge
  reaches the viewport, driven by the `IntersectionObserver` at the end of each
  page.
- **Background.** A single fixed layer (`.page-bg`) is filled with random points
  by JavaScript on every page load, so the pattern changes each time.

## License / content

All textual content is about and by Mario Ullrich. Code may be reused freely.
