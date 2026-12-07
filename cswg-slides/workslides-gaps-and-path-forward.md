# Workslides gaps and path forward

**Status:** Extract for discussion — 2026-12-06. This report is the decision
part of the
Workslides reusable slides-tool assessment (private notes),
broken out so it can be read on its own. It is not a tool selection, release
plan, or authorization to modify a shared template. The full assessment holds
the purpose, boundaries, and the step-by-step verification evidence.

## What was assessed

Every finding below is pinned to these exact versions, so the result can be
checked again after any of them changes.

| Item | Repository | Commit | Notes |
|---|---|---|---|
| Steve's `workslides` baseline | `github.com/stevegt/workslides` (`main`) | `69cb928c03f8f95129fc938e0910c431e1bddd6c` | 2026-07-09, "Update README with revised usage instructions"; assessed read-only |
| JJ's private `workslides` fork | `github.com/computerscienceiscool/workslides` | `069cab52ce1911b4ef15cde6e9f62502fac81407` | 2026-12-05; 20 commits ahead of the baseline, plus uncommitted `USAGE.md` and `metadata.go` changes, so this commit does not fully describe the working tree; private experiments, not part of the baseline |
| Current-template reference copy | `github.com/computerscienceiscool/presentation-template`, `current-template/workshop-YYYY-MM-DD-template/` | `513e85a55f3921481e292509cb8b984afb1c9362` | 2026-11-25; private reference copy, not the shared `ciwg/workshop-YYYY-MM-DD-template` |
| Full assessment this extract comes from | `26-09`, `reports/research/workslides-reusable-slides-tool-assessment.md` | `3e53d58fd2850662a4f7972c23e3cf7ec191c615` | 2026-12-06, "Assess standalone workslides tool" |

### File hashes (SHA-256)

Steve's baseline at `69cb928`:

| File | SHA-256 |
|---|---|
| `main.go` | `4249939671870073fd8236e1b6512a0ed9b7fe63c95f34b57833e8ccf37b62d8` |
| `index.thtml` | `ef3c579a649d3fec92f026950a83c4632ba5d58f80283bb05376b911e5aba766` |
| `main_test.go` | `3b5aa378f436d2a3722b9f28635c1f9fbb28bb42d7469a26a3a637193e245a4f` |
| `go.mod` | `97c6bd3d922c452f8b7efa5506d2c704b750c90ea1537ce27a072250ff4f156f` |
| `images/How-it-works.svg` | `1732e37e58d0fe1d1d8f2ef7285b4b9edd44e01f815885845b985ad69999260b` |

Current-template reference copy at `513e85a`:

| File | SHA-256 |
|---|---|
| `main.go` (249 lines) | `d24af733b0f7e810d937bec7809bac6d3b509f618ad5bd5b81f7a1b4221f6d37` |
| `index.thtml` (76 lines) | `de0e66103cc624fe90c7bdf10272f25cc06167ae9c889aa01e282727ba607df3` |
| `images/How-it-works.svg` | `1732e37e58d0fe1d1d8f2ef7285b4b9edd44e01f815885845b985ad69999260b` |

The shared SVG hash is the same in both, which is part of the evidence for
their common lineage. The two `main.go` and `index.thtml` files differ, as
expected: the baseline is the generic extraction, and the template keeps its
own repository-local server.

## Remaining checks completed — 2026-12-06

These close the open test items in TODO 132. All of them ran in a throwaway
scratch directory with throwaway clones built with Go 1.25.8 through `goenv`.
They used a copy of the current template's `README.md` and `images/`. Nothing
was published, installed, or changed in any repository.

**Current CSWG styling.** Steve's baseline `index.thtml` is identical to the
current template's `index.thtml` except for the fetch target
(`/slides.md` instead of `README.md`). The baseline therefore carries the
current template's styling and Remark.js settings unchanged. No separate
"CSWG styling profile" is missing from the shell itself.

