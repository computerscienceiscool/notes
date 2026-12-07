# How IETF Datatracker handles meeting slides

**Status:** Research findings — 2026-12-06. Source reading and public documentation only; no Datatracker instance was installed or run. Supports TODO 133. Key source claims (allowed extensions, `SessionPresentation`, upload and approval views, LibreOffice conversion) were spot-checked against the clone.

Research notes for the CSWG slides publishing and archival proposal.

**Sources**
- Source code: the local clone at `/home/jj/lab/cswg/datatracker`, commit `c73247410eeb6b79cb4f1b24938ab671385cec36`. All `file:line` references point to that commit. The untracked `AGENTS.md` and `PRESENTATION-CONTEXT.md` were ignored.
- Public pages: fetched 2026-12-06 and cited inline.
- Labels: anything marked **Inference** is my reading, not something the code or a document states.

---

## 1. How presentations are submitted and linked to sessions

### Data model
- **A slide deck is a `Document` with `type_id="slides"`.**
  - The doc type is "Slides", prefix `slides` (`ietf/name/fixtures/names.json`, `name.doctypename` pk `slides`).
  - Its states are `active`, `deleted` and `archived`.
  - It also carries a `reuse_policy` state, `single` or `multiple`.
- **`SessionPresentation` links a document to a session** (`ietf/meeting/models.py:1005-1017`, table `meeting_session_materials`).
  - Fields: `session`, `document`, `rev` (which revision this session presents) and `order`.
  - `unique_together` is `(session, document)`, and links are ordered by `order`.
- **`SlideSubmission` holds a participant's proposal** (`ietf/meeting/models.py:1457-1491`).
  - Fields: `time`, `session`, `sessions` (M2M, the sessions proposed for), `title`, `filename` (the staged file), `submitter`, `status` and `doc`. `doc` is the deck it would revise, or the deck created on approval.
  - Fields also include `resolved` and `resolved_by`.
  - Status values: pending, approved, rejected, withdrawn and expired (names fixture).
  - Resolving a proposal deletes its staged file from the `staging` store (`models.py:1490-1491`).

### Who can upload
- **Rule:** `Session.can_manage_materials` calls `ietf/group/utils.py:202-203`. It allows the Secretariat, or anyone holding one of the group type's `matman_roles`.
- **WG roles** (`ietf/name/fixtures/names.json`, `group.groupfeatures`): `ad`, `chair`, `delegate` and `secr`.
- **RG roles:** `chair`, `delegate` and `secr`.

### Chair (manager) upload flow
The view is `upload_session_slides`, `ietf/meeting/views.py:3632-3829`, at the URL `/meeting/<num>/session/<id>/slides[/<name>]` (`ietf/meeting/urls.py:27`).
- **Login is required.**
- **The form** is `UploadSlidesForm` (`ietf/meeting/forms.py:647-667`). It takes a title (max 255 characters) and a file.
  - Managers also get an "Auto-approve" checkbox, checked by default.
  - They can apply the deck to several sessions of the group at the same meeting (`ApplyToSessionsFormMixin`).
- **When it is approved** (`views.py:3720-3800`):
  1. The document name is derived from meeting, group, session token and a slug of the title (`ietf/meeting/utils.py:897-926`). An example is `slides-124-dispatch-<title-slug>`.
  2. If a document with that name already exists, the upload becomes its next revision. Otherwise it starts at `00`.
  3. The file is saved as `<name>-<rev><ext>`.
  4. A `NewRevisionDocEvent` is recorded.
  5. `SessionPresentation` rows are created or updated at the new rev; a new deck goes at the end of the order (`utils.py:995-1017`).
  6. PPT and PPTX files are converted to PDF (`post_process`).
  7. Meetecho is notified (`tell_meetecho_about_slides`).
- **Other management views:**
  - Add an existing deck to another session: `ajax_add_slides_to_session`, `views.py:3877`.
  - Remove a deck: `ajax_remove_slides_from_session`, `views.py:3950`.
  - Reorder decks: `ajax_reorder_slides_in_session`, `views.py:4034`.

### Participant proposal and approval flow
1. **Propose.** A logged-in user without a manager role uses the same URL. `approved` is forced to `False` (`views.py:3684`).
   - A `SlideSubmission` is created.
   - The file goes into the `staging` blob store as `<name>-ss<id><ext>` (`views.py:3703-3714`).
   - Mail goes to the group chairs, with the proposer on cc (mailtrigger `slides_proposed`; template `ietf/templates/meeting/slides_proposed.txt`).
   - The UI text tells proposers that the session chairs will be asked to approve, and that proposing under the same title makes a new revision of an existing deck (`ietf/templates/meeting/upload_session_slides.html:33-34`).
   - Only one pending revision per deck is allowed at a time (`views.py:3669, 3690-3701`).
