# Versión 10.1

Sebastian HR 10.1 mejora el seguimiento de documentos, las horas extra y la gestión de jornadas. También amplía las opciones de acceso y de la WebAPI, y corrige incidencias en fichajes, ausencias, nóminas y planificación.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la lectura o recepción de sus documentos y consulta quién lo ha hecho y quién tiene confirmaciones pendientes. Puedes filtrar y exportar el estado, y enviar recordatorios; cada documento se destina a firmar o a confirmar su lectura, pero no a ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen de horas extra

Consulta el detalle mensual de las horas extra y descarga un PDF con turnos, fichajes, calificaciones, firmas y el acumulado anual frente al límite del convenio. RR. HH. y los responsables también pueden generar informes para varios empleados desde Fichajes o Empleados.

![Resumen de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: gestión de tiempo extra](../horas/gestion-de-tiempo-extra.es.md)

### Calificación del exceso de jornada

Gestiona desde una lista los excesos de jornada pendientes y decide si se pagan, se compensan con descanso o se asignan a un contador. Configura los criterios por convenio; si queda algún exceso pendiente, no se puede calcular la nómina hasta resolverlo o indicar el motivo para no reconocerlo.

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación del exceso](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Contratos y nóminas

- **Cambios de oficina:** registra en el contrato una oficina nueva desde la fecha que elijas; los cálculos y jornadas se ajustan a la oficina vigente. [Más información](contratos-y-convenios/cambio-de-oficina-del-contrato.es) [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Fechas de nómina:** los ajustes de nómina y los periodos de turno proponen ahora la fecha correcta.

### Administración y plataforma

- **Datos de prueba:** el asistente puede generar noticias, cursos, documentación interna y sugerencias.
- **Página de mantenimiento:** muestra juegos estacionales en el idioma de cada usuario y permite configurar las temporadas.

### Acceso y notificaciones

- **Inicio de sesión:** accede con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** la aplicación puede enviar notificaciones a los dispositivos.
- **Lectura de noticias:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Solicitudes aceptadas:** sus notificaciones abren la solicitud en lugar del chatter.

### Fichajes y jornadas

- **Validaciones de fichaje:** la aplicación comprueba permisos, IP y secuencia, y permite consultar incidencias de empleados.
- **Resumen mensual:** identifica los días en que la hora de salida se generó automáticamente.

### Ausencias y WebAPI

- **Ausencias no planificadas:** sus opciones son solo para gestores y se aplican a los empleados seleccionados que pueden ver.
- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)

### WebAPI

- **Teletrabajo:** consulta el cumplimiento mensual de las reglas por empleado. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta mediante la WebAPI qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiónalos con permisos limitados mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Búsquedas y datos:** busca clientes sin distinguir mayúsculas ni tildes; al crear o actualizar gastos se aplican las reglas de sus formularios. [Más información](../integraciones/web-api.es.md)
- **Noticias e informes:** añade imágenes a noticias y sugerencias, consulta el resumen anual de jornada y recibe el estado de mantenimiento de Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Fichajes:** el servidor cancela la inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** las solicitudes actualizan solo los datos solicitados, se asignan a los responsables correctos y se validan bien, también en operaciones masivas y casos sin validadores.
    - **Ausencias y vacaciones:** se corrigen las cancelaciones, los documentos adjuntos, la aprobación con justificantes, las comprobaciones al borrar y los cálculos de días y compensaciones.
    - **Contratos y empleados:** vuelven a mostrarse los datos contractuales por periodo y se corrigen las fechas, la visibilidad, las sugerencias de usuario y la selección de contrato.
    - **Despliegue, importación y plataforma:** se corrigen la actualización, las importaciones de Excel, las listas de días, las vistas y la visualización de traducciones.
    - **Fichajes:** vuelven a funcionar la asignación de turnos, las restricciones, el cálculo de horas y la carga masiva; también se evitan pérdidas de registros y recargas inesperadas.
    - **Gastos e integraciones:** las líneas respetan las reglas de gasto, se eliminan los documentos de recibos borrados y se gestionan correctamente identificadores y motivos con comillas.
    - **Informes:** se solicita el mes antes de generar informes de localización y se corrigen las semanas ISO de fin de año y la validación de NIE.
    - **Jornadas y planificación:** se corrigen los cálculos de turnos, guardias, horas nocturnas y horas extra, además de los balances, validaciones, descansos y reglas que cruzan la medianoche.
    - **Notificaciones y nóminas:** se corrige el envío a todos los responsables y el tratamiento de balances, horas extra, ausencias, embargos, finiquitos y nóminas complementarias.
    - **WebAPI:** se corrigen consultas de costes y recuentos, la visibilidad de vacaciones de equipos privados y la consulta de incumplimientos de ubicación en SQL Server 2016. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- **Fichajes:** se retira el botón «Recalcular precios», cuya acción ya no estaba disponible.
- **Navegación:** se eliminan pantallas y vistas que ya no se utilizan; no se indica una alternativa.
- **Nóminas:** se retira del balance el botón «Modificación masiva de horas»; no se indica una alternativa.
