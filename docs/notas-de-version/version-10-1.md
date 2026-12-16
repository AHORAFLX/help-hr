# Versión 10.1

Sebastian HR 10.1 incorpora nuevas opciones para gestionar documentos, horas extra y excesos de jornada. También amplía la WebAPI y mejora el control horario, las ausencias y la gestión de contratos.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción o lectura de sus documentos y consulta quién ha respondido y quién tiene confirmaciones pendientes. Puedes filtrar y exportar el estado, y enviar recordatorios. Cada documento se envía para firmar o para confirmar su lectura, pero no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de entrega](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta el detalle diario de las horas extra, incluidos turnos, fichajes, tiempo real y calificación, y descarga el resumen mensual en PDF. El informe muestra el acumulado anual frente al tope del convenio e incluye firmas; RR. HH. y los responsables también pueden generarlo para varios empleados.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen de horas extra](../horas/MonthlyOvertimeSummary.md)

### Calificación de excesos de jornada

Revisa y califica los excesos de jornada pendientes desde una lista, con criterios y destinos configurables por convenio. Puedes repartirlos entre pago, descanso o tiempo para compensar; si queda algún exceso pendiente, no se calcula la nómina. Para no reconocer uno, indica el motivo.

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación del exceso](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Ausencias y contratos

- **Cómputo de permisos:** elige para cada tipo si se cuentan los fines de semana y festivos.
- **Cambios de oficina:** registra en el contrato los cambios con su fecha de entrada en vigor y consulta el historial; los cálculos se ajustan a la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Ausencias no planificadas:** solo los gestores pueden registrarlas y los procesos se limitan a los empleados seleccionados que tienen permiso para ver.

### Fichajes y jornada

- **Validación de fichajes:** la app comprueba permisos, IP y secuencia, y permite consultar incidencias de empleados. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/restricciones-de-fichaje.es.md)
- **Resumen mensual:** identifica los días en que la hora de salida se generó automáticamente. [Más información](../horas/MonthlyOvertimeSummary.md)

### Acceso y notificaciones

- **Acceso con QR:** inicia sesión con un código más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** la aplicación ya puede enviarlas a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Avisos de solicitudes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída; las solicitudes aceptadas abren la solicitud y no el chatter.

### Plataforma y nóminas

- **Datos de prueba:** el asistente puede generar evaluaciones de desempeño y contenidos, y limita los fichajes a la hora de ejecución.
- **Fechas de nómina y turnos:** los nuevos ajustes y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Página de mantenimiento:** incorpora juegos y temas estacionales que los administradores pueden configurar.

### WebAPI: nuevas consultas y gestiones

- **Ausencias y teletrabajo:** adjunta documentos a las ausencias, consulta parte de su configuración y revisa el cumplimiento mensual de teletrabajo por empleado. [Más información](../integraciones/web-api.es.md)
- **Opciones y puntos de acceso:** consulta las opciones disponibles para la aplicación y gestiona usuarios de puntos de acceso con permisos limitados. [Más información](../integraciones/web-api.es.md)

### WebAPI: mejoras para integraciones

- **Búsqueda y gastos:** busca clientes por fragmentos de texto sin distinguir mayúsculas ni tildes, y aplica las reglas de los formularios al crear o actualizar gastos. [Más información](../integraciones/web-api.es.md)
- **Noticias e incidencias:** añade imágenes a noticias y sugerencias, consulta el cumplimiento anual de teletrabajo y recibe avisos cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Fichajes:** el servidor cancela la inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación y validación de solicitudes, la gestión masiva y la aprobación de cambios de datos y fichajes.
    - **Ausencias y vacaciones:** se corrigen las cancelaciones, los adjuntos, los justificantes, las compensaciones y el cálculo de derechos y días.
    - **Empleados, contratos e importaciones:** se corrigen los datos contractuales por fecha, la edición y visibilidad de empleados, y la lectura de fechas en Excel.
    - **Fichajes:** vuelven a funcionar correctamente la asignación de turnos, los avisos, las restricciones, las horas nocturnas y la carga y registro de fichajes.
    - **Jornadas y planificación:** se corrigen los cálculos de horas, incidencias, guardias, saldos y liquidaciones, además de la validación y las reglas de turnos.
    - **Nóminas:** se corrigen los balances, precios y suplementos, así como los cálculos de embargos, finiquitos y nóminas extra y complementarias.
    - **Gastos e informes:** se corrigen las reglas y documentos de gastos, y la generación y el contenido de varios informes.
    - **Plataforma y navegación:** se corrigen traducciones, textos y listas; también vuelven a funcionar la inicialización de contadores y las notificaciones a responsables.
    - **Despliegue e integraciones:** las actualizaciones ya no se detienen por errores al registrar el proceso de generación de QR.
    - **WebAPI:** se corrigen consultas de datos y costes, recuentos, visibilidad de vacaciones privadas y controles anuales de ubicación. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- **Recalcular precios:** se retira el botón; la acción ya no estaba disponible.
- **Pantallas y vistas:** se eliminan las que ya no se utilizan; no se indica una alternativa.
- **Modificación masiva de horas:** se retira el botón del balance; no se indica una alternativa.