2. **Approve or decline.** `approve_proposed_slides`, `views.py:5551-5675`, URL `/meeting/<num>/slidesubmission/<id>` (`urls.py:34`).
   - A manager can edit the title, choose the sessions, then approve or decline.
   - Approval copies the staged bytes into the materials directory and blob store, then follows the same naming and revision path as a direct upload.
   - The new revision event is recorded with the **proposer** as `by`. A separate `approved_slides` DocEvent records the approver (`views.py:5629, 5635`).
   - It sends `slides_approved` mail.
3. **Withdraw.** The proposer can withdraw (`views.py:5678`).
4. **Expire.** Pending proposals expire when proceedings are finalized (`utils.py:300, 308-318`). For interims they expire `INTERIM_SLIDE_PROPOSAL_EXPIRY_DAYS = 14` days after the interim ends (`ietf/settings.py:1093-1094`).
5. **Deadlines.**
   - Uploads are refused after the meeting's correction cutoff, except by the Secretariat (`views.py:3640-3646`; `models.py:1249-1250`, `200-214`).
   - Defaults are a cutoff of meeting date + 26 days and corrections at + 50 days (`settings.py:1090-1092`). Per-meeting `ImportantDate` rows override them.
   - Non-managers also cannot upload once the session is over (`views.py:3651-3655`).

### Public confirmation
- **The feature launched in 2019.** Robert Sparks announced it to WG chairs (forwarded 2019-07-14). "Shortly after IETF 104, we added the ability for presenters to upload slides … anyone logged in who is not a chair/secretary for the group gets a [Propose Slides] button … the chairs will get email … Chairs can then accept or reject each suggestion." Source: https://mailarchive.ietf.org/arch/msg/netmod/ymrbkQZzFJMljUv_K9yXFi6qJ6U/
- **The mailtrigger is public:** https://datatracker.ietf.org/mailtrigger/name/slides_approved/

## 2. Uploaded files, external links, or both?

**Slides are uploaded files only.**
- **No link field.** Neither `UploadSlidesForm` nor `FileUploadForm` (`forms.py:425-491`, `647-667`) has a URL field.
- **`Document.external_url` exists** (`ietf/doc/models.py:155`), but in the meeting app it is used only for `recording` documents (`ietf/meeting/utils.py:1608-1647`; settings `"recording": "{doc.external_url}"` in `MEETING_DOC_*_HREFS`, `settings.py:1045-1088`).
- **Every slides href points to a stored file** under `/meeting/<n>/materials/` or `/proceedings/<n>/slides/`.

**Storage is dual-written:**
- **Filesystem:** `<AGENDA_PATH>/<meeting.number>/slides/<name>-<rev><ext>`. `Meeting.get_materials_path()` is at `models.py:197-198` and `AGENDA_PATH = '/a/www/www6s/proceedings/'` at `settings.py:847`. Writing happens in `handle_upload_file`, `utils.py:1131-1199`.
- **Blob store:** `store_bytes("slides", filename, …)` (`utils.py:1197`; `views.py:5631`). `slides` and `staging` are among the `ARTIFACT_STORAGE_NAMES` buckets backed by `StoredObjectBlobdbStorage` (`settings.py:775-803`). `slides` is listed in `MATERIALS_TYPES_SERVED_BY_WORKER` (`settings.py:807-816`), which suggests a Cloudflare worker serves materials from the blob store.
- **Gap (observation, not tested):** `post_process()` (`utils.py:1776-1801`) writes the converted PDF only to the filesystem. I saw no `store_bytes` call for the PDF in that function.

## 3. Formats accepted, PDF, HTML, conversion

