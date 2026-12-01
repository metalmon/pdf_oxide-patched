# pdf_oxide 0.3.78, with three patches

This is **not a mirror and not a fork of upstream history.** It is the published
`pdf_oxide 0.3.78` crate from crates.io, unpacked, plus the patches below, kept
only so `[patch.crates-io]` can point at it until the fixes land upstream.

Upstream: https://github.com/yfedoseev/pdf_oxide — Apache-2.0, `LICENSE-APACHE`,
`LICENSE-MIT` and `NOTICE` are unchanged from the published crate.

The tests noted below cannot all run in this repository as published: it is the
0.3.78 tarball rather than upstream's git history, so `tests/fixtures/` is
absent and 39 of its own tests fail on missing fixture files, one module
(`html_css::paint`) failing even to build. Tests that need no fixture do run;
the rest were verified from the consuming crate.

## 1. `/ToUnicode` continuation lines — `src/fonts/cmap.rs`

A `beginbfrange` whose destination array is split across lines dropped every
continuation line, so most of the mapping was lost. Brackets delimit an entry,
not line endings (ISO 32000-1:2008 §9.10.3), and real producers break a long
array every 16 values: the opening line is unbalanced and the continuations
carry no `<lo> <hi>` prefix, so a per-line parser read at most the first 16
destinations and silently discarded the rest. Those codes then reached the
`fallback_char_to_unicode` "Direct Unicode" arm, which emits the raw code as a
character — text that is confidently wrong and indistinguishable from real text.

`bf_logical_entries` joins continuation lines until the brackets balance;
`parse_bfrange_line` and `parse_bfchar_line` are untouched. Two tests added: the
real-world six-line array shape, and the splitter's own behaviour including a
stray `]`.

Reported upstream as https://github.com/yfedoseev/pdf_oxide/issues/3345 with the
diagnosis, the observed CMap and an acceptance measurement.

## 2. The outline walk was unbounded — `src/outline.rs`

The destination name tree has had a depth guard since it was written
(`NAME_TREE_MAX_DEPTH`); the outline ITEM tree had none, and three walks were
unbounded, all reachable from a corrupt or crafted file: a self-referential
`/Next` looped for ever, a self-referential `/First` recursed until the stack
died — and a stack overflow ABORTS the process rather than unwinding, so no
caller could catch it — and a `/Dest` given as an indirect reference resolving
to itself recursed the same way.

One `HashSet<ObjectRef>` spanning the whole tree fixes the first two (an outline
item has one parent and appears once, and a mutual `/First` cycle spans LEVELS,
so the set cannot be per sibling chain); `/Dest` gets a hop limit, since a
reference chain is legitimate but a long one is not; `OUTLINE_MAX_DEPTH` bounds
the recursion. An item at the cap keeps its title and destination and loses only
its children.

## 3. A scan's text layer is not returned — `src/document.rs`

`extract_text_with_options` returns an empty string for every page of a document
whose every page is a picture of a document, decided before any text is
assembled.

Such a file had no authoring step: there was never any text in it, and whatever
text it now carries was added over the pictures afterwards by somebody's
software. This library cannot tell a good such layer from a bad one — the bad
ones defeat every quality signal it has. Measured on a real corpus of scanned
orders and certificates, pages that render as Cyrillic came back as fluent
Latin, one letter substituted for another by a converter that dumped glyph codes
through a standard encoding, with every character wrong and the character COUNT
right. `garbled_ratio` counts replacement characters and control junk, not
substitutions, and `invisible_text_ratio` only says the layer sits under the
picture, which is what a good OCR sidecar does too; so those pages reached
`classify_from_signals` as scan-dominant WITH usable text and came out
`TextLayer` at 0.85 confidence. A consumer cannot filter that afterwards, which
is why the judgement is made here. The text of such a page is better recovered
by recognising the picture.

The judgement is the DOCUMENT's, not the page's, and that distinction is load
bearing. A file assembled on a computer can perfectly well draw one page as a
single image — a contents page, a signature block, a form — and that layer was
written by whatever made the file, so it is as good as the rest of it. Measured
on a real 185-page manual, exactly such a page carried the table of contents:
4 990 characters of correct text that a per-page rule discarded. "Every page"
rather than "most pages" is deliberate: a share would be a number tuned to the
corpus that produced it, and the strict form is what a scanner actually emits.

Four additions, no existing behaviour rewritten:

- `PdfDocument::RASTER_COVER_SHEET` (0.80) — the same value as the text-vs-OCR
  classifier's own `scan_cover_min`, so a page cannot be scan-dominant to one
  half of the library and not the other.
- `PdfDocument::page_raster_cover_ratio` — image placements summed against the
  MediaBox via `page_image_handles`, which is phase 1 of the two-phase image
  API: no stream is decoded, and Form XObjects and inline images resolve the
  way the renderer sees them. Overlapping rasters are clamped, so this answers
  "how much of the page is picture", not "how many pictures".
- `PdfDocument::page_is_raster_sheet` — the ratio against that constant.
- `PdfDocument::is_raster_scan` — every page is such a sheet. Answered once per
  document and kept in a `Mutex<Option<bool>>` beside the other caches. The
  common case costs ONE page's content-stream walk, since an authored document
  fails on its first page that is not a picture.

Three tests added (`raster_sheet_tests`), all on hand-assembled pages needing no
fixture: a 50×50 figure on an A4 sheet keeps its text; a two-page document of
full-MediaBox images yields none; and one full-MediaBox sheet among authored
pages keeps its text.

This one is a deliberate divergence in extraction semantics rather than a bug
fix, and it is **not** reported upstream: a general-purpose library may
reasonably prefer to hand back a layer it cannot judge and let the caller
decide. Revisit it if this repository is ever consumed by anything but glossa.

---

**When 1 and 2 are released upstream, this repository survives only for 3.**
If 3 is dropped too, delete the repository and the `[patch.crates-io]` entry
that points at it.
