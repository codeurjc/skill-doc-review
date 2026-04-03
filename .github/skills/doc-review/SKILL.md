---
name: doc-review
description: "Skill para revisar memorias LaTeX según la guía de revisión del proyecto. Incluye reglas reutilizables y ejemplos de salida (resumen + lista detallada)."
---

# Skill: Document Review

Propósito
- Proporcionar un conjunto reutilizable de reglas y plantillas para revisar documentos LaTeX y sus PDFs asociados.

Qué contiene
 - Instrucciones y plantilla de reglas (la fuente de verdad es `REGLAS.md` en la raíz del repositorio). La Skill extrae los identificadores cortos de las reglas desde `REGLAS.md`.
 - Plantillas para informe: resumen por regla + lista detallada de violaciones (las sugerencias de corrección se generan dinámicamente por el LLM).
 - Instrucciones de uso para agentes/prompt

Salida esperada
 - Detalle: para cada incidencia, fichero/posición (si es posible), extracto de texto y sugerencia de corrección.

 Extensibilidad
 - Añadir o editar reglas directamente en `REGLAS.md` usando identificadores cortos. Ver `.github/skills/doc-review/COMO-REVISAR.md` para el formato recomendado.

Invocación desde Copilot Chat
 - Usar el prompt `/review-document` (ver .github/prompts/review-document.prompt.md). Proveer rutas relativas al repositorio: `--tex`, `--pdf`, `--checklist`. Si no se proporciona `--checklist`, se usará `REGLAS.md`.

Implementación
 - La Skill sirve como librería de reglas y guía para el prompt `review-document.prompt.md`, que contiene todos los detalles de implementación (extracción de texto, gestión de herramientas, clasificación de comprobaciones y formato de salida).
