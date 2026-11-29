# pdf_oxide 0.3.78, with one patch

This is **not a mirror and not a fork of upstream history.** It is the published
`pdf_oxide 0.3.78` crate from crates.io, unpacked, plus one patch, kept only so
`[patch.crates-io]` can point at it until the fix lands upstream.

Upstream: https://github.com/yfedoseev/pdf_oxide — Apache-2.0, `LICENSE-APACHE`,
`LICENSE-MIT` and `NOTICE` are unchanged from the published crate.

## The patch

`src/fonts/cmap.rs` — a `/ToUnicode` `beginbfrange` whose destination array is split across lines
dropped every continuation line, so most of the mapping was lost. Brackets delimit an entry, not
line endings (ISO 32000-1:2008 §9.10.3), and real producers break a long array every 16 values:
the opening line is unbalanced and the continuations carry no `<lo> <hi>` prefix, so a per-line
parser read at most the first 16 destinations and silently discarded the rest. Those codes then
reached the `fallback_char_to_unicode` "Direct Unicode" arm, which emits the raw code as a
character — text that is confidently wrong and indistinguishable from real text.

`bf_logical_entries` joins continuation lines until the brackets balance; `parse_bfrange_line` and
`parse_bfchar_line` are untouched. Two tests added: the real-world six-line array shape, and the
splitter's own behaviour including a stray `]`.

Reported upstream as https://github.com/yfedoseev/pdf_oxide/issues/3345 with the diagnosis, the
observed CMap and an acceptance measurement. **When that is released, delete this repository and
the `[patch.crates-io]` entry that points at it.**
