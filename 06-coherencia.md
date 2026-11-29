# 6. Coherencia entre requisitos, diagramas, arquitectura y decisiones

| Requisito / historia | Diagrama UML | Componente C4 | ADR |
|---|---|---|---|
| RF-01 / HU-01 Inicio de sesión | Casos de uso, secuencia de login | Autenticación y roles | ADR-003 |
| RF-02, RF-03, RF-14 / HU-02, HU-03 | Casos de uso, clases (Estudiante) | Estudiantes y docentes | ADR-002, ADR-004 |
| RF-04 / HU-04 | Clases (Docente) | Estudiantes y docentes | ADR-002 |
| RF-05, RF-06 / HU-05, HU-06 | Clases (Curso, Grupo, Periodo) | Cursos y grupos | ADR-002, ADR-004 |
| RF-07 / HU-07 Matrícula | Secuencia de matrícula | Matrícula | ADR-002 (transacción) |
| RF-08, RF-09 / HU-08, HU-09 | Clases (Calificación) | Calificaciones y asistencia | ADR-002, ADR-003 |
| RF-10, RF-11 / HU-10 | Clases (Asistencia) | Calificaciones y asistencia | ADR-003 |
| RF-12 / HU-11 Reportes | Casos de uso | Reportes | ADR-002 |
| RF-13 / HU-12 Usuarios y roles | Clases (Usuario, Rol) | Usuarios | ADR-003 |

| Requisito no funcional | Cómo se atiende en la arquitectura | ADR |
|---|---|---|
| RNF-01 Seguridad, RNF-02 Confidencialidad | Hash de contraseñas, RBAC, expiración de sesión | ADR-003 |
| RNF-03 Usabilidad, RNF-06 Compatibilidad | Aplicación web responsive | ADR-001 |
| RNF-04 Rendimiento | Consultas indexadas en base relacional | ADR-002 |
| RNF-05 Disponibilidad | Despliegue único simple y monitoreado | ADR-004 |
| RNF-07 Respaldo y recuperación | Contenedor de respaldo diario | ADR-002 |
| RNF-08 Mantenibilidad, RNF-10 Escalabilidad | Capas y módulos por dominio | ADR-004 |
| RNF-09 Integridad de los datos | Llaves únicas y restricciones en BD | ADR-002 |
