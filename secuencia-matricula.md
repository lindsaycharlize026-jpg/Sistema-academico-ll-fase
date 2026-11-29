# 3.3 Diagrama de secuencia: Matricular curso (HU-07)

```mermaid
sequenceDiagram
    actor E as Estudiante
    participant UI as Interfaz web
    participant API as API del sistema
    participant S as Servicio de matrícula
    participant BD as Base de datos

    E->>UI: Abre "Matricular cursos"
    UI->>API: GET cursos disponibles
    API->>S: obtenerCursosActivosConCupo()
    S->>BD: consulta cursos activos con cupo
    BD-->>S: lista de cursos
    S-->>UI: lista de cursos
    E->>UI: Selecciona curso y confirma
    UI->>API: POST matrícula (curso)
    API->>S: matricular(estudiante, curso)
    S->>BD: ¿ya está matriculado?
    BD-->>S: respuesta
    alt Ya matriculado
        S-->>UI: Error "ya estás matriculado"
    else Sin cupo
        S-->>UI: Error "sin cupo disponible"
    else Válido
        S->>BD: guardar matrícula y reducir cupo en 1
        BD-->>S: confirmación
        S-->>UI: Matrícula exitosa
        UI-->>E: Curso en mi lista de matrícula
    end
```
