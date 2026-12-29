# Notes: ch14, Chapter XIV, The fundamental theorems of probable inference

PDF 164–177, printed pp. 144–157. The file is `source/entries/ch14.ptx`. The manifest is
`manifest.md`. The zooms are in `zoom/`.

## What was done

- **Pass 1.** I read every page image with the OCR beside it (`./scan pagetext`, and the
  library's text, which is often better for these formulas). The manifest lists the
  divisions, the 55 propositions (24)–(49.1), the definitions XV and XVI, and the 5
  footnotes.
- **Pass 2.** I took the prose from the OCR and checked it on zooms. The mathematics comes
  from zooms (300–900 dpi), with `./scan lines` used to place the boxes. The entry follows
  the conventions of ch12 and ch13:
  - articles are `section`s with an empty title;
  - the propositions are `theorem`s titled with the bare label;
  - derivations are `md` rows with the "by …" column;
  - the dot between factors is `\cdot`.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.

There are no figures and no tables. The entry needs no `left-out.yml`: it starts at the top
of PDF 164 and ends at the foot of PDF 177.

## The faint pages (the main thing to review)

The survey already flags this: the mathematics of PDF 165, 171 and 173 (and the top of
PDF 169) is printed so faint that only broken strokes remain, even at 900 dpi. The words
can be read. The formulas were read from those fragments, with the library's OCR and the
parallel lines. Every supplied sign or letter has a comment in the file. These need a
better copy of the book:

- **PDF 165**
  - (24.4)–(24.7), (25) and its proof, and (25.1). Most signs and all subscripts are
    supplied.
  - (24.5): the exponent of (−1) (read n−1) and the subscripts r, s, t are supplied.
  - The sums in (24.6), (24.7) and (25) show a short upright stroke under Σ. I read it as
    a lower limit "1" and wrote `\sum_1`. No upper limit is visible.
  - The proof of (25), line 4: the reference looks like "(9)", the same as line 2. The step
    is theorem (8) (zero stays zero), so the print may be "(8)" with its lower loop lost.
    I kept "(9)". **Question for the reviewer.**
- **PDF 169**
  - The top lines: (38.1)'s second display and (38.2).
  - (38.2)'s last line, "since a₁/h ≠ 0, unless a₁h is inconsistent", is read from
    fragments.
  - In art. 7, "given a/h₁ and a/h₂ we considered the relation of a₁a₂/h" is how the faint
    line appears. The sense (the combination of *conclusions*) expects a₁/h and a₂/h, so
    either the reading or the print is wrong. I kept it as it appears. **Question.**
- **PDF 171**
  - (41.1) to (46). The letters were read with the library's OCR. The `=` signs, the dots
    and most superscript h's are supplied.
  - Marked UNREADABLE (partial): (42.1), the two "e.g." lines after (42.2), and the three
    lines after "Then by repetition" in (46).
- **PDF 173**
  - (46.2) is mostly read.
  - (47), its proof, and (47.1) are **UNREADABLE**. I reconstructed them from:
    - the fragments;
    - the library's OCR;
    - the proof's closing words ("since a/xh / a/h = x/ah / x/h, etc.");
    - Definition XV;
    - the visible frame of (47.1): "{… abc …}", a fraction with 1 over a brace, a brace,
      and a tall bracket holding three braces.

    The reconstructions agree with each other and with (46.1)–(48). They are still
    reconstructions, to be checked against a better copy.
  - (48) is read with the library's OCR.
- **PDF 175**: in (49.1), the letters inside the braces are read with the library's OCR.

## Looks wrong in the original (kept as printed, with `As printed` comments)

1. **PDF 164, proof of (24), line 1.** The second term is printed "(a+b)āb/h", the same as
   the first term. Writing āb for b in IX. requires the contradictory of āb there: a long
   bar over āb. All the zoom shows is a speck over the b.
2. **PDF 166, (29.1).** The page plainly prints "As in (20)", but the step repeats the proof
   of (29). The xref follows the print (to ch13's (20)).
3. **PDF 174, (49), last display.** It prints "x/bx" where "x/bh" is expected (the parallel
   term is x̄/bh).

## Judgments for the reviewer

- **Article headings.** "2. *The Addition Theorems:*" and the like are `<p><em>…</em>:</p>`
  at the start of the article (as ch12 § 8). The heading of art. 7 is faint; I read it as
  "Theorems on the Combination of Premisses" (with the library OCR's "Combination").
- **Appendix.** The unnumbered "APPENDIX / ON SYMBOLIC TREATMENTS OF PROBABILITY" heading
  is one `section` titled "Appendix: On symbolic treatments of probability" (sentence case,
  as the book's titles).
- **McColl's notation** is two letters stacked with no rule (a over ε). I added a new macro
  to `main.ptx`: `\stk{#1}{#2}` = `\genfrac{}{}{0pt}{}{#1}{#2}`. The lower letter is the
  lunate ε (`\epsilon`).
- **Inline versus display on PDF 176.** The first McColl formula (multiplication) is set at
  the end of a text line, so it is inline. The addition formula, centred on its own line,
  is a display.
- **Short formulas on the label line** ("(24.4) (a+b+c)/h = …", "(37) If p₁/h = …"): where
  a formula is centred or runs onto a second centred line, it is an `md` in the statement.
- **The proof of (25)** is set as text lines flush left ("Since …", "∴ … by (9) …"). I set
  them as prose with inline math; the lines from "Hence" on are a display.
- **Upright capitals** (B, A₁, A₂, G, G′, W, E, F, A, B) are ordinary math letters, as
  ch13 does with P and Q.
- **Signs.**
  - The old slashed equals (PDF 168, 169) is `\neq`.
  - The "<" with an upright stroke (PDF 175) is `\nless`.
  - "≡" in (24.2) is three bars, read on a zoom.
  - The ≥ and > signs of PDF 174 were read on zooms.
- **Terms.** These are `<term>`:
  - "more favourable" (PDF 167);
  - "Inverse Principle of Probability", "direct", and "indirect" or "inverse" (PDF 169);
  - "coefficient of influence" (PDF 170);
  - "separative factors" (PDF 170);
  - "coefficient of dependence" (PDF 171);
  - "commutative rule" (PDF 171);
  - "Rule of Repetition" and "The Cumulative Formula" (PDF 171).

  In the print the words "the coefficient of …" are italic, "the" included. "the" is kept
  as `<em>` and only the term is `<term>`.
- **Cited titles.** McColl's two papers and Leibniz's pamphlet are italic in print, so they
  are in `pubtitle` (the job's rule for cited works), though they are papers.
- **Faint punctuation** read at its sensible value (comments in the file):
  - "valid, since" (PDF 164);
  - "Venn's, but", "speak, by an ellipsis, of", "Laemmel, in" (PDF 176);
  - "coefficient is" (PDF 173), where the OCR reads a comma;
  - "}," in "{…}, {…} … are all unity" (PDF 172).
- **Worn letter.** "Untersuchungen" (PDF 176): the n looks like an r.
- **Footnote on PDF 152 (p. 152).** "See p. 180 below" is written with
  `<!-- XREF: ch16, page 180 (PDF 200), … -->`. ch16 is not transcribed yet.

## Renumbered divisions

- The Appendix (printed unnumbered, PDF 175) is a `section` that PreTeXt numbers 14.9,
  `xml:id` `ch14-appendix`. Nothing in the book refers to it as far as I know.
- The articles 1.–8. keep their numbers (14.1–14.8: `ch14-art-1` … `ch14-art-8`).
- The propositions are PreTeXt-numbered theorems. Other entries refer to them by `xref`
  to `ch14-thm-N` / `ch14-thm-N-M` with `text="custom"` and the printed label, e.g.
  `ch14-thm-24-1` for (24.1) and `ch14-thm-46-2` for (46.2).
- XV. and XVI. are `ch14-def-XV` and `ch14-def-XVI`.

## Conventions to add

- McColl's stacked symbol (no rule): macro `\stk{a}{\epsilon}`.
- The old slashed equals is `\neq`; "<" with an upright stroke is `\nless`.
- The coefficient of influence is `\{a^hb\}` / `\{a^{xh}b^{xh}c\dots\}`, with the raised
  dot between coefficients set as `\cdot`.
- Upright capital letters for events and probabilities are ordinary math letters.
- An article's italic run-in title ("*The Addition Theorems:*") is `<p><em>…</em>:</p>`
  opening the article, as ch12 § 8.

## References made

- To ch12: IX., X., XIII., XIV., (iii.), (iv. c), (v.), (vi.), § 6.
- To ch13: (1.1), (8), (9), (12), (13.1), (15), (19), (20).
- To whole chapters: ch5, ch15, ch16, ch17.
- Comment-only XREFs: "Chap. V. § 4" (ch5) and "p. 180" (ch16).
