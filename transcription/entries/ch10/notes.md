# Notes: ch10, Chapter X, Introductory (printed pp. 115-122, PDF 135-142)

## What was done

- Pass 1: read all eight page images with `./scan pagetext` (Tesseract) and the library text
  beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch10.ptx`. Prose from the OCR checked against the page images;
  every formula, italic word and the Latin read from zooms (the Latin of PDF 137 at 600-800
  dpi). Seven articles as `section`s with empty titles (conventions.md). No macros added, no
  figures, nothing left out (`left-out.yml` not needed: PDF 135 begins with the chapter
  heading, and PDF 142 holds only the end of the chapter).
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays: none in the chapter. Every formula, including the stacked fractions of PDF 141,
  is set inside a text line, so all are `<m>`.

## Structural judgments to check

1. **Definitions II-XII (PDF 140)**: a summary run of short paragraphs, each headed by the
   number the definition bears in Chapter XII. Set as a `dl` inside a `p`, item titles the
   printed numerals (II, III, VI, VII, VIII, IX, X, XI, XII), ids `ch10-def-II` etc., each with
   `<!-- XREF: ch12, Definition N -->`. Not `definition` blocks, since PreTeXt would renumber
   them 10.1, 10.2, ... and the printed numbers are the point ("the numbers referring to the
   numbers of Chapter XII"). The sentences after Definition X's formula ("The symbolical
   development ... b given h.") belong to the same printed paragraph and stay in item X.
2. **Theorems of art. 6 (PDF 141)**: run-in italic heads ("Addition Theorem:", "Theorem of
   Irrelevance:", ...) made `theorem` blocks titled with the name (scans.md: run-in heads
   become the matching block). PreTeXt adds numbers 10.1-10.5 the original does not print.
   The sentence "This theorem enunciated with varying degrees of inaccuracy ... not generally
   proved." ends the printed paragraph of the Theorem of Inverse Probability; it is the
   author's comment, so it is a separate `p` after the block (a paragraph split the original
   does not have).
3. **Terms**: `group` (PDF 137, "the conception of a group of propositions, which is defined
   as"), `inconsistent with itself` (italic, the condition stated just before), `real groups`,
   `Universe of Reference` ("as it has been termed"), the italic names in the definitions list
   (Certainty, Impossibility, Inconsistency, Group, Equivalence, Addition, Multiplication,
   Independence, Irrelevance), `Laws of Thought` ("has termed", PDF 141), `Cumulative Formula`
   ("known as", PDF 141), `numerical approximation` ("may be termed", PDF 142, roman type).
   Kept as `em`: requiring, relevance, inference, implication (PDF 137; definitions given in
   Ch. XI, only mentioned here), relation, arguments, any, possible, excluded, all, every,
   group (PDF 138), argument, addition, multiplication, Certain, Necessary Inference, greater,
   less.
4. **Multiplication dot**: the products `a/bh . b/h` (PDF 140) and `a_1/h . a_2/h` (PDF 141)
   are printed with a dot near the baseline; written `\cdot` (plain standard rendering).
5. **Σ (PDF 141)**: printed in the line with 1 below and n above; written
   `\sum\limits_1^n p_ra/h`, exactly as the page has it (`p_r a/h`).
6. **Footnote of PDF 136-137** (Spinoza): attached to "itself."; one `fn` holding both pages.
   Latin as `foreign xml:lang="la"`; "Ethices" as `pubtitle`; "à priori" (with grave, PDF 137)
   as Latin `foreign`.
7. References: Part I./Part II. (PDF 135) and Chapters VI., XI.-XV. as `xref`s with the printed
   words as custom text.

## Faint or broken marks (kept at their sensible reading)

- PDF 135: "subject, that is to say" — the comma is faint; read as comma. "probable
  Knowledge" — capital K is printed; kept.
- PDF 136, footnote: "delerminatae", "el operandum" — worn t's; read "determinatae", "et".
- PDF 137, footnote: the Latin is very faint. Read as "aliqua nulla alia de causa contingens
  dicitur, nisi respectu defectus nostrae cognitionis (Ethices i. 33 scholium)" (no comma
  visible between 33 and scholium) and "Res singulares voco contingentes, quatenus dum ad
  earum solam essentiam attendimus, nihil invenimus, quod earum existentiam necessario ponat,
  vel quod ipsam necessario secludat. Easdem res singulares voco possibiles quatenus, dum ad
  causas, ex quibus produci debent attendimus, nescimus, an ipsae determinatae sint ad easdem
  producendum (Ethices iv. Def 3, 4)." The punctuation (no comma after the first "quatenus",
  none after "debent", none after "possibiles", "Def" without a point) is as the zooms show
  it. A speck over the e of the second "singulares" was taken as a speck, not an accent.
  Reviewer: worth a second look at 600 dpi, since this Latin is the faintest text of the
  chapter.
- PDF 140: two stray bracket-like marks in Definition X (before "Definition" and before
  "The symbolical"): a lifted space of the type; not transcribed (comment in source).
- PDF 141: the fraction bars of the Theorem of Inverse Probability, and several of its equals
  and plus signs, are nearly invisible; read from the stacking and the sense (comment in
  source). Not raised as a question: the layout leaves no other reading.

## Looks wrong in the original

Nothing found.

## Renumbered divisions

None.

## Conventions to add

- Multiplication dot between probabilities (`a/bh . b/h`): `\cdot`.
- A summary list of another chapter's numbered definitions: `dl` with the printed numerals as
  item titles, XREF comment to the defining chapter in each title.
- Footnote ids `chN-fn-PAGE-K` as in ch1.
