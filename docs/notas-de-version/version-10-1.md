# Versión 10.1

Sebastian HR 10.1 amplía la gestión de documentos y horas extra, y facilita el control de los excesos de jornada. También incorpora cambios en contratos, fichajes, notificaciones y WebAPI, y corrige cálculos y procesos de distintas áreas.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen con un clic que han recibido y leído sus documentos, y consulta el estado y la fecha de cada confirmación. RR. HH. y Administración pueden filtrar y exportar la lista de pendientes, y enviar avisos. Cada documento se envía para firmar o para confirmar su lectura, no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta el detalle diario de las horas extra, incluidos turnos, fichajes, tiempo real y calificación, y descarga el resumen en PDF. El informe muestra el acumulado anual frente al límite del convenio y las firmas. También puedes generarlo para varios empleados desde Fichajes o Empleados.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen de horas extra](../horas/MonthlyOvertimeSummary.md)

### Calificación de excesos de jornada

Gestiona desde una lista los excesos pendientes y decide si se pagan, se compensan con descanso o se asignan a un contador. El convenio permite definir el contador, el máximo mensual y los motivos para no reconocerlos. La nómina no se calcula mientras queden excesos pendientes de calificar.

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Personal y ausencias

- **Cambios de oficina:** registra en el contrato desde qué fecha cambia la oficina y consulta el historial; los cálculos y jornadas se ajustan a la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y se aplican a los empleados seleccionados que tienen permiso para ver.

### Fichajes y jornadas

- **Validación de fichajes:** la app comprueba los permisos, la IP y la secuencia al fichar; también permite consultar las incidencias de los empleados. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/restricciones-de-fichaje.es.md)
- **Resumen mensual:** identifica los días en que el fichaje de salida se generó automáticamente. [Más información](../horas/MonthlyOvertimeSummary.md)

### Acceso y notificaciones

- **Inicio de sesión con QR:** accede con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** envía notificaciones push a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Noticias:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Solicitudes aceptadas:** sus notificaciones abren la vista de la solicitud en lugar del chatter.

### Informes y nóminas

- **Resumen PDF de horas extra:** los nombres de empleados y los convenios largos se muestran correctamente. [Más información](../horas/MonthlyOvertimeSummary.md)
- **Ajustes de nómina y periodos de turno:** proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### Herramientas y plataforma

- **Datos de prueba:** el asistente genera contenidos nuevos y limita los fichajes a la hora en que se ejecuta.
- **Página de mantenimiento:** muestra juegos estacionales en el idioma del usuario y permite configurar sus temporadas.

### WebAPI

- **Ausencias:** adjunta documentos y consulta parte de la configuración de las ausencias. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta por empleado el cumplimiento mensual de las reglas de teletrabajo. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta qué opciones están disponibles y gestiona usuarios de puntos de acceso con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Búsqueda de clientes:** busca por fragmentos de texto, sin distinguir mayúsculas ni tildes. [Más información](../integraciones/web-api.es.md)
- **Gastos:** al crearlos o actualizarlos, se aplican las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento e inserción de fichajes:** consulta si Sebastian HR está en mantenimiento; el servidor cancela la inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crearlas o actualizarlas. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** devuelve los mismos datos que el resumen de Sebastian HR. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** las solicitudes se asignan y validan según corresponda; la gestión masiva omite las que no te toca revisar y solo actualiza los datos incluidos en cada solicitud.
    - **Ausencias y vacaciones:** vuelven a funcionar las cancelaciones, los justificantes, las compensaciones, los derechos anuales y la eliminación de solicitudes y documentos adjuntos.
    - **Empleados y contratos:** se corrigen la edición y selección de contratos, la visibilidad de empleados y las sugerencias de usuario; los contratos discontinuos muestran los datos de cada periodo.
    - **Fichajes:** se corrigen la asignación de turnos y días, las restricciones de IP y ubicación, las horas nocturnas, las cargas masivas y el registro simultáneo.
    - **Jornadas y planificación:** vuelven a calcularse correctamente las horas, incidencias, turnos, guardias y descansos; se corrigen balances, excesos y liquidaciones de bolsas.
    - **Nóminas:** se corrigen balances, precios de horas, embargos, finiquitos, nóminas extra y complementarias, y suplementos condicionados.
    - **Gastos e importaciones:** se respetan las reglas de los gastos y se eliminan sus documentos asociados; las importaciones de Excel interpretan correctamente las fechas y conservan los registros omitidos.
    - **Informes y documentos:** vuelven a mostrarse correctamente los nombres extensos, las semanas ISO y las fechas; se corrigen los informes de localización y la validación de NIE.
    - **Integraciones y WebAPI:** se corrigen identificadores, motivos, recuentos, consultas por atributo y el acceso a datos según permisos y compatibilidad.
    - **Plataforma y notificaciones:** vuelven a funcionar las traducciones y las listas de días; se corrigen el envío a responsables y los errores de vista y actualización.

## Obsoleto

- Se retira el botón «Recalcular precios» de los fichajes; no hay una acción alternativa indicada.
- Se eliminan las pantallas y vistas que ya no se utilizan; no se indica una alternativa.
- Se retira del balance el botón «Modificación masiva de horas»; no se indica una alternativa.
