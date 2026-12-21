# Versión 10.1

Sebastian HR 10.1 amplía el control de las horas extra y facilita la confirmación de documentos personales. También incorpora ajustes en ausencias, contratos, notificaciones y WebAPI, además de corregir cálculos y procesos de uso diario.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen con un clic que han recibido y leído sus documentos personales; la confirmación no se puede solicitar junto con la firma. Consulta quién ha confirmado y quién tiene documentos pendientes, filtra y exporta la lista, y usa los avisos para recordar las confirmaciones.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta y descarga en PDF el resumen mensual de horas extra, con turnos, fichajes, tiempo real, calificaciones y firmas. Incluye el acumulado anual frente al límite del convenio; al calificar horas extra, se actualizan las incidencias de límites y puedes distinguir las horas pendientes o no reconocidas de las ordinarias.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen mensual de horas extra](../horas/MonthlyOvertimeSummary.md)

### Calificación de excesos de jornada

Gestiona los excesos de jornada pendientes desde una lista y califícalos según los criterios definidos para cada convenio. Reparte el tiempo entre pago, descanso o compensación; los importes pasan al balance y la nómina, y no se calcula la nómina mientras queden excesos pendientes de calificar.

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Ausencias y contratos

- **Edición de ausencias:** modifica vacaciones y ausencias directamente desde su ficha.
- **Permisos:** configura si cada tipo cuenta fines de semana y festivos.
- **Contratos LITE:** finalízalos desde la lista o la ficha y bloquea al empleado y sus usuarios; los avisos reflejan el resultado. [Más información](../empleados-y-organizacion/usuarios-de-empleados.es.md)
- **Oficina del contrato:** cambia la oficina desde una fecha y consulta el historial; los cálculos usan la oficina vigente en cada periodo. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Usuarios LITE:** desde la lista de empleados, bloquea los usuarios de los empleados bloqueados. [Más información](../empleados-y-organizacion/usuarios-de-empleados.es.md)

### Fichajes e informes

- **Resumen de horas extra:** descarga informes PDF que admiten nombres y convenios largos. [Más información](../horas/MonthlyOvertimeSummary.md)
- **Control del fichaje:** la app valida permisos, IP y secuencia, y ofrece vistas de incidencias de empleados.
- **Resumen de fichajes:** identifica los días en que la salida se generó automáticamente.

### Acceso y notificaciones

- **Acceso con QR:** usa un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri; la página y el correo también muestran botones para descargar la app.
- **Notificaciones push:** envía notificaciones push a los dispositivos.
- **Mensajes y solicitudes:** al leer un mensaje, su notificación también queda leída; las notificaciones de solicitudes aceptadas abren la solicitud.

### Plataforma

- **Página de mantenimiento:** ofrece temas y juegos estacionales en el idioma del usuario, configurables por los administradores.
- **SQL Server:** vuelve la compatibilidad con SQL Server 2016.

### Nóminas y turnos

- **Fechas propuestas:** los nuevos ajustes de nómina y los periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### WebAPI

- **Ausencias:** adjunta documentos y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta por empleado y mes el cumplimiento de las reglas. [Más información](../integraciones/web-api.es.md)
- **Opciones y usuarios de puntos de acceso:** consulta las opciones disponibles para la app y gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Documentación y búsqueda:** consulta el listado actualizado y la colección de Postman; busca clientes por subcadena, sin distinguir mayúsculas ni tildes. [Más información](../integraciones/web-api.es.md)
- **Gastos:** al crear o actualizar gastos, la WebAPI aplica las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento:** la WebAPI devuelve una respuesta negativa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crearlas o actualizarlas mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Jornada y fichajes:** consulta un resumen anual con los mismos datos que Sebastian HR; el servidor controla la cancelación de inserciones de fichajes. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la actualización de datos solicitados, la gestión masiva, la asignación de responsables y la aprobación de solicitudes y cambios de fichaje.
    - **Ausencias:** se corrigen permisos, cancelaciones, documentos adjuntos, derechos de vacaciones, compensaciones de bolsa y controles de acceso.
    - **Empleados y contratos:** se corrigen la visibilidad, las fechas y los datos de los contratos, incluidos los discontinuos, y la importación de fechas desde Excel.
    - **Fichajes:** vuelven a funcionar los permisos, límites y turnos; se corrigen los cálculos nocturnos, las fechas, las cargas masivas y la pérdida de registros.
    - **Jornadas y horas extra:** se corrigen los recálculos, límites, incidencias, balances, solicitudes y liquidaciones, incluidos los turnos nocturnos y discontinuos.
    - **Nóminas:** se corrigen balances, precios de horas, suplementos, embargos, finiquitos y la generación de nóminas extra y complementarias.
    - **Planificación:** se corrigen la aplicación de descansos, los días libres y especiales, las reglas semanales y los turnos que cruzan la medianoche.
    - **Informes, gastos e importaciones:** vuelven a mostrarse correctamente los datos y nombres; se corrigen justificantes, reglas de gastos y fechas importadas.
    - **Acceso y plataforma:** se corrigen permisos de usuarios, avisos, traducciones, textos y vistas, además de errores de actualización e inicialización.
    - **WebAPI e integraciones:** se corrigen recuentos y consultas, la visibilidad de vacaciones privadas y la compatibilidad con SQL Server 2016.
