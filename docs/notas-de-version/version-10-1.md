# Versión 10.1

Sebastian HR 10.1 amplía las notificaciones y las consultas disponibles mediante WebAPI, y añade opciones para personalizar la página de mantenimiento. También mejora la gestión de ausencias, los fichajes y otros procesos diarios.

## Otras novedades

### Comunicación y avisos

- **Notificaciones push:** la aplicación incorpora notificaciones push con las personalizaciones necesarias. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Noticias:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.

### Plataforma y configuración

- **Página de mantenimiento:** ofrece temas y juegos estacionales, y permite a los administradores configurar sus temporadas.
- **Opciones de aplicaciones:** la WebAPI permite consultar las opciones disponibles para una aplicación. [Más información](../integraciones/web-api.es.md)

### Consultas y datos

- **Teletrabajo:** la WebAPI permite consultar el cumplimiento mensual de las reglas por empleado. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que el resumen de Sebastian HR. [Más información](../integraciones/web-api.es.md)

### Acceso y seguridad

- **Usuarios de puntos de acceso:** la WebAPI permite gestionar usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Acceso con códigos QR:** el inicio de sesión con códigos QR de empleados es más seguro y ya no depende de terminales Kapri. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/terminales-kapri.es.md)

### Ausencias y fichajes

- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, que se aplican a los empleados seleccionados que pueden ver.
- **Resumen mensual de fichajes:** identifica las salidas generadas automáticamente al finalizar la jornada. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/cierre-automatico-de-fichajes-pendientes.es.md)

### WebAPI: noticias y fichajes

- **Imágenes:** la WebAPI admite imágenes en noticias y sugerencias. [Más información](../integraciones/web-api.es.md)
- **Cancelación de fichajes:** el servidor gestiona la cancelación de inserciones de fichajes realizadas mediante la WebAPI. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la actualización de datos personales, la validación masiva y la asignación y aprobación de solicitudes, incluidas las de fichajes.
    - **Ausencias:** vuelven a funcionar correctamente los documentos adjuntos, los justificantes, las vacaciones, las compensaciones y los derechos anuales.
    - **Empleados y contratos:** se corrigen la fecha de fin de contrato, la visibilidad de empleados y la prioridad entre contratos.
    - **Fichajes:** se corrigen la validación por IP y localización, los turnos nocturnos, la carga e importación, los cambios de jornada y los bloqueos al registrar fichajes.
    - **Jornadas y horas:** se corrigen los cálculos de horas, turnos y saldos, la validación de jornadas y el tratamiento de horas extra y bolsas.
    - **Nóminas:** se corrigen los balances, las vacaciones pendientes, las horas extra, los embargos, los suplementos y los datos conservados al limpiar nóminas.
    - **Planificación:** se corrigen los descansos elegidos, los días libres y especiales, los cambios de idioma y los horarios que cruzan la medianoche.
    - **Gastos, informes e importación:** se corrigen la eliminación de recibos, la lectura de fechas de Excel, las semanas ISO y la validación de NIE.
    - **Plataforma e integraciones:** se corrigen las traducciones, la visualización de coordenadas y periodos, y el tratamiento de identificadores y motivos con comillas.
    - **WebAPI:** se corrigen la visibilidad de vacaciones de equipos privados y la consulta del control anual de incumplimientos de ubicación en SQL Server 2016. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- Se retira el botón «Recalcular precios» de fichajes; la acción ya no está disponible y no se indica una alternativa.
- Se retira del balance el botón «Modificación masiva de horas»; no se indica una alternativa.
