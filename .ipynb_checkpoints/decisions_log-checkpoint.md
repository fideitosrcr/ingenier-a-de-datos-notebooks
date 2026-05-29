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