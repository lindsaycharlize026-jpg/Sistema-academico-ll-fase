# 3.2 Diagrama de clases

Modelo del dominio del sistema académico.

```mermaid
classDiagram
    class Usuario {
        +int id
        +String nombreUsuario
        +String contrasenaCifrada
        +boolean activo
        +int intentosFallidos
        +iniciarSesion()
        +cerrarSesion()
    }
    class Rol {
        +int id
        +String nombre
    }
    class Estudiante {
        +int id
        +String cedula
        +String nombre
        +String correo
        +String carrera
    }
    class Docente {
        +int id
        +String cedula
        +String nombre
        +String correo
        +String area
    }
    class Periodo {
        +int id
        +String nombre
        +Date fechaInicio
        +Date fechaFin
    }
    class Curso {
        +int id
        +String codigo
        +String nombre
        +int creditos
        +int cupo
        +boolean activo
    }
    class Grupo {
        +int id
        +int numero
    }
    class Matricula {
        +int id
        +Date fecha
    }
    class Calificacion {
        +int id
        +decimal nota
        +Date fecha
    }
    class Asistencia {
        +int id
        +Date fecha
        +String estado
    }

    Usuario "*" --> "1" Rol : tiene
    Usuario "1" --> "0..1" Estudiante : representa
    Usuario "1" --> "0..1" Docente : representa
    Curso "1" --> "*" Grupo : se ofrece en
    Periodo "1" --> "*" Grupo : contiene
    Docente "1" --> "*" Grupo : imparte
    Estudiante "1" --> "*" Matricula : realiza
    Grupo "1" --> "*" Matricula : recibe
    Matricula "1" --> "0..1" Calificacion : obtiene
    Matricula "1" --> "*" Asistencia : registra
```

**Reglas de negocio reflejadas:** cédula única (RNF-09), código de curso único (HU-05), nota entre 0 y 100 (HU-08), estado de asistencia: presente, ausente o justificado (HU-10).
