# Notes: Chapter XVII (ch17), printed pp. 186-214, PDF 206-234

## What was done

- Pass 1: I read every page image with both OCR texts beside it (`./scan pagetext`, and
  `library` where the main text was poor) and wrote `manifest.md`.
- Pass 2: I wrote `source/entries/ch17.ptx`. Prose comes from the OCR, checked against
  300-400 dpi zooms paragraph by paragraph. Every formula was read from zooms, mostly at
  400-1500 dpi. Zoom images are in `transcription/entries/ch17/zoom/`.
- Pass 3: `./scan validate` is clean, and every reference resolves. I counted the displays on
  each page against the scan and the numbers agree (PDF 207: 1, 208: 8, 209: 5, 210: 11,
  211: 6, 212: 7, 213: 7, 214: 1, 215: 3, 217: 4, 218: 6, 219: 2, 220: 3, 221: 3, 223: 3,
  224: 1, 225: 1, 230: 1).
- No figures, no new macros, nothing in `main.ptx` changed, and no `left-out.yml`: the chapter
  fills PDF 206-234 alone.

## The main difficulty: faint mathematics (PDF 207-213, 215-227)

The survey lists PDF 209-225 as faint, and PDF 207-208 are faint too. On PDF 209, 211, 213
and 221 whole formulas show only as scattered letters, even at 1000-1500 dpi.

Where a sign, exponent, subscript or limit does not show, I followed the practice of
Chapters XV-XVI:
- I supplied it from what is visible, from the working before and after, and from places
  where the chapter repeats the formula. The summary in § 7 (PDF 224-225) repeats the laws of
  error of §§ 4-6, and the clear lines of PDF 210 give the pattern for PDF 209 and 211.
- A comment at each place says what shows and what was supplied.

A reviewer with a better scan should check these places first:
- PDF 207: Boole's equation (fraction bars, = and several − not visible).
- PDF 209: (56.2)-(56.5). Most relation and operation signs are supplied. In (56.5) the last
  line is written u ≥ ... because e/a₁a₂h ≤ 1; only a stroke shows.
- PDF 209, the two lines of (57) at the foot. In the line tagged (i.), the factor after
  e/a₁h shows only as a letter with subscript 1, read as c₁.
- PDF 211: (57.2)-(57.6). Relation signs are supplied as ≥ / ≤ / = from the sense, and the
  subscript s inside the products comes from the last display of (57.1). The text's "cause
  a" (57.6) shows no subscript; I wrote a_r from the display.
- PDF 213 (58)-(58.3): nearly blank. The exponents n, n−1, n−2 and all signs come from the
  algebra of PDF 212. **UNREADABLE** (marked in the file): the exponent in "(p − a)((p − a)/(1 − a))^r
  is positive and decreases as r increases". r is supplied from the words, whose r is clear.
- PDF 215: the limits of Σ and Π. Only a "1" shows under each; the rest comes from PDF 214
  and 216.
- PDF 217-219: the general laws of error, and the McAlister derivation (exponents
  fragmentary).
- PDF 221: the median law. Only "f Ae ∫ — φ( ) + ψ( )" shows of the general form; it is
  written f_q = Ae^{∫(y−y_q)/z_q · φ''(y)dy + ψ(y_q)} from the next display (φ''(y) = −k²).
  The (12) of § 7 (PDF 225) prints a different form, φ(y)(y−y_q)/z_q with no integral; I
  wrote that one with φ'(y) because no prime shows. A reviewer should look at both. "Write
  |y − y_q| = z_q": the bars are supplied.
- PDF 223: **UNREADABLE** (marked): the exponent of A/(y − y_q)^{2k²}. There is room for one
  but nothing shows; 2k² is supplied from e^{−k² log(y−y_q)²}. The cubic my³ − 3y²Σy_q +
  3yΣy_q² − Σy_q³ = 0 is mostly supplied; only "my, 3yΣy, 3yΣy, Σy, 0" show.
- PDF 225: (8), (9), (11) show only fragments. They are read as the laws of PDF 219-220.
- PDF 227: a + bz² = ae^{(b/a)z²}. The exponents show only as a mark and a 2 (and a small a
  in the next line); b/a is supplied from the approximation the text describes.

## What looks wrong in the original (kept as printed, each with a comment)

These are not corrected. Each was confirmed on a zoom.
1. **PDF 210 and 211, long bars.** The working needs a long bar over ā₁ ... ā_{r−1} (the
   contradictory of "none of the first r − 1 causes") in several terms. The print is
   inconsistent:
   - A long bar shows (sometimes displaced) in the brace term c₃{e/a₃h − e‾ā₁ā₂‾/a₃h}, in the
     "finally" line, in (ii.), in the definition of n_r, and in the first line of (57.1).
   - No long bar shows (at 780-886 dpi) in "= c₃p₃ − eā₁ā₂a₃/h", in the last term of the
     next line, in the last two lines of "In general", or after "e/" in the second and third
     lines of (57.1) and in m_r.

   I transcribed each place as it shows. Chapters XIII and XIV had long bars that turned out
   to be in the print but faint ([review ch13/ch14]), so these may be the same. **A reviewer
   with the full-size photograph should check each one.**
