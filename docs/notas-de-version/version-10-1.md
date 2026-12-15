# Versión 10.1

Sebastian HR 10.1 mejora la gestión de documentos, horas extra y jornadas, y amplía las opciones de la WebAPI. También incorpora cambios en contratos, notificaciones y herramientas de administración.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción o lectura de sus documentos y consulta quién lo ha hecho y cuándo. Pueden confirmar con un clic y ver sus tareas pendientes; RR. HH. y Administración pueden filtrar y exportar el estado, y enviar avisos para recordar las confirmaciones.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Resumen mensual de horas extra

Consulta el detalle diario de las horas extra, los fichajes, el turno y la calificación, y descarga el resumen mensual en PDF con firmas y acumulado anual frente al tope del convenio. RR. HH. y los responsables también pueden generar informes para varios empleados.

![Resumen mensual de horas extra](../docs_assets/images/notas-de-version/version-10-1/horas-extra-del-empleado.png)

[Más información: resumen mensual de horas extra](../horas/MonthlyOvertimeSummary.md)

### Calificación de excesos de jornada

Gestiona los excesos de jornada desde una lista y califícalos en un clic según los criterios del convenio. Puedes repartirlos entre pago, descanso y tiempo a compensar; los pendientes impiden calcular la nómina y los excesos no reconocidos requieren un motivo.

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de excesos de jornada](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Contratos y nóminas

- **Oficina del contrato:** registra un cambio de oficina desde una fecha y consulta el historial; los cálculos y jornadas se ajustan a la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Fechas propuestas:** los nuevos ajustes de nómina y los periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### Fichajes y jornadas

- **Validación de fichajes:** la app comprueba permisos, IP y secuencia, y permite consultar las incidencias de los empleados. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/restricciones-de-fichaje.es.md)
- **Salidas automáticas:** el resumen mensual señala los días en que la hora de salida se generó automáticamente. [Más información](../horas/MonthlyOvertimeSummary.md)

### Acceso y notificaciones

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** envía notificaciones push a los dispositivos. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Avisos de la aplicación:** al leer un mensaje, la notificación también queda marcada como leída; los avisos de solicitudes aceptadas abren la solicitud.

### Ausencias y permisos

- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y solo afectan a empleados seleccionados que estén dentro de su ámbito de visibilidad.
- **Documentos de ausencias:** la WebAPI permite adjuntar documentos a las ausencias y consultar parte de su configuración. [Más información](../integraciones/web-api.es.md)

### Plataforma y herramientas

- **Datos de prueba:** el asistente genera contenido nuevo y limita los fichajes a la hora en que se ejecuta.
- **Página de mantenimiento:** incluye juegos y temas estacionales, con temporadas que pueden configurar los administradores.

### WebAPI

- **Teletrabajo:** consulta el cumplimiento mensual de las reglas por empleado. [Más información](../integraciones/web-api.es.md)
- **Opciones de la app:** consulta qué opciones están disponibles para la aplicación. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Búsqueda de clientes:** busca por fragmentos de texto sin distinguir mayúsculas ni tildes; al crear o actualizar gastos, se aplican las reglas de los formularios. [Más información](../integraciones/web-api.es.md)
- **Noticias, mantenimiento y jornada:** añade imágenes a noticias y sugerencias, consulta si Sebastian HR está en mantenimiento y obtiene el mismo resumen anual de jornada que en la aplicación. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** las solicitudes se asignan y validan correctamente, la gestión masiva respeta tus permisos y los cambios personales solo actualizan los campos solicitados.
    - **Ausencias y vacaciones:** se corrigen las cancelaciones, los justificantes, los documentos adjuntos, los días duplicados y los cálculos de vacaciones y compensaciones.
    - **Empleados y contratos:** vuelven a funcionar las sugerencias de usuario y la visibilidad de empleados; se corrigen las fechas, los periodos y la prioridad de contratos.
    - **Fichajes:** se corrigen la asignación de turnos y fechas, las restricciones de IP y localización, las horas nocturnas, las cargas masivas y la pérdida de registros.
    - **Jornadas y planificación:** se ajustan los cálculos de guardias, límites, horas extra y nocturnas, balances, validaciones, descansos y turnos que cruzan la medianoche.
    - **Nóminas:** se corrigen balances, importes de horas, embargos, finiquitos, nóminas extra y complementarias, suplementos y conservación de datos.
    - **Informes e importaciones:** vuelven a mostrarse los nombres extensos y los periodos correctos; las importaciones de Excel interpretan las fechas y conservan los registros ignorados.
    - **Gastos:** las líneas respetan las reglas del tipo de gasto y, al eliminar recibos, también se borran sus documentos asociados.
    - **Plataforma e integraciones:** se corrigen las actualizaciones, las traducciones, la vista de listas y coordenadas, y la gestión de identificadores y motivos con comillas.
    - **WebAPI y notificaciones:** se corrigen consultas y recuentos, el acceso a vacaciones de equipos privados, el envío de avisos y el control anual de ubicación. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- Se retira el botón «Recalcular precios» de fichajes; la acción ya no estaba disponible.
- Se eliminan las pantallas y vistas que ya no se utilizan.
- Se retira del balance el botón «Modificación masiva de horas».
