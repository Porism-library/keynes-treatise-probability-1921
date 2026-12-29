# Notes: ch16, Chapter XVI (printed pp. 164-185, PDF 184-205)

## What was done

- Pass 1: read all 22 page images with both OCR texts (`pagetext` and `pagetext ... library`);
  manifest in `manifest.md`. The chapter runs from the heading on PDF 184 to the end of the
  text on PDF 205; the rest of PDF 205 is blank, so there is no `left-out.yml`.
- Pass 2: wrote `source/entries/ch16.ptx`: 20 articles as `section`s with empty titles
  (`ch16-art-1` … `ch16-art-20`), 39 footnotes (`ch16-fn-PAGE-K`), 13 displays, a page
  comment at every printed page. The prose comes from the OCR, checked against the page
  images. The mathematics was read from zooms, at 600-1200 dpi on the faint pages (PDF 191,
  193, 197, 199, 201-203).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added. No figures. No divisions renumbered.

## Displays per page (scan vs file)

PDF 191: 4, PDF 197: 1, PDF 200: 1, PDF 201: 2, PDF 202: 3, PDF 203: 1, PDF 204: 1, which
makes 13 in the scan and 13 in the file. Formulas that the print sets inside a line of text are
kept inline, with `\dfrac` where the print stacks them:
- PDF 197: "∴ p_r'/p_r = p_s'/p_s, etc., if …, which is the condition already explained".
- PDF 202: "If this is to be equal to [fraction], we must have".
- PDF 203: "so that x_1 = (a/h_1)/(a_1/h_1) . x_2. In".
- PDF 195-196: Bayes's fractions b/N, P/N, P/b.
- The fraction in footnote 2 of p. 168 (PDF 188), and the "concurrent" formula in footnote 1 of
  p. 184 (PDF 204), which the print sets apart in the footnote. A footnote cannot hold a
  display or paragraphs, so it runs on here.

## Unreadable / supplied (reviewer please check)

1. **PDF 193, top line**: the exponent of e in "φ(x) must be of the form Ge^…" is too faint
   to read even at 1200 dpi. There are traces of 3-4 small characters, perhaps ending in x².
   It is written `Ge` with an UNREADABLE comment. Another copy of the scan is needed.
2. **PDF 197**: the subscripts in Donkin's quotation ("suppose of h_r"), in "h_1 … h_m"
   (twice), in "h_r/a = p_r, h_r/aa' = p_r'" and in both formulas are almost invisible. The r
   of p_r' and the shape of the m of the second "h_1 … h_m" can be made out. r and s (and m)
   were supplied from that and the argument, with UNREADABLE comments.
3. **PDF 201**, last line of the display: "a_i/am_ih = 1; m_i/aa_ih = 1". Only the m, the h and
   "= 1" of the second formula are visible. It is supplied from the sentence "m_i follows from
   aa_i". The first formula reads a_i/am_ih: there is a faint subscript after the first a.
4. **PDF 191**: all the displays are faint. The signs were read at 600 dpi and checked against
   the parallel lines. In the last line of the second display, "½ h_2/(h_2', h_1h_1' +
   t_1t_1', h)", the separators could be commas or dots. Commas are written, as in the same
   expression in the clear text just below.
5. **PDF 193 footnotes 2-3**: "pp. 41-44" and "p. 199" are very faint. In the second number
   of footnote 2 the second figure is a thin stroke like the 1 of 41, so it may read "41"
   again; 44 is assumed. Footnote 3 shows a 1 and two figures like 9 (the library's OCR says
   "100").
6. **PDF 199, footnote 4 continued and footnote 1**: the small fractions (2/5, 3/7, 3/5, 4/7,
   12/35; 3/10, ½ + ½ · 3/10 = 13/20) are faint. They were read at 700 dpi, where the 7 of 3/7
   and the 12 over 35 can be seen, and checked by the arithmetic.

## Looks wrong in the original (kept as printed, with `<!-- As printed -->`)

- PDF 190 (p. 170): "I will do more than refer": "no more" is meant.
- PDF 195 (p. 175): "he only give explanations": "gives" is meant.
- PDF 201 (p. 181): "affects the probability either of b or of b_1". The subscript is clearly
  1 at 1000 dpi; the other witness's assertion is b_2.
