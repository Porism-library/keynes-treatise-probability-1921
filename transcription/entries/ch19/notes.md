# Notes: ch19, Chapter XIX, The nature of argument by analogy

## What was done
- Pass 1: read both OCR texts (Tesseract, library) for PDF 242–252, viewed each page, wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/ch19.ptx`. Prose from the OCR, checked against the page
  images; the OCR's mangled lines (PDF 247–250 come out partly "set sideways") were read from the
  images and the library's text. All mathematics read from zooms at 300–1200 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 12 articles (sections), 11 displays (`md`), 7 footnotes. These match the page counts in
  the manifest.

## The scan
PDF 243 and 245 to 251 are printed very faint (lighter ink on these leaves). The prose can be read,
but many subscripts, bars and relation signs in the mathematics are worn away. Each place is
marked in the source with a comment. Where the text or the mathematics forces a reading, I
supplied it and kept the `UNREADABLE` comment, following the rules.

## Unreadable or supplied: please check against a better copy
1. **PDF 243, footnote 1** ("Hence A(φ) ..."): only "Hence A(φ)" can be read. After it there is
   something like "φ(a1) . φ(a2) ..." and a product sign "II" at the end. I did not transcribe
   that part, and left an `UNREADABLE` comment.
2. **PDF 243, display "A(φ).1"**: the instances under the A are invisible. I wrote a1 ... an,
   as in the same expression on PDF 244.
3. **PDF 244, footnote 1**: faint. Read as Ā(φ') = Σ_{x=a_r}^{x=a_s} φ'(x) . Σ_{x=a_r'}^{x=a_s'}
   overline{φ'(x)}. The limits and the extent of the bar (over φ'(x)) need checking.
4. **PDF 245, the relation signs** in "φ( = φ1φ2)", "f( = f1f2)", "φ = φ1φ2", "f = f1f2" are
   almost gone. I read them as "=", as the library's OCR does, but they might be ≡.
5. **PDF 245, the six-line display**: the signs at the head of lines 2 and 5 ("<") and the two
   signs in the last line (">", ">") are invisible. The direction is forced by the argument
   (a more comprehensive condition, or a less comprehensive conclusion, gives a greater à priori
   probability), but whether each is strict cannot be seen. The "=" heading line 4 is also
   supplied.
6. **PDF 245, footnote 1**: faint. Read "If χ(a) is a proposition and χ(a) = h . ψ(a), where h
   is a proposition not involving a, then we must regard ψ(a), not χ(a) as the statement *about*
   a." The letters χ and ψ and the "=" (perhaps ≡) are uncertain.
7. **PDF 247, 248, 249, 251, the instances under the A and Ā** are faint or invisible in several
   displays. I wrote a1 ... an, and ar ... as inside the braces, as the text defines them (PDF
   249) and as PDF 250 prints them.
8. **PDF 249, § 9**: the left subscripts in "_bφ and _bf", in the display after it, and the
   instances "b1 ... bm" are mostly invisible. I wrote b, because the set of instances is b1 ... bm
   and PDF 250 uses the left subscript a for the a set.
9. **PDF 249, subscript of ψ** (k): faint; k is clear on PDF 250 and 252.
10. **PDF 251, line 1, "_aφ̄ _af̄"**: the bar over φ can be seen; the bar over f is invisible. It is
    supplied because the text calls these the contradictories.
11. **PDF 251, "φ̄ f̄ are the contradictories"**: neither bar can be seen; both supplied.
12. **PDF 251, § 11, the three conjunctions** "_aφ _af̄, _aφ̄ _af or _aφ̄ _af̄": the left
    subscripts and the bars are all worn away. The library's OCR shows a mark before each letter,
    so the subscripts are written a. The bars are placed as the sense requires (the three
    combinations other than _aφ _af), but their order **cannot be confirmed**. A reviewer with a
    better copy should check this.

## What looks wrong in the original (kept as printed)
- PDF 250, display: "(_aφ¹)" with a superscript 1, where the negative analogy is φ' everywhere
  else. Probably a misprint for _aφ'. There is an `As printed` comment.
- PDF 250, last line: "analogies _aφ_af, ... but also for sets which show analogies _aφ_af": the
  two are printed identically, with no bars (checked at 1200 dpi, where the print is clear). A bar
  seems to be missing from the second, probably _aφ _af̄. There is an `As printed` comment.
- PDF 252: "superficially differing from another" (for "one another"?). Kept with no comment,
  since it may be the author's own wording.

## Faint marks kept at their sensible reading
- PDF 250: "_{a'}f, part of f, is false": the page shows a full stop after "f" where the sense
  needs a comma. Read as a comma, with a comment.

## Judgments
- The epigraph follows ch18: `introduction` / `blockquote` / `attribution`. The footnote mark that
  the page sets on "Hume." hangs on the end of the quotation, because PreTeXt allows no
  `pubtitle` in a footnote inside `attribution`.
- The footnotes on the displays of PDF 243 and 244 are placed right after the `md`, inside the
  same paragraph, since `fn` cannot go inside `md`.
- The upright A with the instances set beneath it is written `\underset{...}{\mathrm{A}}`, and the
  barred one `\underset{...}{\bar{\mathrm{A}}}`. The large slash after g(φ, f) is `\Big/`, and the
  braces after Π are `\Big\{ ... \Big\}`.
- The six-line display on PDF 245 is one `md` with aligned `mrow`s. "and" and "so that" are
  `\text{}` in the first column.
- The means (1), (2), (3) of § 11 stay separate paragraphs, as printed, so the later references
  "the object of (1)" read as on the page.
- Terms: generalisation, instance, analogy, positive analogy, total positive analogy, known
  positive analogy, negative analogy, total negative analogy, known negative analogy,
  sub-analogies, perfect analogy. "Perfect analogy" is in plain type on the page; the others are
  italic.
- "co-extensive" and "coextensive" (PDF 246) are both printed mid-line, and both are kept.
- References: "(see § 2)", "§ 9" and "(see § 5)" are `xref`s to this chapter's articles.
  "Chapter XXII." is an `xref` to ch22. "the last chapter" and "the following chapter on Pure
  Induction" are left as plain words.

## Renumbered divisions
None.

## Conventions to add
- Keynes's analogy notation (Chapters XIX–XXI): `\underset{a_1\ldots a_n}{\mathrm{A}}` for an
  upright A with the instances below it, and `\underset{...}{\bar{\mathrm{A}}}` for the negative
  analogy. Left subscripts are written `{}_a\phi`.
