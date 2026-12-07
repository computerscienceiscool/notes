# CSWG slides publishing and archival: proposal for Steve

**Status:** Proposal for discussion — 2026-12-06. **Not adopted.** Nothing has
been created in the `ciwg` organization, no template has been changed, and no
process is in effect. Every step below waits for agreement.

**Evidence behind it:**

- Current state of CSWG workshops and slides (private notes)
- [How IETF Datatracker handles meeting slides](datatracker-slide-workflow-findings.md)
- [Workslides gaps and path forward](workslides-gaps-and-path-forward.md)
  and the full workslides assessment (private notes)
- [HedgeDoc and Collab Editor findings](hedgedoc-collab-editor-findings.md)

## Steve's direction: the short-term scope

Steve's highlighted notes (recorded in TODO 133) set the scope, and this
proposal follows them:

- **Short term, build one thing:** `ciwg/workshop-0000-authoring/README.md`,
  with checklists for each path: use the template, or import a non-template
  workshop, video, existing repository, or Pages site.
- **Start with a flowchart** ("do you have X? then do Y"), in Graphviz, so an
  LLM can help write and maintain the README from it.
- **It must be easy,** or not everyone will use it. Ask everyone to use it.
- **Stages:** draft, dogfood it, present it, get feedback from everyone,
  iterate. Presenting just the flowchart first may be enough.
- **The template stays,** as one path through the flowchart.
- **It is a subsidiary page.** A higher-level CSWG "dashboard" (like the Tao
  of IETF or a "how to join" page) will come later and point to it.
- **Don't over-engineer presentations now.** Bigger-picture pieces such as
  landing pages and group philosophy come later from other work.

**Drafts ready for review (not in `ciwg`):**

- Flowchart: [authoring-flow.dot](authoring-flow.dot)
- README: [workshop-0000-authoring-README.md](workshop-0000-authoring-README.md)

**Stage plan:**

1. Draft: done.
2. Present the flowchart to Steve, then to the group.
3. Dogfood it on the next real workshop.
4. Collect feedback from everyone and iterate.
5. Only after agreement: create `ciwg/workshop-0000-authoring` and ask
   everyone to use it.

**Everything below this point is later.** The index, the archive copy,
`presentation.json`, and the standalone tool are options for when the README
works and the bigger CSWG pages exist. They are not part of the short-term
step.

## The problem in one paragraph

CSWG has 25 `workshop-*` repositories mixed in with 28 unrelated repositories
in a flat `ciwg` organization. There is no index. Sixteen have no
description, nine have no Pages site, and the presenter's name usually exists
only inside the slides. Every step is up to the presenter: remembering the
template, naming the repository, running Go, turning on Pages, and editing
URLs by hand. Each repository also carries its own copy of the slide
generator. Lightning talks can add several decks a week, so whatever we do has
to be cheap to follow.

## What Datatracker teaches us

IETF has solved the archive problem for decades. The parts worth copying,
without installing anything:

1. **Keep a copy, not a link.** Datatracker stores uploaded slide files only;
   there is no link field for slides. Copies don't rot and can't change after
   the talk.
2. **PDF is the archive format.** HTML is not accepted for slides; PowerPoint
   is converted to PDF on upload, and IETF Hackathon guidance says decks must
   be PDF.
3. **Every revision keeps its own address.** `…/materials/<name>-00`, `-01`,
   and so on stay reachable forever; the name without a revision gives the
   latest.
4. **A name that says what it is.** `slides-<meeting>-<group>-<title>` makes a
   deck findable without an index.
5. **Who and when are recorded.** Each upload records who uploaded it and, for
   a participant's deck, which chair approved it.
6. **A correction window, then frozen.** Uploads stay open for a while after
   the meeting, then the proceedings are finalized.

## Later: a fuller workflow, once the README works

### 1. Create

- One repository per talk in `ciwg`, keeping today's
  `workshop-YYYY-MM-DD-slug` naming. Slug rule: lowercase, short, no
  presenter name.
- The repository holds only the talk: `README.md` (slides and `???` speaker
  notes) and `images/`.
- The presenter authors with the standalone `workslides` tool, installed once
  per person, instead of copying the generator into each repository. **Until
  the tool has a versioned release, the current template stays the supported
  path.**
- A deck made some other way (Google Slides, PowerPoint, a PDF) is fine. It
  goes in as a PDF plus the same record, the same way Datatracker accepts
  uploaded files. This is also the path for lightning talks and old decks.

### 2. Publish

