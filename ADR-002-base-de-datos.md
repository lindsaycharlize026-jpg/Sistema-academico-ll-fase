# ADR-002: Base de datos relacional (PostgreSQL)

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto
Los datos están fuertemente relacionados (estudiante, matrícula, grupo, curso, nota) y se exigen unicidad de cédulas y códigos, y notas válidas (RNF-09). Además se requieren reportes con filtros (RF-12) y respaldos diarios (RNF-07).

## Decisión
Usar una **base de datos relacional PostgreSQL**, con llaves únicas, llaves foráneas y restricciones de rango.

## Alternativas consideradas
- Base de datos NoSQL (documentos): flexible, pero más débil para integridad referencial y reportes.
- Hojas de cálculo: es el problema actual (pérdida y duplicidad de datos).

## Consecuencias
- (+) La base de datos garantiza integridad (sin cédulas duplicadas, notas fuera de rango).
- (+) Transacciones para matrícula y cupo.
- (+) Respaldos y restauración con herramientas estándar.
- (−) Requiere diseño previo del esquema y migraciones al cambiar el modelo.
