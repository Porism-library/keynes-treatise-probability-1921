# Notes: Chapter XII (ch12), PDF 153–158

## What was done

- Read both OCR texts (Tesseract and the library's) for PDF 153–158, looked at each page
  image, and read every formula and italic word from zooms (300–900 dpi).
- Wrote `source/entries/ch12.ptx`: eight articles as `section`s with empty titles (per
  conventions.md), the fourteen Roman-numbered definitions as `definition` blocks titled with
  their numeral, and the six axioms (i.)–(vi.) as `axiom` blocks titled i–vi. The parts
  (iv. a)–(iv. c) are a `dl` inside axiom iv.
- `./scan validate`: clean, every reference has its target.
- Display count, scan against file: PDF 154 5/5, PDF 155 3/3, PDF 156 0/0, PDF 157 1/1,
  PDF 158 0/0.
- Nothing left out on these pages (no left-out.yml needed); running heads and page numbers
  omitted.

## The scan

PDF 155 and the formula lines of PDF 157 are printed extremely faintly: letters can mostly be
made out but many thin signs (=, +, ≡, bars) are partly or wholly invisible. Where a sign is
supplied, a comment in the source says so. A reviewer with a better copy should check:

1. **PDF 154, Def. VIII**: `If b/ah=1 and a/bh=1, (a≡b)/h=1`. The equals signs and the sign
   between a and b are nearly invisible; ≡ taken from (ii.) on PDF 155, where it is visible,
   and from Chapter X's restatement.
2. **PDF 155, axiom (iii.)**, first line `(a+b ≡ ā b̄)/h = 1`: a bar over each of a and b is
   seen, but no longer bar over both. Logically one expects a+b ≡ the contradictory of āb̄
   (an overline over the pair); transcribed as seen, `\bar{a}\bar{b}`. **Reviewer check.**
3. **PDF 155, (iii.)** second line `(aa ≡ a)/h = 1`: only "(aa", "a)" and "1" visible; signs
   supplied. Third line: read as a with a double bar, `\bar{\bar{a}}`.
4. **PDF 155, "If a/h=1, ah≡h."**: faint; second sign read as ≡ by its width.
5. **PDF 155, Def. IX and X**: signs almost invisible; read as `ab/h+a\bar{b}/h=a/h` and
   `ab/h=a/bh·b/h=b/ah·a/h` from the sentence before them, the library OCR, and Chapter X's
   restatement (ch10.ptx). The dot between factors is set as `\cdot`.
6. **PDF 157, axiom (v.)**, second line: UNREADABLE in part; supplied as
   `[±Q±S]=[±P±Q]−[∓R∓S]` by the pattern of the first line. **Reviewer check.**
7. **PDF 157, (vi.)**: the = in `P(R±S)=PR±PS` is invisible; supplied.
8. **PDF 157, art. 7**: `P+Q=R+S`, `P−R=S−Q`, `P−R`, `S−Q`,
   `(P+Q)(R+S)=(P+Q)R+(P+Q)S=[PR+QR]+[PS+QS]=[PR+QS]+[QR+PS]`: most operators only partly
   visible; read with the library OCR and the sense. The sign in "(P+Q)S" looks like a faint
   dot; read as +.
9. **PDF 156, (iv. c)**: the four signs read as ⋚ (`\lesseqgtr`: less-than over equals over
   greater-than), clearly seen only in "P+Q ⋚ P+R".
10. **PDF 157, first paragraph**: faint + in "P+Q and PQ" and = in "P+S+T=R", "(P+S)+T=R".

## Judgments

- **"Def."**: printed at the right margin of each definition. Kept: as `\tag*{Def.}` on the
  displayed ones (I–V, IX, X), and as the last word of the paragraph for the others.
- **Footnote mark printed twice** (PDF 154, after "certainty" in II and "impossibility" in
  III): the note is attached in II; the mark in III is recorded in a comment.
- **Run-in italic heads** ("Preliminary Definitions:", "Preliminary Axioms:", "Addition and
  Multiplication.—", "Independence:", "Irrelevance:") kept as `em` text in the article, not
  as titles, since article 8 holds two of them.
- Statements "This is the Axiom of Equivalence." (after ii) and "That is to say, …" (after iii)
  are paragraphs after the axiom blocks; "Thus any conclusion …" stays inside axiom (i.), being
  in the same printed paragraph.
- **(iv. b)** is printed as two aligned lines; set as one paragraph (comment in source).
- **Terms**: inconsistent (VI), the group specified by h / the group h (VII), Equivalence,
  Axiom of Equivalence, sum, product, independent (XIII), irrelevant on the whole /
  irrelevant (XIV).
- "re-/arrangement" at a line end (PDF 157) written "rearrangement"; the entry has no other
  instance.
- XI: P = R/Q is printed as a built-up fraction; `\dfrac`.
- e.g., i.e., E.g. are printed italic: `em`.

## References

- `Part I.` → part1, `Part II.` → part2, Chapters III., IV., V., XI. → ch3, ch4, ch5, ch11.
- `§§ 5, 6<!-- XREF: ch11, §§ 5, 6 -->` (PDF 154).
- Footnote PDF 154: "See p. 155 below" → `XREF: ch14, Appendix: On symbolic treatments of
  probability, page 155 (PDF 175)`.
- Footnote PDF 158: "Chapter IV. § 14" → xref ch4 + `XREF: ch4, § 14`.
- Def. IX and X cited in art. 6 as `xref text="custom"` to ch12-def-IX, ch12-def-X.
- Note: ch10.ptx refers to this chapter's definitions with `XREF: ch12, Definition II` etc.
  Its numbers XI and XII there correspond to the Independence and Irrelevance definitions,
  which this chapter prints as XIII and XIV (ch10's own numbering, not checked here); a
  linking script should not match ch10's "Definition XI/XII" to ch12-def-XI/XII blindly.

## Renumbered divisions

None. (Definitions and axioms keep their printed numerals as titles; PreTeXt adds its own
chapter-prefixed numbers.)

## Conventions to add

- Roman-numbered definitions with "Def." at the right margin: `definition` titled with the
  numeral, "Def." kept as `\tag*{Def.}` on displays and as a final word otherwise.
- Lower-case Roman axioms "(i.)": `axiom` titled with the bare numeral.
- The less/equal/greater sign: `\lesseqgtr`.
- The dot between probabilities in a product (a/bh . b/h): `\cdot`.

## Looks wrong in the original

Nothing confirmed; item 2 above is a possible missing overline, but the scan is too faint to
say.
