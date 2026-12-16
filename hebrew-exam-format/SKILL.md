---
name: hebrew-exam-format
description: "Get a Hebrew physics or math exam ready to print: Hebrew proofing, every sub-item (סעיף) on its own line, David font with consistent styling, and all symbols, parameters, units and data as Word equations."
metadata:
  author: "Lior Yosub"
  contact: "lior@hemda.org.il"
---

## When to use
Use on a Hebrew exam or worksheet (physics or math) open in Word that needs to be ready for print. Trigger phrases: "format the exam", "prepare the exam for print", "Hebrew exam format", "convert the math to equations and fix the font".

## Inputs
- `target`: the whole open document (default).

## Goal
When finished:
- Every body paragraph uses Hebrew proofing.
- Every sub-item (סעיף) starts on its own line, as its own paragraph.
- All text is in David (12pt body, 14pt bold black question headings) with consistent spacing and alignment.
- Every physics/math symbol, parameter, unit and data value is a Word equation. Variables are italic and units are upright.
- No layout breakage was introduced.
- The user gets a short report that also lists content issues that weren't fixed.

## Steps

### 1. Read the document
Read the full text and formatting of every paragraph with `execute_office_js`: style, font name, size, bold and color, alignment, line spacing, space before/after, and table nesting.
Find:
- Question headings ("שאלה N"), even when they are plain Normal paragraphs.
- Paragraphs that already contain equations (text with characters in U+1D400–U+1D7FF or ℎ).
- Inline images and floating shapes.
- Sub-item markers (see step 3 for what counts as one), and whether each sits at the start of its paragraph or in the middle of one.

Record the page count and which page each heading is on.
**Done when:** you have a list of heading paragraph indices, math-containing paragraph indices, and sub-item markers per question.

### 2. Set proofing language to Hebrew
Set `range.languageId = "Hebrew"` and `range.languageIdOther = "Hebrew"` on `body.getRange("Whole")`.
Check `languageId` on each paragraph afterwards. The whole-range read returns null when values are mixed, so check per paragraph.
**Done when:** every paragraph reads `Hebrew`.

### 3. Start every sub-item on its own line
Students lose sub-items that hide in the middle of a paragraph, so each sub-item must begin a new paragraph. Do this before styling, so the new paragraphs get the font and spacing in step 4.

**What counts as a sub-item marker:**
- Hebrew letters: `א.` `ב.` … , `א)` `ב)` … , `(א)` `(ב)` …
- Numbers: `1.` `2.` … , `1)` `2)` … , `(1)` `(2)` …
- Second-level markers inside a sub-item (e.g. `1)` under `א.`, or `i.` `ii.`).
- Word auto-numbered list paragraphs (`paragraph.isListItem`) are already separate paragraphs; just note them.

**How to tell a marker from ordinary text:** a candidate is a marker only when
- it is at the start of a paragraph, or comes right after sentence-ending punctuation (`.` `?` `:` `!`), a closing parenthesis, or a tab, and is followed by a space; and
- it fits the sequence within the question: the markers restart at each "שאלה" heading and run in order (א, ב, ג … or 1, 2, 3 …). A lone `ב.` with no `א.` before it in the same question is suspect: leave it and flag it in the report.

These are NOT markers: section references ("סעיף ב", "בסעיף א'"), point values ("(5 נק')"), figure numbers ("תרשים 1"), decimals and quantities ("1.2", "3 m"), anything inside an equation, and the Hebrew letter at the end of a word or abbreviation (e.g. "מס'").

**Splitting:** for each marker found in the middle of a paragraph, search for the marker text inside that paragraph, take the hit, and insert a paragraph mark before it (`hit.insertText("\n", "Before")` creates a new paragraph in Word). Then remove any trailing space or tab left at the end of the previous paragraph. Collect all hits first and split each one exactly once, working from the last hit in the document to the first so earlier indices don't shift.
- A marker that follows a manual line break (`\v`, Shift+Enter) already starts a new line: leave it.
- Don't split inside table cells. Flag such cases in the report instead.
- If the paragraph holds an equation, split only between runs, never inside an `m:oMath` block; if the marker sits inside one, flag it instead.
- If the paragraph anchors an image or shape, read its OOXML first and keep the `w:drawing` in the part it belonged to.
- The new paragraph keeps the original's style and alignment. Sub-item paragraphs must not be headings, even if the original was.

**Done when:** re-reading the document finds every sub-item marker at the start of a paragraph (or after a manual line break), and the paragraph count went up by exactly the number of splits.

