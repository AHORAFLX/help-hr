# Versión 10.1

Sebastian HR 10.1 mejora la gestión de documentos y amplía el acceso desde la aplicación y la WebAPI. También incluye ajustes en nóminas, ausencias y mantenimiento, además de correcciones en fichajes, jornadas y otros procesos.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen con un clic que han recibido y leído sus documentos, y consulta quién lo ha hecho y quién tiene tareas pendientes. Puedes filtrar y exportar el estado, y enviar recordatorios. Cada documento se destina a firma o a confirmación de lectura, no a ambas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

## Otras novedades

### Acceso y notificaciones

- **Acceso con QR:** inicia sesión con un código más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** recibe notificaciones push en la aplicación.
- **Mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.

### Nóminas y fichajes

- **Fechas propuestas:** los nuevos ajustes de nómina y de periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Resumen mensual:** identifica los días en que la salida se generó automáticamente.

### Ausencias y gastos

- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y solo para los empleados seleccionados que pueden ver.
- **Gastos:** la WebAPI aplica las reglas de los formularios al crear y actualizar gastos. [Más información](../integraciones/web-api.es.md)

### Mantenimiento de la aplicación

- **Juegos estacionales:** la página de mantenimiento muestra juegos en el idioma del usuario y permite configurar sus temporadas.
- **Modo de mantenimiento:** la WebAPI devuelve una respuesta negativa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)

### Consultas mediante la WebAPI

- **Teletrabajo:** consulta el cumplimiento de las reglas por empleado y mes. [Más información](../integraciones/web-api.es.md)
- **Opciones disponibles:** consulta qué opciones están disponibles para la aplicación. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)

### Usuarios y contenido en la WebAPI

- **Puntos de acceso:** gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crear o actualizar estos contenidos. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor se encarga de cancelar la inserción. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación y validación de solicitudes, la gestión masiva, los cambios de datos personales y las modificaciones de fichajes.
    - **Ausencias:** vuelven a funcionar correctamente los documentos adjuntos, los justificantes, el cálculo de vacaciones y las compensaciones de la bolsa de horas.
    - **Empleados y contratos:** se corrigen las sugerencias de usuario, la visibilidad de empleados, la elección de contrato y la conservación de sus fechas.
    - **Fichajes:** se corrigen el control por IP y ubicación, los avisos, los fichajes simultáneos y masivos, y el cálculo de horas nocturnas y turnos.
    - **Jornadas y horas extra:** se corrigen los cálculos de jornada, límites, descansos, bolsas y balances, así como la validación y el estado de las solicitudes.
    - **Nóminas:** se corrigen los cálculos de balances, embargos, finiquitos, pagas extra, suplementos y precios de hora, y se conservan los datos al limpiar nóminas.
    - **Planificación:** se corrigen la aplicación de descansos, los días libres y especiales, y las reglas de turno que cruzan la medianoche o cambian con el idioma.
    - **Gastos e importaciones:** se aplican las reglas de los tipos de gasto, se eliminan los documentos asociados a recibos borrados y se corrigen las importaciones de Excel.
    - **Informes y plataforma:** se corrigen la selección de periodos, las semanas ISO, la validación de NIE, las traducciones y algunos errores de visualización.
    - **WebAPI e integraciones:** se corrigen consultas, permisos y recuentos, así como el acceso a datos privados y el tratamiento de identificadores y comillas.

## Obsoleto

- **Recalcular precios:** se retira este botón porque la acción ya no estaba disponible.
- **Pantallas y vistas:** se eliminan las que ya no se utilizan.
- **Modificación masiva de horas:** se retira este botón del balance.
