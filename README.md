# DSGN 205 — Page Layout

The student site. **Nothing in `docs/` is edited by hand.**

The source of truth is the course design folder:

```
_0 2026/DSGN Program/program-graphic-design/03_courses/DSGN-205/
  01_design/   glossary · rubrics · assessments · readings-and-viewings
  02_source/   week-01 … week-15 · assets
```

Change the markdown, then:

```bash
python3 build.py
```

`docs/` is regenerated and GitHub Pages serves it. Point it at another folder with `DSGN205_COURSE=/path/to/course`.

---

## What is published, and what is not

**Published** — `01-lesson` · `04-lab` · `05-assignment` · `05-checkpoint` · `student-files/*` · the ON SCREEN layer of `02-slides` · glossary · competency rubric · project brief · project rubric · critique rubric · the review list.

**Withheld** — `00-week-outline` · `03-demo` · `06-instructor-guide` · the SAY and WATCH FOR layers of every slide · course specification · course outline · assessment evidence · module plans · time on task · schedule · syllabus · the instructor guide for the project · `course-assets.md` · `course-media-sources.md` · the *Selecting the material* briefs in readings and viewings.

**Every link is resolved against the published set.** A link to a withheld file is unwrapped to plain text rather than left dangling, and tracking links are dropped — so nothing in `docs/` points at material students should not have.

Verified on this build: **84 pages · 451 internal links · 0 dead · 0 withheld files reachable · 0 stray markdown.**

---

## Three things that bite

**`WEEK_DOCS` needs the checkpoint row.** Six of the fifteen weeks deliver a project phase rather than a graded exercise, and carry `05-checkpoint.md` instead of `05-assignment.md`. **DSGN 107 had no checkpoints, so its `build.py` has no row for them** — inheriting it unchanged silently drops six weeks' deliverables with no error. The row is added here with a comment saying why.

**`assets/` holds instructor material as well as images.** Only image files are copied into `docs/`. Everything students receive goes through `collect()`, where publishing is an explicit decision — never by being in a folder that gets copied.

*This was a real leak on DSGN 107's first build: an answer key and a walkthrough schedule both reached `docs/`. The guard is inherited here and verified — 15 assets on disk, 15 images copied, no `.md` in `docs/assets/`.*

**Screen copy is a blockquote. Unquoted text in an ON SCREEN block is a stage direction** and is dropped. Writing `> Blank.` publishes the word "Blank." to students; writing `Blank.` does not.

*Four slides in this course rely on it — week 1 slide 7, week 6 slide 3, week 12 slide 6, week 14 slide 7. All confirmed absent from `docs/`.*

---

## Assets

Specified in `02_source/course-assets.md`, 20 of them. A slide names its file in the `Selected` field:

```
| **Selected** | `assets/05-2-bleed.svg` |
```

An asset that does not exist yet resolves to a **"Shown in class."** placeholder rather than a broken image — so the deck names what is missing instead of faking it. **15 render; 5 are placeholders.**

**Four of the twenty are tagged `FIND` and can never be generated.** They are real published work students read for a maker's decisions, and a generated image has no maker. **One of them — `05-3` — cannot be constructed at all**, because a spread drawn to have a recoverable grid has one only because it was drawn to. See `course-media-sources.md`.

---

## Differences from `dsgn-107/build.py`

Eleven constants and one structural row:

| | |
|---|---|
| `COURSE` · `COURSE_LONG` | `DSGN 205` · `Page Layout` |
| `DEFAULT_COURSE_DIR` · env override | `DSGN-205` · `DSGN205_COURSE` |
| `REFERENCE` | `community-publication-{student-brief,rubric,rubric-critique}` |
| Third rubric slug | `critique-rubric.html`, not `walkthrough-rubric.html` |
| **`WEEK_DOCS`** | **`05-checkpoint.md` row added** |

`NUMBER_WORD` already carried `15`. The week-count, phase-count and asset-tag handling are course-agnostic.
