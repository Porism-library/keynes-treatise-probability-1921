# Notes: Chapter XI (ch11), printed pages 123–132, PDF 143–152

## What was done
- Pass 1: read all ten page images with both text layers (Tesseract and the library's);
  manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch11.ptx`: fourteen articles as `section`s with empty
  titles (`ch11-art-1` … `ch11-art-14`), page comments for pages 123–132, four footnotes,
  two `definition` blocks for the run-in heads of § 12. Prose from the library text (much
  the better reading here; Tesseract garbled pp. 147 and 149), checked against the images;
  every formula and every italic read from zooms.
- Pass 3: `./scan validate` clean, every reference has its target.
- The entry fills PDF 143 from the chapter heading and ends on PDF 152 after five lines;
  nothing else is on those pages, so there is no `left-out.yml`.
- Displays: the chapter has none (every formula is set in the line); the file has none.

## Could not settle (for the reviewer)
- **PDF 151, § 13, generalised definition of requirement**, last relation of
  "and q/h′ … q/h". The line is very faint and the sign shows only as a short dash and a
  speck. Written `q/h'\neq q/h` with an `UNREADABLE` comment: the sense requires ≠ (it
  generalises q/h′≠1 of § 11, and with = the clause would say nothing), and the library's
  OCR gives "•*" rather than "=" there. A person should check this against a better copy. On the
  same line, the slashes of h′/h″ and p/h″ are lost in the print; supplied.

## Faint or worn marks, kept at their sensible reading
- PDF 147: the dash after "theory of numbers" is faint; read as an em dash, matching the
  one after "theorems".
- PDF 150, Hypothetical Inference: the ≠ of "q/h≠1" is worn (OCR: "q/h- 1"); read as ≠.
- PDF 149 footnote (ch11-fn-129-1): very faint; read at 600 dpi with the library text
  ("Subgroups have only been defined, it must be noticed (see § 7 above) when the
  fundamental set of the group has been, in some way, uniquely determined."), which fits
  every shape visible.

## Looks wrong in the original
Nothing I could confirm. "minimum" (PDF 145, Tesseract "mawmum") is printed plainly.
"proper groups" (PDF 150, Assertoric Inference) is printed so, kept. One might expect
"real", but it is not a misprint I can confirm.

## Judgments for the reviewer
- **a / α, PDF 148, § 9**: in "any other probability by α, the product α . γ = α" and "ω
  denotes impossibility and α any other relation … α . ω = ω, α + ω = α", the letter is
  round with no stem or tail (zooms p148d, p148f, p148g at 590–650 dpi). It differs from
  the Latin *a* of the proposition "if a is excluded" on the same line (zoom p148e), so it is written α.
  The propositions *a* (a/h = 1 and so on) are Latin. PDF 150, § 13: "p/h = α … of degree
  α" read as α (zoom p150e).
- ≠ is printed in the old form (a + crossed by a bar, PDF 148–150); written `\neq`.
- `.` in the products α . γ is written `\alpha\,.\,\gamma`, a spaced period as printed.
- **Terms** (decided by the sentence): group (§ 4, again § 6 for the narrower
  definition), logically inconsistent, logically consistent (plain type), formal
  implication, formally true (plain), empirical propositions (plain), fundamental,
  sub-group (plain), certain / follows from / impossible (§ 9), hypothetical groups, real
  groups, Universe of Reference, requirement, does not require / requires / within the
  group (§ 11), is prior to (§ 12), the absolute probability of p, the probability of p,
  absolutely certain, certain, absolutely impossible, impossible, the italic definiendum
  of the generalised requirement (§ 13), necessary and sufficient (§ 14, plain type).
  In the italic heads of the requirement and priority definitions the letters are kept
  outside the `term` ("p <term>does not require</term> q").
- **em, not term**: hypothetical, any, variables, certain (§ 2), possible, containing,
  excluding, following from, logically involved in, logical principle (§ 5, the word is
  introduced and then explained in terms of formal implication), group (§ 5, "We might
  define a group"), all, less, minimum, criterion, uniquely, additional, rationally bound
  up, unknown, some, product, rationally certify, no, and italic i.e.
- **"Mr. Russell's *Logic of Implication*"** (PDF 144) is italic. I took it for the name of
  Russell's logical doctrine rather than a book title, so `em`, not `pubtitle`. The
  reviewer may prefer `pubtitle`.
- § 6 (i.)–(iii.) is set as an `ol` with marker "(i.)", since each item is a paragraph of its own
  on the page. The (i.)–(iii.) of § 7 run on inside the sentence and stay as text.
- § 12 "Hypothetical Inference.—" and "Assertoric Inference.—" are `definition` blocks
  titled with the name (run-in heads). The priority definitions that follow, with no
  heading, are paragraphs with terms.
- Hyphenation at line ends followed the entry's own spelling ("sub-group" is hyphenated
  mid-line on PDF 146 and kept; "subgroup" on PDF 149, 151 kept as printed).
- References: § 18 of Chapter IV → printed text plus `<!-- XREF: ch4, § 18 -->` and an
  `xref` to ch4. Chapter XIII → `xref` ch13. §§ 6, 7, 11, 13 → `xref`s to this entry's
  articles.

## Renumbered divisions
None. The articles are `section`s numbered by PreTeXt, as conventions.md lays down.

## Conventions to add
- ≠ (printed as an old-style crossed equals sign) → `\neq`.
- ∴ → `\therefore`.
- The spaced product point "α . γ" → `\alpha\,.\,\gamma`.
