# 4.3 C4 - Nivel 3: Componentes de la API

```mermaid
C4Component
    title Componentes de la API del Sistema Académico

    Container(web, "Aplicación web", "JavaScript", "Interfaz de usuario")
    ContainerDb(bd, "Base de datos", "PostgreSQL", "Datos académicos")

    Container_Boundary(api, "API del sistema") {
        Component(aut, "Autenticación y roles", "Servicio", "Inicio de sesión, bloqueo, expiración y permisos por rol")
        Component(est, "Estudiantes y docentes", "Servicio", "Registro, actualización y búsqueda")
        Component(cur, "Cursos y grupos", "Servicio", "Cursos, períodos y asignación de docentes")
        Component(mat, "Matrícula", "Servicio", "Matrícula con validación de cupo y duplicados")
        Component(not, "Calificaciones y asistencia", "Servicio", "Notas, historial y asistencia")
        Component(rep, "Reportes", "Servicio", "Reportes filtrados y exportación PDF/Excel")
        Component(usr, "Usuarios", "Servicio", "Crear usuarios, asignar roles, desactivar cuentas")
        Component(dat, "Acceso a datos", "Repositorios", "Consultas y transacciones")
    }

    Rel(web, aut, "Autentica", "JSON/HTTPS")
    Rel(web, est, "Usa")
    Rel(web, cur, "Usa")
    Rel(web, mat, "Usa")
    Rel(web, not, "Usa")
    Rel(web, rep, "Usa")
    Rel(web, usr, "Usa")
    Rel(aut, dat, "Usa")
    Rel(est, dat, "Usa")
    Rel(cur, dat, "Usa")
    Rel(mat, dat, "Usa")
    Rel(not, dat, "Usa")
    Rel(rep, dat, "Usa")
    Rel(usr, dat, "Usa")
    Rel(dat, bd, "SQL")
```

| Componente | Historias que cubre |
|---|---|
| Autenticación y roles | HU-01 |
| Estudiantes y docentes | HU-02, HU-03, HU-04 |
| Cursos y grupos | HU-05, HU-06 |
| Matrícula | HU-07 |
| Calificaciones y asistencia | HU-08, HU-09, HU-10 |
| Reportes | HU-11 |
| Usuarios | HU-12 |
