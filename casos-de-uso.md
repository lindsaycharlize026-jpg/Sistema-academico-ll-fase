# 3.1 Diagrama de casos de uso

Actores tomados de las historias de usuario: Estudiante, Docente, Personal administrativo y Administrador del sistema.

```mermaid
flowchart LR
    E([Estudiante])
    D([Docente])
    A([Personal administrativo])
    S([Administrador del sistema])

    subgraph SIS[Sistema Académico]
        UC1((Iniciar sesión))
        UC2((Matricular cursos))
        UC3((Consultar notas e historial))
        UC4((Ingresar calificaciones))
        UC5((Ver lista de estudiantes))
        UC6((Registrar asistencia))
        UC7((Registrar estudiantes))
        UC8((Buscar y corregir datos))
        UC9((Gestionar docentes))
        UC10((Gestionar cursos))
        UC11((Asignar docente a curso))
        UC12((Generar reportes))
        UC13((Crear usuarios y asignar roles))
    end

    E --- UC1
    E --- UC2
    E --- UC3
    D --- UC1
    D --- UC4
    D --- UC5
    D --- UC6
    A --- UC1
    A --- UC7
    A --- UC8
    A --- UC9
    A --- UC10
    A --- UC11
    A --- UC12
    S --- UC13
```

| Caso de uso | Actor | Historia |
|---|---|---|
| Iniciar sesión | Estudiante, docente, administrativo | HU-01 |
| Registrar estudiantes | Administrativo | HU-02 |
| Buscar y corregir datos | Administrativo | HU-03 |
| Gestionar docentes | Administrativo | HU-04 |
| Gestionar cursos | Administrativo | HU-05 |
| Asignar docente a curso | Administrativo | HU-06 |
| Matricular cursos | Estudiante | HU-07 |
| Ingresar calificaciones | Docente | HU-08 |
| Consultar notas e historial | Estudiante | HU-09 |
| Ver lista y registrar asistencia | Docente | HU-10 |
| Generar reportes | Administrativo | HU-11 |
| Crear usuarios y asignar roles | Administrador | HU-12 |
