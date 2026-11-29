# Sistema Académico

Expediente técnico de documentación de software (Fase II).

- **Universidad:** Universidad Florencio del Castillo
- **Curso:** Documentación de Software
- **Profesor:** Jeinner Estrada Solano
- **Integrantes:** Lindsay Salazar Alvarez, Joshua Viquez Navarro

## Descripción

Sistema para gestionar estudiantes, docentes, cursos, matrícula, calificaciones y asistencia, evitando la pérdida de información y los errores del manejo disperso de datos.

## Índice de la documentación

| # | Sección | Contenido |
|---|---------|-----------|
| 1 | [Contexto](docs/01-contexto.md) | Descripción, justificación, audiencias, objetivo |
| 2 | [Requisitos](docs/02-requisitos/) | [Funcionales](docs/02-requisitos/funcionales.md), [No funcionales](docs/02-requisitos/no-funcionales.md), [Historias de usuario](docs/02-requisitos/historias-usuario.md), [Matriz de trazabilidad](docs/02-requisitos/matriz-trazabilidad.md) |
| 3 | [Diagramas UML](docs/03-diagramas-uml/) | [Casos de uso](docs/03-diagramas-uml/casos-de-uso.md), [Clases](docs/03-diagramas-uml/clases.md), [Secuencia: matrícula](docs/03-diagramas-uml/secuencia-matricula.md), [Secuencia: inicio de sesión](docs/03-diagramas-uml/secuencia-login.md), [Entidad-relación](docs/03-diagramas-uml/entidad-relacion.md) |
| 4 | [Arquitectura C4](docs/04-arquitectura-c4/) | [Contexto](docs/04-arquitectura-c4/nivel1-contexto.md), [Contenedores](docs/04-arquitectura-c4/nivel2-contenedores.md), [Componentes](docs/04-arquitectura-c4/nivel3-componentes.md) |
| 5 | [ADR](docs/05-adr/) | Decisiones técnicas 001 a 004 |
| 6 | [Coherencia](docs/06-coherencia.md) | Relación entre requisitos, diagramas, arquitectura y ADR |

## Herramientas

Markdown, Git/GitHub, Mermaid (los diagramas se ven directamente en GitHub), UML, modelo C4 y ADR.

## Convención de commits

Mensajes cortos en español, en infinitivo o presente: `Agrega diagrama de clases`, `Corrige matriz de trazabilidad`.
