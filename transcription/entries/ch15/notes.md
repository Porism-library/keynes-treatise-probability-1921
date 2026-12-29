# Notes: ch15, Chapter XV, Numerical measurement and approximation of probabilities

PDF 178-183 (printed 158-163). The whole chapter, from its heading at the top of PDF 178 to the
foot of PDF 183; Chapter XVI begins on PDF 184. No text of another entry shares these pages, so
there is no `left-out.yml`.

## What was done

- Pass 1: read all six pages with both OCR texts; manifest in `manifest.md`.
- Pass 2: the prose comes from the OCR, checked against zooms of every paragraph. The
  mathematics comes from zooms (300-1200 dpi; files in `zoom/`). Markup follows ch12-ch14:
  articles are `section`s with empty titles; Def. XVII-XIX are `definition`s titled with
  the numeral, with `\tag*{Def.}`; axiom (vii.) is an `axiom` titled "vii"; (50)-(54) are
  `theorem`s titled with the number, with their "For ..." derivations as displays after
  them; the low dot is `\cdot`.
- Pass 3: `./scan validate` is clean and every reference has its target.

Display count by page: 178: 3; 179: 3 (then / and / ∴ …, 6 lines); 180: 1 (2 lines);
182: 4 ((51) proof of 5 lines; (52) proof of 2; (53) proof of 3; these are all); 183: 6
((i.)-(vi.); whence c−a…; μ+ρ…; whence ρ… with ∴ d−a−μ… (2 lines); μ≯… (3 lines, the first
on the line of "We have still to eliminate μ.")). The statements of (50), (54) and the "If
a/h = q₁/r₁ …" line (PDF 180) are set in running text and are inline.

## Could not settle (UNREADABLE comments in the file)

- **PDF 179, (50) and its proof.** The mathematics is very faint. The equals signs in the
  statement, the right-hand members of the "then" and "and" lines (a/f, b/h), the equals
  signs that begin the last three lines, and the numerator m+n of the last fraction are
  supplied from the pattern that is visible. The words and the line "∴ a/f + b/h = n.P + m.P"
  can be read.
- **PDF 183, the working of (55)** from "whence c−a≮0" to "Upper limits of c". Every
  relation sign and many letters are lost. The text supplies them from the visible fragments,
  the library's OCR and what the substitutions force. The signs are written ≮ (lower bounds)
  and ≯ (upper bounds): ≮ is printed clearly in (51) (PDF 182), and one sign in the line
  "∴ d−a−μ≮0" shows its slanting stroke. A reviewer with a better copy should check every
  sign on this page (≮ against ≥, ≯ against ≤), and the order of the upper limits
  "b+1−e, a+1−d, a+b".

## Looks wrong in the original (kept as printed)

- PDF 179, (50): the proposition adds a/f and b/h, two probabilities on different
  premisses, though the addition of Chapter XII is defined for a common premiss. The line
  "∴ a/f + b/h = …" shows f and h plainly. No "As printed" comment was added, since this is
  not a clear misprint.

## Judgments for the reviewer

- PDF 183: (55) is set as an `example` titled 55, not a `theorem`, because it brings in a
  method shown by an example and does not state a result. The closing paragraph ("This
  example … Boole …") is outside the block.
- PDF 183: the unknowns are λ, μ, ν, ρ, σ, τ, υ. The third is ν (pointed foot), the last υ
  (rounded foot), which keeps the Greek alphabetical run.
- PDF 183: the labels (i.)-(vi.) are `\tag{i.}` etc., on `mrow`s with ids `ch15-eq-i` …
  `ch15-eq-vi`, and the text's "(i.)", "(iii.)" … are `xref`s to them.
- PDF 180: the subscripts of the two sums are read as s (a_s/h_s). They are small and faint.
- PDF 178: "is said to be r times the probability" makes `<term><m>r</m> times</term>`.
  The italic *twice* is `em`.
- PDF 181: "that of ‘practical certainty.’" makes a `term` inside `sq`, with the full stop
  inside the quote as printed. *Consistence* (Yule's heading) is `em`.
- PDF 181, footnote 2: Boole's paper title is in `q` + `articletitle`. "On Statistical
  Conditions." (a chapter title) is a plain `q`.
- PDF 182, (51): "xy/h≮0" is `\not\lt` (zoomed at 600 dpi). Proof of (52): plain `>`.
- PDF 182: "both of two": the f is broken and looks like "oi". It is kept as "of", with a
  comment.
- PDF 181: "non-numerical" is broken at a line end and kept hyphenated, because PDF 180
  prints it hyphenated mid-line. "equi-/probability" is joined, as the book spells
  "equiprobability" elsewhere.
- The running heads on PDF 179, 181 and 183 read "FUNDAMENTAL THEOREMS" (Chapter XIV's head).
  They are left out like all running heads.

## References

- Chapter III. (ch3), Chapter XII. (ch12), Chapter V. (ch5), Chapter XVII. (ch17): xrefs
  to the entries.
- (24.1), (24.2), (32): ch14 theorems. X.: ch12-def-X. (2), (3): ch13-thm-2, ch13-thm-3.
- (vii.), (XIX.), (51), (53), (i.)-(vi.): xrefs within this entry.

## Renumbered divisions

None.

## Conventions to add

- ≮ and ≯ (not less than, not greater than): `\not\lt`, `\not\gt`.
- The numbered propositions after Chapter XIV continue as `theorem`s titled with the number
  (here (50)-(54)). A numbered item that introduces a method by an example ((55)) is set as
  an `example`.
