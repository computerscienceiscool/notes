# Draft: Datatracker for MCP-weekly notes and slides

**Audience:** MCP-weekly participants  
**Length:** 7–10 minutes, then discussion  
**Status:** discussion draft — this describes a small pilot, not a completed deployment

## Core message

Datatracker can give MCP-weekly one durable, searchable home for each meeting:
the agenda, notes, slides, links, and later the reviewed record. It does not
replace GitHub, MCP, or the tools we use to create work. It connects the
meeting record around that work.

---

## Slide 1 — MCP-weekly needs a durable meeting home

**On slide**

```text
MCP-weekly in Datatracker

One place for the meeting record:
agenda · notes · slides · links · history
```

**Talk track**

“Today, information about a weekly meeting can be spread across calendars,
chat, documents, slide folders, repositories, and people's memory. The idea is
not to move all of that into one tool. The idea is to give each MCP-weekly
meeting a durable record that points to the right material.”

---

## Slide 2 — What Datatracker already organizes

**On slide**

```text
People and groups
Meetings and sessions
Agendas, minutes, slides, recordings, and materials
Documents, status, review, and history
Search, permissions, notifications, and APIs
```

**Talk track**

“Datatracker is the IETF's public coordination system. The useful part for us
is its meeting-and-materials model: a meeting contains sessions, and a session
can hold its agenda, minutes, slides, and other material.”

---

## Slide 3 — The proposed MCP-weekly record

**On slide**

```text
MCP-weekly meeting
  └─ MCP-weekly session
       ├─ agenda
       ├─ live notes / reviewed minutes
       ├─ presentation slides
       ├─ recordings or related links
       └─ related work documents
```

**Talk track**

“This is the small, understandable unit: one meeting record and its session.
The agenda tells people what is planned. Notes capture what happened. Slides
and links give the discussion its context. Later, anyone can find the same
record without asking who has the latest copy.”

---

## Slide 4 — Notes: live work and reviewed record

**On slide**

```text
During the meeting
  live collaborative notes

After review
  selected, immutable minutes snapshot
  attached to the session record
```

**Talk track**

“The direction we are building is to let authorized people work in a live
document during the meeting, then deliberately freeze a reviewed snapshot.
The live notes can continue to improve; the reviewed record stays stable. This
is a pilot workflow and still needs deployment configuration before it is live
for the team.”

---

## Slide 5 — Slides and other materials

**On slide**

```text
For each MCP-weekly session:

• slides belong with the meeting where they were discussed
• PDFs remain downloadable meeting material
• repositories and source files remain where they belong
• Datatracker supplies the durable meeting context
```

**Talk track**

“The slides do not need to become source code or be copied into a repository
that is not their home. Datatracker holds the meeting-facing PDF and connects
it to the agenda and minutes. GitHub remains the source of truth for code,
branches, issues, and pull requests.”

---

## Slide 6 — What people gain

**On slide**

```text
Before: “Where are last week's notes and slides?”

After: open the MCP-weekly meeting record

• see what was planned
• read reviewed notes
• download slides
• follow related work
• search prior meetings
```

**Talk track**

“The value is institutional memory. A new participant, someone who missed a
meeting, or someone trying to understand an old decision gets a clear starting
point.”

---

## Slide 7 — A small pilot, not a migration project

**On slide**

```text
Start with a few MCP-weekly meetings

1. create the meeting/session record
2. attach agenda and slides
3. capture notes
4. review and publish the meeting record
5. learn what is useful before expanding
```

**Talk track**

“We do not need to import every historical meeting first. We can begin with a
small number of upcoming MCP-weekly sessions, see how the record feels, and
adjust the workflow with the people actually using it.”

---

## Slide 8 — Questions for the group

**On slide**

```text
What should every MCP-weekly record contain?

Who may create, edit, review, and publish notes?

Which materials belong in Datatracker,
and which should remain external links?
```

**Talk track**

“The immediate goal is not to settle every process question. It is to agree on
whether one durable record for MCP-weekly notes and slides would help, and what
the smallest useful pilot would look like.”

---

## Suggested live demo

Use a pre-created, safe local test meeting. Do not create or upload anything
during the presentation unless that is specifically planned.

1. Open the meeting/session page.
2. Point out the agenda and material areas.
3. Open the minutes area and explain the distinction between live notes and a
   reviewed snapshot.
4. Open a PDF slide deck from the same session.
5. Return to the meeting page and show that the materials remain connected.
6. Briefly show a past meeting to demonstrate searchable history.

## Presenter guardrails

- Say **“pilot”** or **“proposed workflow”** for anything not yet deployed.
- Do not claim that Grid Editor, browser handoff, or automatic minutes export
  is live until its deployment configuration and test environment exist.
- Do not promise that Datatracker replaces GitHub, MCP archival material, chat,
  or source-document repositories.
- Keep the demo read-only unless the group has explicitly approved a test
  upload.

## One-sentence close

“Datatracker can give MCP-weekly a durable home for the meeting record while
letting each existing tool continue to own the work it does best.”
