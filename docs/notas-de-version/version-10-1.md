# Versión 10.1

Sebastian HR 10.1 amplía la gestión de documentos y de los excesos de jornada, y añade nuevas opciones para acceder a la aplicación. También mejora la WebAPI y corrige problemas en fichajes, jornadas, ausencias y nóminas.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen con un clic que han recibido y leído sus documentos, y consulta quién ha confirmado y quién tiene tareas pendientes. RR. HH. y Administración pueden filtrar y exportar el estado, y enviar avisos. Cada documento se envía para firmar o para confirmar su lectura, no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación del exceso

Activa la gestión en el convenio y revisa los excesos pendientes en una lista para asignarlos a pago, descanso, tiempo a compensar o no reconocido. La lista incluye el turno, los fichajes, el estado y el historial; también puedes configurar límites y motivos. El pago y las compensaciones se incorporan a sus balances correspondientes.

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Acceso y plataforma

- **Acceso con QR:** inicia sesión con un código más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** la aplicación incorpora notificaciones push.
- **Mantenimiento:** la página muestra juegos estacionales en el idioma del usuario y permite configurar sus temporadas.
- **Noticias:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.

### Ausencias, fichajes y nóminas

- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y solo para empleados seleccionados que estén dentro de su ámbito de visibilidad.
- **Resumen mensual:** identifica los días en que la salida se generó automáticamente.
- **Fechas sugeridas:** los nuevos ajustes de nómina y los periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### WebAPI: ausencias y teletrabajo

- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Reglas de teletrabajo:** consulta mediante la WebAPI si cada empleado cumple las reglas, por mes. [Más información](../integraciones/web-api.es.md)

### WebAPI: opciones y accesos

- **Opciones de la aplicación:** consulta mediante la WebAPI qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona mediante la WebAPI usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### WebAPI: gastos y contenidos

- **Gastos:** al crear o actualizar gastos mediante la WebAPI, se aplican las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Imágenes:** añade imágenes a noticias y sugerencias al crearlas o actualizarlas mediante la WebAPI. [Más información](../integraciones/web-api.es.md)

### WebAPI: consultas y fichajes

- **Mantenimiento:** la WebAPI devuelve una respuesta negativa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que el resumen de Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** la cancelación de una inserción queda en manos del servidor. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** las solicitudes se asignan a los validadores correctos; las aprobaciones, las gestiones masivas y los cambios de datos personales respetan los campos solicitados y los permisos.
    - **Ausencias y vacaciones:** se corrigen los permisos de cancelación, la eliminación de documentos, la aprobación con justificantes y los cálculos de vacaciones y compensaciones.
    - **Empleados y contratos:** se corrigen la edición y selección de contratos, la visibilidad de empleados y las sugerencias de nombre de usuario.
    - **Fichajes:** vuelven a funcionar correctamente el registro simultáneo, la carga e importación, la localización, los turnos nocturnos, el destajo y la asignación de jornada.
    - **Jornadas y horas:** se corrigen los cálculos de incidencias, horas extra, noche y contadores, así como la validación y liquidación de bolsas.
    - **Nóminas:** se corrigen balances, suplementos, horas extra, precios por hora, embargos, finiquitos y la generación de nóminas complementarias.
    - **Planificación:** los cambios de horario, días libres, días especiales y reglas que cruzan la medianoche respetan los turnos y descansos configurados.
    - **Gastos, importación e informes:** se respetan las reglas de gastos; se conservan los registros importados y los informes gestionan correctamente periodos y datos.
    - **Notificaciones, plataforma e instalación:** llegan a todos los destinatarios; se corrigen traducciones y vistas, y las actualizaciones ya no se detienen por errores al generar códigos QR.
    - **WebAPI e integraciones:** se corrigen consultas, recuentos, permisos para vacaciones de equipos privados y el manejo de identificadores y motivos con comillas.
