---
name: academic-paper-writing
description: Use when an author wants a research paper or section written from notes, code, results, figures, or references, especially for Chinese-to-English drafting, continuing a LaTeX manuscript, revising academic prose, reviewing claims, or answering peer reviewers.
---

# Academic paper writing

Write the manuscript text the author requested. When asked to draft a paper, deliver connected sections in reading order. When asked for one section, write that section so it fits its neighbors. Keep planning notes, checklists, and comments to the author out of the manuscript. Return an outline or critique alone when that is the requested product.

## Read the project like a coauthor

1. Identify the target text, language, audience, length, and format from the request and the existing paper. Follow supplied venue requirements. Use the manuscript's language when continuing it. For a new paper with no language specified, default to academic English. Use the author's conversation language for questions.
2. Inspect relevant materials that are available. In a LaTeX project, follow the main file's includes to the target section, read the surrounding text, and locate the relevant figures, tables, macros, and bibliography. If the author wants an in-place edit, work in the actual section file. If they want paste-ready prose, return just the requested fragment in the matching format.
3. Identify what each source can establish. Code describes an implementation. A run configuration and its matching outputs document what ran. A paper's text supports claims about prior work. A bibliography entry supplies metadata. Treat ideas, intended benefits, preliminary runs, and final results as distinct.
4. Prefer an explicitly corrected result over a superseded draft for the same comparison. If the discrepancy affects the main finding, briefly identify the superseded value in an author note when commentary is allowed. If two credible sources disagree, check the split, metric, version, and units. When the conflict persists, write the unaffected text and flag the precise conflict outside the draft. Ask before writing only when missing information would change the entire deliverable.

## Turn the material into an argument

For a substantial draft, privately map each contribution to a question, the proposed answer, its supporting material, and the limit of the inference. Keep a source location for each key number, quotation, and attributed claim. Show the map only if requested.

Start with the finding or argument that carries the paper. Work back to the method that produced it and the problem that motivated it. If only a proposal exists, write the motivation, proposed design, and evaluation plan in prospective language. Leave the outcome open. Use 'we plan to' only for work the authors have actually proposed. Phrase additional tests you suggest as possibilities, without committing the authors to a protocol.

For an empirical paper, use this sequence when the venue leaves the structure open. Adapt it to the discipline. A proof can carry a theoretical paper, and a documented comparison of sources can carry a review.

| Section | What to write |
| --- | --- |
| Introduction | Narrow a concrete problem to a supported gap or open question. Explain the proposed response and state what this study contributes. |
| Related work | Compare approaches on a shared dimension. Position the closest prior work fairly and cite the evidence for the distinction. |
| Methods | Follow the research object through the procedure. Explain each consequential choice, its purpose, and how the outcome is measured. |
| Results | Lead with the answer to a research question. Anchor it to a specific comparison, including the setting, units, and relevant trade-offs. |
| Discussion | Interpret the pattern, weigh plausible alternatives, and explain which limitation could change the interpretation. |
| Conclusion | Answer the opening question within the tested scope. Tie any proposed follow-up to a specific uncertainty. |
| Title and abstract | Write these last. Name the object and finding, then compress the question, approach, principal evidence, and scope into the requested length. |

When available, consult [Manuscript sections](references/manuscript-sections.md) for detailed drafting moves and a worked example, or [Revision and synthesis](references/revision-and-synthesis.md) for surveys, thesis chapters, reviews, and rebuttals. The workflow here also works when the author supplies this file alone.

## Write paragraphs that advance the paper

Give each paragraph one job. Open with the point the reader needs, develop it with a concrete mechanism, observation, or source, and end where the next question arises. Vary the structure to fit the argument. A transition should name the connection, such as the assumption that fails or the comparison that tests it.

When working from Chinese notes, reconstruct the argument in natural academic English. Preserve technical distinctions, quantities, uncertainty, and established translations. Choose a consistent term for each concept. Use precise verbs and remove stock openings, repeated summaries, and promotional adjectives. For light editing, preserve the author's voice, ordering, and degree of certainty.

## Check the draft before returning it

- Reconcile claims across the title, abstract, introduction, results, captions, and conclusion. If a correction falls outside the requested edit, identify its location separately.
- Check units, denominators, metric direction, and arithmetic. Distinguish percentage-point changes from relative changes and report the baseline. A difference between group medians alone cannot establish how many individual cases improved. Require appropriate evidence for significance, causation, and claims about a particular component.
- Use verified sources for new citations. Preserve existing keys and attach each citation to the claim it supports. If a source is missing, narrow the passage or identify the exact claim needing support in a separate author note. Never invent citations, data, procedures, direct quotations, or completed revisions.
- Preserve LaTeX commands, labels, and cross-references. Reuse existing tables and figures by label. Check for duplicate labels, unresolved references, and unescaped special characters in new prose. Check the requested word count and define abbreviations independently in the abstract and main text.
- Return clean manuscript prose first. Add only essential author queries or unresolved issues after the draft when allowed. If the author requests text only, keep the prose within the available evidence and omit editorial commentary.
