# Deep Research Skill

## Overview

The **Deep Research** skill turns an agent into an adaptive research assistant that can produce structured Markdown reports from multiple sources. It supports three research depth levels so the same skill can handle basic school-style summaries, university/professional reports, and exhaustive academic or technical deep dives.

## Activation Triggers

Use this skill when the user asks for:

- "deep research"
- "investiga a fondo"
- "evaluación técnica de"
- research, investigation, comparison, or technical evaluation

## Depth Levels

### Level 1 (Low) - Basic / Educational

- Best for school homework, basic explanations, and general knowledge.
- Uses 1 to 2 quick searches.
- Produces a short, didactic report with simple language and 1-2 basic sources.

### Level 2 (Medium) - University / Professional

- Best for university reports, work reports, and structured technical narratives.
- Uses 3 to 5 targeted searches across different angles.
- Produces a formal report with a table of contents, inline citations, and a clear conclusion.

### Level 3 (High) - Academic / Deep Dive

- Best for complex research, architectural decisions, exhaustive comparisons, and academic-level analysis.
- Uses broad exploration plus deeper targeted research across 10+ sources when possible.
- Produces a detailed report with citations, consensus vs. debate, technical trade-offs, and source credibility notes.

## Workflow

1. **Triage the request**: Identify whether the request fits Level 1, 2, or 3. Recommend a better level when appropriate, but respect the user's final choice.
2. **Plan the research**: Break the topic into sub-questions or angles according to the selected level.
3. **Collect sources**: Use available search and fetch tools in the current agent environment. Prefer native web/search/read tools before shell commands.
4. **Cross-check findings**: Avoid relying on a single source for important claims. Flag uncertainty when evidence is weak.
5. **Write the report**: Save the complete output to a Markdown file instead of dumping the long report into chat.
6. **Notify the user**: Reply with the file path and a short summary.

## Output Contract

The final report must be written to a Markdown file.

### File Naming

Use the main topic in `snake_case`:

- "One Piece" -> `one_piece.md`
- "Sistema Solar" -> `sistema_solar.md`
- "Rust vs Go" -> `rust_vs_go.md`

### Output Directory

- On Patri's machine (`C:\Users\patri`), save reports to:
  `C:\Users\patri\Proyectos\Investigaciones\`
- In other environments, save reports to the current working directory unless the user provides a path.

## Report Structure

Level 2 and Level 3 reports should use this structure. Match the user's requested language for report headings when appropriate:

1. **Executive Summary**
2. **Key Findings / Detailed Analysis**
3. **Consensus vs. Debate** (Level 3)
4. **Technical Evaluation / Trade-offs**
5. **Conclusion / Recommendation**
6. **Sources Consulted** with credibility notes

## Portability

This skill is tool-agnostic. It can run in OpenCode, Claude Code, Hermes, Antigravity, or similar agent environments as long as the agent has some way to search, fetch, read, and write files.

---

Author: OpenCode | Version: 2.0 | License: MIT
