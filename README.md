# Academic Paper Writing

An English-language Agent Skill for turning research notes into a manuscript and checking whether each contribution has the evidence it needs. It supports original research, literature surveys, thesis chapters, and point-by-point reviewer responses.

## Use with Codex

Copy the repository folder into your personal skills directory as `~/.agents/skills/academic-paper-writing`, or place it under `.agents/skills/` in a project. Keep `SKILL.md` and the `references` directory together. Start a new session in the project and invoke the skill by name.

**Example request**

> Use $academic-paper-writing to revise my abstract using the attached results table. Keep it under 180 words, retain the units, and flag any contribution the table cannot support.

For a review instead of a rewrite, ask for a contribution-to-evidence table and supply the sections or data to check. You can also read the [skill instructions](SKILL.md) directly. The examples are fictional.

Released under the [MIT License](LICENSE).
