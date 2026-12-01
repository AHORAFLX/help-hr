# Versión 10.1

Sebastian HR 10.1 amplía lo que puedes consultar con el asistente y las posibilidades de la WebAPI. También mejora las notificaciones, el acceso y la gestión diaria de ausencias y fichajes, y corrige cálculos de jornadas y nóminas.

## Lo más destacado

### Vacaciones y permisos del equipo

Consulta con el asistente las vacaciones y los permisos de las personas a tu cargo y de tu equipo. Para quienes tienes a cargo, puedes ver el motivo y el saldo; para tus compañeros, las solicitudes aceptadas y pendientes.

[Más información: gestión de vacaciones](../ausencias-y-vacaciones/gestion-de-vacaciones.es.md)

## Otras novedades

### Ausencias y control horario

- **Ausencias no planificadas:** sus procesos quedan restringidos a gestores y a los empleados seleccionados que tengan permiso para verlas.
- **Resumen mensual:** señala los días en que el fichaje de salida se generó automáticamente.

### Acceso y seguridad

- **Usuarios de puntos de acceso:** la WebAPI permite gestionarlos con permisos limitados. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/punto-de-acceso.es.md)
- **Acceso con QR:** el inicio de sesión de empleados es más seguro y ya no depende de terminales Kapri.

### Aplicación y comunicación

- **Notificaciones push:** la aplicación incorpora notificaciones push con las personalizaciones necesarias. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Noticias:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Página de mantenimiento:** ofrece temas y juegos estacionales, y permite a los administradores configurar las temporadas.

### Asistentes y cumplimiento

- **Teletrabajo:** la WebAPI permite consultar el cumplimiento de las reglas por empleado y mes. [Más información](../integraciones/web-api.es.md)
- **Fichajes pendientes:** los asistentes de IA pueden identificar quién debía fichar y no lo hizo. [Más información](../integraciones/web-api.es.md)

### WebAPI: noticias y opciones

- **Opciones de la aplicación:** la WebAPI permite consultar qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Imágenes en noticias y sugerencias:** puedes añadirlas al crear o actualizar esos contenidos mediante la WebAPI. [Más información](../integraciones/web-api.es.md)

### WebAPI: datos y fichajes

- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor cancela la operación cuando corresponde. [Más información](../integraciones/web-api.es.md)
- **Documentación:** incluye información sobre ausencias no planificadas y parámetros de MCP. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la actualización de datos, la gestión masiva, la asignación de responsables, los tipos de solicitud y la aprobación de fichajes y pasos sin validador.
    - **Ausencias y vacaciones:** vuelven a funcionar la gestión de documentos adjuntos, la aprobación con justificantes, los permisos de borrado, las compensaciones y el cálculo del derecho anual.
    - **Empleados y contratos:** se conservan las fechas de fin, se mantiene correctamente el estado del empleado y se muestran los empleados según los permisos de acceso.
    - **Fichajes:** se corrigen el redondeo, las restricciones de IP y ubicación, las horas nocturnas y extra, la asignación de turnos, los balances, las importaciones y la pérdida de registros.
    - **Jornadas y planificación:** se corrigen los límites semanales, los cálculos con varios contratos, las horas extra, los días de standby, los balances y la validación de turnos y descansos.
    - **Nóminas:** se corrigen la limpieza de datos, los balances y compensaciones, los finiquitos, las horas extra, los embargos, los suplementos y la valoración de jornadas y ausencias.
    - **Informes, gastos e importaciones:** vuelven a funcionar la eliminación de documentos asociados, las fechas ISO, la validación de NIE y los periodos de fin de año.
    - **Integraciones y plataforma:** se corrigen la lectura de identificadores y motivos con comillas, las traducciones, las listas de días y la visualización de coordenadas.
