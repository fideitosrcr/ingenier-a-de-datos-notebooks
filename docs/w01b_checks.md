# Checks de calidad - W01B

## Check 1: Conteo de filas y columnas
- **Query**: `SELECT COUNT(*) FROM raw_ps` y `PRAGMA table_info('raw_ps')`
- **Resultado**: 6291 filas, 10 columnas.

## Check 2: Nulos en columna `pl_name`
- **Query**: `SELECT COUNT(*) FROM raw_ps WHERE pl_name IS NULL`
- **Resultado**: 0 (no hay nulos en nombres de planeta).

## Check 3: Muestra de 10 filas
- **Query**: `SELECT pl_name, hostname, discoverymethod, disc_year FROM raw_ps LIMIT 10`
- **Resultado**:
  [('EPIC 212297394 c', 'EPIC 212297394', 'Transit', 2021),
 ('TOI-4010 b', 'TOI-4010', 'Transit', 2023),
 ('nu Oph b', 'nu Oph', 'Radial Velocity', 2012),
 ('TOI-2384 b', 'TOI-2384', 'Transit', 2024),
 ('HAT-P-28 b', 'HAT-P-28', 'Transit', 2011),
 ('TOI-7510 d', 'TOI-7510', 'Transit', 2025),
 ('TOI-1174 b', 'TOI-1174', 'Transit', 2024),
 ('HD 72659 b', 'HD 72659', 'Radial Velocity', 2002),
 ('TOI-4641 b', 'TOI-4641', 'Transit', 2023),
 ('TOI-1136 f', 'TOI-1136', 'Transit', 2022)]

## Check extra (tarea): Duplicados por `pl_name`
- **Query**: 
  ```sql
  SELECT pl_name, COUNT(*) FROM raw_ps GROUP BY pl_name HAVING COUNT(*) > 1

- Años inválidos: [(2026, 204)]