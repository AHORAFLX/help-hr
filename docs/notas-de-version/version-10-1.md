# Versión 10.1

Sebastian HR 10.1 facilita el seguimiento de documentos y la gestión de los excesos de jornada. También incorpora cambios en contratos, notificaciones y WebAPI, junto con correcciones en fichajes, jornadas y nóminas.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción y lectura de sus documentos, y consulta quién ha respondido y quién tiene confirmaciones pendientes. Pueden confirmar con un clic; RR. HH. y Administración también pueden filtrar y exportar el estado y enviar avisos. Cada documento se envía para firmar o para confirmar su lectura, no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de entrega](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación del exceso

Consulta y califica los excesos de jornada desde una lista, con límites y motivos configurados por convenio. Puedes repartir cada exceso entre pago, descanso y tiempo a compensar; los pendientes impiden calcular la nómina. Los responsables solo ven a las personas de su ámbito de control de acceso.

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de horas](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Empleados y acceso

- **Oficina del contrato:** registra un cambio de oficina desde la fecha que indiques y consulta el historial; los cálculos y jornadas usan la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.

### Notificaciones y plataforma

- **Notificaciones push:** recibe notificaciones push en la aplicación.
- **Página de mantenimiento:** muestra juegos de temporada en el idioma de cada usuario y permite configurar las temporadas.
- **Mensajes leídos:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.

### Fichajes y nóminas

- **Fechas propuestas:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Resumen mensual:** identifica con «A» los días en que se ha generado automáticamente una salida.

### WebAPI: ausencias y teletrabajo

- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Reglas de teletrabajo:** consulta mediante la WebAPI el cumplimiento por empleado y mes. [Más información](../integraciones/web-api.es.md)

### WebAPI: acceso y opciones

- **Opciones de la aplicación:** consulta mediante la WebAPI qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona mediante la WebAPI usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### WebAPI: operaciones e información

- **Gastos:** al crear o actualizar gastos mediante la WebAPI, se aplican las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento:** la WebAPI devuelve una respuesta negativa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Imágenes en noticias y sugerencias:** añade imágenes al crearlas o actualizarlas mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor decide si se cancela una inserción de fichajes solicitada mediante la WebAPI. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la actualización de datos solicitados, la gestión masiva, la asignación de responsables y la aprobación de solicitudes de datos personales y fichajes.
    - **Ausencias y vacaciones:** vuelven a funcionar correctamente las cancelaciones, los documentos adjuntos, los justificantes, las compensaciones y el cálculo de días de vacaciones.
    - **Empleados y contratos:** se corrigen los datos por periodo de contratos discontinuos, las fechas de fin, la visibilidad y prioridad de contratos, y las sugerencias de usuario.
    - **Despliegue y plataforma:** las actualizaciones ya no se detienen por errores al generar códigos QR; también se corrigen traducciones, listas de días y la vista de coordenadas.
    - **Fichajes:** se corrigen los cambios de fecha y turno, los avisos, las restricciones de IP y ubicación, los cálculos nocturnos, la carga masiva y la pérdida de registros.
    - **Gastos:** las líneas respetan las reglas del tipo de gasto y, al eliminar un recibo, también se borran sus documentos asociados.
    - **Informes y validación:** se corrigen la selección del mes para informes de ubicación, las semanas ISO de fin de año y la validación de NIE.
    - **Jornadas y planificación:** se corrigen los cálculos de guardias, límites semanales, turnos, horas extra y nocturnas, balances, validaciones y reglas de horario.
    - **Nóminas:** se corrigen la limpieza y los balances, los embargos y finiquitos, las nóminas extra y complementarias, los precios por hora y los suplementos condicionales.
    - **WebAPI e integraciones:** se corrigen los incrementos de costes, los recuentos, el acceso a vacaciones de equipos privados y las consultas de incumplimientos de ubicación. [Más información](../integraciones/web-api.es.md)
