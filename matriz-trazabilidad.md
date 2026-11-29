# 2.4 Matriz de trazabilidad

## Requisitos funcionales ↔ historias de usuario

| Requisito funcional | Historia de usuario | Actor | Criterios |
|---|---|---|---|
| RF-01 Inicio de sesión | HU-01 Iniciar sesión | Estudiante, docente o administrativo | 4 |
| RF-02 Registro de estudiantes | HU-02 Registrar estudiantes | Personal administrativo | 3 |
| RF-03 Actualización de datos | HU-03 Buscar y corregir datos | Personal administrativo | 3 |
| RF-04 Gestión de docentes | HU-04 Gestionar docentes | Personal administrativo | 3 |
| RF-05 Gestión de cursos | HU-05 Gestionar cursos | Personal administrativo | 3 |
| RF-06 Asignación de docentes | HU-06 Asignar docente a un curso | Personal administrativo | 3 |
| RF-07 Matrícula de cursos | HU-07 Matricular cursos | Estudiante | 3 |
| RF-08 Registro de calificaciones | HU-08 Ingresar calificaciones | Docente | 3 |
| RF-09 Consulta de calificaciones | HU-09 Consultar notas e historial | Estudiante | 3 |
| RF-10 Lista de estudiantes por curso | HU-10 Ver lista y registrar asistencia | Docente | 3 |
| RF-11 Registro de asistencia | HU-10 Ver lista y registrar asistencia | Docente | 3 |
| RF-12 Reportes académicos | HU-11 Generar reportes | Personal administrativo | 3 |
| RF-13 Gestión de usuarios y roles | HU-12 Crear usuarios y asignar roles | Administrador del sistema | 3 |
| RF-14 Búsqueda de información | HU-03 Buscar y corregir datos | Personal administrativo | 3 |

## Requisitos no funcionales ↔ historias

| Categoría | Historias donde más aplica |
|---|---|
| Seguridad | HU-01, HU-12 |
| Confidencialidad | HU-08, HU-09, HU-10, HU-12 |
| Usabilidad | HU-01, HU-07, HU-09 |
| Rendimiento | HU-03, HU-07, HU-11 |
| Disponibilidad | HU-07, HU-08 |
| Compatibilidad | HU-01, HU-07, HU-09 |
| Respaldo y recuperación | HU-02, HU-05, HU-08 |
| Mantenibilidad | Todas |
| Integridad de los datos | HU-02, HU-04, HU-05, HU-08 |
| Escalabilidad | HU-07, HU-11 |

## Requisitos ↔ diagramas, arquitectura y ADR
Consultar [06-coherencia.md](../06-coherencia.md).