- **Allowed extensions** for slides: `.doc .docx .pdf .ppt .pptx .txt` (`settings.py:1100`). The comment notes that `.zip` was removed.
- **HTML is not accepted** for slides. It is accepted for agendas and minutes.
- **No MIME allowlist for slides.** `MEETING_VALID_UPLOAD_MIME_TYPES['slides'] = []` (`settings.py:1110`), so `validate_mime_type` sniffs but does not restrict slides (`ietf/utils/validators.py:92-110`).
- **Size limit:** `DATATRACKER_MAX_UPLOAD_SIZE = 40960000` bytes, about 40 MB (`settings.py:1181`; enforced at `validators.py:74-89`).
- **Form hint:** the form label asks "Did you remember to put in slide numbers?" (`forms.py:443-444`).
- **Titles:** they must stay inside the Unicode BMP. Interim titles may not end in `-NN` (`forms.py:670-678`).
- **Conversion:** PPT and PPTX are converted to PDF with headless LibreOffice. `PPT2PDF_COMMAND = soffice --headless --safe-mode --norestore --convert-to pdf:… --outdir` (`settings.py:1182-1189`; `post_process`, `utils.py:1770-1801`).
  - After conversion, `uploaded_filename` is switched to `.pdf`.
  - A `(System)` event "Converted document to PDF" is logged.
  - The original `.pptx` stays alongside the PDF.
  - `.doc` and `.docx` are **not** converted.
  - The production image installs `libreoffice-nogui` "needed via PPT2PDF_COMMAND" (`dev/build/Dockerfile:12-14`).
- **Serving:** `materials_document` serves the PDF when several extensions exist (`views.py:415-425`).
- **PDF is not required by the code.**
  - IETF Hackathon guidance does require it. The IETF 126 kickoff deck says: "You MUST upload in PDF format"; "If uploading a revision, keep the EXACT SAME file name, or upload specifically as a revision of your previous upload"; "Presentations will be made in the order in which they are uploaded to the datatracker"; "Presentations are part of the IETF proceedings." Source: https://datatracker.ietf.org/meeting/126/materials/slides-126-hackathon-sessc-ietf-hackathon-kick-off-00 (slides 16-19).
  - The IETF 120 hackathon notes record piloting Datatracker uploads instead of GitHub, and the plan to "Move completely to Datatracker presentation uploads only for future hackathons if the current pilot is successful." Source: https://ekr.github.io/auto-minutes/minutes/ietf120/hackathon-kickoff.txt (an auto-generated, unofficial summary).
  - Older hackathons used GitHub repos, for example https://github.com/IETF-Hackathon/ietf114-project-presentations
- **Real example of conversion.** The deck `slides-124-dispatch-dacp-data-access-and-collaboration-protocol` serves both `…-02.pptx` and `…-02.pdf`. Its history shows "(System) Converted document to PDF" after each "New revision available" for revs 00, 01 and 02. Sources: https://datatracker.ietf.org/doc/slides-124-dispatch-dacp-data-access-and-collaboration-protocol/ and the `/history/` page.

## 4. How past slides stay accessible

- **Versioned and unversioned URLs.**
  - Versioned: `/meeting/<num>/materials/<name>-<rev>`.
  - Current: `/meeting/<num>/materials/<name>`.
  - Optional extension: `/meeting/<num>/materials/<name>-<rev>.pdf` (`urls.py:70-71, 91`; `settings.py:1045-1088`).
  - The view resolves `-NN` against `revisions_by_newrevisionevent()`, so **every past revision stays addressable** (`views.py:341-369`).
- **Mirror on www.ietf.org.** `MEETING_DOC_CDN_HREFS` maps slides to `https://www.ietf.org/proceedings/{meeting.number}/slides/{doc.name}-{doc.rev}` (`settings.py:1061`). `DOC_HREFS` maps to `https://www.ietf.org/slides/{doc.name}-{doc.rev}` (`settings.py:879`).
  - Verified: https://www.ietf.org/proceedings/124/slides/slides-124-dispatch-dacp-data-access-and-collaboration-protocol-02.pdf returns a PDF.
- **Proceedings.** `/meeting/<num>/proceedings` lists each session's materials (`views.py:5135`).
  - Finalizing sets `meeting.proceedings_final = True`, freezes the proceedings cache key and expires pending proposals (`utils.py:277-305`, `1803-1825`).
  - Proceedings format versions change at meetings 97 and 111 (`settings.py:1194-1199`).
  - For meetings ≤96, files are served from the legacy location (`views.py:426-427`; `PROCEEDINGS_V1_BASE_URL`).
