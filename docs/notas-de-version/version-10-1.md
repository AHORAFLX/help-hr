# Versión 10.1

Sebastian HR 10.1 mejora la gestión de documentos y de los excesos de jornada, y añade opciones para contratos, acceso y notificaciones. También amplía la WebAPI y corrige problemas en fichajes, ausencias, jornadas y nóminas.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción y lectura de documentos, o que los firmen; cada documento se envía para una sola de estas opciones. Consulta quién ha confirmado, revisa los pendientes y filtra o exporta el estado para hacer seguimiento.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación de horas extra

Revisa los excesos de jornada pendientes y decide en un clic cómo reconocerlos, según los criterios configurados en el convenio. Puedes repartirlos entre pago, descanso y tiempo a compensar; no se calculará la nómina mientras queden excesos pendientes de resolver.

![Calificación de horas extra](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación de horas extra](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de excesos](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Empleados y contratos

- **Cambio de oficina:** registra desde qué fecha cambia la oficina de un contrato y consulta el historial; los cálculos se ajustan a la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Datos de prueba:** el asistente puede generar noticias, cursos, documentación interna y sugerencias.

### Acceso y plataforma

- **Código QR:** accede con un código más seguro que se incluye en el correo de confirmación y no depende de terminales Kapri.
- **Página de mantenimiento:** muestra juegos estacionales en el idioma del usuario y permite configurar las temporadas.

### Notificaciones y noticias

- **Notificaciones push:** la aplicación puede enviarlas a los dispositivos.
- **Lectura de mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Solicitudes aceptadas:** sus notificaciones abren la vista de la solicitud, en lugar del chatter.

### Fichajes y ausencias

- **Ausencias no planificadas:** sus opciones quedan reservadas a los gestores y solo afectan a los empleados seleccionados que pueden ver.
- **Control de fichajes:** la app comprueba permisos, dirección IP y secuencia, y ofrece vistas de incidencias de empleados.
- **Resumen mensual:** identifica los días en que se ha generado automáticamente un fichaje de salida.

### Turnos y nóminas

- **Fechas propuestas:** los nuevos ajustes de nómina y los periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### WebAPI

- **Ausencias:** permite adjuntar documentos y consultar parte de la configuración. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** permite consultar por empleado el cumplimiento mensual de las reglas. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** permite consultar qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** permite gestionarlos con permisos limitados. [Más información](../integraciones/web-api.es.md)
- **Búsquedas y formularios:** busca clientes sin distinguir mayúsculas ni tildes y aplica las reglas de los formularios al crear o actualizar gastos. [Más información](../integraciones/web-api.es.md)
- **Noticias e imágenes:** permite añadir imágenes al crear o actualizar noticias y sugerencias. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento y jornadas:** informa si Sebastian HR está en mantenimiento y ofrece el mismo resumen anual de jornada que la aplicación. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se asignan a los validadores correctos y respetan los campos solicitados, los permisos y los pasos sin validadores.
    - **Ausencias y vacaciones:** se corrigen las cancelaciones, los documentos adjuntos, las compensaciones, los días duplicados y los cálculos de derechos y saldos.
    - **Empleados, contratos e importaciones:** vuelven a funcionar la edición y visibilidad de empleados, los contratos con varios periodos y la lectura de fechas en Excel.
    - **Fichajes:** se corrigen las restricciones, los cambios de fecha y jornada, los turnos nocturnos, las cargas masivas y los registros simultáneos.
    - **Jornadas y planificación:** vuelven a calcularse correctamente los turnos, las horas, las guardias, los descansos, los días libres y los saldos.
    - **Nóminas:** se corrigen los balances, las horas extra, los embargos, los finiquitos, los suplementos y la generación de nóminas.
    - **Gastos e informes:** se respetan las reglas de gasto y se corrigen los justificantes, los periodos de los informes y algunas validaciones.
    - **Plataforma y despliegue:** se corrigen errores de actualización, traducciones, listas de fechas y visualización.
    - **WebAPI e integraciones:** se corrigen consultas, recuentos y controles de acceso, además de la gestión de identificadores y motivos con comillas. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- **Fichajes:** se retira «Recalcular precios»; la acción ya no está disponible.
- **Navegación:** se eliminan las pantallas y vistas que ya no se utilizan.
- **Nóminas:** se retira «Modificación masiva de horas» del balance.
