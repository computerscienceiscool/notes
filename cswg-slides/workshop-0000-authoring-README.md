# How to add a workshop to CSWG

> **DRAFT for discussion.** This is the proposed README for
> `ciwg/workshop-0000-authoring`, which does not exist yet. Nothing here is
> CSWG policy until the group has tried it and agreed. The existing workshop
> template is not replaced; it is path A below.

This page is the one place to start when you give a workshop or want an old
one saved where people can find it. Follow the flowchart, then do the
checklist for each box you pass through. Most workshops need only two or three
of them.

Later, a higher-level CSWG page (how to join, how the group works) will point
here. This page only covers workshops.

## The flowchart

The flowchart is the source of truth:
[`authoring-flow.dot`](authoring-flow.dot). This README follows it; change the
flowchart first, then update the checklists to match. (A rendered picture will
go here.)

In words:

1. **Do you already have slides?**
   - No → **A. New deck.**
   - Yes, as files → **B. Import slide files.**
   - Yes, as a repository or Pages site somewhere else → **C. Existing
     repository.**
2. **Want a web page for the slides?** Yes → **D. GitHub Pages.**
3. **Is there a video?** Yes → **E. Video.**
4. Everyone: **F. Workshop record**, then tell the group.

## A. New deck: use the template

- [ ] Open
      [workshop-YYYY-MM-DD-template](https://github.com/ciwg/workshop-YYYY-MM-DD-template/)
      and click **Use this template**.
- [ ] Set **Owner** to `ciwg`.
- [ ] Name it `workshop-YYYY-MM-DD-short-title`: the date you present,
      lowercase, a few words, no presenter name.
- [ ] Write your slides in `README.md`. Put pictures in `images/`.
- [ ] Run `make` to see the slides at `http://localhost:8192` while you edit.
- [ ] Commit and push.

## B. Import slide files

For decks made elsewhere: PDF, PowerPoint, Google Slides, or Markdown.

- [ ] Create a new **empty** repository in `ciwg` named
      `workshop-YYYY-MM-DD-short-title`, using the date it was presented.
- [ ] Add the slides as a **PDF** (export Google Slides or PowerPoint to PDF).
      Keep the original file too if you have it.
- [ ] Add a short `README.md`: the title, the date, the presenter(s), and one
      line on what it covers.
- [ ] Commit and push.

## C. Existing repository or Pages site elsewhere

> **Open question for the group:** copy it into `ciwg`, or only link to it?
> Until that is decided, do the record (F) with a link to where it lives now.

- [ ] Note the repository URL and the Pages URL, if any.
- [ ] Skip to **F** and use those links.

## D. GitHub Pages (optional web page)

- [ ] In the repository, go to **Settings → Pages**.
- [ ] Under **Build and deployment**, choose **Deploy from a branch**,
      `main`, `/ (root)`, then **Save**.
- [ ] After a minute or two, open
      `https://ciwg.github.io/<repository-name>/` and check the slides and
      pictures show.
- [ ] Optional: in the repository's **About** box, tick **Use your GitHub
      Pages website**.

## E. Video

- [ ] Upload the video where CSWG keeps videos (to be decided; never commit
      video files to Git).
- [ ] Add the video link to the README.

## F. Workshop record (everyone)

Put these at the top of the repository's `README.md` (or, for path C, wherever
the group keeps records until that is decided):

- [ ] Title
- [ ] Date presented
- [ ] Presenter(s)
- [ ] Repository link
- [ ] Pages link (if any)
- [ ] Video link (if any)
- [ ] One-line summary
- [ ] Add the same one-line summary as the repository's **About**
      description, so it shows in the `ciwg` repository list.

Do **not** link to MCPs or anything with personal information.

Then tell the group where it is.

## Help and feedback

This is a draft we are trying out. If a step is confusing or missing, say so;
the flowchart and this page will change based on what people run into.
