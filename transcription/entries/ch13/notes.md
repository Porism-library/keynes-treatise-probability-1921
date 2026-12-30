# Notes: Chapter XIII (ch13), PDF 159–163

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md and identifiers.md, the book's
  conventions.md, the finished Chapter XII (`ch12.ptx`) and its review file.
- Pass 1: manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch13.ptx`, from its heading
  (PDF 159) to the end of (23) (PDF 163). Chapter XIV begins at the head of PDF 164, so nothing
  is left out and there is no `left-out.yml`.
  The prose comes from the Tesseract text checked against the page. The mathematics comes from
  zooms of every display (in `zoom/`), with the library's OCR as a second guide.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure and markup choices (for the reviewer)

- Articles "1." and "2." are `section`s with empty titles (conventions.md).
- The 34 numbered propositions (1)–(23) are `theorem`s titled with the printed label ("1.1").
  PreTeXt adds its own numbers (13.1 … 13.34). Keynes calls them "theorems" (PDF 159).
  Each argument follows as plain paragraphs, with no `proof`, since no "Proof" is printed.
- Derivation lines are `md` rows in four columns:
  `\text{For} \amp formula \amp\amp \text{by }<xref …>`.
  The left-margin word goes in the first column, the justification in the last, and the original
  column layout is approximate. Each "by …" holds an `xref` inside the `mrow`. That validates,
  but it should be checked in the HTML and PDF builds (render risk). Inside math the italic letter of
  "(iv. b)" is printed upright, because an `xref`'s text there cannot hold `<m>`. In prose it
  is `(iv. <m>b</m>)`.
- References to Chapter XII's definitions and axioms are `xref`s to the ids in `ch12.ptx`:
  II., IV., V., VI., VIII., IX., X., (ii.), (iii.), (iv.), (iv. b), (iv. c).
- Lines that begin at the left margin with words and run on as text (e.g. "∴ ā/bh = 0 by (8)
  if bh is not inconsistent," on PDF 160, "whence a/aa = 1 by (ii.) …" on PDF 161, "∴ h̄₁/h₂h = 0
  by (15.1) …" on PDF 162) are prose with inline math. Centred lines are displays.
- `<term>`: "principle of equivalence" (PDF 161), "group" (16.3, PDF 162, in printed single
  quotes), "Law of Contradiction" (PDF 163) and "Law of Excluded Middle" (PDF 163).
  *Certain* and *Necessary* (PDF 159) are `<em>`: they are italic, and they name De Morgan's
  phrase rather than define a term here. A reviewer may prefer `term`.
- *vice versa* (PDF 161) is `<foreign xml:lang="la">`.
- *i.e.* (PDF 159, 160, 161) is italic on the page: `<em>` in prose and `\textit` in the
  display row of (6).

## Faint print: what was supplied (all marked in comments in the file)

The survey already notes that PDF 159–183 print the mathematics faint. Zooming past about 400 dpi
shows no more, because the scan itself has lost the ink. The policy, as in ch12: letters are
read from what can be seen, and signs (=, +, <, >, ≡) that cannot be seen are supplied from the
visible pattern, the parallel lines, and the definition or axiom cited. Each case has a comment.
The main places:

- PDF 159: (1) and its proof (the ≡ of "bh ≡ h" is supplied as the sign of axiom (iii.));
  (1.1), (1.3) proofs; the signs < and > of (2) and (3) (by Definitions IV. and V.).
- PDF 161: (11); **(12)'s statement is marked UNREADABLE**. Only "If (", ")/h", "1", "a/h"
  and "/h" can be seen, and "(a ≡ b)/h = 1, a/h = b/h" is supplied from VIII. in its proof and
  from (12.1) and the paragraph that follows, which share the hypothesis. (12.1) and its proof
  (the letter x is read from short strokes). (13)'s first display ("a/a = aa/a = a/aa . a/a",
  read from fragments). (14): the sign in "a/f ≠ 0" is unclear and read as ≠.
- PDF 163: (21), (22), (23) and their derivations are read from fragments throughout.
  In (23) "(iv.)" may have lost a letter.

A reviewer with a better scan should check every line of PDF 161 and 163 in particular.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

1. PDF 160, (8): "by (5)". The step from a/bh . b/h = 0 is (6). The page shows (5) clearly.
2. PDF 161, (15): "by II.", and PDF 163, (23): "by II. and (iv.)". Both are seen plainly as II.
   The step is Definition X.
3. PDF 162, (16), third line: a thin long bar over the whole of h̄₁h₂, above the short bar on h₁. First read
   without it; corrected 2026-12-30 from the full-size photograph. The original is right.
4. PDF 162, after (16.2): "This is the converse of (14)." One would expect (16). The page shows (14).
5. PDF 163, (20), first line: "(aā ≡ a + ā)/h = 1", printed plainly with no long bar. It
   follows axiom (iii.) as printed (with ā for b), and so carries the same question as the reader's
   note in ch12 (READING 1, GitHub issue 15). The sense needs the contradictory of aā or of a + ā.
   **Second line**: "a + ā/h = 0" is very faint, and it cannot be seen whether a bar or brackets
   cover a + ā. The sense (by (1.3)) needs the contradictory of a + ā. It is kept as seen, and
   it changes the mathematics, so it is a question for a person.
6. PDF 162, (18): "Thus unless a is inconsistent, ā is not inconsistent". The logic of the
   argument reads as "if a is inconsistent". Kept as printed and noted in a comment only. It
   is not certain to be a misprint.

## Faint marks kept at their sensible reading

- PDF 162, (18): after "where h is not inconsistent" and "Thus unless a is inconsistent"
  the mark looks like a full stop. It is read as a comma, because the lower-case word after it
  requires one.
- PDF 159, (1.1): the parentheses of "by (iv. c)" are invisible and supplied.

## Letters: Latin or Greek

No case arose. Every letter is a, b, h, f, x, P, Q, read as Latin. No α appears.

## Renumbered divisions

None. The articles keep "1." and "2.", but the theorems are numbered by PreTeXt (13.1–13.34).
Other entries should refer to them by `xref` to `ch13-thm-N` / `ch13-thm-N-M` (e.g.
`ch13-thm-1-3` for (1.3), `ch13-thm-16-2` for (16.2)) with `text="custom"`.

## Conventions to add

- Keynes's numbered propositions of Part II ("(1)", "(1.1)", …) are `theorem`s titled with
  the bare printed label, id `chN-thm-1-1`. References to them are `xref text="custom"`
  with the printed label in brackets.
- The step-by-step derivations with a "by …" column are `md` rows
  `\text{word} \amp formula \amp\amp \text{by }<xref/>`, with the dot between factors as
  `\cdot` (as ch12) and ∴ as `\therefore`.
- The horseshoe of implication is `\supset`. Peano's "⊃:" is `\supset:`.

## Effort

About one working session. Most of the time went on zooming faint lines.
