# Versión 10.1

Sebastian HR 10.1 incorpora nuevas formas de confirmar documentos y gestionar los excesos de jornada. También amplía las opciones de la WebAPI y corrige aspectos de fichajes, ausencias, nóminas y planificación.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen la recepción y lectura de sus documentos, y consulta quién ha respondido y quién tiene confirmaciones pendientes. Pueden confirmar con un clic; RR. HH. y Administración pueden filtrar y exportar el estado, y enviar recordatorios. Cada documento se envía para firmar o confirmar su lectura, pero no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

### Calificación del exceso

Consulta y califica los excesos de jornada pendientes desde una lista, con criterios definidos en el convenio. Puedes repartir cada exceso entre pago, descanso o tiempo por compensar; los importes y horas se incorporan a sus balances correspondientes. No podrás calcular la nómina mientras queden excesos pendientes de calificar.

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/calificacion-del-exceso.png)

![Calificación del exceso](../docs_assets/images/notas-de-version/version-10-1/revision-del-exceso.png)

[Más información: calificación de horas extra](../horas/calificacion-del-exceso.es.md)

## Otras novedades

### Empleados y acceso

- **Cambios de oficina:** registra en el contrato una oficina distinta desde una fecha y consulta el historial; los cálculos y jornadas usan la oficina vigente. [Más información](../contratos-y-convenios/cambio-de-oficina-del-contrato.es.md)
- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin necesidad de terminales Kapri.

### Jornadas y nóminas

- **Resumen de fichajes:** identifica en el resumen mensual los días en que la salida se generó automáticamente.
- **Fechas de nómina:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta.

### Comunicación y plataforma

- **Notificaciones push:** recibe notificaciones push de la aplicación.
- **Mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Página de mantenimiento:** muestra juegos de temporada en el idioma del usuario y permite configurar las temporadas.

### Ausencias

- **Documentos de ausencia:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Ausencias no planificadas:** sus opciones quedan restringidas a los gestores y se aplican a los empleados seleccionados que pueden ver.

### WebAPI: datos y acceso

- **Teletrabajo:** consulta mediante la WebAPI el cumplimiento de las reglas por empleado y mes. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta mediante la WebAPI qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona mediante la WebAPI usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### WebAPI: operaciones

- **Gastos:** al crear o actualizar gastos, la WebAPI aplica las reglas configuradas en los formularios. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crear o actualizar estos contenidos mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que el resumen de Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento e inserción de fichajes:** la WebAPI informa si Sebastian HR está en mantenimiento y deja al servidor cancelar una inserción. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación y validación de solicitudes, la gestión masiva y la aprobación de cambios personales y de fichajes.
    - **Ausencias y vacaciones:** se corrigen las cancelaciones, los documentos adjuntos, la aprobación con justificantes, los cálculos de días y la compensación de horas.
    - **Contratos y empleados:** se muestran los datos correctos según la fecha y se corrigen la edición de contratos, la visibilidad y la prioridad entre contratos.
    - **Fichajes:** vuelven a funcionar correctamente el registro, la carga masiva, las restricciones de acceso, los turnos nocturnos y la asignación de jornada.
    - **Gastos e importación:** se aplican las reglas de gastos y se corrigen la eliminación de recibos y la lectura de fechas y registros de Excel.
    - **Informes e integraciones:** se corrigen los periodos, semanas, datos y validaciones de informes, así como el uso de identificadores y motivos en las integraciones.
    - **Jornadas y horas:** se corrigen los cálculos de turnos, horas extra, noches, incidencias, balances y liquidaciones, también con varios contratos.
    - **Nóminas y notificaciones:** se corrigen los cálculos, balances, suplementos y datos conservados en nómina; los avisos llegan a todos sus destinatarios.
    - **Planificación:** se corrigen los descansos, los días libres y especiales, los turnos que cruzan la medianoche y la identificación de los días de la semana.
    - **Plataforma y WebAPI:** se corrigen las traducciones, la visualización de listas y mapas, las consultas de costes y recuentos y la compatibilidad con SQL Server 2016.

## Obsoleto

- **Recalcular precios:** se retira el botón porque la acción ya no está disponible.
- **Pantallas y vistas:** se eliminan las que ya no se utilizan.
- **Modificación masiva de horas:** se retira el botón del balance.
