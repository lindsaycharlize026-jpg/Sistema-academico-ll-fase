# 4.1 C4 - Nivel 1: Contexto del sistema

Muestra el sistema académico, sus usuarios y los sistemas externos con los que interactúa.

```mermaid
C4Context
    title Contexto del Sistema Académico

    Person(est, "Estudiante", "Matricula cursos y consulta notas e historial")
    Person(doc, "Docente", "Ingresa notas, ve listas y registra asistencia")
    Person(adm, "Personal administrativo", "Gestiona estudiantes, docentes, cursos y reportes")
    Person(sadm, "Administrador del sistema", "Crea usuarios y asigna roles")

    System(sis, "Sistema Académico", "Gestiona estudiantes, cursos, docentes, matrícula, notas y asistencia")

    System_Ext(corr, "Servicio de correo", "Envío de notificaciones (opcional)")

    Rel(est, sis, "Usa", "HTTPS")
    Rel(doc, sis, "Usa", "HTTPS")
    Rel(adm, sis, "Usa", "HTTPS")
    Rel(sadm, sis, "Administra", "HTTPS")
    Rel(sis, corr, "Envía correos", "SMTP")
```

| Elemento | Descripción |
|---|---|
| Estudiante, Docente, Personal administrativo, Administrador | Los cuatro actores identificados en las historias de usuario |
| Sistema Académico | Sistema que se documenta |
| Servicio de correo | Sistema externo opcional para avisos |