- PDF 202 (p. 182): the last denominator has "(1 − x_2)", confirmed at 1200 dpi. Since
  ā/a_1h = 1 − x_1, "(1 − x_1)" is meant.
- PDF 203 (p. 183): "We require a/a_1h_2h_2". It is faint, but the first subscript of h is
  shaped like a 2; the display below has a/a_1h_1h_2.

## Judgments

- **v, not r (PDF 192-193)**: F(v), v² = x²+y²+z², V(v) are printed faint and thin, so that the
  letter looks like r. It is read as v, the total velocity named in the text ("the total
  velocity is v' by V(v)"), which p. 174 (PDF 194) prints clearly in V(v)/h.
- **α (PDF 204)**: Johnson's credibility ("A's credibility for x as α") is printed wider and
  rounder than the italic a of "If a represents the fact of A's testimony". a already names
  the testimony, so it is read as α (conventions: a / α).
- **Radical (PDF 204)**: the display prints a√x/h . x̄/h with no overline. In the same
  expression in the next line the overline covers x/h only, so both are written
  `\alpha\sqrt{x/h}\cdot\bar{x}/h`. A reviewer may judge whether √(x/h . x̄/h) is meant.
- **Upright b (PDF 196)**: "b/h = b/N" has an upright b in the numerator, unlike the italic b of
  the quotation. It is kept as `\mathrm{b}`.
- **Barred equals (PDF 203)**: "a/h_1 ≠ a_1/h_1" is printed as an equals sign with a vertical
  stroke. Written `\neq` (scans.md).
- **Quotation marks inside a display (PDF 202)**: "by the hypothesis of “independence”" stands
  on a display line. It is written in `\text{}` with Unicode curly quotes, since `<q>` cannot
  go inside mathematics.
- **De Morgan's quotation (PDF 189)** opens with a double mark and closes with a faint mark
  that looks single. It is set as one `<q>`, with a comment.
- **Terms**: `dependence for knowledge` (PDF 185); Cournot's `subjective probability`,
  `objective probability`, `objective possibility` (PDF 186); `independent` in the definitions
  quoted from Yule, Boole and De Morgan; Boole's `conditioned` (PDF 187); `Unabhängigkeitsaxiom`
  (footnote, PDF 197); `credibilities` (PDF 201); `credibility` (Johnson, PDF 204).
- **Bayes's "Memoir"** (italic, PDF 194-195) is `<em>`, not `<pubtitle>`: it is the generic word
  used as a short name, and a link script would mismatch it.
- **Encyclopædia**: the italic æ ligature is clear at 1000 dpi on PDF 198 and is kept in all
  three places.
- **Broken letters** set at their sensible reading: "Sci·nce" → "Science" (PDF 198, footnote 3);
  "Fais list" → "This list" (PDF 200, footnote 2). Both have comments.
- **Footnote layout**: footnote 2 of p. 180 (a column of six citations) and footnotes 4 of
  p. 178 and 1 of p. 184 (two paragraphs each) run on as one paragraph, since `fn` holds no
  lines or paragraphs. Footnote 4 of p. 178 runs on to p. 179 and is one `fn`; a page comment
  marks the turn inside it.
- **Cross-references**: Definition XIII. → `ch12-def-XIII`; Theorem (33) → `ch14-thm-33`;
  (24.1) → `ch14-thm-24-1`; theorem(s) (38) → `ch14-thm-38`; (38·2) → `ch14-thm-38-2`;
  §§ 7, 8 of Chapter XIV. → `ch14-art-7`, `ch14-art-8`; "p. 155 above" → `ch14-appendix`
  (McColl's notes, p. 155); "p. 175" → `ch16-laplace-principle`; § 6, § 7 → own articles;
  chapters → `ch8`, `ch12`, `ch14`, `ch24`, `ch25`, `ch29`, `ch30`; Part III. → `part3`.
  "Chapter XXIV. § 3" has `<!-- XREF: ch24, § 3 -->` for the § 3.

## Renumbered divisions

None.

## Conventions to add

- The printed " . " between probabilities (a product, or the separator inside a premiss as in
  "Y(y)/X(x) . h") is written `\cdot`, as Chapter XIV already does.
- "à priori" / "à posteriori" are `<foreign xml:lang="la">`, as in Chapter XIV.
- A barred equals sign is `\neq`.
