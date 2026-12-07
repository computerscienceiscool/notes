# HedgeDoc and Collab Editor: findings for a bounded experiment

**Status:** Research findings — 2026-12-06. Documentation and source reading only; nothing was installed or run. Supports TODO 134. Experiment input, not a selection.

Status: **experiment input only, not a selection or rollout decision.**
Researched 2026-12-06. Read-only; nothing installed or run.
"Inference" marks anything not stated directly by a source.

## 0. Checking the claim: "HedgeDoc uses CodeMirror and Automerge; GPL3 license"

| Part of the claim | HedgeDoc 1.x (stable) | HedgeDoc 2 (alpha) | Collab Editor (`ex3-grid-editor-websocket`) |
|---|---|---|---|
| CodeMirror | Yes, **CodeMirror 5** (`@hedgedoc/codemirror-5` 5.65.12, patched) | Yes, **CodeMirror 6** (`@codemirror/*` 6.x, `@uiw/react-codemirror`) | Yes, **CodeMirror 6** |
| Automerge | **No.** Operational transformation (vendored OT.js over Socket.IO) | **No.** **Yjs** (CRDT), `yjs` 13.6.32 over `ws` | **Yes**, Automerge 2 + automerge-repo |
| GPL3 | **No.** **AGPL-3.0** | **No.** **AGPL-3.0** | **No license declared**: no LICENSE file, and GitHub reports none for `ciwg/grid-examples` |

