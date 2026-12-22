# Working on this repo

Patrick Durkee's academic site: <https://www.pdurkee.com>. Quarto website at the
root, with a separate Quarto **book** (an open-access personality textbook)
nested at `personality/`.

`CLAUDE.md` is a symlink to this file. Read this first, whatever agent you are.

---

## Hard rules

These come from the repo owner. They are not suggestions.

- **Never modify `textbook-source/word/`.** Those `.docx` files are the
  immutable originals the book was converted from. Never edit, never delete.
- **Never write to the iCloud research-audit folder**
  (`~/Library/Mobile Documents/com~apple~CloudDocs/research audit/`). Read-only
  source material.
- **Never invent bibliographic facts** — years, journal names, author order,
  titles, DOIs, links, or publication status. Look them up (Crossref, OpenAlex,
  the publisher's own record) or ask. Never guess a repository URL or build an
  OSF link from a project name.
- **No destructive git.** No `git reset --hard`, no force push, no history
  rewriting.
- **Commit messages are short blurbs** describing what changed. No attribution
  trailers, no `Co-Authored-By`, no "Generated with" lines.
- **Confirm before deploying** anything the owner has not explicitly asked to
  publish. Pushing to `master` puts it on the live site within about 40 seconds.

---

## How deployment works

Netlify builds from `origin/master` and serves `www.pdurkee.com`. There is no
manual deploy step: **push to master and it goes live.** Config is in
`netlify.toml`; Quarto is pinned there to match the local version.

CI renders HTML only. It has **no LaTeX and no rsvg-convert**, so:

| artifact | built where | tracked? |
|:--|:--|:--|
| site + book HTML | Netlify, from source | no (`_site/` is ignored) |
| `personality/_downloads/*.pdf`, `*.epub` | **locally**, by you | **yes, committed** |
| `files/cv/cv.pdf` | **locally**, by you | **yes, committed** |

This is the single most important thing to understand: **editing a chapter and
pushing updates the website but not the PDF/EPUB downloads.** They are committed
build artifacts. If chapter content changed and the downloads should match, run
`scripts/build-downloads.sh` and commit `personality/_downloads/`.

The same applies to web edits made through GitHub's "Edit this page" links.

---

## Build commands

```bash
./build.sh
```

Builds everything: syncs a freshly knitted CV into `files/cv/`, stamps the
book's last-updated date from git history, renders the site, renders the book,
and copies the book plus its downloads into `_site/`.

A Quarto project has exactly one type, which is why the book is a second project
rendered separately and copied in — not rendered into `_site` directly. Order
matters: rendering the site clears `_site/personality`.

```bash
scripts/build-downloads.sh    # rebuild the committed PDF + EPUB (needs LaTeX + rsvg-convert)
scripts/build-workshop-zip.sh # rebuild files/r-workshop/r-workshop-1.zip
python3 scripts/qa_book.py    # compare rendered book against the Word sources
```

---

## Updating the CV

Source is `_cv-source/cv.Rmd` with the Pandoc/LaTeX template
`_cv-source/rap-latex-cv.tex`. Both are tracked. The knit output
`_cv-source/cv.pdf` is **gitignored**; the published copy is `files/cv/cv.pdf`,
which is tracked.

```bash
export RSTUDIO_PANDOC="/Applications/RStudio.app/Contents/Resources/app/quarto/bin/tools/aarch64"
cd _cv-source && Rscript -e 'rmarkdown::render("cv.Rmd", quiet=TRUE)'
cp cv.pdf ../files/cv/cv.pdf
```

`RSTUDIO_PANDOC` is required. Pandoc is not on `PATH`; it ships inside RStudio,
and without this `rmarkdown::render` fails with "pandoc version 1.12.3 or higher
is required". `build.sh` does the copy step for you if the knit is newer.

### Conventions inside the CV

- `\me` is a macro for the author's own name — use it, don't write the name out.
- `\pubitem{number}{icons}{citation}` — icons render in the margin.
  - Contribution: `\faLightbulbO` concept/design, `\faTable` data collection,
    `\faBarChart` analysis, `\faPencil` writing.
  - Paper notes go in a `\textsuperscript{}` on a second line:
    `\faRegistered` registered report, `\faCheckCircle` preregistered,
    `\faDatabase` open data, `\faFileCodeO` open code.
  - Authorship: `\faUnsorted` shared first, `\textdagger` undergraduate mentee,
    `\textdaggerdbl` graduate mentee.
- **Contribution icons are the owner's call.** Source them from the paper's own
  CRediT/contribution statement if it has one, otherwise ask. Do not infer them
  from author position.
- Entries are ordered by **acceptance date**, newest first. Where no acceptance
  date is published, first-online is the accepted proxy — say so when you use it.
- Very long author lists follow the ellipsis convention already used by the
  Tyner et al. and Sell et al. entries. Preserve the owner's actual position.
- `\pubitem{N.}` numbers repeat across sections (publications *and* posters), so
  anchor text edits on something unique, not on the number alone.
- Spacing tweaks live in `cv.Rmd`'s `header-includes`, **not** in
  `rap-latex-cv.tex`, which is shared with `short_cv.Rmd` and
  `teaching_focused_cv.Rmd`. They must be wrapped in `\AtBeginDocument{...}`:
  the template loads `parskip` and `titlesec` *after* `header-includes`, so a
  bare `\titlespacing` there dies with "Undefined control sequence".

---

## The textbook (`personality/`)

Its own `_quarto.yml`, its own theme files, its own chapter list.

- **`date-modified` is not a valid key under `book:`** — Quarto hard-errors.
  The last-updated line in `personality/index.qmd` is stamped by `build.sh` from
  git history instead. The `date:` field is the *published* date and should not
  move.
- **Draft chapters.** The chapter list in `personality/_quarto.yml` sometimes
  carries uncommitted local additions for chapters that are not ready to
  publish. Never commit those lines, never mention such chapters in commit
  messages, and **reset `personality/_quarto.yml` to `HEAD` before running
  `scripts/build-downloads.sh`**, or an unpublished chapter lands in the
  committed PDF and EPUB. Restore the working copy afterwards.
- `number-sections: true` must stay on. With it off, `index.qmd` counts as a
  chapter and every cross-reference shifts by one.
- **Conditional content**: use `when-format="html:js"` to target the web build
  alone. `when-format="html"` also matches EPUB, which is HTML-based, and a
  comma list in `unless-format="pdf,epub"` does not match PDF. Website-only
  navigation (start-reading buttons, the contents list, GitHub edit links) must
  be wrapped this way or it leaks into the downloads.
- `repo-url` / `repo-branch` / `repo-subdir` / `repo-actions` generate the
  "Edit this page" and "Report an issue" links. `repo-subdir: personality` is
  required because the book is not at the repo root.
- Reader contributions arrive as fork-and-PR. Nothing merges without the owner.

---

## Theming

Bootswatch `litera` base plus layered SCSS, listed in both `_quarto.yml` files:

```
light: [litera, styles.scss, theme-editorial.scss, ...]
dark:  [litera, styles.scss, dark.scss, theme-editorial.scss, theme-editorial-dark.scss, ...]
```

`scss:defaults` merge with later files winning, so one well-placed rule can
compile correctly into both bundles.

**Dark mode has bitten this site repeatedly.** Bootstrap and Quarto hardcode
light colours for code, and specificity decides the winner:

- `pre > code.sourceCode > span` is (0,1,3) and outranks `code span.dv` (0,1,2).
- `p code:not(.sourceCode)` is (0,1,2) and outranks `:not(pre) > code` (0,0,2),
  because `:not()` takes its argument's specificity.

Match Quarto's own selectors rather than inventing looser ones, and check any
code styling in **both** themes before shipping.

---

## Toolchain

| tool | version here | needed for |
|:--|:--|:--|
| Quarto | 1.6.42 | site + book (keep in step with `netlify.toml`) |
| R | 4.5.0 | knitting the CV |
| rmarkdown / knitr / tinytex | 2.29 / 1.50 / 0.57 | same |
| pdflatex | via TinyTeX | CV and book PDF |
| rsvg-convert | `brew install librsvg` | book PDF (SVG figures) |
| pypdf | 6.16.2 | verifying built PDFs |

`scripts/` conversion tools need `lxml`, which macOS system Python lacks — use
the project venv (see `scripts/README.md`).

Git authenticates through the macOS Keychain (`credential.helper = osxkeychain`)
over an HTTPS remote. **Never ask for or accept a token pasted into a chat** —
it would be written to the transcript. The owner authenticates the machine once
(`gh auth login` or an SSH key) and agents simply run `git`.

---

## Verify before reporting done

The owner expects claims to be checked, not assumed.

- After a push, poll the live URL until it actually changes before saying it is
  live. Netlify takes roughly 40 seconds.
- After rebuilding a PDF, extract its text (pypdf) and confirm the change is
  present — and, for the book, confirm that unpublished chapters are *absent*.
- After touching navigation or links, re-render and check for broken internal
  references. Beware false positives: `&` in filenames appears HTML-escaped in
  the rendered output, and `/personality/` only exists in `_site` after
  `build.sh` copies the book in.
- Kill any preview server you start. Leaving one running blocks the port and the
  owner sees "Address already in use".

## Content and tone

Prose on this site is the owner's own voice. When drafting or revising copy,
keep it plain and direct, cut throat-clearing, and avoid the register of
marketing copy. Offer a draft and let the owner shape it rather than editing
published prose unasked.
