# Notes: ch1, Chapter I, The meaning of probability (pp. 3-9, PDF 23-29)

## What was done

- Pass 1: read both OCR texts (Tesseract and library) for PDF 23-29, looked at each page
  image, wrote `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch1.ptx`: an epigraph, then
  nine numbered articles as `section`s with empty titles (`ch1-art-1` ... `ch1-art-9`),
  four footnotes (`ch1-fn-4-1`, `ch1-fn-4-2`, `ch1-fn-5-1`, `ch1-fn-5-2`), page comments
  for pp. 3-9. Italic words checked on the page images and zooms.
- Pass 3: `./scan validate` is clean; every reference has its target.
- No displays, figures, tables or macros. Displays counted per page: 0 on every page.

## Judgments for the reviewer

- **Articles** (PDF 23-29): printed "1." ... "9." are sections numbered 1.1 ... 1.9 by
  PreTeXt (book numbering, chapter prefix); the printed number is in each
  `<!-- Original: N. -->` comment.
- **Epigraph** (PDF 23): this PreTeXt schema allows no `epigraph` in a chapter or its
  `introduction`, so it is a `blockquote` with `attribution` (Leibniz, small capitals on
  the page) inside an `introduction`.
- **α** (PDF 24, § 3 and footnote 1): the degree letter is α, per conventions.md (its
  reference crop is this very footnote); in § 3 the two "degree α" letters have the same
  shape as the footnote's α and differ from the propositions' a.
- **Terms**: "certain", "probable" (§ 2, italic, PDF 23); "probability-relation" (§ 3,
  italic, PDF 24); "evidence", "conclusions" (§ 5, plain type, "which we call our ...",
  PDF 25). Other italics are `em`.
- **Foreign titles in § 6** (PDF 26): *Wahrscheinlichkeitsrechnung*, *Calcul des
  probabilités* name a kind of treatise, not a cited work, so `foreign`, not `pubtitle`.
  The four works in footnote 2 of p. 5 are `pubtitle`.
- **"Chap. XVII."** (footnote 1, p. 5, PDF 25): an `xref` to `ch17` with the printed words.
  **"Chapter II. § 5"** (footnote 2, p. 4, PDF 24): printed words + `<!-- XREF: ch2, § 5 -->`.
- **Hyphenation**: "know-/ledge", "inde-/pendent", "post-/poning", "informa-/tion",
  "par-/ticular" etc. joined. "probability-relation" kept hyphenated (printed so mid-line,
  § 8, PDF 28); "subject-matter", "starting-point", "self-consistent" printed mid-line with
  hyphens.

## Looks wrong in the original (kept as printed)

- PDF 25, § 4: "vague and unambiguous" — the sense requires "ambiguous". Confirmed on a
  zoom; comment `As printed` in the file.

## Faint or damaged marks (kept at their sensible reading)

- PDF 25, footnote 2: the quotation from Ancillon prints "passe" and "ou a venir" with no
  visible accents (faint type; "présent" beside them shows its accent). Kept as the page
  shows; the French would be "passé", "à". A reviewer may want a better scan.
- PDF 25, footnote 2: "Über" in Stumpf's title is faint; read as Ü.
- PDF 26, § 7: the two dashes in "about b—namely that b is true—which" are faint (the
  library OCR shows them).
- PDF 28, § 8: "the danger of misdescribing": the o of "of" is broken (Tesseract read "cf").

## Renumbered divisions

- Printed articles 1.-9. → PreTeXt sections 1.1-1.9, `ch1-art-1` ... `ch1-art-9`.

## Conventions to add

- Numbered articles of a chapter: `section` with `<title/>`, id `chN-art-K`, comment
  `<!-- Original: K. -->`.
- Chapter epigraphs: `introduction` > `blockquote` with `p` (quotation in `q`, foreign text
  in `foreign xml:lang`) and `attribution` (name in ordinary case), since `epigraph` does
  not validate in a chapter here.
