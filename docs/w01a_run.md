# Runbook de ejecución - W01A

## Objetivo
Ejecutar el notebook W01A para verificar el entorno local y generar evidencia de que DuckDB funciona correctamente.

## Prerrequisitos
- Python 3.9+ instalado.
- Entorno virtual creado y activado.

## Pasos de instalación
1. Clonar/crear proyecto en P:\ingdatos.
2. Activar entorno: `.venv\Scripts\activate.ps1`
3. Instalar dependencias: `pip install duckdb jupyter`
4. Lanzar Jupyter: `jupyter notebook`

## Ejecución
- Abrir W01A.ipynb.
- Ejecutar todas las celdas (Kernel → Restart & Run All).

## Resultados esperados
- `SELECT 42` → [(42,)]
- `SUM(x)` → [(6,)]
- Las consultas de students y submissions producen los conteos mostrados en el notebook.

## Solución de problemas
- Si el kernel falla, asegurarse de que el entorno virtual esté seleccionado.
- Si aparece `NameError: name 'null' is not defined`, es porque se pegó JSON en una celda de código – borrar esa celda.