**Speaker notes (Steve's baseline, `69cb928`).** The template's one `???`
note sits on a slide that builds in three steps (Remark.js `--`
increments). In presenter mode (`#p8`) the note appears under "Notes for
current slide" on the last step, slide 8 of 12. The audience view of the same
slide shows no note. Presenter mode works as the template documents.

**GitHub Pages asset paths, simulated locally.** A real public Pages test is
still not done, because publishing needs agreement. Instead, the fork's
static export was served by a plain static file server from a project subpath,
`/workshop-test/`, the same shape as a GitHub Pages project site:

- `workslides --html index.html README.md` (fork, `069cab5`) wrote a single
  `index.html` with the audience Markdown embedded. It has no `fetch`, no
  `/slides.md`, and no `ws://` connection, so it needs no live server.
- The page rendered at `/workshop-test/#4`, and the deck-relative
  `images/How-it-works.svg` loaded with HTTP 200. The only 404 was the
  browser's automatic `/favicon.ico` request.
- The exported page contains no speaker notes; even its presenter view
  (`#p8`) shows an empty notes panel.

This shows deck-relative assets survive a subpath host. Steve's baseline still
cannot do this, because it has no export command.

**GitHub Pages, actually published (JJ-approved, 2026-12-06).** The same kind
of export was pushed to a throwaway public repository,
`computerscienceiscool/workslides-pages-test`, and served by GitHub Pages at
`https://computerscienceiscool.github.io/workslides-pages-test/` (branch
`main`, root folder). It contained only `index.html`, `images/`, and the
audience `presentation.pdf`.

| Served file | HTTP | SHA-256 matches local copy |
|---|---|---|
| `index.html` | 200 | yes, `2e768e5edb9b063038ab5c0727ccb3416257a19a1ea3a7c96c92185263601f26` |
| `images/How-it-works.svg` | 200 | yes, `1732e37e58d0fe1d1d8f2ef7285b4b9edd44e01f815885845b985ad69999260b` |
| `presentation.pdf` | 200 | yes, `e088877b40390b547629937eb7bf8d032313eadda98b3a0167c8141e2743f034` |

Headless Chrome rendered slide 4 with the diagram from the live site, and the
presenter view (`#p8`) showed an empty notes panel. The only 404 was
`/favicon.ico`. Deck-relative asset paths work on a real Pages project site.

**Archive outputs and hashes (fork experiments, `069cab5`).**

| Check | Result |
|---|---|
| `--pdf presentation.pdf` | 13 pages at 1152 × 648 pt (16:9); every build step is its own page; no `???` note text |
| `--notes-pdf presentation-notes.pdf` | 1 page, US Letter landscape, containing only the note |
| `workslides metadata README.md` | wrote `presentation.json` with all three artifacts and their SHA-256 hashes, which matched `sha256sum` |
| `workslides metadata --validate README.md` | "artifact validation passed", exit 0 |
| `--validate` after appending one line to `index.html` | "html: SHA-256 mismatch", exit 1 |

Defects found in the fork's experiments (not in Steve's baseline):

1. The audience PDF ends with an extra blank page: 12 slides, 13 pages.
2. The notes PDF labels the note "Slide 6" (its position in the Markdown
   source), while the presenter view and the audience PDF both show that
   slide as 8 because each build step counts. A presenter matching notes to
   pages would look in the wrong place.
3. `USAGE.md` documents the first summary status as `generated-unreviewed`, but
   the code and its test write `generated-outline-needs-human-review`.

## Known gaps relative to the intended workflow

Verified source inspection and temporary execution show `workslides` is
currently a live local server. It deliberately keeps generated HTML in memory
and does not provide:

- a static HTML bundle/export command;
- an audience PDF export;
- a separate presenter-notes PDF export;
- an archive/metadata export for a future Datatracker-like workflow; or
- a demonstrated current-CSWG styling profile.

These are product requirements to evaluate and design, not defects in the
existing local-server scope.

### GitHub Pages and remote-source conclusion

Steve's baseline cannot be published unchanged to GitHub Pages: its audience
page fetches `/slides.md` from the live server and opens a `ws://` reload
connection. It writes no static HTML artifact. No actual public Pages test was
performed, because publication is outside this assessment's authority and the
source result is already decisive.

Remote Markdown URL support is **not needed for the smallest useful workflow**.
Keeping the source locally in the presentation repository gives authorship,
revision history, deck-relative assets, and offline reproduction. A later
builder could optionally fetch an explicitly pinned remote source, but that is
a separate security and provenance design—not a prerequisite for local
authoring, static export, or archival artifacts.

## Output model to discuss

The following is a proposal for discussion, not an adopted command interface:

| Output | Intended use | Notes |
|---|---|---|
| Live local deck | authoring and presenting | 16:9, with current presenter-mode behavior |
| Static audience HTML | optional web host such as GitHub Pages | normal audience view; no separate hosting dependency assumed |
| Audience PDF | archival/Datatracker-oriented submission | excludes `???` speaker notes |
| Optional notes PDF | presenter/private archive | explicitly includes speaker notes; separate from audience PDF |

The audience PDF should have a 16:9 rendering profile by default to match the
live deck. A letter-landscape profile could be an explicit print option rather
than silently changing slide layout.

## Portability rule

Each presentation should ultimately carry only:

```text
README.md              # slide source, including current presenter notes
images/                # optional presentation-specific assets
index.html             # generated audience-web artifact when wanted
presentation.pdf       # generated audience/archive artifact when wanted
presentation-notes.pdf # optional, separate presenter artifact
presentation.json      # metadata and provenance record, with SHA-256 hashes
```

