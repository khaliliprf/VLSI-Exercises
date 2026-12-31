# VLSI course notes review through textbook Chapter 10

Read this guide with the [project rules](../AGENTS.md) and the [course notes rules](AGENTS.md). It governs the current section-by-section review of the comprehensive Persian notes, from the opening prerequisites through Chapter 10 of Weste and Harris, *CMOS VLSI Design: A Circuits and Systems Perspective*, fourth edition. Use the opening source map to match textbook topics to the notes. Chapter numbers can differ.

## Review Progress

Read this section and **Open Prerequisites** when resuming in a new chat. Use the section numbers in the notes. Wait for the user's section and observations unless already provided. Earlier approvals apply only to their original scope.

- **Completed** — First review of notes Chapter 0, §§0.1–0.9, including the exercises and answers. The revised [comprehensive PDF](complete.pdf) passed XeLaTeX, cross-reference and visual checks. Revisit Chapter 0 as later applications reveal prerequisite needs.
- **Next** — Notes Chapter 1, starting with the [chapter introduction](booklet-01/content.tex) and [§1.1, from integrated circuits to VLSI](booklet-01/ch1-intro-mos.tex) (`sec:ch1-history`). No Chapter 1 edits have been approved.

## Open Prerequisites

These are checks to perform at the indicated applications. Existing explanations may already suffice. Verify the earliest actual use and move the check earlier if needed.

