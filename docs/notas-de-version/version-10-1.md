# Versión 10.1

Sebastian HR 10.1 mejora la gestión de fichajes, nóminas y ausencias, y amplía las opciones de la WebAPI. También incorpora notificaciones push y ajustes en la plataforma, junto con correcciones en los cálculos y las tareas diarias.

## Otras novedades

### Plataforma y comunicación

- **Notificaciones push:** la aplicación incorpora notificaciones push con las personalizaciones necesarias. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Juegos de temporada:** la página de mantenimiento ofrece juegos estacionales en el idioma del usuario y permite configurar sus temporadas.
- **Noticias:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.

### Nóminas y fichajes

- **Fechas de nómina:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Resumen mensual:** identifica los días en que la salida se generó automáticamente.

### Acceso y puntos de fichaje

- **Acceso con QR:** el inicio de sesión mediante códigos QR de empleados es más seguro y ya no depende de terminales Kapri. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/terminales-kapri.es.md)
- **Usuarios de puntos de acceso:** la WebAPI permite gestionar usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### Ausencias y teletrabajo

- **Documentos de ausencias:** la WebAPI permite adjuntar documentos a las ausencias y consultar parte de su configuración. [Más información](../integraciones/web-api.es.md)
- **Reglas de teletrabajo:** la WebAPI permite consultar el cumplimiento mensual por empleado. [Más información](../integraciones/web-api.es.md)
- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y se aplican únicamente a los empleados seleccionados que pueden ver.

### WebAPI: consultas

- **Opciones de aplicaciones:** la WebAPI permite consultar las opciones disponibles para una aplicación. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)

### WebAPI: gestión de contenidos

- **Imágenes:** puedes añadir imágenes al crear o actualizar noticias y sugerencias mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** la WebAPI delega en el servidor la cancelación de la inserción. [Más información](../integraciones/web-api.es.md)

### Opciones retiradas

- **Recalcular precios:** se retira el botón porque la acción ya no estaba disponible.
- **Pantallas y vistas:** se eliminan las que ya no se utilizan.
- **Modificación masiva de horas:** se retira el botón del balance.

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** vuelven a funcionar la asignación y validación de solicitudes, la gestión masiva y la aprobación de cambios personales y de fichajes.
    - **Ausencias, vacaciones y documentos:** se corrigen la aprobación de solicitudes, el borrado de adjuntos, los días pasados, las compensaciones y el cálculo del derecho anual.
    - **Empleados y contratos:** se corrigen la fecha de fin del contrato, la visibilidad de empleados y la prioridad entre contratos.
    - **Fichajes e importación:** vuelven a funcionar los avisos, las restricciones de acceso, el cálculo de horas nocturnas, la asignación de turnos y las cargas e importaciones.
    - **Jornadas y planificación:** se corrigen los cálculos de incidencias, horas extra, bolsas y balances, así como la validación de jornadas y la aplicación de turnos.
    - **Nóminas:** se corrigen la limpieza de datos, los balances, los embargos, los finiquitos, las pagas extra, los suplementos y el cálculo de precios.
    - **Informes:** se corrigen la selección del mes, las semanas ISO de fin de año y la validación de NIE.
    - **Plataforma y despliegue:** se corrigen los errores de actualización, traducción, periodos de días y coordenadas.
    - **Integraciones y WebAPI:** se corrigen la gestión de comillas, la exposición de datos y las consultas de vacaciones y cumplimiento de ubicación.

## Obsoleto

- **Recalcular precios:** se retira el botón porque la acción ya no estaba disponible.
- **Pantallas y vistas:** se eliminan las que ya no se utilizan.
- **Modificación masiva de horas:** se retira el botón del balance.
