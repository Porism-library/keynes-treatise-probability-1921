# Notes: ch9, Chapter IX, The constructive theory of Part I. summarised

PDF pages 131–132 (printed 111–112).

## What was done
- Pass 1: read both page images with the Tesseract and library text layers; manifest written.
- Pass 2: prose from the text layer, checked against the page images and 300-dpi zooms of
  PDF 131 (both halves); PDF 132 read from the page image, which is clear. The two OCR
  readings were compared word by word; their errors ("arsument", "hmit", "ze.",
  "avinmet rical", "facourably relerant", "Parts JIT.", "Part II." for "Part III." in
  Tesseract; "COXSTRUCTIVK", "menus", "Tin*" in the library's) were resolved on the image.
- Five articles as empty-titled `section`s `ch9-art-1` … `ch9-art-5`, per conventions.md.
  Page comments for pages 111 and 112 (the second falls mid-sentence in article 2).
- Pass 3: `./scan validate` clean; every reference has its target.

## Counts
5 sections, 0 displays (none printed), 0 figures, 0 footnotes, 3 `term`s, 8 part `xref`s.

## Judgments for the reviewer
- PDF 131: `term` for *probable*, *certain* ("is termed probable (or in the limit
  certain)") and *relations of probability* ("we term relations of probability").
- PDF 131: *favourably relevant* is `em`, not `term`: the notion is defined in an earlier
  chapter, and here it is recalled.
- PDF 132: "the methods of inference now commonly known as *statistical*" kept as `em`
  (a name in common use, not defined here); a reviewer might prefer `term`.
- PDF 132: "Part II.", "Parts III., IV., and V.", "Part III.", "Part IV.", "Part V." are
  `xref`s with `text="custom"` (printed words, trailing period included) to `part2` …
  `part5` in main.ptx.
- Space before ";" ("a/h ;", "comparison ;", "in detail ;") is old typography, dropped.
- The chapter title keeps "Part I." as printed, as plain text (no xref in a title).

## Looks wrong in the original
Nothing.

## Unreadable
Nothing.

## Left out
Nothing (running heads and the page number 111/112 only); no left-out.yml needed.

## Renumbered divisions
None.

## Conventions to add
None.
