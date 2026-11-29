# 2.2 Requisitos no funcionales

Describen cómo debe comportarse el sistema: qué tan seguro, rápido y fácil de usar debe ser.

| ID | Categoría | Descripción |
|----|-----------|-------------|
| RNF-01 | Seguridad | Las contraseñas se guardan cifradas y la sesión se cierra tras un tiempo de inactividad (por ejemplo, 15 minutos). |
| RNF-02 | Confidencialidad | Cada usuario solo ve la información que su rol permite. Un estudiante nunca ve datos de otro. |
| RNF-03 | Usabilidad | Un usuario nuevo puede hacer tareas básicas (consultar notas, matricular) sin capacitación larga; mensajes de error comprensibles. |
| RNF-04 | Rendimiento | Las consultas normales responden en menos de 3 segundos con la carga habitual. |
| RNF-05 | Disponibilidad | Disponible al menos el 95 % del tiempo, con mayor estabilidad en períodos de matrícula y entrega de notas. |
| RNF-06 | Compatibilidad | Funciona en Chrome, Edge y Firefox, y se ve bien en computadora y celular. |
| RNF-07 | Respaldo y recuperación | Copia de seguridad al menos una vez al día, con posibilidad de restaurarla. |
| RNF-08 | Mantenibilidad | Sistema documentado y organizado para corregir errores o agregar funciones sin afectar lo existente. |
| RNF-09 | Integridad de los datos | Sin datos duplicados (por ejemplo, misma cédula) ni notas fuera del rango válido. |
| RNF-10 | Escalabilidad | Debe crecer en estudiantes y cursos sin tener que rehacerse. |
