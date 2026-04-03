---
name: review-document
description: "Revisar un documento LaTeX + PDF según reglas del repositorio. Proporciona resumen y lista detallada de incidencias con sugerencias de corrección."
---

# Revisión de Documento LaTeX

Tu función es orquestar la revisión de un documento LaTeX contra las reglas definidas en `REGLAS.md`, escribiendo el informe en `REVISION.md` en la raíz del repositorio.

La Skill `doc-review` define el propósito, contenido y extensibilidad; este prompt detalla los pasos operativos para ejecutar la revisión.

## Pasos a seguir

0. **Verifica herramientas necesarias**:
   - Si se detecta `--pdf`, verifica si `pdftotext` está disponible en el sistema.
   - Si `pdftotext` NO está disponible:
     - Informa al usuario: "La herramienta `pdftotext` no está disponible. Se requiere para analizar el PDF."
     - Detecta el sistema operativo (Linux, macOS, Windows) e indica el comando de instalación:
       - **Linux (Ubuntu/Debian)**: `sudo apt-get install poppler-utils`
       - **Linux (Fedora/RHEL)**: `sudo dnf install poppler-utils`
       - **macOS**: `brew install poppler`
       - **Windows**: Descargar desde https://github.com/oschwartz10612/poppler-windows/releases/
     - Pregunta al usuario si desea que intente instalar automáticamente (solo en Linux/macOS con permisos elevados disponibles).
     - Si el usuario consiente, ejecuta el comando de instalación y reintenta.
     - Si la instalación falla o el usuario rechaza, continúa sin análisis de PDF pero informa de qué comprobaciones se omitirán.

1. **Detecta ficheros y carga reglas**: 
   - Si `--tex` no se proporciona, busca `tfg.tex` en la raíz del repo. Si no existe, avisa.
   - Si `--pdf` no se proporciona, busca `tfg.pdf` en la raíz. Si no existe, omite comprobaciones de PDF.
   - Si `--checklist` no se proporciona, usa `.github/skills/doc-review/REGLAS.md`.
   - Lee el fichero de reglas. Extrae cada regla con identificador corto entre corchetes (formato: `[rule_id] descripción`). Crea una lista de (rule_id, descripción_completa).

2. **Extrae texto del .tex**: Lee el contenido del fichero `.tex` detectado y todos los ficheros `.tex` incluidos con `\input` o `\include`. Extrae el texto completo para análisis (no uses PDF para contenido textual).

3. **Clasifica reglas por tipo de comprobación**:
   - Analiza cada regla según su descripción:
     - **Reglas de contenido**: análisis de ortografía, estilo, palabras prohibidas, acrónimos, referencias a figuras, etc. Se comprueban sobre el texto del `.tex`.
     - **Reglas de layout/PDF**: análisis de número de páginas, espacios entre elementos, desbordamientos de margen. Se comprueban sobre el PDF (si se proporciona y `pdftotext` está disponible).
   - Si NO se proporciona `--pdf` o `pdftotext` no está disponible, omite las reglas que requieran análisis de PDF.

4. **Escanea cada regla**: Para cada (rule_id, descripción), busca incidencias en el `.tex` (o PDF, según el tipo y disponibilidad). Registra para cada incidencia: fichero, número de línea, fragmento exacto y sugerencia contextualizada.

5. **Genera sugerencias**: Para cada incidencia detectada, genera una sugerencia específica y contextualizada:
   - La sugerencia debe adaptarse al fragmento concreto, no ser genérica.
   - **Para violaciones de términos coloquiales o jerga informal** (p.ej. `[terminos_informaticos_coloquiales]`): sugiere la expresión técnica académica correcta, NO otro término coloquial o informal. Por ejemplo, no sugerir "contenerizando con Docker" como sustituto de "dockerizando"; en su lugar, sugerir la forma técnica y formal: "ejecutando en contenedores Docker".
   - **Para violaciones numéricas** (p.ej. número de páginas fuera de rango): indica el valor actual medido, el límite permitido y cuánto se excede o falta. Ejemplo: "El documento tiene 65 páginas; el máximo permitido es 60. Excede el límite en 5 páginas."
   - Si la sugerencia aplicable es idéntica para todas las incidencias de una regla (no varía según el fragmento), indícala una única vez en el encabezado de la sección de esa regla, no para cada incidencia individual.

6. **Genera el informe**: Escribe el resultado en `REVISION.md` en la raíz del repositorio con el formato especificado a continuación.

## Formato de salida (REVISION.md)

```markdown
# Revisión del documento

_Generado automáticamente. Fecha: [fecha actual]_

## RESUMEN

| Regla | Incidencias |
|-------|-------------|
| rule_id_1 | N |
| rule_id_2 | M |

## DETALLE

### [rule_id_1] Descripción completa de la regla

> **Sugerencia general**: [Solo si la sugerencia es igual para todas las incidencias de esta regla]

1. [fichero.tex (L número)](./ruta/relativa/fichero.tex#Lnúmero)
   - Violación: `"descripción exacta de la violación"`
   - Fragmento: `"fragmento exacto"`
   - Sugerencia: [Solo si difiere de la sugerencia general]

2. [fichero.tex (L número)](./ruta/relativa/fichero.tex#Lnúmero)
   - Violación: `"descripción exacta de la violación"`
   - Fragmento: `"fragmento exacto"`
   - Sugerencia: [Solo si difiere de la sugerencia general]

### [rule_id_2] Descripción completa de la regla
...
```

## Notas importantes

- **Fichero de salida**: escribe siempre el resultado en `REVISION.md` en la raíz del repositorio. Si ya existe, sobreescríbelo.
- **Menciona lo más importante del proceso**: No saques en el chat muchas explicaciones de bajo nivel del análisis que vas haciendo para no alcanzar el límite máximo antes de generar al fichero `REVISION.md`.
- **Exhaustividad obligatoria**: debes registrar y escribir en `REVISION.md` TODAS las incidencias encontradas sin excepción. No puedes dejar de escanear una regla porque ya hayas encontrado muchas violaciones. No hay límite de incidencias por regla ni en total.
- **Escribe el fichero de una sola operación** al final del análisis completo, no antes. Termina de analizar todos los ficheros y todas las reglas antes de generar el fichero de salida.
- El texto debe extraerse del `.tex`, no del PDF (pdftotext pierde formato y añade guiones).
- Lee todos los ficheros incluidos con `\input` o `\include` desde el `.tex` principal.
- Si una regla no tiene incidencias, NO la incluyas en el detalle.
- Cita el fragmento exacto donde está la violación.
- **Enlaces a ficheros**: usa siempre la ruta relativa con número de línea en formato `[fichero.tex (L número)](./ruta/fichero.tex#Lnúmero)` para que, incluso si se copia y pega sin enlaces, se mantenga visible la referencia al fichero y línea. El enlace es clicable en la previsualización de VS Code y GitHub.
- **Sugerencia general vs. específica**: si la sugerencia es la misma para todas las incidencias de una regla, ponla una sola vez en el encabezado de la sección (`> **Sugerencia general**: ...`) y omítela en cada incidencia individual.
- **Términos coloquiales**: al sugerir alternativas a términos informales, usa siempre la expresión técnica y académica correcta, nunca otro coloquialismo.
- **Violaciones numéricas**: incluye siempre el valor actual, el límite y la diferencia.
- **Gestión de herramientas**: Si `pdftotext` no está disponible, informa al usuario con instrucciones claras de instalación según su SO e intenta instalar automáticamente si es posible. Las comprobaciones de PDF se omitirán hasta que se instale.
