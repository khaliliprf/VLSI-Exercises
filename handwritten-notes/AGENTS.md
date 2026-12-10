# Handwritten VLSI notes

Apply the root AGENTS.md to this directory. The rules below govern transcription, scientific review, and verification of the page PDFs. See [README.md](README.md) for the current review coverage and build command.

## Standalone lecture notes

- Build the standalone document from `lecture-notes.tex`. Keep its editable topic files, note formatting, sources, and figure crops in `compiled/`. Use `notes/common/settings.tex` for the cover, typography, and counter conventions.
- Follow the sequence of the recorded explanations, questions, assumptions, and examples within each topic. Record the one-based physical scan pages near each topic or passage. Retain the scan-page comments and labels in the editable text when merging passages across pages. Compare uncertain or incomplete passages against the scan and nearby pages. Convert arrows and braces according to their function in the source.
- Compare every inline and displayed relation against the relevant fourth-edition textbook or course slide. Check notation, units, sign conventions, assumptions, and limits. Define equivalent notation at first use when it matters for following the lecture. Use `\frac` for mathematical fractions, numbered displays with semantic `\label` and `\eqref`, and separate rows for independent relations.
- Retain the recorded statement when a scientific conflict is confirmed. Place a red «نیازمند بررسی» marker by the statement with the exact difference, reference, and consequence. Leave the final correction for the user's decision. Mark genuinely unreadable fragments as such and keep any model-based reconstruction separate. Use the pale-blue «نکتهٔ تکمیلی» box for added explanations or derivations and the standard «پرسش کلاس» heading for recorded questions.
- Match figures using the quantities, labels, curves, circuit structure, and analysis in the lecture. Prefer a legible matching textbook panel and cite its printed figure number and page. Place each analyzed plot beside its analysis so the reader can identify the relevant curve or region. Attribute lecture annotations and added guides explicitly. Flag uncertain matches for review.
- Build and visually inspect every changed PDF page at each stage. Check figure placement, Persian and Latin direction, digits, equation numbering, reference targets, fractions, and note styles. Report scan-page coverage, verified sources, and decisions still open. Follow the user's requested approval cadence. Publish the verified build as `lecture-notes.pdf` and confirm it matches the build output.

## Page identity and transcription

- Use the one-based physical page index in [the scanned notes](../assets/VLSI_compressed.pdf). Keep the existing matching TeX and PDF basenames and one output page per scan page. If a review comment gives a conflicting page number, locate the quoted expression and verify it against the scan before editing.
- Preserve the readable wording, order, formulas, labels, and substantive marginal notes. Make transcription corrections where the scan or user clarification establishes the reading. Apply explicitly requested corrections and completions in place. Keep recurring symbols consistent when their meaning is demonstrably the same, such as \(W\) for channel width and \(v\) for carrier velocity.
- Resolve each transcription footnote and its marker before removal. Use the scan, adjacent pages, and any user-confirmed reading. If evidence leaves a consequential gap, preserve the readable part and explain the uncertainty in a note on that page. A derivation from the textbook can explain the correct result while the missing handwriting remains unresolved.
- Remove the notebook's Subject and Date fields when revising a page. Carry substantive content beside the header into the page body. Preserve standalone labels and annotations unless their removal is part of the requested revision.

## Scientific review

- Check the entire page, including unmarked equations, figures, and worked examples. Use the fourth edition of Weste and Harris for scientific claims and the relevant course slides for lecture-specific figures, examples, and numbering. Check the equation or figure in the source itself before assigning a reference.
- Compare assumptions, symbols, units, sign conventions, inequalities, and boundary conditions before treating a difference as a mistake. Recalculate disputed examples from the circuit and stated inputs. Identify the contribution of an individual node as such when reporting a total.
- Preserve clear original statements and put substantive corrections, missing assumptions, and source-supported completions in a same-page box titled «یادداشت علمی». Cite the source and the relevant section, equation, figure, example, or slide. Keep a proposed reading distinct from a result derived using an explicit model.
- When a requested figure needs replacement, use the matching source panel with attribution if available. Otherwise, redraw the figure from the supported model and state its scope. Keep labels and physically meaningful distinctions legible. Mark qualitative plots as qualitative and use numerical scales only when supported by the source.

## Typesetting and verification

- Use XeLaTeX and the project's shared Persian typesetting settings. Keep Persian in logical Unicode order, use explicit direction for Latin terms where needed, and preserve the source notation inside math. Let prose wrap naturally and retain purposeful breaks in headings, lists, equations, and diagrams.
- Compile affected pages from the repository root with the documented build script. Keep compiler outputs and previews in build/. Inspect the log for missing glyphs, unresolved references, and overflow. If the installed TeX environment prevents a build, diagnose the existing setup and report any remaining limitation.
- Render each revised PDF and compare it with its scan page and the approved edits. Check text completeness, Persian and Latin direction, digits, inequality signs, equations, diagram labels, margins, and figure spacing. Confirm that there is exactly one page, that a scientific box fits on the same page, and that obsolete footnote markers and header fields are gone.
- Replace only the PDF paired with an in-scope, reviewed TeX file. Confirm that the archived PDF matches the reviewed build, for example by comparing SHA-256 hashes. Check the final diff for unrelated files and unintended changes to the transcription.
