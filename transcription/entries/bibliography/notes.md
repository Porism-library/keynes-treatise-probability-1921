# Notes: Bibliography (appendix `bibliography`), printed pp. 429-458, PDF 451-480

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, csl-bibliography.md) and the book's
  conventions.md (nothing in it applies to this entry: it has no mathematics besides one
  superscript).
- Tried out the structure with `./scan validate` first. An appendix allows neither an
  `epigraph` nor a `references` after an `introduction`, so the structure is: appendix title,
  a titled `paragraphs` "Introduction" (the epigraph is a `blockquote` with `attribution`), then
  `references` with an empty `<title/>`, since the list has no heading.
- Every page was read on zooms at 300 dpi (in three or four strips), and the faint lines at
  600 dpi. The text came from the Tesseract layer, with the library's OCR as a second reading.
  Many pages of this bibliography are printed very faintly in places (PDF 455, 457, 459, 461,
  463, 465, 467, 469, 471, 473, 477, 479). There the words were read from the letter shapes,
  and both OCR readings were used to confirm them. Each such place has a comment.
- Page comments `<!-- page N (PDF M) -->` mark the start of each printed page. The running
  continuation heads ("BERNOULLI, DANIEL.—*continued.*" and the like) are left out, with a
  comment for each one.
- `./scan validate`: clean. Every reference has its target.

## Model of the list (reviewer: please check that it suits)

- One `biblio type="raw"` for each printed paragraph that is a work. An author's first work
  begins with the name; further works of the same author (printed indented, without the name)
  are `biblio`s of their own, with no xml:id.
