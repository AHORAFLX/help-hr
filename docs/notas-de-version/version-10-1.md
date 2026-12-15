# Versión 10.1

Sebastian HR 10.1 refuerza la gestión de documentos y horas extra, con nuevas opciones para confirmar lecturas, consultar resúmenes y calificar excesos de jornada. También amplía las funciones de fichajes, notificaciones y WebAPI, y corrige incidencias en áreas clave.

## Lo más destacado

### Confirmación de documentos

Al cargar un documento personal, puedes pedir al empleado que confirme su recepción y lectura. Desde su área personal, puede confirmar con un clic y consultar sus pendientes; RR. HH. y Administración pueden revisar estados, filtrar y exportar la lista, y enviar avisos. Cada documento se destina a firma o confirmación, no a ambas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta el detalle diario de horas extra, turnos, fichajes y calificaciones, y descarga el resumen mensual en PDF. Incluye el acumulado anual frente al límite del convenio y las firmas; RR. HH. y los responsables también pueden generar informes para varios empleados desde Fichajes o Empleados.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen de horas extra](../horas/MonthlyOvertimeSummary.md)

### Calificación del exceso de jornada

Gestiona los excesos pendientes desde una lista y decide si se pagan, se compensan con descanso o se asignan a un contador. Configura por convenio los criterios, límites y motivos para no reconocerlos; la nómina no se calcula mientras queden excesos pendientes de calificar.

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de jornada](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Contratos y nóminas

- **Cambios de oficina:** registra en el contrato desde cuándo cambia la oficina y consulta el historial; los cálculos y jornadas se ajustan a la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Fechas propuestas:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta.

### Fichajes y ausencias

- **Ausencias no planificadas:** estas opciones quedan reservadas a gestores y solo afectan a los empleados seleccionados que pueden ver.
- **Validación de fichajes:** la app comprueba permisos, IP y secuencia al fichar, y permite consultar incidencias de empleados. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/restricciones-de-fichaje.es.md)
- **Resumen mensual:** identifica los días en que la salida se generó automáticamente. [Más información](../horas/MonthlyOvertimeSummary.md)

### Noticias y notificaciones

- **Avisos push:** la aplicación puede enviar notificaciones push a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Mensajes leídos:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Solicitudes aceptadas:** sus notificaciones abren la solicitud correspondiente, no el chatter.

### Administración y acceso

- **Código QR de acceso:** inicia sesión con un código más seguro que llega en el correo de confirmación y no depende de terminales Kapri.
- **Página de mantenimiento:** muestra juegos estacionales en el idioma del usuario y permite configurar sus temporadas.
- **Datos de prueba:** el asistente puede generar noticias, cursos, documentación interna y sugerencias.

### WebAPI: ausencias y acceso

- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta por empleado el cumplimiento mensual de las reglas. [Más información](../integraciones/web-api.es.md)
- **Opciones disponibles:** consulta qué opciones puede usar la aplicación. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### WebAPI: consultas y operaciones

- **Búsqueda de clientes:** busca por fragmentos de texto, sin distinguir mayúsculas ni tildes. [Más información](../integraciones/web-api.es.md)
- **Gastos:** aplica las reglas de los formularios al crear y actualizar gastos. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crearlas o actualizarlas. [Más información](../integraciones/web-api.es.md)
- **Jornadas y fichajes:** el resumen anual ofrece los mismos datos que Sebastian HR y el servidor cancela la inserción de fichajes cuando corresponde. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento:** la WebAPI informa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación de solicitudes y la gestión masiva, y vuelven a funcionar las aprobaciones de cambios personales, fichajes y solicitudes genéricas o sin validadores.
    - **Ausencias:** se corrigen las cancelaciones, los justificantes, la eliminación de documentos, el cálculo de vacaciones y las compensaciones de la bolsa de horas.
    - **Empleados y contratos:** vuelven a funcionar las sugerencias de usuario, la visibilidad y las fechas de contrato; también se muestran correctamente los datos de contratos discontinuos.
    - **Fichajes:** se corrigen la asignación de turnos y días, los controles de IP y ubicación, el cálculo de horas nocturnas, los balances, las cargas masivas y el registro simultáneo.
    - **Jornadas y turnos:** se corrigen los recálculos, límites, horas extra, días de standby, solicitudes pendientes, bolsas de horas y reglas de horario, incluidos los turnos que cruzan medianoche.
    - **Nóminas:** se corrigen los cálculos de balances, embargos, finiquitos, pagas extra y complementarias, junto con la valoración de horas y ausencias.
    - **Planificación:** se aplican los descansos elegidos y se reconocen correctamente los días libres, especiales y las reglas semanales, aunque cambie el idioma.
    - **Gastos e importaciones:** se respetan las reglas de los tipos de gasto y se eliminan los documentos asociados; Excel interpreta correctamente las fechas y conserva los registros ignorados.
    - **Informes y plataforma:** se corrigen los nombres largos, la selección del mes, las semanas ISO, la validación de NIE, las traducciones y la visualización de listas y mapas.
    - **Notificaciones e integraciones:** los avisos llegan a todos sus destinatarios; también se corrigen identificadores y motivos con comillas en Kapri y los correos de aprobación.
    - **WebAPI:** se corrigen consultas, recuentos y controles de vacaciones de equipos privados, así como la compatibilidad con SQL Server 2016.

## Obsoleto

- **Recalcular precios:** se retira el botón, cuya acción ya no estaba disponible; no se indica una alternativa.
- **Pantallas y vistas sin uso:** se eliminan; no se indica una alternativa.
- **Modificación masiva de horas:** se retira el botón del balance; no se indica una alternativa.
