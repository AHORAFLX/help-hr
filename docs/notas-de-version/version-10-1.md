# Versión 10.1

Sebastian HR 10.1 incorpora nuevas formas de confirmar documentos y gestionar las horas extra, desde su consulta mensual hasta la calificación de los excesos de jornada. También amplía la gestión de ausencias, contratos y WebAPI, y corrige aspectos del control horario, las nóminas y la planificación.

## Lo más destacado

### Confirmación de documentos

Puedes pedir a los empleados que confirmen la recepción y lectura de sus documentos personales, incluso al subirlos con Intelligent PDF Splitter. Cada persona confirma con un clic; RR. HH. y administración consultan el estado, la fecha y la hora, filtran y exportan los pendientes y reciben avisos para hacer seguimiento.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta las horas extra de cada mes y descarga el resumen en PDF; RR. HH. y responsables también pueden generarlo para varias personas. Incluye fichajes, tiempo real, calificación y firmas, además del acumulado anual frente al límite del convenio. Los límites y las horas pendientes o no reconocidas se reflejan en las incidencias y los totales.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen mensual de horas](../horas/MonthlyOvertimeSummary.md)

### Calificación de excesos de jornada

Gestiona desde una lista los excesos de jornada pendientes y decide si se pagan, se compensan con descanso o se asignan a un contador. Configura los límites y motivos según el convenio; la nómina no se calcula mientras queden excesos pendientes. Los responsables solo ven a las personas dentro de su ámbito de acceso.

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Ausencias y vacaciones

- **Edición de ausencias:** modifica vacaciones y ausencias directamente desde su ficha. [Más información](../ausencias-y-vacaciones/gestion-de-vacaciones.es.md)
- **Días no laborables:** configura para cada tipo de permiso si se cuentan fines de semana y festivos. [Más información](../ausencias-y-vacaciones/restricciones-de-ausencias.es.md)

### Empleados y contratos

- **Contratos LITE:** finalízalos desde la lista o la ficha; el empleado y sus usuarios quedan bloqueados, y los avisos reflejan el resultado. [Más información](../introduccion/ediciones-lite-y-pro.es.md)
- **Oficina del contrato:** cambia la oficina desde una fecha, consulta el historial y obtén cálculos basados en la oficina vigente en cada periodo. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Usuarios bloqueados:** bloquea desde la lista de empleados LITE los usuarios de empleados bloqueados. [Más información](../empleados-y-organizacion/usuarios-de-empleados.es.md)

### Fichajes y jornadas

- **Validación de fichajes:** la app comprueba permisos, dirección IP y secuencia, y ofrece vistas de incidencias de empleados. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/restricciones-de-fichaje.es.md)
- **Resumen de fichajes:** el resumen mensual señala los días con una salida generada automáticamente. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/casos-de-uso-de-fichajes.es.md)

### Acceso y comunicación

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** envía notificaciones push a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Noticias:** al leer un mensaje en la aplicación, su notificación también se marca como leída.
- **Solicitudes aceptadas:** sus notificaciones abren la vista de la solicitud en lugar del chatter.

### Plataforma, nóminas y herramientas

- **Fechas de nómina:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Página de mantenimiento:** ofrece temas y juegos estacionales en el idioma de cada usuario, configurables por administración.
- **Compatibilidad:** la base de datos vuelve a ser compatible con SQL Server 2016. [Más información](../introduccion/requisitos-de-instalacion.es.md)

### WebAPI

- **Ausencias:** adjunta documentos y consulta parte de la configuración de las ausencias mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta por empleado y mes el cumplimiento de las reglas mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Opciones y accesos:** consulta las opciones disponibles para la aplicación y gestiona usuarios de puntos de acceso con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Consultas y documentación:** consulta el listado actualizado y la colección de Postman; busca clientes por subcadena sin distinguir mayúsculas ni tildes. [Más información](../integraciones/web-api.es.md)
- **Reglas de formularios:** al crear o actualizar gastos, la WebAPI aplica las reglas del formulario. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento:** la WebAPI responde negativamente cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Noticias y jornada:** añade imágenes a noticias y sugerencias, consulta el resumen anual de jornada con los mismos datos que en Sebastian HR y deja que el servidor cancele la inserción de fichajes. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se actualizan solo los datos solicitados; la gestión masiva respeta quién puede validar y se asignan y aprueban correctamente las solicitudes, incluso sin validadores en un paso.
    - **Ausencias y vacaciones:** se corrigen los permisos para solicitar cancelaciones y registrar ausencias, la gestión de documentos justificativos y los cálculos de días, compensaciones y derechos anuales.
    - **Empleados, contratos e importaciones:** se corrigen los datos según la fecha en contratos discontinuos, la fecha de fin, la visibilidad y selección de empleados, las sugerencias de usuario y las fechas importadas desde Excel.
    - **Fichajes:** se corrigen los permisos de consulta, los cambios de fecha y turno, los avisos, las restricciones de IP y ubicación, los turnos nocturnos, la carga, el cálculo y el guardado de fichajes.
    - **Jornadas y horas:** vuelven a funcionar los cálculos con varios contratos, jornadas nocturnas y límites semanales; se corrigen los excesos, balances, bolsas de horas y validaciones.
    - **Nóminas:** se corrigen la limpieza y generación de nóminas, los embargos y finiquitos, los precios de horas, los balances, las ausencias computables y los suplementos.
    - **Planificación:** se aplican los descansos elegidos y se reconocen correctamente los días libres, especiales y los turnos o reglas que cruzan la medianoche.
    - **Gastos, informes e integraciones:** se corrigen las reglas de gastos y sus documentos, los nombres extensos, la selección de periodos, los datos de informes y el tratamiento de identificadores y motivos.
    - **Plataforma, navegación y seguridad:** se corrigen traducciones, listas y vistas; se restablecen la inicialización de contadores y el envío a responsables, y se limitan los permisos de gestión de usuarios.
    - **WebAPI:** se corrigen el acceso a incrementos de costes, los recuentos, la visibilidad de vacaciones privadas y la consulta anual de incumplimientos de ubicación en SQL Server 2016. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- Se retira el botón «Recalcular precios»; la acción ya no estaba disponible y no se indica una alternativa.
- Se eliminan las pantallas y vistas que ya no se utilizan; no se indica una alternativa.
- Se retira del balance el botón «Modificación masiva de horas»; no se indica una alternativa.
