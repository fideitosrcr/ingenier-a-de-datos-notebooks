# Log de Decisiones Técnicas - W01A

## 1. Estructura de carpetas
- Decisión: data/raw, data/silver, data/gold, artifacts/, docs/.
- Motivación: Separar capas Bronze, Silver, Gold para trazabilidad y mantenibilidad.

## 2. Motor de base de datos
- Decisión: DuckDB con archivo único data/exoplanets.duckdb.
- Motivación: Embebido, sin servidor, ideal para analytics local.

## 3. Gestión de rutas en notebook
- Decisión: Notebook en raíz y rutas relativas a PROJECT_ROOT = Path.cwd().
- Motivación: Funciona sin importar desde dónde se lance Jupyter (siempre que esté en la raíz).

## 4. Control de versiones
- Decisión: .gitignore excluye .venv, *.duckdb, data/raw/*.csv.
- Motivación: Mantener repo ligero y no subir datos pesados.


### 4.2 Actualizar `docs/decisions_log.md`

Añade una entrada como esta al final del archivo (manteniendo el formato que ya tienes):

```markdown
## Decisión sobre trazabilidad del raw

- **Fecha**: (2026-02-23)
- **Decisión**: Guardar SHA-256 del CSV raw en artifacts por cada ejecución.
- **Razón**: Detectar cambios invisibles del dato (DDIA reliability/operability).
- **Alternativas**: Confiar en el nombre del archivo (rechazada), usar solo fecha de descarga (rechazada).
- **Evidencia**: raw_sha256=3c67b65ad2c3b65caddb80ddd1c400fc0d12a55f11cb623c15bdf9f7542c7b4d, n_rows=6087, n_cols=16