- **Document pages.** `/doc/slides-…/` shows revisions, state and sessions, and `/history/` shows events.
- **No hard deletion.** Removing a deck from a session deletes the `SessionPresentation` link. The document can move to state `deleted`, but files and revisions are not purged. **Inference:** this is from the state model and the absence of file-delete code in these paths, so not exhaustively verified.
- **Post-meeting corrections window.** For example, IETF 124 had a proceedings cutoff of 2025-12-01 and a corrections cutoff of 2026-01-05 (https://datatracker.ietf.org/meeting/124/important-dates/). Agendas say "Upload using the Meeting Materials Management Tool."

## 5. Why uploaded copies rather than links

I found **no explicit stated reason** in the code or in the docs I fetched. What is stated:
- **Proceedings:** "Presentations are part of the IETF proceedings" (IETF 126 hackathon deck above).
- **Public record:** the Note Well says "The IETF routinely makes public written, audio, video, and photographic records of IETF activities" (https://www.ietf.org/about/note-well/).
- **Contributions:** RFC 5378 §1 defines a Contribution to include "any statement made within the context of an IETF activity … oral statements in IETF sessions as well as written and electronic communications … addressed to … any IETF working group" (https://www.rfc-editor.org/rfc/rfc5378.html).

**Inference** (reasons the design implies):
- **Permanence and link rot.** Proceedings are a long-lived archive; an external link can change or vanish after the meeting.
- **Fixed content.** A link can be edited after the fact. A stored revision pins exactly what was presented, which matters for a Contribution under BCP 78/79 and Note Well and for any later IPR question.
- **Versioning.** Each upload is a numbered, immutable revision with an audit trail of who uploaded and approved it.
- **Integration.** The Meetecho slide display and offline proceedings need bytes on IETF infrastructure.
- **Security.** Files are validated for type and size and served from a controlled origin.

## 6. Metadata on a slide deck

- **Document:**
  - `name` (derived: `slides-<meeting>-<group>[-<sess token>]-<title slug>`)
  - `title`
  - `rev` (2-digit)
  - `group`
  - `uploaded_filename`
  - `abstract`, editable via `ietf/doc/views_material.py:52-90`
  - states (`slides`: active, deleted or archived; `reuse_policy`)
  - `time` and full `DocHistory`
  - `DocEvent`s: new_revision with uploader, approved_slides with approver, changed_document for conversion
- **SessionPresentation:** session, document, `rev` presented and `order`.
- **SlideSubmission (proposals):** submitter, time, status, resolved and resolved_by, proposed sessions, and staged filename.
- **Session and meeting context:** meeting number, timeslot, room and group, through the session.

## 7. Concrete URL patterns and examples

- Meeting materials index: https://datatracker.ietf.org/meeting/124/materials
- Proceedings: https://datatracker.ietf.org/meeting/124/proceedings
- Versioned deck: https://datatracker.ietf.org/meeting/124/materials/slides-124-dispatch-dacp-data-access-and-collaboration-protocol-02
- With an explicit format: `…-02.pdf` and `…-02.pptx` (the same path with an extension)
- Archive mirror: https://www.ietf.org/proceedings/124/slides/slides-124-dispatch-dacp-data-access-and-collaboration-protocol-02.pdf
- Document page and history: https://datatracker.ietf.org/doc/slides-124-dispatch-dacp-data-access-and-collaboration-protocol/ (append `history/`)
- Other examples: https://datatracker.ietf.org/meeting/124/materials/slides-124-ietf-sessc-1-ietf-124-plenary-part-1-00 and https://datatracker.ietf.org/meeting/125/materials/slides-125-deleg-wg-chair-slides-00

## 8. Dev container setup (README and compose only; nothing was run)

- **How to start:** `README.md:80-95` says development uses Docker. Run `cd docker; ./run`, or use the VS Code "Reopen in container" flow. The details are in `docker/README.md`.
- **Containers** (`docker-compose.yml`):
  - `app`: Django dev server on 8000 behind nginx, built from `docker/app.Dockerfile`.
  - `db`: `ghcr.io/ietf-tools/datatracker-db:latest`, a nightly dump of the production DB on PostgreSQL 17 (`README.md:109`).
  - `pgadmin`.
  - `static`: `ghcr.io/ietf-tools/static`.
  - `mq`: RabbitMQ 3.
  - `celery`: worker.
  - `replicator`: a Celery worker on the `blobdb` queue.
  - `blobstore`: MinIO, `ghcr.io/ietf-tools/datatracker-devblobstore`, API on 9000 and console on 9001 (`README.md:114-128`).
  - `blobdb`: Postgres 17 for blobs.
  - Optional and commented out: `typesense` and Celery `beat`.
- **File storage:**
  - Named volumes: `postgresdb-data`, `app-assets`, `minio-data` and `blobdb-data`.
  - The dev settings put materials at `AGENDA_PATH = '/assets/www6s/proceedings/'` (`docker/configs/settings_local.py:30`) and point blob storage at `http://blobstore:9000` (`:87`).
  - Assets are not included in the image. They are fetched with `docker/scripts/app-rsync-extras.sh` (`docker/README.md:212-214`).
- **Resource needs:** the README gives no CPU, RAM or disk figures.
  - It warns that cloning the full history takes "a long time / disk space" (`README.md:67`).
  - **Inference:** about 9 always-on containers, including two Postgres instances (one loaded with a production-size DB dump), MinIO, RabbitMQ and two Celery workers, implies several GB of RAM and tens of GB of disk. That is heavyweight for a small WG.
- **Note:** the dev `app` image does not appear to install LibreOffice; only `dev/build/Dockerfile` (production) does. **Inference:** PPTX-to-PDF conversion would log an error and skip in the dev environment.

## Caveats
- Some of the proposal workflow is recent or unusual and may postdate older public documentation. This covers proposals spanning several sessions, withdraw, expiry with `resolved_by`, the one-pending-revision rule and `INTERIM_SLIDE_PROPOSAL_EXPIRY_DAYS`. I described the code as it is at the stated commit and did not compare it with upstream history.
- I did not find a current official IETF "how to upload slides" help page. The ietf.org meeting-preparation page (https://www.ietf.org/how/meetings/preparation/) links only a chair slide template and a Meetecho materials video.

## 9. Local test deployment — 2026-12-06 (JJ-approved)

A test-only Datatracker ran on JJ's machine from the clone at
`c73247410eeb6b79cb4f1b24938ab671385cec36`, using its documented dev
containers. Every published port was bound to `127.0.0.1` through an extra,
untracked compose file (`docker/docker-compose.local-only.yml`); Datatracker's
own files were not changed.

**Setup findings:**

- **It broke on the day of the test.** The dev image installs the newest
  `pipx` without a version pin, and `pipx` 1.19.3 (released 2026-12-06) fails
  the image build with "Cannot write the shared pip path". Upstream `main`
  had no fix yet. The workaround was local copies of `app.Dockerfile` and
  `celery.Dockerfile` that hold `pipx<1.19` during that step
  (`docker/*.local-only.Dockerfile`, untracked).
- **Containers:** nine ran. Datatracker splits its jobs into separate
  services, and the dev setup starts all of them so the whole IETF site works
  as it does in production:

  | Container | What it does | Needed for slides? |
  |---|---|---|
  | `app` | The website itself (Django), behind nginx | Yes |
  | `db` | Main database, preloaded with a copy of IETF's public data | Yes |
  | `blobstore` | File storage (MinIO, S3-style) where uploaded slides are kept | Yes |
  | `blobdb` | Second database recording what is in file storage | Yes |
  | `static` | Fonts, icons, and style files | Mostly; pages look broken without it |
  | `mq` | Message queue (RabbitMQ) handing background jobs to workers | Only for background jobs |
  | `celery` | Background worker: email, notifications, scheduled tasks | Only for background jobs |
  | `replicator` | Worker copying stored files between storage systems | Only for IETF's mirroring |
  | `pgadmin` | Developer web tool for looking inside the database | No |

  For slides alone the core is four or five; the rest exists because IETF runs
  it at scale (thousands of participants, email, mirrored files).
- **Size:** about 4.5 GB downloaded. On disk, roughly 20–25 GB: the database
  image (6.8 GB) and its data volume (4.7 GB), the app base image (6.7 GB),
  and three locally built images (app, celery, replicator) of about 8 GB each
  that share most of their layers.
- **Memory:** about 3.5 GB in use, nearly 2 GB of it the `celery` worker.
- **Setup time:** roughly 10 minutes for package installs, asset builds, and
  database migrations before the web server answered at
  `http://localhost:8000`.
- **No LibreOffice** in the dev app image (`which soffice` finds nothing), so
  PowerPoint-to-PDF conversion was not tested.

**Slide-flow test.** A throwaway meeting (`990`), group (`cswgtest`), session,
chair, and participant were created with Datatracker's own test factories,
and the real views were driven through Django's test client:

| Step | Result |
|---|---|
| Chair uploads a PDF, auto-approve on | Document `slides-990-cswgtest-test-deck`, revision `00` |
| Chair uploads the same deck again | Revision `01`; the session now presents `01` |
| `/meeting/990/materials/<name>-00` and `-01` | Both HTTP 200, `application/pdf`, the original and the revised bytes respectively |
| Chair uploads an `.html` file | Refused; no document created |
| Participant proposes a PDF | `SlideSubmission` in state `pending`; no document exists yet |
| Chair approves the proposal | State `approved`; document `slides-990-cswgtest-participant-deck` created |
| Approved document's history | `new_revision` by the participant, then `approved_slides` by the chair |

This confirms the source reading in sections 1–4 on a running instance:
uploaded files only, no HTML, numbered revisions that each keep their own
address, and a recorded uploader and approver for proposed slides.

**Cleanup:** the containers, images, and volumes stay until JJ decides;
removing them frees roughly 25 GB.
