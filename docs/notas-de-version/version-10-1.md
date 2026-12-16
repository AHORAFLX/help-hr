# Versión 10.1

Sebastian HR 10.1 amplía el control de las horas extra y la gestión de documentos de empleados. También incorpora ajustes en ausencias, contratos, notificaciones y WebAPI, y corrige el funcionamiento de fichajes, jornadas y nóminas.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción y lectura de sus documentos y consulta quién lo ha hecho, con la fecha y la hora. RR. HH. y Administración pueden filtrar y exportar el estado, y enviar avisos. Cada documento se envía para firmar o para confirmar su lectura, no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta las horas extra de cada mes y descarga un resumen PDF; RR. HH. y los responsables también pueden prepararlo para varias personas. Incluye fichajes, tiempo trabajado, calificación y acumulado anual frente al límite del convenio. Las incidencias de límites se actualizan al calificar las horas.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen mensual](../horas/MonthlyOvertimeSummary.md)

### Calificación del exceso de jornada

Gestiona desde una lista los excesos de jornada pendientes y decide si se pagan, se compensan con descanso o se asignan a un contador. Configura por convenio los límites, el contador y los motivos para no reconocer un exceso. La nómina no se calcula mientras queden excesos pendientes.

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Ausencias y contratos

- **Cómputo de permisos:** decide en cada tipo si se cuentan los fines de semana y festivos.
- **Cambios de oficina:** registra desde qué fecha cambia la oficina del contrato y consulta el historial; los cálculos y jornadas usan la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Ausencias no planificadas:** solo los gestores pueden registrarlas, y los procesos se limitan a los empleados seleccionados que pueden ver.

### Fichajes y jornadas

- **Validación al fichar:** la app comprueba permisos, IP y secuencia de fichajes, y ofrece vistas de incidencias de empleados. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/restricciones-de-fichaje.es.md)
- **Resumen de fichajes:** identifica los días en que la salida se ha generado automáticamente.
- **Incidencias de fichaje:** al leer un mensaje en la aplicación, también se marca como leída su notificación.

### Aplicación y notificaciones

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** la aplicación ya puede enviarlas a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Solicitudes aceptadas:** sus notificaciones abren la vista de la solicitud.
- **Mantenimiento:** la página muestra temas y juegos estacionales en el idioma del usuario, configurables por los administradores.

### Nóminas e informes

- **Fechas propuestas:** los ajustes de nómina y los periodos de turno proponen ahora la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Resumen PDF de horas extra:** admite nombres de empleados y convenios largos. [Más información](../horas/MonthlyOvertimeSummary.md)

### WebAPI

- **Ausencias:** adjunta documentos y consulta parte de la configuración. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta por empleado y mes el cumplimiento de sus reglas. [Más información](../integraciones/web-api.es.md)
- **Aplicación:** consulta las opciones disponibles y gestiona usuarios de puntos de acceso con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Documentación:** consulta el listado actualizado de la WebAPI y su colección de Postman. [Más información](../integraciones/web-api.es.md)
- **Búsqueda de clientes:** busca por una parte del nombre, sin distinguir mayúsculas ni tildes. [Más información](../integraciones/web-api.es.md)
- **Gastos:** al crearlos o actualizarlos, la WebAPI aplica las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crearlas o actualizarlas. [Más información](../integraciones/web-api.es.md)
- **Jornadas y fichajes:** consulta el resumen anual con los mismos datos que en Sebastian HR; el servidor decide si cancela la inserción de fichajes. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** vuelven a funcionar la asignación a validadores, la gestión masiva y la aprobación automática; se guardan correctamente los cambios solicitados.
    - **Ausencias:** se corrigen las cancelaciones, los documentos adjuntos, la aprobación con justificantes y los cálculos de vacaciones y compensaciones.
    - **Empleados y contratos:** se corrigen la visibilidad según permisos, la edición de contratos, los periodos contractuales y la importación de fechas desde Excel.
    - **Fichajes:** se corrigen permisos, IP y ubicación, cambios de fecha y turno, fichajes simultáneos, cargas desde Excel y el cálculo de horas nocturnas.
    - **Jornadas y contadores:** se corrigen los cálculos con varios contratos, los límites semanales, las horas extra, los saldos y las validaciones de jornadas.
    - **Planificación:** los turnos respetan los descansos, los días libres y especiales, el idioma del sistema y las reglas que cruzan la medianoche.
    - **Nóminas:** se corrigen embargos, finiquitos, nóminas extra y complementarias, balances, horas extra y suplementos.
    - **Gastos e importaciones:** vuelven a aplicarse las reglas de gastos y se corrigen los recibos y la lectura de fechas y registros en Excel.
    - **Informes y traducciones:** se corrigen los nombres largos, la selección del mes, las semanas de fin de año y varios textos traducidos.
    - **Plataforma e integraciones:** se corrigen la actualización, las listas y vistas, las notificaciones y varias consultas y recuentos de la WebAPI.

## Obsoleto

- **Recalcular precios:** se retira el botón, cuya acción ya no estaba disponible.
- **Pantallas y vistas:** se eliminan las que ya no se utilizan.
- **Modificación masiva de horas:** se retira el botón del balance.