The reusable tool owns the Go program, HTML/CSS/Remark.js implementation,
live server, static export, and PDF rendering. A tool-version/provenance record
should accompany generated artifacts so old decks can be reproduced after the
tool changes.

### `presentation.json`: the hash-carrying provenance record

`presentation.json` is that record. It sits beside the source and lists each
generated artifact with its SHA-256 hash, so an archive or a later
Datatracker-like system can check that the files it holds are the ones that
were generated and reviewed.

It exists today **only in JJ's private fork**
(`computerscienceiscool/workslides` at
`069cab52ce1911b4ef15cde6e9f62502fac81407`, `metadata.go`), not in Steve's
baseline at `69cb928`. It is an experiment for discussion, like the fork's
static HTML and PDF export.

What the fork's `workslides metadata /path/to/slides.md` command records:

| Field | Content |
|---|---|
| `title`, `source` | taken from the first heading and the Markdown filename |
| `summary`, `summary_status` | a first outline draft marked `generated-outline-needs-human-review` (the fork's `USAGE.md` says `generated-unreviewed`, which the code does not write), later `human-approved` or `human-rejected` |
| `presenters`, `date`, `links` | set explicitly by a person; never guessed |
| `tool_version` | currently the placeholder `development`; a real version is needed once distribution and versioning are decided (path step 4) |
| `artifacts` | the generated files found beside the source: `index.html`, `presentation.pdf`, `presentation-notes.pdf` |
| `artifact_sha256` | the SHA-256 hash of each of those files |
| `review_history` | each approve or reject decision, with its note |

Hash behavior:

- The command fills in `artifact_sha256` when the artifacts already exist
  beside the source, so artifacts are generated first and the record is
  written last.
- `workslides metadata --validate README.md` checks that every recorded
  artifact still exists and still matches its recorded hash, without changing
  the record.
- Regenerating an artifact changes its hash, so the record has to be written
  again after any re-export. A stale record fails validation instead of
  silently vouching for different files.
- The record does not yet hash the source `README.md` or `images/`. Adding a
  source hash, together with a real `tool_version`, is what would let an old
  deck be reproduced and checked after the tool changes.

### Publishing speaker notes is a human-in-the-loop step

The audience PDF and static HTML exclude `???` notes, but
`presentation-notes.pdf` contains them. Whether the notes PDF goes into a
public archive is a person's decision for each deck, never the tool's:

- The expected default is to keep the notes PDF private.
- Some decks may deliberately publish their notes, so the workflow should
  allow it rather than forbid it.
- The tool should never publish or upload the notes PDF on its own; a person
  makes and records the choice, the same way the summary is approved or
  rejected in `review_history`.
- If the notes stay private, leave the notes PDF's entry out of the public
  copy of `presentation.json` too, or the public record lists a file the
  archive does not hold.

## Datatracker constraint

IETF Datatracker's current slide-upload formats are PDF/PPT/PPTX (older chair
guidance also lists text and DOC); HTML is not a slide-upload format. The IETF
Hackathon pattern supports an HTML web version but generates/uploads a PDF for
Datatracker. Therefore, static HTML is useful but cannot replace a PDF export
in a migration-ready workflow.

## Recommendation for Steve

**Usable as-is:** yes, for a developer who has a local checkout and Go 1.25+
and wants a generic local Remark.js authoring server with live reload and
deck-relative assets. It demonstrably renders the current template's Markdown
and SVG diagram without copying the server into that test deck.

**Not usable as-is for the intended broader workflow:** it has no static
publication artifact, PDF/archive output, or established versioned
installation/distribution path. It therefore cannot yet replace the existing
template's GitHub Pages path, and it is not a Datatracker-oriented workflow.

**Smallest proposed path forward, after scope agreement:**

1. Preserve the existing template while the standalone tool is evaluated; do
   not migrate or modify shared presentation repositories yet.
2. Define a portable static-audience HTML output that keeps the current
   Remark.js visual behavior and deck-relative assets, then prove it in a
   non-shared sample repository.
3. Add only the archival outputs the group actually wants: an audience PDF
   without `???` notes and, separately, an optional presenter-notes PDF,
   each recorded with its SHA-256 hash in `presentation.json`.
4. Decide tool distribution and versioning before asking presentations to call
   a shared command. A workstation-relative `../workslides` path is useful
   development duct tape, not a shared workflow boundary.
5. After those bounded proofs, decide whether the tool, the existing template,
   or both should be the supported CSWG authoring path; then plan migration
   without copying the Go generator into each presentation repository.

The current private fork's static export, PDF, metadata, and review experiments
may inform those discussions, but they remain experiments until their scope,
behavior, and ownership are reviewed. They are not evidence that the committed
Steve baseline already provides those capabilities.
