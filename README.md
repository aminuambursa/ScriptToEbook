# Script-to-Ebook Skills

A complete end-to-end pipeline that turns a one-line book idea (or a rough
script/premise) into a fully structured, professionally typeset ebook —
with a custom AI-generated cover, chapter artwork, front/back matter, table
of contents, and final **EPUB + PDF + DOCX** output ready for distribution
on Amazon KDP, Apple Books, Kobo, Gumroad, or your own site.

## Pipeline Overview (5 Steps)

Each step is its own skill. Every step ends with a **mandatory human review
gate** — Claude never auto-proceeds to the next step. You approve, edit, or
iterate, then tell Claude to move on.

| # | Skill | Produces | Purpose |
|---|-------|----------|---------|
| 1 | `generating-book-outline-from-idea` | `outline.md` | Expertly crafts a detailed, chapter-by-chapter book outline from any idea or logline. |
| 2 | `extracting-chapters-and-assets`   | `chapters.json`, `cover_spec.json`, `visual_assets.json`, `metadata.json` | Extracts every chapter, generates cover & interior-art prompts, sets up metadata. |
| 3 | `generating-cover-and-chapter-images` | `./cover/`, `./interior/`, updated JSON with `image_url` | Generates the front cover (2:3) and optional chapter illustrations via kie.ai nano-banana-pro, hosts on imgbb. |
| 4 | `writing-chapter-content`          | `./chapters/chapter_01.md` … | Writes the full prose for every chapter at publishable quality. |
| 5 | `compiling-final-ebook`            | `./book.epub`, `./book.pdf`, `./book.docx` | Assembles cover + front matter + chapters + back matter into distribution-ready files. |

## Quick Start

```bash
# 1. Drop these skill folders into ~/.claude/skills/
#    (or install as a Cowork plugin)

# 2. In any empty project folder, just tell Claude:
#    "I want to write a book about X"
#    — Claude will walk you through all 5 steps.

# 3. API keys (only needed for Step 3 — image generation)
#    On first run, generate_images.py auto-creates a .env template:
#      KIE_API_TOKEN=...
#      IMGBB_API_KEY=...

# 4. Step 5 needs these Python packages:
pip install ebooklib markdown reportlab python-docx requests Pillow
```

## Project File Layout (after full run)

```
my-book/
├── .env                        # API keys (auto-created Step 3)
├── outline.md                  # Step 1 output
├── chapters.json               # Step 2 outputs
├── cover_spec.json             # "
├── visual_assets.json          # "
├── metadata.json               # "  (title, author, ISBN, blurb, etc.)
├── cover/
│   └── cover.png               # Step 3 — 2:3 book-cover aspect ratio
├── interior/
│   ├── chapter_01.png          # Step 3 — optional chapter art
│   └── ...
├── chapters/
│   ├── chapter_01.md           # Step 4 — one markdown file per chapter
│   └── ...
└── dist/
    ├── book.epub               # Step 5 — KDP/Apple/Kobo ready
    ├── book.pdf                # "       — print-ready PDF
    └── book.docx               # "       — editable Word version
```

## What Makes This "Professional"

- **Proper book structure** — title page, copyright page, dedication, TOC,
  chapters with drop caps / section breaks, about-the-author, other titles.
- **Cover art at correct aspect ratio** (1600×2400 — KDP spec).
- **Valid EPUB 3** with navigable TOC, landmarks, cover image, and metadata.
- **Print-ready PDF** — 6×9 trim, 0.75" margins, proper pagination, page
  numbers, running headers.
- **Editable DOCX** — for authors who want to hand it to a human editor.
- **Metadata.json drives everything** — title, subtitle, author, pseudonym,
  ISBN, publisher, blurb, keywords, BISAC categories, language, copyright
  year — all set once, used everywhere.

## Review Gates

Every skill ends with a mandatory review prompt. Approval keywords: `approved`,
`approve`, `proceed`, `looks good`, `next step`, `go ahead`, `continue`,
`LGTM`, `ship it`, `all good`, `move on`, `next`.

You can also edit any output file directly, then say "done — continue."
