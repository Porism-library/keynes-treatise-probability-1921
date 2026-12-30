# Notes: Chapter XVIII, Introduction (ch18)

## What was done

- Pass 1: read PDF 237–241 (page images, both OCR readings); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch18.ptx`. I took the prose from the two OCR readings (the library's is much the better here, since Tesseract garbled the faint lines) and checked every paragraph against zooms at 250–600 dpi. The chapter has no mathematics, displays, figures or tables (0 displays on every page, 0 in the file).
- Pass 3: `./scan validate` is clean, and every reference has its target.

The chapter runs from the heading on PDF 237 to the end of PDF 241. Nothing on these pages belongs to another entry, so `left-out.yml` is not needed.

## Structure

- The epigraph is an `introduction` holding a `blockquote` (conventions.md), with the quotation in `q` and the attribution "Hume". The printed "—Hume." is set in small capitals at the end of the last line; I dropped the dash and the full stop, as ch1 does ("Leibniz").
- Articles 1–7 are `section`s with empty titles, `ch18-art-1` … `ch18-art-7`.
- References to whole entries are `xref`s: Chapter XIX. → ch19, XX. → ch20, XXI. → ch21, Chapter XXII. → ch22, Part V. → part5 (PDF 238, 240).

## Judgments for the reviewer

1. **Footnote 1 moved (PDF 237).** The page puts the footnote mark on "Hume." in the attribution. PreTeXt's schema allows a `fn` in `attribution`, but not a `pubtitle` inside that `fn`. So I hung the footnote on the end of the quotation, just before the attribution, and recorded the move in a comment. The alternative would be to keep the mark on the attribution and drop the `pubtitle`.
2. **"country," (PDF 239, line 2).** On the page the mark looks like a full stop, perhaps a comma with a worn tail. The next line goes on "in January" in lower case, so I read it as a comma, with a comment.
3. **"inductions." (PDF 240).** The full stop is smudged; read as a full stop, with a comment.
4. **Terms**, chosen by the sentence:
   - `term`: Pure Induction ("may be termed", PDF 238), inductive ("call arguments inductive which…", PDF 238), Negative Analogy (PDF 239), universal induction (PDF 240), Inductive Correlation (PDF 240).
   - `em`, as mentions or stress: the later italic "the term *inductive*" and "the expression *Pure Induction* must be kept for…" (PDF 238); I treat this last as a restriction of a term already defined, not a new definition. "*Analogy*" in art. 3 is also `em`: it is named, not defined, there.
5. **Letters A, B, C (art. 5, PDF 219–220)** are printed as upright roman capitals, not math italic. I kept them as plain text.
6. **Hyphenation.** Words split at line ends were joined: justification, satisfactory, regarding, assumptions, experiments, characteristics, conclusion, instances, inductions, Correlation, presents, interpreted, generalisation. "non-essential" is hyphenated mid-line, so it keeps its hyphen.
7. Apostrophes are typed as U+0027, as PreTeXt's validation asks.

## Looks wrong in the original

Nothing.

## Conventions to add

- Upright capital letters used as names in the prose (A, B, C for groups of characteristics, ch18 art. 5) are written as plain text, not `<m>`. Later chapters of Part III (ch19 onward) use such letters heavily, so the book should fix one choice.
- An epigraph attribution that carries a footnote whose text holds a `pubtitle`: the `fn` goes at the end of the quotation's `p`, since the schema refuses `pubtitle` there.

## Renumbered divisions

None.