### 4. Apply the David font and consistent styling
- **Body text:** on every non-heading paragraph that has no equations, set `font.name` and `font.nameBidirectional` to "David", `font.size` and `font.sizeBidirectional` to 12, and color to #000000. Table cells included.
- **Paragraphs that contain equations:** split them with `getTextRanges([" "])`. Apply the font only to tokens that contain no math characters. Skip paragraphs that are pure equations.
- **Question headings:** apply `styleBuiltIn = "Heading2"` to every "שאלה" heading. Set the Heading 2 style font to David, 14pt, bold, black, with keepWithNext. Then write those values directly on each heading, including the `Bidirectional` variants.
- **Spacing:**
  - Non-table, non-heading paragraphs: line spacing 18, space before 0, space after 4.
  - Headings: space before 0, space after 6.
  - Justified Hebrew body paragraphs become Right-aligned.
- **"המשך השאלה בעמוד הבא" notes:** give them all the same format (Left-aligned, bold).

**Rule:** never set a font on equation runs, because that breaks math rendering. Afterwards, read one equation paragraph's OOXML and confirm the equation runs still use Cambria Math.
**Done when:** every paragraph's bidirectional font is David at 12 or 14pt, except the equations.

### 5. Convert symbols, parameters, units and data to equations
Replace each plain-text target with an inline equation. Search for the target inside its paragraph, then call `insertOoxml(pkg, "Replace")` on the hit. `pkg` is a minimal package containing `<w:p><m:oMath>…</m:oMath></w:p>`; a single-paragraph package merges inline.

**Run markup:**
- Variables: `<m:r><w:rPr><w:rFonts w:ascii="Cambria Math" w:hAnsi="Cambria Math"/><w:sz w:val="24"/><w:szCs w:val="24"/></w:rPr><m:t xml:space="preserve">…</m:t></m:r>`
- Units: same run, with `<m:rPr><m:sty m:val="p"/></m:rPr>` added so they are upright.
- Superscripts (e.g. a "t" run followed by a superscript "2"): use `m:sSup`.
- Unit ratios (m/s, rad/sec): use `m:f` fractions.

**What to convert:**
- Single-letter variables in Hebrew text (M, m, n, t, h, F, d, v, α).
- Point labels (A, B, P, Q).
- Expressions such as F=2mg and m=100 gr.
- Quantities with units (3m, 1.2 rad/sec, 60 cm).
- Data values in tables, and the variable/unit table headers (e.g. "t [sec]").

**Search options:** use `matchCase` plus `matchWholeWord` for single letters. Do not use whole-word matching when Latin text is attached to Hebrew (e.g. "שלt2"); insert a space before the new equation in that case.

**Do NOT convert:**
- Point values like "(5 נק')"
- Figure numbers ("תרשים 1")
- Graph labels ("1-4")
- Item or sub-item numbers
- Section references ("סעיף ב")
- Measurement-number (index) columns in tables (e.g. "מס' מדידה")

**Equations that already exist:** for units with no upright style, read the OOXML and add `m:sty p` to those unit runs only.

**Rule:** collect the hits first and replace each one exactly once. Never loop "search again until no hits" on digit-only targets: converted numbers still match the search, so the loop never ends.
**Done when:** the paragraph count is unchanged by this step, and the read-back text shows math italic characters at every target and none at the excluded items.

### 6. Fix layout problems, then verify
Compare the page count and heading pages with step 1, then run `verify_doc_visual`. Splitting sub-items in step 3 can legitimately add lines or a page; that is expected, but a question heading must not end up alone at the bottom of a page and a sub-item marker must not be left alone at the end of a line. Fix problems caused by this run:
- **Point labels that wrapped onto a new line:** remove one manual tab before the label. Delete `search("^t")` hits.
- **Figure separated from its caption:** set keepWithNext on the figure paragraph.
- **"המשך השאלה בעמוד הבא" not ending a page:** insert a page break after the note.
- **Blank last page:** delete the trailing empty paragraphs (never the final one), but only after checking their OOXML for `w:drawing`. Shrink the last paragraph to 1pt.

Never delete paragraphs that anchor images or shapes.
**Done when:** `verify_doc_visual` shows no new wraps, split figures or blank last page.

### 7. Report
Write a short bullet summary covering:
- What changed: sub-items moved to their own line (grouped by question), font, headings, the equations converted (grouped by question), and layout fixes.
- What was left as plain text.
- Content issues that were already in the document, flagged but not fixed: duplicated or out-of-order question numbers, list numbering that restarts (two "1)"), a blank first page caused by a leading page break, wrong section references, point labels sitting in separate paragraphs, sub-item sequences with gaps or duplicates (e.g. א, ג with no ב), and sub-items that couldn't be split (inside a table or an equation).

Check every claim against the read-back before reporting it.