2. PDF 210: the first term subtracted in the line "∴ e/h = eā₁ā₂ā₃/h + c₁p₁ + c₂p₂ + c₃p₃
   − ..." prints a double bar over a₁. That equals the plain e a₁a₂/h of the line above, so
   it is consistent, only odd.
3. PDF 210: in the "finally" line, the first ā of the last term shows no subscript 1.
4. PDF 210, first line of (57.1): the long bar begins over the e, written \overline{eā₁ … ā_{r−1}}.
   The definition of n_r just above has it over the ā's only.
5. PDF 210 (57.1): Π with limits r − 1 and 1 is followed by the written-out product
   (1 − c₁) … (1 − c_{r−1}), as printed.
6. PDF 218: in the geometric-mean argument, the function on the right is printed φ (looped),
   where the arithmetic-mean argument above used θ.
7. PDF 222: Laplace's law is printed φ(z) = (m/2)e^{−my}, after "z = φ(y)".
8. PDF 225, (10): the integral has no dy (the same law on PDF 220 has it).
9. PDF 227: Maclaurin's expansion begins φ(x) = φ(0) + zφ'(0) + ... The argument is an
   italic x (1500 dpi, the same shape as the x of x₁x₂ on PDF 228); z is meant.
10. PDF 234: "If the observations are, relevant to these data, strictly 'independent,'" is
    printed with that comma.

## Faint marks kept at their sensible reading (not questions)

- PDF 226 fn 1: "lif-renten". No dot shows over the i at 1500 dpi; the Dutch of the time
  would be "lyf".
- PDF 226: "in 1671," is read with a comma ("was" follows).
- PDF 229: "Merriman's," is read with a comma (the print shows a stop; "opens" follows).
- PDF 229: the dash after "The Method of Least Squares." is faint. It is kept, as after the
  headings of §§ 9, 11 and 12.
- PDF 209: the second line of (57) ends with a stop that may be a comma.
- Page 199 fn 1 (PDF 219): the date "(1903)" and the words of this very faint footnote are read
  with the library OCR.
- PDF 207 fn 1-3, 227 fn 1-3: faint footnotes read with the library OCR and letter shapes
  ("Crelle's Journal, vol. l. p. 268"; "Ellis, Least Squares"; "Connaissance des temps";
  "Bertrand, Calcul des probabilités, p. 267").

## Judgments a reviewer should check

- **Block classes.** (56), (57), (58) and their sub-items are `problem` blocks titled
  "56", "56.1", and so on: the items are problems ("Required the probability of E"), and each
  sub-item's statement holds its own working.
  - Chapters XIII-XV used `theorem` for the same numbered run. A reviewer may prefer
    `theorem` for uniformity.
  - The solution paragraphs after (56), (57) and (58) are plain paragraphs, since no
    "Solution" is printed.
  - (i.)-(iv.) are `problem` (questions); (v.) and (vi.) are `proposition`.
- **Equation labels.** The display labels (i.), (ii.), (iii.) (PDF 209-210) are hand tags on
  `mrow`s with ids, as in ch15, and "equation (i.)", "equation (ii.)" in (57.2) link to them.
- **Relation sign.** ">" or "<" with a short bar **above** (PDF 208, 209, 211) is written
  \geq / \leq. It is the old form of "not less than" / "not greater than", and the sense
  agrees (y ≥ 0 hence u ≤ c₁p₁ + c₂p₂).
- **Not-equal.** The old not-equal sign (an = crossed by a vertical stroke, PDF 228) is
  written \neq.
- **Tall brackets.** Tall brackets that show only as vertical strokes (PDF 209, 211, 213,
  215) are written as braces; the left-only braces of the "greatest of / least of" displays
  as \left\{ ... \right. .
- **Text-only lines.** "∴ finally we have e/h = ..." (PDF 210), the (56.2) limit and the
  Maclaurin line (PDF 227) share their lines with words, so they are inline, not displays.
  The indented lines of (i.) on PDF 217 that mix formula and words are displays with \text.
- **Terms.**
  - possible cause (206), Challenge Problem (207), permanent cause (212), law of error
    (214), median (220), mean of error (222), arithmetic average (225), Method of Least
    Squares (226), index number and weights (231), economic barometers (233).
- **Italics as foreign.** Italic Latin is `foreign xml:lang="la"`: à priori, à posteriori,
  data, quaesitum, vice versa, aequalibus aequalia, op. cit., E.g. (fn. on 214). Also
  Schurzen is `nds`, and the French and German quotations are `fr` / `de`.
- **Moved footnote mark.** The footnote mark of PDF 212 stands inside the display after
  "x_s/t̄h,". The `fn` is placed right after that display, with a comment.
- **Footnote check.** Footnote 1 on PDF 206: "§ 2", "§§ 3-7", "§§ 8-11" link to this
  chapter's articles.

## Conventions to add

- The barred > / < (bar above the sign) is \geq / \leq.
- Tall brackets too faint to tell braces from square brackets are written as braces.
- The printed product dot between probabilities is \cdot (already the practice of
  Chapters XIV-XVI).

## Renumbered divisions

None.

## References to other entries

- Chapter XIV → `ch14`
- (24) → `ch14-thm-24`
- (24.2) → `ch14-thm-24-2`
- (4) → `ch13-thm-4` (ab/h ≤ b/h, the step used)
- Chapter XVI., § 6 → `ch16` and `ch16-art-6` (twice: PDF 206 fn 2 and PDF 208)
