# Versión 10.1

Sebastian HR 10.1 facilita la confirmación de documentos y la gestión de los excesos de jornada. También incorpora cambios en contratos, fichajes, notificaciones y WebAPI, junto con mejoras generales de uso y correcciones.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción y lectura de sus documentos y consulta quién lo ha hecho, cuándo y quién tiene tareas pendientes. Puedes filtrar y exportar el estado, y enviar recordatorios. Cada documento se envía para firmar o para confirmar su lectura, pero no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación del exceso

Revisa los excesos de jornada pendientes y decide si se pagan, se compensan con descanso o tiempo, o no se reconocen. La lista muestra fichajes, turnos, estados e historial; además, puedes configurar límites y motivos. El pago, el descanso y el tiempo a compensar se reflejan en sus balances correspondientes.

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Empleados, contratos y acceso

- **Oficinas de contrato:** cambia la oficina asignada desde una fecha y consulta el historial de cambios. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Inicio de sesión:** accede con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.

### Jornada y nómina

- **Nuevos ajustes:** los ajustes de nómina y los periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Resumen de jornada:** el resumen mensual señala las salidas generadas automáticamente; el resumen anual de la WebAPI ofrece los mismos datos que la aplicación.
- **Inserción de fichajes:** la WebAPI deja que el servidor cancele la inserción de fichajes. [Más información](../integraciones/web-api.es.md)

### Ausencias

- **Documentos adjuntos:** añade documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Ausencias no planificadas:** las opciones de gestión solo están disponibles para gestores y se aplican a empleados seleccionados que pueden ver.

### Notificaciones y aplicación

- **Notificaciones push:** la aplicación ya puede enviar notificaciones push.
- **Mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Página de mantenimiento:** ofrece juegos estacionales en el idioma del usuario y permite configurar las temporadas.

### WebAPI: consultas y acceso

- **Teletrabajo:** consulta el cumplimiento de las reglas por empleado y mes. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Puntos de acceso:** gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crear o actualizar estos contenidos. [Más información](../integraciones/web-api.es.md)

### WebAPI: gastos y mantenimiento

- **Gastos:** al crear o actualizar gastos, la WebAPI aplica las reglas de sus formularios. [Más información](../integraciones/web-api.es.md)
- **Modo de mantenimiento:** la WebAPI devuelve una respuesta negativa mientras Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la actualización de datos solicitados, la validación masiva, la asignación de responsables y la aprobación de solicitudes.
    - **Ausencias y vacaciones:** se corrigen las cancelaciones, los documentos adjuntos, los justificantes, los cálculos de vacaciones y las compensaciones.
    - **Empleados y contratos:** se corrigen las sugerencias de usuario, las fechas de fin, la visibilidad de empleados y la prioridad entre contratos.
    - **Fichajes:** se corrigen los avisos, las restricciones, los turnos nocturnos, la carga masiva, la asignación de turnos y el registro simultáneo.
    - **Gastos, importaciones e integraciones:** se respetan las reglas de gasto, se eliminan los documentos asociados y se conservan correctamente los datos importados y recibidos.
    - **Informes:** se corrigen la selección del mes, las semanas ISO de fin de año y la validación de NIE.
    - **Jornadas y horas:** se corrigen los límites semanales, los cálculos de horas extra y nocturnas, los días de standby y los balances.
    - **Nóminas:** se corrigen los balances, las compensaciones, los embargos, los finiquitos, las horas extra y la valoración de horas y ausencias.
    - **Planificación:** se aplican los descansos elegidos y se reconocen correctamente los días libres, los días especiales y los turnos que cruzan medianoche.
    - **Plataforma y WebAPI:** se corrigen la actualización, las traducciones, las listas de días, la vista y las consultas de la WebAPI.

## Obsoleto

- **Recalcular precios:** se retira el botón, ya que la acción no está disponible.
- **Pantallas y vistas antiguas:** se eliminan las que ya no se utilizan; no se indica una alternativa.
- **Modificación masiva de horas:** se retira el botón del balance; no se indica una alternativa.
