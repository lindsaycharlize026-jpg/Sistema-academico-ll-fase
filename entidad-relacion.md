# 3.5 Diagrama entidad-relación (modelo de datos)

```mermaid
erDiagram
    ROL ||--o{ USUARIO : asigna
    USUARIO |o--o| ESTUDIANTE : representa
    USUARIO |o--o| DOCENTE : representa
    CURSO ||--o{ GRUPO : se_ofrece
    PERIODO ||--o{ GRUPO : contiene
    DOCENTE ||--o{ GRUPO : imparte
    ESTUDIANTE ||--o{ MATRICULA : realiza
    GRUPO ||--o{ MATRICULA : recibe
    MATRICULA ||--o| CALIFICACION : obtiene
    MATRICULA ||--o{ ASISTENCIA : registra

    ROL {
        int id PK
        string nombre
    }
    USUARIO {
        int id PK
        string nombre_usuario UK
        string contrasena_hash
        bool activo
        int rol_id FK
    }
    ESTUDIANTE {
        int id PK
        string cedula UK
        string nombre
        string correo
        string carrera
    }
    DOCENTE {
        int id PK
        string cedula UK
        string nombre
        string area
    }
    CURSO {
        int id PK
        string codigo UK
        string nombre
        int creditos
        int cupo
        bool activo
    }
    PERIODO {
        int id PK
        string nombre
        date inicio
        date fin
    }
    GRUPO {
        int id PK
        int curso_id FK
        int periodo_id FK
        int docente_id FK
    }
    MATRICULA {
        int id PK
        int estudiante_id FK
        int grupo_id FK
        date fecha
    }
    CALIFICACION {
        int id PK
        int matricula_id FK
        decimal nota
        date fecha
    }
    ASISTENCIA {
        int id PK
        int matricula_id FK
        date fecha
        string estado
    }
```
