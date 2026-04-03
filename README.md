# doc-review Skill

Skill reutilizable para revisar documentos LaTeX contra un conjunto configurable de reglas. Genera informes detallados con incidencias, ubicaciones exactas y sugerencias de corrección contextualizadas.

## Características

- ✅ Revisión automatizada de documentos LaTeX (`.tex`)
- ✅ Análisis de PDF (número de páginas, espacios, márgenes) *opcional*
- ✅ Conjunto extensible de reglas con identificadores cortos
- ✅ Informe estructurado: resumen + detalle de incidencias
- ✅ Sugerencias contextualizadas y específicas para cada violación
- ✅ Gestión automática de herramientas (`pdftotext`)

## Instalación

### Paso 1: Clonar este repositorio

```bash
# En la carpeta de tus proyectos
git clone https://github.com/codeurjc/doc-review.git
```

### Paso 2: Activar al skill

#### Opción 1: Copiar archivos a la carpeta .github del proyecto del documento LaTex

```bash
cp -r doc-review/.github/* .github/
```

#### Opción 2: Abrir el documento y la skill a la vez en un workspace de VSCode

En VSCode, con el proyecto del documento LaTex abierto, ejecutar:

`File > Add folder to workspace` y seleccionar la carpeta del skill.

## Requisitos

- **VS Code** con GitHub Copilot habilitado
- **Python 3.7+** (para análisis de PDF)
- **pdftotext** (se instala automáticamente si falta, o manualmente: `pip install pdftotext`)

### Instalación manual de pdftotext por sistema:

