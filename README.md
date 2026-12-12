# Academic Paper Writing

Give a writing agent your notes, results, and any existing manuscript. Ask for a paper, a section, or a revision. The skill guides the agent through reading the material, drafting connected prose, and checking claims against their sources.

## Give the skill to an agent

**For one conversation**, attach [SKILL.md](SKILL.md) alongside your research materials and ask the agent to follow it. The core instructions work on their own. Include the [section guide](references/manuscript-sections.md) for detailed drafting examples or the [revision guide](references/revision-and-synthesis.md) for surveys, thesis chapters, and peer review.

**For repeated use with Codex**, place the repository folder at `~/.agents/skills/academic-paper-writing` for personal use or `.agents/skills/academic-paper-writing` inside a project. Start a new session and use `$academic-paper-writing` in your request.

## Prompts to adapt

### Draft a paper from a research folder

> Use $academic-paper-writing to write a first draft in academic English from my Chinese research notes, method description, final tables, and reference papers. Follow the attached journal template. Write the manuscript in reading order. List only the missing facts that affect interpretation, in Chinese, after the draft.

### Continue an existing LaTeX paper

> Use $academic-paper-writing to write the Results section in the existing manuscript. Read the Methods section and final tables first. Reuse the paper's labels, macros, and terminology. Explain the main comparison and the trade-off across subgroups. Edit only the Results file.

### Write from an idea before experiments are complete

> Use $academic-paper-writing to draft the Introduction and proposed Methods from these notes. Describe the planned evaluation in future tense. Flag any literature claims that still need a source.

### Revise a passage

> Use $academic-paper-writing to condense this abstract to 180 words. Keep the comparator, main numerical result, and most important limitation. Return only the revised English abstract.

### Check a paper before submission

> Use $academic-paper-writing to map each claimed contribution to the supporting table, figure, proof, or source. For each overstatement, quote the original sentence and propose a replacement.

The worked example uses fictional data. Released under the [MIT License](LICENSE).
