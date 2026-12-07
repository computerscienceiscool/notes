# CSWG slides: authoring, publishing, and archiving

Work from December 4–6, 2026 on how CSWG creates, publishes, and keeps
workshop slides. Everything here is **for discussion; nothing is adopted**,
and nothing has been created in the `ciwg` organization.

## 1. Workshop authoring README and flowchart

[workshop-0000-authoring-README.md](workshop-0000-authoring-README.md) ·
[authoring-flow.dot](authoring-flow.dot)

A first draft of the README for the proposed `ciwg/workshop-0000-authoring`
repository, driven by a Graphviz "do you have X? then do Y" flowchart. It
covers a new deck from the current template, importing slide files as a PDF,
an existing repo or Pages site, GitHub Pages, video, and a short workshop
record, each as a short checklist. The template stays as one path through the
flowchart, and the README says the flowchart is the source of truth so an LLM
can keep the two in step. The next step would be presenting the flowchart.

## 2. Workslides tool assessment and path forward

[workslides-gaps-and-path-forward.md](workslides-gaps-and-path-forward.md)

A tested assessment of the committed `workslides` baseline (`69cb928`). It
builds, its tests pass, it renders the current template's slides and images
with the same styling, and speaker notes behave correctly in presenter mode.
It works well as a local authoring server, but it has no static HTML or PDF
export yet, so it can't replace the template's GitHub Pages path on its own.
A private fork's export experiments were tested separately and worked,
including a real published GitHub Pages test. Every finding is pinned to exact
commit hashes and file checksums, and the report ends with a short,
step-by-step path forward that doesn't copy the generator into each
presentation repo.

## 3. CSWG slides publishing and archival proposal

[cswg-slides-publishing-and-archival-proposal.md](cswg-slides-publishing-and-archival-proposal.md)

The short-term step is one `ciwg/workshop-0000-authoring/README.md` driven by
a Graphviz flowchart, with the current template as one path through it. Built
in stages: draft (done), present the flowchart, dogfood it on the next
workshop, gather feedback, iterate. The fuller ideas (PDF archive copies, a
workshop record, an index) are parked for later. They borrow from how
Datatracker keeps slides, which was tested locally, without running
Datatracker itself.

## 4. Datatracker and HedgeDoc experiments

[datatracker-slide-workflow-findings.md](datatracker-slide-workflow-findings.md) ·
[hedgedoc-collab-editor-findings.md](hedgedoc-collab-editor-findings.md)

Datatracker ran locally from its own dev containers, and the slide flow worked
end to end: chair uploads, numbered revisions that each keep their own
address, refusing HTML, and a participant proposal approved by the chair. It
needs nine containers, about 25 GB of disk and 3.5 GB of memory, and a new
`pipx` release broke its build on the day of the test. HedgeDoc 1.12.3 also ran
locally; two people editing the same note saw each other's changes within
seconds, but anyone can edit without logging in by default. HedgeDoc is
AGPL-3.0 and doesn't use Automerge; the CodeMirror-and-Automerge pairing is the
Collab Editor (`ex3-grid-editor-websocket`). Nothing was exposed or rolled out.
