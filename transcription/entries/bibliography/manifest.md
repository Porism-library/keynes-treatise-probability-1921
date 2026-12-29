# Manifest: Bibliography (appendix `bibliography`)

Printed pages 429-458, PDF pages 451-480. Entry before: ch33; entry after: index.

## 1. Front matter

- p. 429 (PDF 451): half-title "BIBLIOGRAPHY". p. 430 (PDF 452): blank.
- p. 431 (PDF 453): heading "BIBLIOGRAPHY" again, subheading "INTRODUCTION", an epigraph
  in small type ("There is no opinion, however absurd or incredible, ... —DESCARTES.").
- No byline (the book's author).

## 2. Divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Bibliography (half-title and page heading) | `appendix` title | `bibliography` |
| Introduction (pp. 431-433) | titled `paragraphs` | `bibliography-introduction` |
| The alphabetical list (pp. 433-458), no heading | `references` with empty title | `bibliography-list` |

PreTeXt does not allow an `epigraph` in an appendix, nor a `references` after an
`introduction`; hence the titled `paragraphs` and a `blockquote` with `attribution` for the
epigraph.

## 3. Numbered items

None. No theorems, displays, figures or tables. One footnote (p. 432, PDF 454, on
"slight;": Laurent's list).

## 4. Numbering

Nothing numbered in the original. PreTeXt numbers the `biblio` items of the list; that is a
typographic addition.

## 5. Macros and notation

None added. One piece of mathematics: Bekker number "70ᵃ 3" (Aristotle, p. 434), written
`70<m>^{\mathrm{a}}</m> 3`.

## 6. Bibliography

The whole entry is a bibliography. Model:

- one `biblio type="raw"` per printed paragraph that is a work: an author's first work starts
  with the name (small capitals, transcribed in ordinary case); each further work of that
  author (printed indented, no name) is its own `biblio`, without an id;
- a paragraph that comments on the preceding work (bracketed remarks, lists of parts,
  "See ...") is a `note` (one `p` per printed paragraph) inside that work's `biblio`;
- the first `biblio` of each author has `xml:id="bibliography-<surname>"` (with a suffix
  where needed: `-daniel`, `-jac`, `-g`, `-m`, `-2`, ...);
- quoted titles are `q`; titles of books and journals `pubtitle`; unquoted titles of papers
  published in a journal are left plain;
- cross-references inside the list (italic or small-capital names: "vide *Maseres*",
  "See CRAIG", "[See also LEXIS, MEINONG and SIGWART.]") are `xref text="custom"` to the
  named author's `biblio`.

No DOIs (works of 1611-1921; not looked up, no network).

## 7. Figures and tables

None.

## 8. Render risks

`Œ`, `ü`, `é`, `à` etc. in text; `lq` for two unmatched opening quotation marks; `ellipsis`.

## 9. Unreadable

- PDF 459 (p. 437), Bradley: last page number "201-2??" partly invisible.
- PDF 479 (p. 457), Welton: third figure of the year "18?6".

## 10. Looks wrong in the original (kept, with `As printed` comments)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1921 book).
