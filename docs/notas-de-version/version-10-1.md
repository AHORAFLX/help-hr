# Versión 10.1

Sebastian HR 10.1 añade notificaciones push, opciones estacionales en la página de mantenimiento y nuevas posibilidades para la WebAPI. También mejora la gestión de ausencias, los fichajes y la consulta de información.

## Otras novedades

### Plataforma y comunicación

- **Notificaciones push:** la aplicación incorpora notificaciones push con las personalizaciones necesarias. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Página de mantenimiento:** incluye temas y juegos estacionales, y permite a los administradores configurar las temporadas.

### Ausencias

- **Documentos de ausencia:** la WebAPI permite adjuntar documentos a las ausencias y consultar parte de su configuración. [Más información](../integraciones/web-api.es.md)
- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y se aplican a los empleados seleccionados que pueden ver. [Más información](../ausencias-y-vacaciones/restricciones-de-ausencias.es.md)

### Teletrabajo y fichajes

- **Cumplimiento del teletrabajo:** la WebAPI permite consultar el cumplimiento mensual de las reglas por empleado. [Más información](../integraciones/web-api.es.md)
- **Resumen mensual de fichajes:** identifica las salidas generadas automáticamente al finalizar la jornada.

### Opciones y accesos de la WebAPI

- **Opciones disponibles:** la WebAPI permite consultar qué opciones están disponibles para una aplicación. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** la WebAPI permite gestionar usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### Noticias y comunicación

- **Lectura de mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Imágenes en noticias y sugerencias:** la WebAPI permite añadir imágenes al crear o actualizar estos contenidos. [Más información](../integraciones/web-api.es.md)

### Consultas de la WebAPI

- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que el resumen de Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor cancela la inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación y validación de solicitudes, las aprobaciones masivas y los cambios de datos personales y fichajes. [Más información](../solicitudes-e-instancias/flujos-de-aprobacion.es.md)
    - **Ausencias:** vuelven a funcionar correctamente los documentos adjuntos, las solicitudes de varios días, las vacaciones y las compensaciones de la bolsa de horas. [Más información](../ausencias-y-vacaciones/gestion-de-vacaciones.es.md)
    - **Empleados y contratos:** se corrigen la fecha de fin del contrato, la visibilidad de empleados y la selección de contrato en caso de empate. [Más información](../empleados-y-organizacion/ambitos-de-visibilidad.es.md)
    - **Fichajes:** vuelven a funcionar la actualización de pantalla, las restricciones de acceso, los turnos nocturnos, la ubicación y la gestión de registros. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/casos-de-uso-de-fichajes.es.md)
    - **Jornadas y horas:** se corrigen los cálculos de turnos, horas nocturnas y extra, bolsas, contadores, saldos y validaciones. [Más información](../horas/gestion-de-tiempo-extra.es.md)
    - **Nóminas:** se corrigen los balances, las compensaciones, los finiquitos, las horas extra, los embargos y los suplementos. [Más información](../nominas/ajustes-de-nomina.es.md)
    - **Planificación:** vuelven a aplicarse los descansos elegidos, se reconocen los días libres y especiales, y se corrigen los horarios que cruzan la medianoche. [Más información](../turnos-y-planificacion/turnos.es.md)
    - **Informes y plataforma:** se corrigen las semanas ISO, la validación de NIE, las traducciones, las listas de días y la visualización de coordenadas. [Más información](../informes/catalogo-de-informes.es.md)
    - **Gastos e importación:** al eliminar recibos se borran sus documentos, y la importación de fichajes conserva los registros ignorados y lee bien las fechas ISO.
    - **Integraciones y WebAPI:** se corrigen identificadores y textos con comillas, y vuelven a funcionar las consultas de vacaciones y de incumplimientos de ubicación. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- Se retira el botón «Recalcular precios» de fichajes; la acción ya no está disponible y no se indica una alternativa.
- Se retira del balance el botón «Modificación masiva de horas»; no se indica una alternativa.
