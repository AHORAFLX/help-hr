# Versión 10.1

Sebastian HR 10.1 facilita el seguimiento de documentos y la gestión de los excesos de jornada. También incorpora cambios en contratos, fichajes, notificaciones y WebAPI, y corrige problemas en procesos de toda la aplicación.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción y lectura de sus documentos, y consulta quién ha respondido y quién tiene tareas pendientes. Pueden confirmar con un clic; RR. HH. y Administración también pueden filtrar y exportar el estado, además de enviar avisos para recordar la confirmación.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación de horas extra

Consulta y califica los excesos de jornada desde una lista, con límites y motivos definidos en el convenio. Puedes repartir cada exceso entre pago, descanso o tiempo a compensar; no se calcula la nómina mientras queden excesos pendientes de calificar.

![Calificación de horas extra](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de horas extra](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Empleados, contratos y plataforma

- **Cambio de oficina:** registra desde qué fecha cambia la oficina de un contrato y consulta el historial; los cálculos se adaptan a la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Página de mantenimiento:** ofrece juegos estacionales en el idioma del usuario y permite configurar las temporadas.

### Fichajes, jornadas y ausencias

- **Ausencias no planificadas:** limita su gestión a los gestores y a los empleados seleccionados que pueden ver.
- **Control al fichar:** la aplicación valida permisos, dirección IP y secuencia, y añade vistas de incidencias de empleados.
- **Resumen mensual:** identifica los días en que se ha generado automáticamente una salida.
- **Fechas de nómina y turnos:** los nuevos ajustes proponen la fecha correcta.

### Noticias y notificaciones

- **Notificaciones push:** la aplicación puede enviarlas a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Mensajes leídos:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Solicitudes aceptadas:** sus notificaciones abren la vista de la solicitud en lugar del chatter.

### WebAPI: consultas y gestión

- **Ausencias:** consulta parte de su configuración y adjunta documentos a las solicitudes. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta el cumplimiento mensual de las reglas por empleado. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### WebAPI: búsquedas y operaciones

- **Clientes:** busca por fragmentos de texto sin distinguir mayúsculas ni tildes. [Más información](../integraciones/web-api.es.md)
- **Gastos:** al crearlos o actualizarlos, se aplican las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crearlas o actualizarlas. [Más información](../integraciones/web-api.es.md)
- **Fichajes:** el servidor cancela su inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)

### WebAPI: informes y estado

- **Mantenimiento:** la WebAPI informa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación de responsables, la gestión masiva y la aprobación de solicitudes, incluidas las de cambios personales y fichajes.
    - **Ausencias y vacaciones:** se corrigen solicitudes, cancelaciones, justificantes, eliminaciones, compensaciones y cálculos de derechos y días.
    - **Empleados, contratos e importaciones:** se corrigen la edición y consulta de contratos, la visibilidad de empleados, las sugerencias de usuario y la lectura de fechas en Excel.
    - **Fichajes:** se corrigen la asignación de fechas y turnos, las restricciones y la ubicación, los cálculos nocturnos, la carga masiva y la pérdida de registros.
    - **Jornadas y planificación:** se corrigen el recálculo, los límites, las horas extra y nocturnas, las bolsas de horas, los días libres y los turnos que cruzan medianoche.
    - **Nóminas y balances:** se corrigen cálculos de embargos, finiquitos, horas extra, suplementos y compensaciones, además de la conservación de datos y días validados.
    - **Gastos e informes:** se aplican correctamente las reglas de gastos y se corrigen recibos, periodos, semanas, validaciones y datos de los informes.
    - **Notificaciones e integraciones:** se corrige el envío a todos los responsables y la gestión de identificadores y motivos con comillas.
    - **Plataforma:** vuelven a mostrarse bien los textos traducidos y se corrigen listas de días, periodos largos y coordenadas.
    - **WebAPI:** se corrigen consultas, recuentos y el acceso a datos de vacaciones y controles de ubicación.

## Obsoleto

- **Botón «Recalcular precios»:** se retira porque la acción ya no estaba disponible; no se indica una alternativa.
- **Pantallas y vistas obsoletas:** se eliminan las que ya no se utilizan; no se indica una alternativa.
- **Botón «Modificación masiva de horas»:** se retira del balance; no se indica una alternativa.
