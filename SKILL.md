---
name: deep-research
description: "Trigger: deep research, investiga a fondo, evaluación técnica de. Conduct deep parallel research using context7, webfetch, and delegate, outputting structured analysis to a specific file."
license: MIT
metadata:
  author: opencode
  version: "1.0"
---

# Skill: deep-research

## Activation Contract
Activate this skill when the user explicitly requests deep research, comprehensive technical evaluation, or architectural analysis ("deep research", "investiga a fondo", "evaluación técnica de").

## Hard Rules
- NEVER stop at a superficial answer. Deep research requires multiple searches and analysis.
- ALL research MUST include a "Trade-offs" (Pros & Cons) section. In engineering, there are no silver bullets.
- DO NOT output the final report in the chat. The final report MUST be written to the target output file.
- Default target output file: `C:\Users\patri\OneDrive\Desktop\demo\respuesta.txt`. (If the user provides a different path in the prompt, use it).
- When encountering PDFs online, download them to `C:\Users\patri\AppData\Local\Temp\opencode` and use the native `read` tool to extract text.
- When encountering DOCX, attempt extraction using Python scripts or terminal tools if available, otherwise notify the user.
- Utilize the `context7_resolve-library-id` and `context7_query-docs` tools for authoritative library/framework documentation.

## Execution Steps
1. **Analyze Request:** Break down the complex topic into 3-5 sub-questions or angles to investigate.
2. **Parallel Collection:**
   - Use `webfetch` to read articles and specifications.
   - Use `context7_resolve-library-id` and `context7_query-docs` to get official documentation.
   - For intensive background work, consider using `delegate` with the `researcher` agent.
3. **Handle Binary Files:** If a PDF is found, use `bash` (e.g., `curl` or `Invoke-WebRequest`) to download it to `C:\Users\patri\AppData\Local\Temp\opencode\`, then use `read` to parse its contents.
4. **Synthesize:** Consolidate findings into a structured markdown report.
5. **Output Generation:** Write the final structured report using the `write` tool to the target file (`C:\Users\patri\OneDrive\Desktop\demo\respuesta.txt` unless otherwise specified).
6. **Notify:** Inform the user in the chat that the research is complete and the file has been written, providing a very brief 1-sentence summary.

## Output Contract
The output MUST be written to the designated file in the following markdown structure:
1. **Resumen Ejecutivo**
2. **Fuentes Consultadas** (with links, including any downloaded PDFs)
3. **Evaluación Técnica / Trade-offs** (Pros and Cons)
4. **Conclusión / Recomendación Arquitectónica**
