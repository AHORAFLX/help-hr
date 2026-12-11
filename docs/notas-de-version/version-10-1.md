# Versión 10.1

Sebastian HR 10.1 incorpora nuevas formas de confirmar documentos y gestionar los excesos de jornada. También añade opciones para contratos, fichajes y la WebAPI, y mejora la planificación, las nóminas y la experiencia de uso.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen que han recibido y leído sus documentos personales, y consulta quién lo ha hecho y cuándo. Pueden confirmar con un clic y ver sus pendientes; RR. HH. y Administración pueden filtrar y exportar el estado, y enviar avisos. Cada documento se envía para firmar o confirmar su lectura, no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de entrega](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación del exceso de jornada

Consulta y califica los excesos de jornada desde una lista, con los criterios que configures en el convenio. Puedes repartir cada exceso entre pago, descanso o tiempo a compensar; los pagos pasan al balance y a la nómina, y los descansos a la bolsa de horas. La nómina no se calcula mientras queden excesos pendientes.

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación del exceso](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Contratos y nóminas

- **Cambios de oficina:** registra desde qué fecha cambia la oficina de un contrato y consulta el historial; los cálculos y jornadas se ajustan a la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Fechas propuestas:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### Fichajes y ausencias

- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones y solo sobre los empleados seleccionados que pueden ver.
- **Validaciones al fichar:** la app comprueba permisos, dirección IP y secuencia de fichajes, y ofrece vistas de incidencias de los empleados.
- **Cierres automáticos:** el resumen mensual señala los días en que se ha generado automáticamente una salida. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/cierre-automatico-de-fichajes-pendientes.es.md)

### Plataforma y notificaciones

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** la aplicación incorpora notificaciones push.
- **Juegos estacionales:** la página de mantenimiento muestra juegos en el idioma del usuario y permite configurar sus temporadas.
- **Mensajes leídos:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.

### WebAPI: empleados y configuración

- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta el cumplimiento mensual de las reglas por empleado. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### WebAPI: búsquedas y formularios

- **Búsqueda de clientes:** busca por fragmentos de texto, sin distinguir mayúsculas ni tildes. [Más información](../integraciones/web-api.es.md)
- **Gastos:** al crear o actualizar gastos, se aplican las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Imágenes:** añade imágenes al crear o actualizar noticias y sugerencias. [Más información](../integraciones/web-api.es.md)

### WebAPI: datos y estado

- **Mantenimiento:** la WebAPI indica cuándo Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor cancela la inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación de solicitudes, las validaciones masivas y automáticas, los cambios de datos personales y las aprobaciones de fichajes y solicitudes genéricas.
    - **Ausencias y vacaciones:** vuelven a funcionar correctamente las cancelaciones, los justificantes, la eliminación de documentos, las compensaciones y los cálculos de días y derechos.
    - **Empleados y contratos:** se corrigen los datos contractuales por fecha, las fechas de fin, la visibilidad, los criterios de desempate y las importaciones desde Excel.
    - **Fichajes:** se corrigen la edición y asignación de fichajes, los controles de IP y localización, los turnos nocturnos, las cargas masivas y los fichajes simultáneos.
    - **Jornadas y horas extra:** se corrigen el recálculo, los límites semanales, las horas nocturnas, los excesos, los balances y las liquidaciones de bolsas.
    - **Planificación:** vuelven a aplicarse los descansos elegidos y se reconocen correctamente los días libres, los días especiales y los turnos que cruzan la medianoche.
    - **Nóminas:** se corrigen los balances, las horas extra, las ausencias, los suplementos, los precios por hora, los embargos, los finiquitos y la generación de nóminas.
    - **Gastos e informes:** se respetan las reglas de los gastos y sus justificantes; se corrigen la selección del mes, las semanas ISO y la validación de NIE.
    - **Plataforma y notificaciones:** se corrigen las actualizaciones, la entrega de avisos, las traducciones, las listas de días y algunos errores de visualización.
    - **Integraciones y WebAPI:** se corrigen el tratamiento de identificadores y comillas, los recuentos de datos y las consultas de costes y cumplimiento.

## Obsoleto

- Se retira el botón «Recalcular precios» de fichajes; no hay una alternativa indicada.
- Se eliminan las pantallas y vistas que ya no se utilizan.
- Se retira del balance el botón «Modificación masiva de horas»; no hay una alternativa indicada.
