# ADR-004: Arquitectura en capas con módulos separados

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto
El equipo es pequeño y el sistema debe poder mantenerse y crecer sin rehacerse (RNF-08, RNF-10).

## Decisión
Se usará una **API REST en capas** (presentación, servicios de negocio, acceso a datos) organizada en **módulos por dominio**: autenticación, personas, cursos, matrícula, calificaciones/asistencia, reportes y usuarios. Se despliega como una sola aplicación (monolito modular).

## Alternativas consideradas
- Microservicios: complejidad innecesaria para el tamaño del proyecto.
- Código sin capas: dificulta el mantenimiento y las pruebas.

## Consecuencias
- (+) Cambios localizados sin afectar otros módulos.
- (+) Más simple de desplegar y documentar.
- (+) Si crece, los módulos pueden separarse después.
- (−) Todos los módulos escalan juntos.