The words "Automerge" and "GPL" did not appear in any HedgeDoc file checked (both
branches' package.json files, README files and LICENSE files). "CodeMirror +
Automerge" matches the Collab Editor, not HedgeDoc. **Inference:** the claim
probably mixed the two up. The GPL3 part matches neither: HedgeDoc is AGPL-3.0,
and the Collab Editor declares no license at all. The AGPL/GPL difference
matters: under the AGPL, people who use a modified HedgeDoc over a network must
be offered its source.

## 1. HedgeDoc

Sources:
- Repo: https://github.com/hedgedoc/hedgedoc (default branch `develop` = HedgeDoc 2; `master` = 1.x)
- 1.x package.json: https://raw.githubusercontent.com/hedgedoc/hedgedoc/master/package.json (version 1.12.3, `"license": "AGPL-3.0"`)
- 1.x LICENSE: https://github.com/hedgedoc/hedgedoc/blob/master/LICENSE (GNU Affero GPL v3)
- 2.x package.json files: https://github.com/hedgedoc/hedgedoc/blob/develop/frontend/package.json, https://github.com/hedgedoc/hedgedoc/blob/develop/backend/package.json, https://github.com/hedgedoc/hedgedoc/blob/develop/commons/package.json (all `2.0.0-alpha.3` or `0.4.0`, `"license": "AGPL-3.0"`)
- develop README ("Licensed under AGPLv3"; 1.x is "maintenance-only"; HedgeDoc 2 is "a complete rewrite"): https://github.com/hedgedoc/hedgedoc/blob/develop/README.md
- GitHub API reports the license as AGPL-3.0. Releases: 1.12.3 (2026-11-27) is the latest stable; v2.0.0-alpha.3 (2024-09-18) is the latest 2.x prerelease: https://github.com/hedgedoc/hedgedoc/releases
- OT doc: https://docs.hedgedoc.org/dev/ot/ ("HedgeDoc uses a vendored version of OT.js", `public/vendor/ot/`; server side in `lib/ot/`, including `editor-socketio-server.js`)
- Docker: https://docs.hedgedoc.org/setup/docker/
- Configuration: https://docs.hedgedoc.org/configuration/
- 1.x features: https://github.com/hedgedoc/hedgedoc/blob/master/public/docs/features.md
- 1.x release notes: https://github.com/hedgedoc/hedgedoc/blob/master/public/docs/release-notes.md
- HedgeDoc 2 auth: https://docs.hedgedoc.dev/references/config/auth/
- HedgeDoc 2 compose: https://github.com/hedgedoc/hedgedoc/blob/develop/docker/docker-compose.yml and `docker/.env`
- History page (lists "2025: Tentative release date of HedgeDoc 2"): https://hedgedoc.org/history/

### HedgeDoc 1.x (current stable, 1.12.3, maintenance-only)

- **License:** AGPL-3.0. The HedgeDoc logo is excluded and has its own terms.
- **Editor:** CodeMirror 5 (a HedgeDoc fork, `@hedgedoc/codemirror-5` 5.65.12) with Markdown rendering by markdown-it 15.
- **Real-time sync:** operational transformation. It uses a vendored OT.js (`lib/ot/*` on the server, `public/vendor/ot/ot.min.js` with a CodeMirror adapter on the client) over Socket.IO 4. It is server-centric: a central server orders the operations (inference, from OT.js's client/server design).
- **Multi-user editing:** yes. Real-time co-editing shows other users' cursors and selections. Per-note permissions are Freely, Editable, Limited, Locked, Protected and Private, and only the note's owner can change them. `CMD_DEFAULT_PERMISSION` defaults to `editable`.
- **Auth:** local email (on by default), LDAP, SAML, OAuth2 (generic), GitHub, GitLab, Google, Dropbox, Facebook, Twitter and Mattermost. Anonymous users can create notes by default (`CMD_ALLOW_ANONYMOUS=true`), and `CMD_ALLOW_FREEURL` is off by default. The dependency list also includes `passport-openid`.
- **Storage:** an SQL database through Sequelize 5. It supports SQLite (the default), PostgreSQL, MariaDB and MySQL. Image uploads go to the filesystem by default, or to S3, MinIO, Azure, Imgur or Lutim.
- **Docker:** the official image is `quay.io/hedgedoc/hedgedoc` (amd64 and arm64). The documented compose file is "minimal, not for production" and has two containers: `database` (`postgres:18.6-alpine`, volume `database:/var/lib/postgresql`) and `app` (`quay.io/hedgedoc/hedgedoc:1.12.3`, volume `uploads:/hedgedoc/public/uploads`, port 3000, `CMD_DB_URL`, `CMD_DOMAIN`). The docs give a backup recipe (`docker-compose exec database pg_dump hedgedoc -U hedgedoc > backup.sql`) and a restore recipe. TLS and a reverse proxy are up to the operator.
- **Slide mode:** yes, using reveal.js 3.9.2. Set the YAML metadata `type: slide`, and use `slideOptions` for settings.
- **Export:** Markdown, HTML and raw HTML downloads; save to and import from Dropbox if configured; import from the clipboard. **PDF export was disabled in 1.5.0 (2019) for security reasons** (see CVE-2021-29475). Gists, PDFs, YouTube and Vimeo can be embedded in a note, but these are embeds, not exports.
- **Other:** MathJax, Mermaid, Graphviz, PlantUML, ABC notation, a table of contents and revision history (revisions are an inference from the features doc and product history; not separately checked).

### HedgeDoc 2 (in development, latest v2.0.0-alpha.3)

- **License:** AGPL-3.0 (the frontend, backend and commons packages; the compose file is `AGPL-3.0-only`).
- **Editor:** CodeMirror 6 (`@codemirror/view` 6.43.x and related packages, `@uiw/react-codemirror`) in a React frontend.
- **Real-time sync:** **Yjs CRDT**. `yjs` 13.6.32 is a dependency of the frontend, backend and commons packages. The backend's `realtime-note.ts` holds a `RealtimeDoc` built from an "initial yjs state" and emits `yDocUpdate` events over WebSocket (`ws`). Not Automerge.
- **Multi-user editing:** yes, by design; this is the realtime-note module. Per-user invites to notes are by username (from the auth docs). Feature parity with 1.x is **not complete**: the README says it "does not implement all features yet."
- **Auth:** local accounts, LDAP (more than one provider allowed) and OIDC (more than one provider allowed). The docs recommend an external identity provider. Guest access is not covered on the auth page (not verified).
- **Storage:** a NestJS backend with Knex 3. It supports PostgreSQL, MySQL/MariaDB (`mysql2`) and SQLite (`better-sqlite3`). Media backends are the filesystem, S3/MinIO and Azure Blob (from the dependencies and `.env`; inference for anything beyond these).
- **Docker:** images `ghcr.io/hedgedoc/hedgedoc/backend:develop` and `ghcr.io/hedgedoc/hedgedoc/frontend:develop`. The repo's compose file has four containers: `backend`, `frontend`, `db` (`postgres:15`) and `proxy` (`caddy:latest`, ports 80 and 443). Its volumes are `hedgedoc_uploads` and `caddy_data`. **The `db` service has no data volume in that file**, so as written the database would not survive the container being recreated (an observation; it is a development compose file). It uses `HD_*` environment variables (`HD_BASE_URL`, `HD_SESSION_SECRET`, `HD_DATABASE_*`, `HD_MEDIA_BACKEND`, `HD_AUTH_LOCAL_*`).
- **Slide mode:** reveal.js 5.2.1 is a frontend and commons dependency (**inference:** slide mode is carried forward; not checked in a running instance).
- **Export:** not verified for 2.x.
- **Timeline:** the history page gave "2025" as a tentative release date. As of 2026-12-06 there is still no 2.0 final release, and the last alpha was in September 2024. **Inference:** HedgeDoc 2 is not ready to rely on for an experiment that needs stability.

## 2. Collab Editor (`ex3-grid-editor-websocket`)

**Which one:** JJ identified `~/lab/cswg/grid-examples/ex3-grid-editor-websocket`
as the Collab Editor and probably its most stable version (corrected
2026-12-06; an earlier draft of this report wrongly pointed at
`~/lab/collab-web-editor`). Repository `ciwg/grid-examples`, commit
`34f6af418fc63869fc7cbd45a10b903a17c0eb9d`; the `ex3` directory last changed
in `f64b891` (2026-10-06). Source: `ex3-grid-editor-websocket/README.md`,
`web/package.json`.

- **What it is:** a PromiseGrid example app for shared document editing, with
  browser, Neovim, and Charm terminal (TUI) front ends speaking the same
  protocols.
- **Sync:** Automerge 2 CRDT (`@automerge/automerge` ^2.2.8). Each client keeps
  its own replica and convergence happens there; the Go relay verifies,
  stores, and relays signed change packets but is "not the editor of record."
- **Editor:** CodeMirror 6 with Markdown support in the browser.
- **Grid design:** every message is a signed envelope
  `grid([42(pCID), payload, proof])`, and each protocol is identified by the
  hash of its spec. Document sync (`live-document`) and cursors and presence
  (`live-awareness`) are separate protocols, as are metadata and publishing.
- **Does well:**
  - real-time co-editing with remote cursors, a peer list, and presence
  - Markdown preview and split view, find and replace, import and export
  - comments, saved versions, an activity feed, and history
  - publishing a chosen version as a signed, content-addressed artifact, and
    restoring one without rewriting history
  - document metadata (summary, tags, collections, archive state) with catalog
    search
  - the same document edited from a browser, Neovim, or the terminal
- **Limits:**
  - **License:** none declared. Without one, others have no stated right to
    use or change it; this needs a decision before any wider use.
  - **Access control:** local connections need no setup; remote access uses a
    single shared bootstrap token, which the README calls relay-local
    configuration, "not a general PromiseGrid identity or auth API." There are
    no user accounts or per-document permissions.
  - Some workflow state (recent documents, bookmarks, local snapshots) lives
    only in each browser.
  - It is an example app, not a packaged product; there is a `compose.yaml` and
    `Dockerfile`, but no published image or production deployment guide was
    reviewed.
  - No slide mode.

## 3. Comparison (experiment input, not a selection)

| | HedgeDoc 1.x | HedgeDoc 2 | Collab Editor (ex3) |
|---|---|---|---|
| Maturity | Stable, widely deployed, maintenance-only | Alpha, stalled since 2024-09 | Example app, actively developed in `grid-examples` |
| Sync model | Server-ordered OT | Server-hosted Yjs CRDT | Automerge CRDT in each client; relay stores and forwards signed changes |
| Editor | CodeMirror 5 | CodeMirror 6 | CodeMirror 6 |
| Offline editing | No (inference) | Not verified | Not verified |
| Auth and permissions | Many providers; six permission levels per note | Local, LDAP, OIDC | Signed messages; one shared token for remote access; no accounts or per-document permissions |
| Storage | SQL database + uploads | SQL database + media backend | Relay log and content-addressed store; some state per browser |
| Slides | reveal.js | reveal.js dependency (unverified) | None |
| Export | md, html, raw html (no PDF) | Not verified | Import/export; signed, content-addressed publish of a chosen version |
| Docker | Official image + documented compose | Development compose (ghcr `:develop` tags) | `compose.yaml` and `Dockerfile` in the repo; no published image |
| License | AGPL-3.0 | AGPL-3.0 | None declared |

**Lessons each could offer a combined result (inference):** HedgeDoc shows the
operational parts: auth providers, per-note permissions, SQL persistence with a backup
recipe, slides and a Docker image. The Collab Editor shows client-side CRDT sync
with CodeMirror 6 + Automerge, signed and content-addressed history, versioned
publishing, and the same document in a browser, Neovim, or the terminal.
HedgeDoc 2's move from OT to a CRDT (Yjs) also points the same way as the Collab Editor's design.

### Decisions a rollout would require (none made here)

1. **Hosting:** self-hosted or managed; where it runs; TLS and reverse proxy; who operates it; patch cadence (HedgeDoc 1.x has frequent security releases).
2. **Auth:** which identity provider (OIDC, LDAP or SAML); whether anonymous or guest editing is allowed (HedgeDoc 1.x allows anonymous note creation by default); the default note permission. For the Collab Editor, accounts and per-document permissions would have to be built; today remote access is one shared token.
3. **License:** under AGPL-3.0 (HedgeDoc), modifications offered over a network must be made available as source. The Collab Editor declares no license, so one has to be chosen before anyone else can rely on it. Decide whether any changes would be kept private.
4. **Data ownership and privacy:** where note content and uploads live; whether notes for client work may sit on a shared server; retention and deletion; whether URL-only access is acceptable.
5. **Backups:** HedgeDoc has a documented `pg_dump` and upload-volume recipe. For the Collab Editor, the relay's data root (log, content-addressed store, identity seed) has to be backed up; browser-local state is not covered. Test restores.
6. **Which Collab Editor version:** JJ identifies `ex3-grid-editor-websocket` as the most stable; `ex3.5-grid-editor-dtls` is a later DTLS variant. Confirm with Steve which one a comparison should use.
7. **Version:** HedgeDoc 1.x (stable, legacy stack) versus waiting for HedgeDoc 2 (no release date).

## 4. Local HedgeDoc test — 2026-12-06 (JJ-approved)

HedgeDoc 1.12.3 (`quay.io/hedgedoc/hedgedoc:1.12.3`) ran on JJ's machine with
two containers, the app and `postgres:17-alpine`, published only on
`127.0.0.1:3300`. The compose file lived in a scratch folder outside every
repository.

**Multi-user editing: works.** One note was opened in two separate browser
tabs:

1. Tab A added a heading; tab B saw it within about three seconds.
2. Tab B added a line; tab A saw it within about two seconds.
3. Both tabs showed "2 ONLINE" in the toolbar.

**Observed defaults that matter for a rollout:**

- Neither tab logged in. Anyone who can reach the server can create a note
  and edit it, which is HedgeDoc 1.x's default (`CMD_ALLOW_ANONYMOUS=true`).
  A shared CSWG instance would need that turned off and a login provider
  chosen.
- The HedgeDoc image is 0.9 GB; the two containers used about 250 MB of
  memory. Setup took under a minute once the image was downloaded, far lighter than
  Datatracker's nine containers.

The test containers and their two volumes stay until JJ decides to remove
them.
