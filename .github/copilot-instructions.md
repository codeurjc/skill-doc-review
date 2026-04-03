# Instrucciones para GitHub Copilot

## Revisión de Documentos LaTeX

Este repositorio contiene una herramienta para revisar memorias LaTeX contra un conjunto de reglas de calidad.

### Cómo usar

Cuando el usuario quiera revisar un documento LaTeX, reconoce una solicitud como:
- "Revisa el documento"
- "Chequea el TFG"
- "Haz una revisión del LaTeX"
- O usa directamente el comando: `/review-document --tex tfg.tex --pdf tfg.pdf`

### Acción esperada

1. Invoca el prompt `review-document` (disponible como `/review-document` en slash commands).
2. El prompt proporcionará instrucciones detalladas sobre cómo proceder.
3. Sigue los pasos: carga reglas, extrae texto del `.tex`, ejecuta comprobaciones, genera resumen y detalle.
4. Proporciona la salida estructurada con resumen y detalle de incidencias.

### Contexto importante

- El fichero `REGLAS.md` contiene todas las reglas de revisión con identificadores cortos (p.ej. `[sin_erratas]`).
- El texto debe analizarse desde los ficheros `.tex`, no desde el PDF (pdftotext pierde formato).
- El PDF se usa solo para: número de páginas, espacios entre párrafos y sobrepaso de márgenes.
- Cada incidencia debe incluir: rule_id, archivo, línea aproximada, fragmento exacto y sugerencia específica.

### Ficheros de referencia

- `.github/skills/doc-review/REGLAS.md` — define todas las reglas con identificadores (en la raíz del proyecto)
- `.github/skills/doc-review/COMO-REVISAR.md` — guía de uso para usuarios y ejemplos
- `.github/skills/doc-review/SKILL.md` — documentación de la skill
- `.github/prompts/review-document.prompt.md` — instrucciones ejecutables del prompt
