# ADR-001: Aplicación web responsive como tipo de cliente

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto
Los usuarios (estudiantes, docentes y personal administrativo) usan computadora y celular, con distintos navegadores. Se busca evitar instalaciones (RNF-06, RNF-03).

## Decisión
Se desarrollará una **aplicación web responsive**, accesible desde Chrome, Edge y Firefox, en lugar de una aplicación móvil nativa o de escritorio.

## Alternativas consideradas
- App móvil nativa: mayor costo y mantenimiento por plataforma.
- App de escritorio: obliga a instalar y actualizar en cada equipo.

## Consecuencias
- (+) Sin instalación, una sola base de código, actualización centralizada.
- (+) Cumple compatibilidad en computadora y celular.
- (−) Requiere conexión a internet y no aprovecha funciones nativas del dispositivo.
