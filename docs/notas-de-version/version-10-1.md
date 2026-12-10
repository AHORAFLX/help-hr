# Versión 10.1

Sebastian HR 10.1 mejora la confirmación de documentos y la gestión de los excesos de jornada. También amplía las opciones de la WebAPI y corrige aspectos de fichajes, ausencias, jornadas y nóminas.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen con un clic que han recibido y leído sus documentos, y consulta quién lo ha hecho y cuándo. RR. HH. y Administración pueden revisar pendientes, filtrar y exportar el estado, y enviar recordatorios. Cada documento se destina a firma o a confirmación, no a ambas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación de excesos

Consulta los excesos de jornada en una lista y califica los pendientes según los criterios configurados para cada convenio. Puedes repartir el tiempo entre pago, descanso y compensación; el resultado se refleja en los balances correspondientes. La nómina no se calcula mientras queden excesos pendientes de calificar.

![Calificación de excesos](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de excesos](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Contratos y nóminas

- **Cambios de oficina:** registra en el contrato la oficina vigente desde una fecha y consulta el historial; los cálculos y jornadas se ajustan a ella. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Fechas de nómina y turnos:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### Acceso y notificaciones

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/terminales-kapri.es.md)
- **Notificaciones push:** la aplicación incorpora notificaciones push. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)

### Ausencias y fichajes

- **Ausencias no planificadas:** sus opciones quedan reservadas a los gestores y solo se aplican a los empleados seleccionados que pueden ver.
- **Resumen mensual:** identifica los días en que la salida se generó automáticamente. [Más información](../informes/informes-de-control-horario.es.md)

### Plataforma y comunicación

- **Página de mantenimiento:** ofrece juegos estacionales en el idioma del usuario y permite configurar sus temporadas.
- **Lectura de mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)

### WebAPI: ausencias y gastos

- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración. [Más información](../integraciones/web-api.es.md)
- **Reglas de gastos:** al crear o actualizar gastos, la WebAPI aplica las reglas de los formularios. [Más información](../integraciones/web-api.es.md)

### WebAPI: noticias y disponibilidad

- **Imágenes:** añade imágenes al crear o actualizar noticias y sugerencias. [Más información](../integraciones/web-api.es.md)
- **Modo de mantenimiento:** la WebAPI devuelve una respuesta negativa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)

### WebAPI: jornada y teletrabajo

- **Teletrabajo:** consulta el cumplimiento de las reglas por empleado y mes. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** devuelve los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)

### WebAPI: opciones y acceso

- **Opciones disponibles:** consulta qué opciones están disponibles para la aplicación. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor decide si se cancela la inserción. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** vuelven a actualizarse solo los datos solicitados; las solicitudes se asignan y validan correctamente, también en gestiones masivas y pasos sin validadores.
    - **Ausencias y vacaciones:** vuelven a respetarse los permisos de cancelación, los justificantes, la eliminación de documentos y los cálculos de días y compensaciones.
    - **Empleados y contratos:** se corrigen los datos por periodo de contratos discontinuos, las fechas de fin, la visibilidad y la selección del contrato aplicable.
    - **Fichajes:** vuelven a funcionar correctamente los avisos, las restricciones de IP y ubicación, los turnos nocturnos, la carga masiva y el registro simultáneo.
    - **Gastos e importaciones:** se respetan las reglas de gastos y se corrigen la eliminación de recibos y la lectura de fechas y registros en archivos Excel.
    - **Informes e integraciones:** se corrigen la selección de periodos, las semanas ISO, la validación de NIE y el uso de identificadores y motivos con comillas.
    - **Jornadas y horas:** vuelven a calcularse correctamente las guardias, los límites semanales, las horas extra y nocturnas, los balances y las liquidaciones.
    - **Notificaciones y nóminas:** se corrigen los destinatarios de avisos, los balances mensuales, los cálculos de nómina, los embargos, los finiquitos y los suplementos.
    - **Turnos y planificación:** vuelven a aplicarse los descansos elegidos, los días libres y especiales, las reglas que cruzan la medianoche y los días de la semana.
    - **Plataforma, despliegue y WebAPI:** se corrigen las traducciones, las listas de días, la vista con coordenadas, la actualización y varias consultas de la WebAPI.

## Obsoleto

- Se retira el botón «Recalcular precios» de fichajes; las notas no indican una alternativa.
- Se eliminan pantallas y vistas que ya no se utilizan; las notas no indican una alternativa.
- Se retira del balance el botón «Modificación masiva de horas»; las notas no indican una alternativa.
