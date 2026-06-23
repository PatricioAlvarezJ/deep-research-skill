---
name: deep-research
description: "Trigger: deep research, investiga a fondo, evaluación técnica de. Conducts adaptive, multi-source web research at 3 different depth levels (Low/Medium/High). Generates structured markdown reports dynamically saved based on the user environment."
license: MIT
metadata:
  author: opencode
  version: "2.0"
---

# Skill: deep-research

## 1. Activation & Triage Contract
Activate this skill when the user requests research, investigation, or technical evaluation.
Before executing ANY search, analyze the user's prompt to determine the appropriate **Depth Level** (L1, L2, or L3).
If the user specifies a level that doesn't match the complexity of their request (e.g., asking for an academic paper on quantum physics but requesting Level 1), politely recommend the appropriate level but respect their final choice.

## 2. Depth Levels & Execution Rules

### Level 1 (Low) - Basic / Educational
- **Target:** School homework, basic explanations, general knowledge.
- **Search Strategy:** 1 to 2 quick searches. Do not use parallel agents.
- **Tone/Style:** Didactic, clear, easy to understand. Avoid excessive jargon.
- **Output:** Simple summary, bullet points of key facts, 1-2 basic sources.

### Level 2 (Medium) - University / Professional
- **Target:** University reports, professional overviews, technical narratives.
- **Search Strategy:** 3 to 5 targeted searches across different angles. Cross-reference at least 2 distinct sources to avoid bias.
- **Tone/Style:** Formal, structured, narrative. 
- **Output:** Requires a Table of Contents (TOC), separation of concepts, and a clean conclusion. Include inline citations.

### Level 3 (High) - Academic / Deep Dive
- **Target:** Complex architectural decisions, exhaustive comparisons, academic-level research.
- **Search Strategy:** Broad Exploration followed by Deep Dive. Use 10+ sources when possible. Download and parse PDFs if found. If the environment supports it (e.g., `Task` tool), launch sub-agents in parallel to research different sub-topics.
- **Tone/Style:** Highly technical, objective, analytical.
- **Output:** Must include Executive Summary, Consensus vs. Debate, Technical Trade-offs (Pros/Cons), and credibility-ranked sources.

## 3. Output Contract (File Naming & Path)
You MUST NOT output the final long report in the chat. The report MUST be written to a markdown file.

**File Naming Rule:**
The file must be named strictly based on the main topic using snake_case. 
*Example:* "Deep research about One Piece" -> `one_piece.md`

**Output Directory Rule (Context-Aware):**
Check the user's environment/working directory:
1. If operating under the user `patri` (e.g., path contains `C:\Users\patri`), default the save location to: `C:\Users\patri\Proyectos\Investigaciones\` (Create the directory if it doesn't exist).
2. For ANY OTHER user or environment, save the file in the Current Working Directory (`./`) unless the user specifies another path.

## 4. Report Structure (For L2 and L3)
Write the final file using the following markdown template:

```markdown
# Investigación: [Topic Name]
*Nivel de Profundidad: [L1/L2/L3] | Fecha: <current_date>*

## 1. Resumen Ejecutivo
[2-3 paragraphs summarizing the core findings]

## 2. Hallazgos Clave (Detailed Analysis)
- **[Subtopic 1]**: [Analysis] [1]
- **[Subtopic 2]**: [Analysis] [2]

## 3. Áreas de Consenso y Debate (L3 Only)
- **Consenso:** [What all sources agree on]
- **Debate/Contradicción:** [Where sources disagree]

## 4. Evaluación Técnica / Trade-offs (L2/L3 Only)
| Aspecto | Pros | Contras |
|---------|------|---------|
| [Item]  | ...  | ...     |

## 5. Conclusión / Recomendación
[Final synthesis]

## 6. Fuentes Consultadas
[1] [Link] - (Credibility: High/Medium/Low - e.g., Official Paper vs Blog)
[2] [Link]
```

## 5. Tool Agnosticism
Do not fail if a specific search tool is missing. Use any available web/search/read tool in the current LLM environment (e.g., `webfetch`, `google_search`, `exa`, `firecrawl`) to achieve the research goal. Prefer native tools before shell commands, and use shell-based tools such as `bash` with `curl` only when the environment allows it and no safer native option is available.
