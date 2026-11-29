# 4.2 C4 - Nivel 2: Contenedores

```mermaid
C4Container
    title Contenedores del Sistema Académico

    Person(usr, "Usuarios", "Estudiante, docente, administrativo y administrador")

    System_Boundary(sis, "Sistema Académico") {
        Container(web, "Aplicación web", "HTML, CSS, JavaScript (responsive)", "Interfaz para computadora y celular")
        Container(api, "API del sistema", "Servidor de aplicación en capas, REST", "Lógica de negocio, autenticación y control de roles")
        ContainerDb(bd, "Base de datos", "Relacional (PostgreSQL)", "Usuarios, estudiantes, docentes, cursos, matrículas, notas, asistencia")
        Container(resp, "Respaldo diario", "Tarea programada", "Copia de seguridad de la base de datos")
    }

    System_Ext(corr, "Servicio de correo", "SMTP")

    Rel(usr, web, "Usa", "HTTPS")
    Rel(web, api, "Llama", "JSON/HTTPS")
    Rel(api, bd, "Lee y escribe", "SQL")
    Rel(resp, bd, "Respalda", "Diario")
    Rel(api, corr, "Envía avisos", "SMTP")
```

| Contenedor | Responsabilidad | Requisitos que atiende |
|---|---|---|
| Aplicación web | Interfaz clara, adaptable a celular | RNF-03, RNF-06 |
| API del sistema | Reglas de negocio, roles, sesión | RF-01 a RF-14, RNF-01, RNF-02 |
| Base de datos | Persistencia con restricciones de unicidad | RNF-09, RNF-04 |
| Respaldo diario | Copia y restauración | RNF-07 |
