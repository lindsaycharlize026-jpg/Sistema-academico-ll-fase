# 2.3 Historias de usuario con criterios de aceptación

## HU-01 Iniciar sesión (RF-01)
Como estudiante, docente o administrativo, quiero iniciar sesión con mi usuario y contraseña para entrar a mis opciones de forma segura.
- Con datos correctos, el sistema me lleva a mi pantalla de inicio según mi rol.
- Con datos incorrectos aparece un mensaje de error y no me deja entrar.
- Tras 5 intentos fallidos, la cuenta se bloquea temporalmente.
- Puedo cerrar sesión desde cualquier pantalla.

## HU-02 Registrar estudiantes (RF-02)
Como personal administrativo, quiero registrar a un estudiante nuevo para tener sus datos en un solo lugar.
- Los campos obligatorios están marcados y no puedo guardar si falta alguno.
- Si la cédula ya existe, el sistema avisa y no crea un duplicado.
- Al guardar aparece un mensaje de confirmación y el estudiante queda visible en el listado.

## HU-03 Buscar y corregir datos de un estudiante (RF-03, RF-14)
Como personal administrativo, quiero buscar a un estudiante y corregir sus datos para mantener la información actualizada.
- Puedo buscar por nombre o cédula y veo resultados coincidentes.
- Puedo editar los datos permitidos y guardar los cambios.
- Si no hay resultados, el sistema lo indica claramente.

## HU-04 Gestionar docentes (RF-04)
Como personal administrativo, quiero registrar y actualizar la información de los docentes para saber quién puede impartir cada curso.
- Puedo crear un docente con sus datos básicos y su área.
- Puedo modificar sus datos después de creado.
- No se permite registrar dos docentes con la misma cédula.

## HU-05 Gestionar cursos (RF-05)
Como personal administrativo, quiero crear y editar cursos para mantener actualizada la oferta académica.
- El curso se guarda con código, nombre, créditos y cupo.
- No puede haber dos cursos con el mismo código.
- Un curso desactivado no aparece para matrícula, pero conserva su historial.

## HU-06 Asignar docente a un curso (RF-06)
Como personal administrativo, quiero asignar un docente a un curso o grupo para que cada grupo tenga un encargado.
- Puedo elegir un docente registrado y un curso del período activo.
- El sistema muestra el docente asignado en el detalle del curso.
- Puedo cambiar la asignación antes de que inicie el período.

## HU-07 Matricular cursos (RF-07)
Como estudiante, quiero matricular los cursos que voy a llevar para quedar inscrito en el período.
- Solo veo cursos activos y con cupo disponible.
- Si ya estoy matriculado en ese curso, el sistema no me deja repetirlo.
- Al confirmar, el curso aparece en mi lista de matrícula y el cupo baja en uno.

## HU-08 Ingresar calificaciones (RF-08)
Como docente, quiero ingresar las calificaciones de mis estudiantes para que queden registradas oficialmente.
- Solo puedo ver e ingresar notas de los cursos que tengo asignados.
- Solo se aceptan notas dentro del rango válido (de 0 a 100).
- Puedo corregir una nota y el cambio queda guardado con fecha.

## HU-09 Consultar notas e historial (RF-09)
Como estudiante, quiero consultar mis notas y mi historial para saber cómo voy en mis cursos.
- Veo únicamente mis propias calificaciones.
- Las notas aparecen organizadas por curso y por período.
- Puedo ver el promedio o estado final de cada curso cuando esté disponible.

## HU-10 Ver lista de estudiantes y registrar asistencia (RF-10, RF-11)
Como docente, quiero ver la lista de mis estudiantes y registrar la asistencia para llevar control de mis grupos.
- Veo la lista actualizada de matriculados en cada curso mío.
- Puedo marcar presente, ausente o justificado por lección.
- Puedo consultar la asistencia de fechas anteriores.

## HU-11 Generar reportes (RF-12)
Como personal administrativo, quiero generar reportes de matrícula y notas para tomar decisiones y entregar información cuando la piden.
- Puedo filtrar por período, carrera o curso.
- El reporte se puede descargar (PDF o Excel).
- Los datos del reporte coinciden con los del sistema.

## HU-12 Crear usuarios y asignar roles (RF-13)
Como administrador del sistema, quiero crear usuarios y asignarles un rol para que cada persona acceda solo a lo que le corresponde.
- Puedo crear un usuario y escoger su rol (estudiante, docente o administrativo).
- Puedo desactivar una cuenta sin borrar su información.
- Un usuario desactivado ya no puede iniciar sesión.