| Status | Application in the notes | Minimum skill and current coverage | What to check and where |
| --- | --- | --- | --- |
| Open | [§1.1, Moore's Law](booklet-01/ch1-intro-mos.tex) | Read doubling, powers and logarithms. [§0.1](booklet-01/foundations-math.tex) introduces exponents, slope and exponential change. | Check that §1.1 explains how equal ratios give equal steps on a logarithmic axis before interpreting the slope. Link the relevant basics. |
| Open | [Chapter 1, MOS devices](booklet-01/ch1-intro-mos.tex) and [static gates](booklet-01/ch1-static-logic.tex) | Relate terminal voltage differences to conduction and trace paths to both rails. §§0.2–0.3 cover circuit conventions and [§0.7](booklet-01/foundations-logic.tex) covers ideal switches. Its transistor example is optional. | Check that Chapter 1 teaches terminal roles, polarity and threshold assumptions before using them. Link the switch example and verify that the main explanation stands alone. |
| Open | [Chapter 4, switching activity](booklet-05/switching-activity.tex) | Distinguish counting bit patterns from assigning probabilities. §0.5 covers counting. Chapter 4 introduces transition probabilities. | Check conditional probability and independence before multiplying probabilities. Put reusable basics in Chapter 0 if needed and derive the switching case at its use. |
| Open | [Chapter 5, variability and Monte Carlo](booklet-06/variability.tex) | Interpret mean, variance, correlation and the fraction of passing samples. Chapter 5 introduces these applications. | Verify the probability foundation before computing path variation or estimating yield. Link shared basics and keep model-specific assumptions beside each calculation. |

## Scope and reader feedback

- Review the entire section or subsection named by the user, including its examples, figures, tables, exercises, and transitions. Locate it in [complete.tex](complete.tex) and its nested inputs. Check related passages where an assumption, symbol, or reference crosses a file boundary.
- Treat the user's questions, quotations, and screenshots as evidence of where a reader gets stuck. Use them to improve the notes. Give a separate tutorial in chat only when the user explicitly asks for one.
- For each question, identify the first point where the reader needs the missing idea. Check nearby passages for similar unexplained terms, implicit assumptions, skipped steps, and likely follow-up questions. Integrate the answers into the normal teaching sequence in the approved revision.
- Reread the revised passage from the learner's perspective. Verify that the reader can answer each original question using the notes up to that point, follow the reasoning, and interpret the result without the chat.
- Keep submitted exercises, the class transcription, and course assets outside the edit scope. Maintain the independence of the notes and submission solutions.

## Sources and scientific checks

- Follow the project source hierarchy. Check relevant course slides and the textbook against the actual diagrams, equations, definitions, and assumptions. Use authoritative supplementary sources for foundations the course takes for granted. Resolve differences in notation and report substantive conflicts.
- Read the corresponding class material through [lecture-notes.tex](../handwritten-notes/lecture-notes.tex) and its [topic files](../handwritten-notes/compiled/). Distinguish recorded explanations, editorial supplements, and unresolved review markers. Check the scan when a reading affects the conclusion.
- Verify definitions, symbol meanings, reference directions, polarity, units, domains, operating conditions, model assumptions, and limits of validity. Check inline math and unnumbered displays as carefully as numbered equations. Recalculate examples and test relevant boundary cases.
- Cite sources at the point of use with verified bibliographic details and precise section, figure, slide, or page locators. Distinguish printed pages, PDF positions, and physical scan pages. Credit original and adapted material accurately.

## Prerequisites and teaching sequence

- Assume no prior Digital Electronics course and limited confidence in mathematics. For each prerequisite in circuits, digital logic, probability, or mathematics, identify where it is used, the minimum skill needed, and whether earlier coverage is sufficient.
- Teach reusable foundations in the opening prerequisite chapter and link to them precisely at the point of use. Explain a short, specific application beside its circuit, formula, or proof. Use both locations when the application adds a new step.
- Put essential explanations in the main reading path before the first real use. Keep the opening study guide and its links consistent with the actual learning sequence.
- Keep the cumulative prerequisite list above and summarize its changes in chat. Track first use, required depth, current coverage, proposed location, and status. Leave dependencies on later chapters open during the first pass through the prerequisites.
- Maintain a reference table in the prerequisites for Greek letters used in the comprehensive notes. Include upper- and lowercase forms, relevant glyph variants, names, Persian pronunciations, and examples of actual use. Distinguish visually similar symbols, units, prefixes, and operators.
- Define unfamiliar quantities, notation, and abbreviations before relying on them. Explain the physical or logical meaning and why the concept matters. Keep the explanation focused on what the reader needs to do next.
- Distinguish definitions, identities, assumptions, approximations, and derived results. Name identities and show why they hold. Explain intermediate algebra, conditions for reversible operations, sign choices, and root selection. Connect each result to its units and interpretation.

## Examples, visuals, and further reading

- Start worked examples in their own paragraph with a clear label or introduction. State the givens and the question, work through the calculation, and interpret the answer. Avoid attaching an example to a definition with a bare transition such as «پس».
- Use tables for comparable items such as prefixes, symbols, or candidate roots. Check that readers can match each item with its meaning and distinguish decimal bounds from punctuation and numbering.
- Look for useful figures throughout the review, including for definitions. Prefer a matching textbook figure or course slide. Use reliable teaching sources for foundational material. Select the image by its actual content, readability, and relevance to the learner.
- Include a cited figure, a clearly attributed redraw, or an original diagram derived from the stated model. Identify simplifications and additions. Plot the actual example when teaching graph reading, with consistent scales, labels, units, points, and slopes. Show reference directions and polarities on circuit diagrams.
- For every circuit concept, law, and model, use a schematic to make the reasoning visible. Mark the nodes, reference arrows, polarities, and traversal path needed for the calculation. Explain the assumptions and why the references were chosen before using them. Show the physical setup and the equivalent circuit together when that helps explain the model.
- Place each visual near its first use, refer to it in the prose, and explain what to observe. Check that diagrams, captions, and calculations agree. Inspect the rendered PDF for floats interrupting sentences or derivations and correct the placement.
- Put important results on a separate display line after their introduction. Show the intermediate steps needed to follow a derivation and explain what the result means for the example.
- Propose class material under «مطالعهٔ بیشتر» only when it adds an optional explanation, example, or perspective. Give the exact insertion point, learning benefit, and corresponding class section, source lines, and scan page when available. Integrate essential class insights into the main explanation.

## Token efficiency and review quality

- Recommend the model and reasoning effort best suited to the section's scientific complexity, ambiguity, teaching needs, and verification demands. Consider token usage, cost, and speed only when the alternatives are expected to deliver equivalent quality and reliability.
- Reduce redundant work with focused searches, concise tool output, and reuse of verified results when the source and assumptions are unchanged. Never reduce review coverage, skip derivations or source comparisons, omit useful visuals, or weaken numerical checks, XeLaTeX verification, or PDF inspection to save tokens.

## Reporting, approval, and verification

- Report in Persian with English technical terms. Give precise LaTeX file and line references. Identify scientific issues, missing prerequisites, teaching and Persian writing improvements, and worthwhile class additions. Separate confirmed findings from open questions.
- Present a short plan covering the objective or uncertainty, affected files and sections, proposed edits, impacts on other sections and references, risks, and verification. Recommend a currently available model and reasoning effort with a brief rationale. Keep the recommendation advisory.
- Wait for explicit approval before creating, editing, moving, deleting, or generating files. Work in small approved increments. Inspect existing changes first and obtain approval for scope changes and separately restricted actions.
- For LaTeX changes, build [complete.tex](complete.tex) from the project root with `powershell -NoProfile -ExecutionPolicy Bypass -File ./build.ps1 -Document notes/complete.tex`. Repeat until references stabilize. Keep working artifacts in `build/`. Check errors, unresolved references, duplicate destinations, missing glyphs, and overflow.
- Inspect the rendered changes and all checkpoints in [the notes verification rules](AGENTS.md#review). Check B Nazanin, Persian spelling and digits, bidirectional text, decimals, mathematical signs, unit formatting, captions, page breaks, and navigation. Verify that each changed cross-reference reaches the intended content.
- After each increment, report changed files and reasons, actual checks and results, residual risks or skipped checks, and the proposed next step. Wait for confirmation before starting another increment.

## Maintenance and final audit

- Include this guide in each section's proposed edit scope. After each approved section review, refresh **Review Progress** and **Open Prerequisites** together. Record the last verified section, the next starting point and any pending checks. Mark resolved items with their teaching and use locations for the final audit. Keep detailed findings and verification reports in chat.
- Update this English guide when the user adds or revises a rule for the remainder of the review. Reconcile superseded wording. Keep shared editorial conventions in the root [AGENTS.md](../AGENTS.md) and follow the applicable approval process.
- At the end of textbook Chapter 10, revisit every tracked prerequisite. Confirm that the required depth is taught before use, that local applications and links are present, and that the guide, notation, figures, and references agree across chapters. Report each remaining gap explicitly.
