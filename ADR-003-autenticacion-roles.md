# ADR-003: Autenticación con contraseñas cifradas y control de acceso por roles

- **Estado:** Aceptada
- **Fecha:** 2026-10

## Contexto
El sistema maneja información sensible (notas, datos personales). Cada usuario solo debe ver lo que su rol permite (RNF-02) y las contraseñas deben protegerse (RNF-01).

## Decisión
- Contraseñas almacenadas con **hash seguro con sal** (por ejemplo, bcrypt), nunca en texto plano.
- **Control de acceso por roles (RBAC)** validado en el servidor: estudiante, docente, administrativo y administrador.
- Sesión con **cierre automático a los 15 minutos de inactividad**.
- **Bloqueo temporal tras 5 intentos fallidos**.
- Un estudiante solo consulta registros asociados a su propio identificador.

## Alternativas consideradas
- Validar permisos solo en la interfaz: insegura.
- Inicio de sesión externo (SSO institucional): válido a futuro, pero fuera del alcance inicial.

## Consecuencias
- (+) Cumple seguridad y confidencialidad (HU-01, HU-09, HU-12).
- (+) Fácil de ampliar con nuevos roles.
- (−) Requiere pruebas de permisos en cada endpoint.
