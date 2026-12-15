# Versión 10.1

Sebastian HR 10.1 refuerza la gestión de documentos y horas extra, con nuevas opciones para confirmar lecturas, consultar resúmenes y calificar excesos de jornada. También incorpora mejoras en contratos, fichajes, notificaciones y WebAPI, además de corregir distintos cálculos y procesos.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción y lectura de sus documentos, y consulta quién lo ha hecho y quién tiene tareas pendientes. Puedes filtrar y exportar el estado, y enviar avisos para recordarlo. Cada documento se envía para firmar o para confirmar su lectura, no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de entrega](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta y descarga un PDF con el detalle diario de las horas extra, los turnos, los fichajes y su calificación, además del acumulado anual frente al tope del convenio y las firmas. Puedes generar informes para varios empleados; el resumen también admite nombres de empleados y convenios largos.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen de horas extra](../horas/MonthlyOvertimeSummary.md)

### Calificación de excesos

Revisa los excesos de jornada pendientes desde una lista y decide si se pagan, se compensan con descanso o se asignan a un contador. Configura los criterios por convenio; si quedan excesos pendientes, no se calcula la nómina. Para no reconocer uno, indica el motivo.

![Calificación de excesos](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de excesos](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación del exceso](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Contratos y nóminas

- **Cambios de oficina:** registra desde qué fecha se aplica una nueva oficina al contrato y consulta el historial; los cálculos y jornadas usan la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Fechas de nómina:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### Fichajes y control horario

- **Validaciones al fichar:** la app comprueba los permisos, la IP y la secuencia de los fichajes, y permite consultar las incidencias de los empleados. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/incidencias-en-el-dashboard.es.md)
- **Salidas automáticas:** el resumen mensual señala los días en que la salida se generó automáticamente. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/cierre-automatico-de-fichajes-pendientes.es.md)

### Acceso y ausencias

- **Acceso con QR:** inicia sesión con un código QR más seguro incluido en el correo de confirmación, sin depender de terminales Kapri. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/terminales-kapri.es.md)
- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y se aplican a los empleados seleccionados que tienen permiso para ver. [Más información](../ausencias-y-vacaciones/restricciones-de-ausencias.es.md)

### Comunicación y notificaciones

- **Notificaciones push:** la aplicación puede enviar notificaciones push a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Mensajes leídos:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Solicitudes aceptadas:** sus notificaciones abren la solicitud correspondiente en lugar del chatter.

### Herramientas y mantenimiento

- **Datos de prueba:** el asistente puede generar noticias, cursos, documentación interna y sugerencias.
- **Página de mantenimiento:** ofrece juegos estacionales en el idioma de cada usuario y permite configurar las temporadas.

### WebAPI

- **Ausencias y teletrabajo:** permite adjuntar documentos a las ausencias, consultar parte de su configuración y ver el cumplimiento mensual de las reglas de teletrabajo por empleado. [Más información](../integraciones/web-api.es.md)
- **Opciones y puntos de acceso:** permite consultar las opciones disponibles para la aplicación y gestionar usuarios de puntos de acceso con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Búsqueda y formularios:** busca clientes por fragmentos de texto sin distinguir mayúsculas ni tildes, y aplica las reglas de los formularios al crear o actualizar gastos. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** permite añadir imágenes al crearlas o actualizarlas; también informa si Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Jornadas y fichajes:** el resumen anual de jornada ofrece los mismos datos que Sebastian HR, y el servidor cancela la inserción de fichajes cuando corresponde. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** las solicitudes se asignan y validan correctamente; las acciones masivas respetan quién puede aprobarlas y los cambios de datos solo actualizan los campos solicitados.
    - **Ausencias y vacaciones:** se corrigen las cancelaciones, los justificantes, la eliminación de documentos y los cálculos de compensaciones y días de vacaciones.
    - **Empleados y contratos:** se corrigen la edición y selección de contratos, la visibilidad de empleados, los periodos contractuales y la importación de fechas desde Excel.
    - **Fichajes:** vuelven a funcionar correctamente la asignación de turnos y días, las restricciones por IP y ubicación, los fichajes nocturnos, la carga masiva y el registro simultáneo.
    - **Jornadas y planificación:** se corrigen los cálculos de turnos, incidencias, horas nocturnas y horas extra, así como los saldos, las guardias y la validación de días.
    - **Nóminas:** se corrigen los cálculos de balances, horas extra, embargos y finiquitos, además de la generación de nóminas y el tratamiento de suplementos.
    - **Gastos e importaciones:** los gastos respetan las reglas de cada tipo y, al eliminar un recibo, también se borran sus documentos; las importaciones de Excel conservan y leen correctamente los datos.
    - **Informes y avisos:** se corrigen los periodos solicitados, las semanas de fin de año, la validación de documentos y el envío de notificaciones a todos los responsables indicados.
    - **Plataforma:** se corrigen las traducciones, la visualización de textos y listas de días, y un error que podía detener la actualización.
    - **WebAPI e integraciones:** se corrigen consultas, recuentos y datos de la WebAPI, la visibilidad de vacaciones de equipos privados y la gestión de identificadores y motivos con comillas.