- After the talk, the presenter generates the outputs and commits them:
  - `index.html`: the audience web page, for GitHub Pages
  - `presentation.pdf`: the audience PDF, with no speaker notes
  - `presentation.json`: the record, with SHA-256 hashes of the outputs
- Turning on Pages is optional. The PDF is the copy that counts.
- Speaker notes stay private by default. Publishing
  `presentation-notes.pdf` is a deliberate choice the presenter makes for
  each deck.

### 3. Record and index

- The presenter fills in the record's human fields: title, presenters, date,
  links, and a one-line summary (the tool drafts one; a person approves it).
- One index page lists every talk: date, title, presenter, links to the
  repository, PDF, and video. To start, it can be a hand-edited list in a
  single repository. Later it can be generated from each repository's
  `presentation.json`.
- Cheap wins that need no tool: a repository description and a
  `cswg-workshop` GitHub topic on every talk repository.

### 4. Archive

- The archive unit is `presentation.pdf` + `presentation.json` (+ the source).
- A correction window, for example two weeks after the talk, then the record
  is frozen. Later fixes are a new revision, never an overwrite.
- `workslides metadata --validate` proves the files still match their hashes.

### What makes adoption easy

- One short authoring README with a checklist, the document the proposed
  `ciwg/workshop-0000-authoring` repository was meant to hold. It does not
  exist yet.
- The authoring flowchart, rendered. It is a draft today and has never been
  rendered.
- A starter repository with only `README.md` and `images/`.
- A "PDF-only" path for anyone who doesn't want to touch Go or Markdown.
- One person to walk the next presenter through it the first time.

## Alternatives and tradeoffs

| Option | Gains | Costs |
|---|---|---|
| **A. Keep today's template only** | Nothing to change; people know it | Generator copied into every repository; no PDF or record; discovery stays hard |
| **B. One repository per talk, standalone tool, PDF + record** (recommended) | Keeps current naming and Pages habit; adds the archive copy and the record; no generator copies | Needs a released, versioned tool; someone keeps the index |
| **C. One archive repository with a folder per talk** (like the old `ciwg/workshops`) | Far fewer repositories; one place to browse; easy for lightning talks | One Pages site for everything; bigger repository; less per-talk ownership |
| **D. Run Datatracker now** | The real IETF workflow: uploads, approvals, proceedings, revisions | About nine containers to run and maintain, including two databases, a blob store, and a message queue; built for IETF, not a small group |

B and C can mix: real workshops get their own repository, and lightning talks
and old decks go into the shared archive.

## The future: Datatracker or a Grid-based replacement

- **Immediate needs** (above) depend only on GitHub and the slide tool.
  Nothing waits on Grid infrastructure.
- **What carries forward:** the PDF, the source, and `presentation.json`. Its
  fields map onto what Datatracker stores:

  | `presentation.json` | Datatracker |
  |---|---|
  | `title` | document title |
  | `summary` | abstract |
  | `date`, workshop | meeting and session |
  | `presenters` | uploader |
  | review history | approval record |
  | Git revision | revision number |
  | `artifact_sha256` | (none; our addition) |

- **Public access:** the audience PDF and web page are meant to be public;
  speaker notes, MCP links, and anything personal are not, unless someone
  decides otherwise for a specific deck.
- **Datatracker and HedgeDoc stay experiments** (TODO 134), run only locally,
  with no rollout without agreement.

## Decisions needed

### Technical

1. Release and version `workslides` so presenters can install a pinned
   version, or keep the template as the only path for now.
2. Whether generated `index.html` and PDFs are committed to each repository.
3. Where the index lives and when it becomes generated rather than
   hand-edited.
4. Whether `presentation.json` should also hash the source and record a real
   tool version (both missing today).
5. Fix the three small defects found in the fork's exports before anyone
   relies on them.

### Human process

1. Who may create repositories in `ciwg`, and who owns the index.
2. Option B, C, or the mix.
3. Workshop identity: date-based names as today, or a numbered ID.
4. What is public by default, and who decides exceptions such as publishing
   speaker notes.
5. How long the correction window is.
6. Whether old decks and lightning talks are imported, and by whom.
7. Video: where it lives and what consent is needed (a separate decision,
   TODO 124).

## What I am asking

Agreement on the short-term step: review the draft flowchart and README, then
present the flowchart to the group. The fuller workflow (Option B with the C
mix) is for discussion later, not now. **Nothing goes into the team directory or
the `ciwg` organization until you agree.** The first concrete step after
agreement would be a trial on one real talk in a non-shared repository.