- **Linux (Ubuntu/Debian)**: `sudo apt-get install poppler-utils`
- **Linux (Fedora/RHEL)**: `sudo dnf install poppler-utils`
- **macOS**: `brew install poppler`
- **Windows**: Descargar desde [https://github.com/oschwartz10612/poppler-windows/releases/](https://github.com/oschwartz10612/poppler-windows/releases/)

## Uso

### Uso básico

En VS Code, abre el chat de Copilot y usa:

```
/review-document
```

O proporciona rutas explícitas:

```
/review-document --tex tfg.tex --pdf tfg.pdf
```

### Parámetros

| Parámetro | Descripción | Obligatorio | Defecto |
|-----------|-------------|------------|---------|
| `--tex` | Ruta al fichero LaTeX principal | No | `tfg.tex` |
| `--pdf` | Ruta al PDF generado (para verificar layout) | No | `tfg.pdf` (si existe) |
| `--checklist` | Fichero de reglas personalizado | No | `.github/skills/doc-review/REGLAS.md` |

### Ejemplo completo

```
/review-document --tex ./fuentes/tesis.tex --pdf ./output/tesis.pdf --checklist ./reglas-personalizadas.md
```

### Salida

El resultado se escribe automáticamente en `REVISION.md` en la raíz de tu repositorio:

```markdown
# Revisión del documento

## RESUMEN
| Regla | Incidencias |
|-------|-------------|
| sin_erratas | 5 |
| acrónimos_definidos | 2 |

## DETALLE
### [sin_erratas] El documento no debe contener erratas...
1. [tfg.tex (L 42)](./tfg.tex#L42)
   - Violación: `"typo encontrado"`
   - Fragmento: `"contiente"`
   - Sugerencia: Cambiar `"contiente"` por `"contiene"`
```

## Extensión: Añadir reglas propias

### 1. Editar `REGLAS.md`

Localiza [`.github/skills/doc-review/REGLAS.md`](.github/skills/doc-review/REGLAS.md) y añade nuevas reglas siguiendo el formato:

```markdown
## [rule_id] Descripción completa de la regla

Detalles opcionales sobre qué se valida y cómo interpretarlo.

**Tipo**: contenido | layout  
**Ámbito**: .tex | pdf
```

### 2. Formato de identificadores

Los identificadores deben:
- Estar entre corchetes: `[mi_regla]`
- Usar snake_case: `[terminos_coloquiales]`
- Ser únicos en el fichero

### 3. Tipos de reglas

- **contenido**: Analiza el texto del `.tex` (ortografía, estilo, palabras prohibidas, acrónimos, etc.)
- **layout**: Analiza el PDF (número de páginas, espacios, márgenes)

### Ejemplos de reglas personalizadas

```markdown
## [url_sin_hipervinculos] Las URLs deben ser hipervínculos

Detecta URLs en formato texto plano que deberían estar enlazadas.

**Tipo**: contenido  
**Ámbito**: texto .tex
```

```markdown
## [capitulos_minusculos] Los títulos de capítulos deben utilizar Mayúsculas

Asegura consistencia en capitalización de títulos.

**Tipo**: contenido  
**Ámbito**: comandos \chapter, \section
```

## Aspectos técnicos

### Extracción de texto

- El texto se extrae **preferentemente desde los ficheros `.tex`** (introduccion.tex, anexos.tex, etc.)
- `pdftotext` se usa **solo para comprobaciones específicas del PDF**: número de páginas, espacios entre párrafos, desbordamientos de margen
- **Razón**: `pdftotext` pierde formato (negritas, cursivas) y puede introducir guiones por cortes de línea. Por eso, las comprobaciones de contenido (ortografía, estilo, acrónimos) siempre usan el `.tex` cuando está disponible

### Parámetros opcionales

Todos los parámetros son opcionales. Si no proporcionas:
- `--tex`: busca `tfg.tex` en la raíz. Si no existe, avisa
- `--pdf`: busca `tfg.pdf` en la raíz. Si no existe, omite comprobaciones de PDF automáticamente
- `--checklist`: usa `.github/skills/doc-review/REGLAS.md`. Si no existe, avisa

### Gestión de herramientas

Si `pdftotext` no está disponible en tu sistema:

1. **Detección automática**: El agente lo detecta al inicio
2. **Información clara**: Te muestra exactamente qué herramienta falta y por qué
3. **Instalación automática** (Linux/macOS): Te ofrece instalar automáticamente si tienes permisos
4. **Comportamiento sin herramienta**: Si no se instala, el agente continúa analizando el `.tex` pero **omite**:
   - Verificación de número de páginas
   - Análisis de espacios entre párrafos
   - Detección de desbordamientos de margen
   
   Todas las comprobaciones de contenido (erratas, terminología, referencias, acrónimos, etc.) funcionan normal

## Solución de problemas

### `pdftotext` no está disponible

**Síntoma**: "La herramienta `pdftotext` no está disponible"

**Solución**: La skill intenta instalarlo automáticamente. Si falla:

```bash
# Ubuntu/Debian
sudo apt-get install poppler-utils

# macOS
brew install poppler

# Windows: Descargar desde el enlace en Requisitos
```

### No se encuentran reglas

**Síntoma**: "No se cargaron reglas"

**Solución**: Verifica que `REGLAS.md` existe en `.github/skills/doc-review/REGLAS.md` y contiene al menos una regla con formato `[rule_id]`.

### El PDF no se analiza

**Síntoma**: Solo se analizan ficheros `.tex`, no el PDF

**Posibles causas**:
- El fichero `tfg.pdf` no existe → proporciona `--pdf /ruta/correcta.pdf`
- `pdftotext` no instalado → instala (ver arriba)
- El PDF está corrupto → regenera desde el `.tex`

### Las incidencias no aparecen en REVISION.md

**Síntoma**: El fichero se crea pero está vacío

**Soluciones**:
1. Verifica que tu documento tenga violaciones reales (no siempre hay incidencias)
2. Comprueba que `REGLAS.md` contiene reglas válidas con formato `[rule_id]`
3. Intenta con un documento pequeño para verificar que funciona

## Ejemplos

Ver la carpeta [`.github/skills/doc-review/ejemplos/`](.github/skills/doc-review/ejemplos/) para:
- Documentos de prueba
- Ficheros de reglas personalizadas
- REVISION.md de ejemplo

## Referencia rápida: Estructura interna

```
.github/
├── skills/doc-review/
│   ├── SKILL.md              ← Descripción de capacidades
│   ├── REGLAS.md             ← Reglas de revisión (editable)
│   ├── COMO-REVISAR.md       ← Guía para users
│   └── ejemplos/
└── prompts/
    └── review-document.prompt.md  ← Implementación (no editar)
```

## Licencia

[MIT License](LICENSE)

## Contribuciones

Si encuentras bugs o tienes mejoras:

1. Abre un issue describiendo el problema
2. Incluye: versión de VS Code, sistema operativo, fragmento de `tfg.tex` si es relevante
3. Propón cambios vía pull request