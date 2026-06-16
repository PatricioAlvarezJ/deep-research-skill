# Deep Research Skill

## Descripción General
La skill **Deep Research** está diseñada para elevar la capacidad del agente OpenCode de un simple asistente de respuestas rápidas a un **Analista de Investigación Arquitectónica**. Evita las limitaciones de uso de plataformas comerciales al aprovechar las herramientas locales y nativas del sistema, realizando búsquedas paralelas exhaustivas y análisis críticos de tecnologías, librerías y patrones de diseño.

## Palabras Clave de Activación (Triggers)
El agente cargará esta skill automáticamente cuando detecte en el prompt del usuario frases como:
- *"deep research"*
- *"investiga a fondo"*
- *"evaluación técnica de"*

## Flujo de Trabajo (Workflow)

1. **Desglose Estructural**: El agente no busca la pregunta literal, sino que desglosa el problema en múltiples sub-consultas arquitectónicas.
2. **Recolección en Paralelo**:
   - **Páginas Web**: Usa la herramienta `webfetch` intensivamente.
   - **Documentación Oficial**: Usa la integración nativa `context7` para consultar librerías y frameworks actualizados.
   - **Archivos Binarios (PDFs)**: Descarga PDFs a la carpeta temporal de OpenCode (`~AppData/Local/Temp/opencode`) y extrae su texto usando la herramienta nativa `read`.
   - **Delegación**: Para investigaciones masivas, lanza el agente secundario `researcher` en segundo plano.
3. **Análisis Crítico**: **REGLA ESTRICTA**. No se permite entregar información puramente descriptiva. Todo reporte debe analizar las ventajas y desventajas (Trade-offs).
4. **Volcado a Archivo**: Para no saturar la interfaz de chat, el resultado completo se guarda estructurado en disco.

## Contrato de Salida (Output Contract)

A menos que el usuario especifique otra ruta en el momento, el agente volcará todo el reporte de investigación en el archivo:
`C:\Users\patri\OneDrive\Desktop\demo\respuesta.txt`

El documento generado siempre tendrá la siguiente estructura Markdown:

1. **Resumen Ejecutivo**: 1-2 párrafos con el "TL;DR" técnico.
2. **Fuentes Consultadas**: Lista de enlaces útiles y documentos (PDFs) leídos.
3. **Evaluación Técnica / Trade-offs**: Análisis honesto de Pros y Contras.
4. **Conclusión / Recomendación Arquitectónica**: La postura del agente sobre qué camino tomar, basada en los hallazgos.

---
*Autor: OpenCode | Versión: 1.0 | Licencia: MIT*