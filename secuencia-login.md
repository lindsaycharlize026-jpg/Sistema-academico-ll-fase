# 3.4 Diagrama de secuencia: Iniciar sesión (HU-01)

```mermaid
sequenceDiagram
    actor U as Usuario
    participant UI as Interfaz web
    participant API as API del sistema
    participant A as Servicio de autenticación
    participant BD as Base de datos

    U->>UI: Ingresa usuario y contraseña
    UI->>API: POST /login
    API->>A: autenticar(usuario, contraseña)
    A->>BD: buscar usuario
    BD-->>A: usuario (hash, rol, activo, intentos)
    alt Usuario inactivo o bloqueado
        A-->>UI: Acceso denegado
    else Contraseña incorrecta
        A->>BD: incrementar intentos fallidos
        A-->>UI: Error de credenciales (bloqueo tras 5 intentos)
    else Credenciales correctas
        A->>BD: reiniciar intentos fallidos
        A-->>API: sesión con rol
        API-->>UI: sesión iniciada
        UI-->>U: Pantalla de inicio según rol
    end
```