- A paragraph that comments on the work before it (bracketed remarks; the lists of parts of
  Ars conjectandi, of Condorcet's six-part memoir, of the papers in the Cournot issue, of
  Pearson's "Contributions"; "See ...") is a `note` inside that work's `biblio`, with one `p`
  for each printed paragraph. A comment that runs onto the next page (Couturat, PDF 461-462;
  Messina, PDF 472-473) joins the `biblio` on the earlier page, with the page comment inside
  that `biblio`.
- Editions and translations printed as paragraphs of their own ("Germ. transl. ...",
  "2nd edition ...", "Ditto ...") are `biblio`s.
- PreTeXt numbers the `biblio`s and prints its own label for each. That is a difference of
  typography only.
- Author names are printed in small capitals; they are written here in ordinary case.
- Quoted titles are `q` (`sq` for nested ones). Titles of books and journals, including
  abbreviated ones, are `pubtitle`. Titles of papers published in a journal and printed
  without quotes (Babbage, Bayes, De Morgan's Camb. Phil. Soc. papers, Tozer, Dedekind, ...)
  are left plain.
- Cross-references inside the list are `xref text="custom"` to the author's first `biblio`:
  the italic "vide *Maseres*", "*Vastel*", "[See also *Leibniz*.]", and every name printed in
  small capitals as a pointer ("See CRAIG", "See BAYES", "[See also LEXIS, MEINONG and
  SIGWART.]", "See TODHUNTER", and others).
  "Halley. See Craig." points to the "[Craig (?).]" entry (`bibliography-craig-2`), because
  that is the one "Also attributed to HALLEY".
  Names in the plain text of a remark ("With reference to Marbe, Brömse, and Grimsehl,
  *q.v.*") are not linked.
- Page ranges are written with a hyphen throughout. The print uses a short rule, and a
  slightly longer one in some year ranges (e.g. "1761–1780", PDF 462).
- The wider space before each new initial letter is marked by a comment only.

## Unreadable

- PDF 459 (p. 437), Bradley, *Principles of Logic*: "pp. 201-2…". The figures after "201-2"
  are too faint to read. Marked `UNREADABLE`.
- PDF 479 (p. 457), Welton, *Manual of Logic*: the year reads "18?6", and its third figure is
  too faint. Marked `UNREADABLE`.

## Readings of faint text a reviewer may want to check (none changes mathematics)

- PDF 455: "minds,—Leibniz": the comma or point and the dash are barely visible.
- PDF 453-455: in the faint lines of the Introduction the commas look like points; the
  library's OCR and the grammar give commas.
- PDF 457: "4 Teile" (the 4 is faint; Ars conjectandi has four parts).
- PDF 459: "Brendel" (B, D, E, L clear). "Bravais" entry, first line faint.
- PDF 461: "Liouv. J. (1) iii., 1838": no comma visible after "(1)".
- PDF 463: "Drobisch, A." (the initial looks like A., although the next entry is M. W. Drobisch).
- PDF 463: "Dormoy ... 1878" (Tesseract has 1873; the zoom shows 1878).
- PDF 465: "Förster ... Pp. 40 ... 1875" (first and last figures faint).
- PDF 467: "Hélie. Mémoire ...": the accents are not visible.
- PDF 477: "Schweggler, F." and "Segueri, Paolo" (the author is Paolo Segneri; both OCR
  readings and the shapes give U); "Sabudski-Eberhard"; "Stehr, F. W.".
- PDF 478: "Uber die Anwendung" (second Stumpf, K. entry): no umlaut visible; transcribed
  "Über", with a comment.
- PDF 479: "Waring, E." (the initial could be E or F).
- PDF 472: "Petersburg, 1911": the full stop is not visible.

## What looks wrong in the original (kept as printed, each with `<!-- As printed: ... -->`)

- PDF 459: "La Valeur practique" (French "pratique").
- PDF 462: "Warscheinlichkeitstheorie" (Czuber, Ditto entry).
- PDF 464: "Hermathene" (journal Hermathena); "Phil. Mag. (5) vol. xxiii. pp. 1887."
  has no pages.
- PDF 466: "il giuoci dei dadi", "intorno le stima" (Galileo).
- PDF 467: "Grellings, K." (Grelling); "Hansdorff, F." (Hausdorff); "Die Grundlage der
  Wahrscheinlichkeitsurteils" (des).
- PDF 470: Lexis, "Über die Wahrscheinlichkeitsrechnung ... Statistik.": the closing
  quotation mark is missing. Written with `<lq/>` so that no closing mark is added.
- PDF 471: "Mansions, P." (Mansion).
- PDF 472: "Charkowv".
- PDF 474: "G. U. Yale" (Yule).
- PDF 475: "Pièron" (Piéron); "medische statistick" (statistiek).
- PDF 476: "qui se committent" (commettent); "James Bernouilli's" (Rayleigh).
- PDF 477: "Normal Distribution and Correlation. Roy. Soc. Trans.": the closing quotation
  mark is missing (`<lq/>`); "auf statischem Boden" (statistischem).
- Other spellings that match the page and may be the author's or the period's were kept
  without comment: "le loterie de Gênes" (PDF 456), "Kollectivmasslehre" (Lipps, PDF 471),
  "Würfelsversuchen" (PDF 480), "accidentales" (PDF 467), "Mathematic" (Hagen, PDF 467),
  "Mentré" (PDF 461) beside "Mentrè" (PDF 472), "Bernoulli, Jac." beside "James Bernoulli".

## Judgments

- Ellipses (". . .") are `<ellipsis/>` (Gardon, Lagrange, Maseres).
- Abbreviations in italics (*s.v.*, *q.v.*, *loc. cit.*, *passim*, *Vide*, *Ibid.*, *A priori*,
  *à posteriori*, *versus*) are `em`. "*Index Expurgatorius*" (Introduction) is `em`.
- "Stat. JL." (PDF 461): written "Stat. Jl." (a J followed by a small capital L), with a comment.
- The Bekker reference "70ᵃ 3" (PDF 456): `70<m>^{\mathrm{a}}</m> 3`.
- "Œuvres" keeps its ligature (Œ is a letter, not a typographic ligature).
- Line-end hyphens follow the entry's own spelling elsewhere. Compounds that occur unhyphenated
  are joined (Wahrscheinlichkeitsrechnung, Fehlerausgleichung, Knabenquote, ...). Hyphens
  printed mid-line are kept ("Kollektiv-begriffe", "Lebens-Versicherungs-Wissenschaft",
  "Moral-statistik", "Wahrscheinlichkeits- und").

## Renumbered divisions

None. The entry has no numbered divisions.

## Conventions to add

- A bibliography in the original: `references` holding one `biblio type="raw"` for each printed
  work paragraph, with commentary paragraphs as `note`s (as described above).
- Quotation marks that the original opens but never closes: `<lq/>`, with an `As printed`
  comment.
- Page ranges in bibliographic matter: a hyphen.

## Counts

- Pages: 30 (2 of them the half-title and the blank).
- Displays: none on any page; footnotes: 1 (PDF 454); figures and tables: none.
