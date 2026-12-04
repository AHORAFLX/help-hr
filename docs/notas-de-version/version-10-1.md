# Versión 10.1

Sebastian HR 10.1 refuerza la gestión de documentos y añade nuevas opciones de acceso, notificaciones y WebAPI. También afina el control horario, las ausencias y los procesos de nómina, y corrige incidencias en distintas áreas de la aplicación.

## Lo más destacado

### Confirmación de documentos

Pide a tus empleados que confirmen con un clic que han recibido y leído sus documentos, y consulta quién ha respondido y quién tiene confirmaciones pendientes. Puedes revisar, filtrar y exportar el estado, y enviar avisos para recordar las confirmaciones; cada documento se envía para firmar o para confirmar su lectura.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de documentos](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

## Otras novedades

### Plataforma y acceso

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Página de mantenimiento:** muestra juegos estacionales en el idioma del usuario y permite configurar las temporadas.

### Notificaciones

- **Avisos push:** la aplicación incorpora notificaciones push.
- **Mensajes leídos:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.

### Gestión diaria

- **Nóminas y turnos:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta.
- **Ausencias no planificadas:** sus opciones quedan reservadas a los gestores y solo afectan a los empleados seleccionados que pueden ver.
- **Resumen mensual de fichajes:** identifica los días en que la salida se generó automáticamente.

### WebAPI: consultas

- **Ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta mediante la WebAPI el cumplimiento de las reglas por empleado y mes. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta mediante la WebAPI qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)

### WebAPI: gestión

- **Puntos de acceso:** gestiona usuarios con permisos limitados mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Gastos:** la WebAPI aplica las reglas de los formularios al crear y actualizar gastos. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crearlas o actualizarlas mediante la WebAPI. [Más información](../integraciones/web-api.es.md)

### WebAPI: jornadas y mantenimiento

- **Mantenimiento:** la WebAPI devuelve una respuesta negativa cuando Sebastian HR está en mantenimiento. [Más información](../integraciones/web-api.es.md)
- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor decide si se cancela una inserción mediante la WebAPI. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación de solicitudes, las validaciones, la gestión masiva y la aprobación de cambios personales y de fichajes.
    - **Ausencias:** vuelven a funcionar correctamente las cancelaciones, los justificantes, la eliminación de documentos, las compensaciones y el cálculo de vacaciones.
    - **Empleados y contratos:** se corrigen el acceso a empleados, las sugerencias de usuario, la edición de contratos y la prioridad entre contratos.
    - **Fichajes:** se corrigen los avisos, las restricciones, los turnos nocturnos, la geolocalización, la carga masiva y la gestión de fichajes simultáneos.
    - **Jornadas y horas:** se corrigen los cálculos de turnos, horas extra, bolsas, balances, días de standby y validaciones.
    - **Nóminas:** se corrigen los balances, los suplementos, los precios por hora, los embargos, los finiquitos y la generación de nóminas.
    - **Planificación:** se aplican correctamente los descansos elegidos, los días libres, los días especiales y los turnos que cruzan la medianoche.
    - **Gastos e importaciones:** se respetan las reglas de gasto y se corrigen la eliminación de recibos y la importación de fichajes desde Excel.
    - **Informes e integraciones:** se corrigen los periodos y validaciones de informes, y la gestión de identificadores y motivos en Kapri y los correos.
    - **Plataforma y WebAPI:** se corrigen traducciones, listas de días, coordenadas, consultas y compatibilidad con SQL Server 2016; la actualización ya no se detiene por el registro de QR.

## Obsoleto

- **Recalcular precios:** se retira el botón porque la acción ya no estaba disponible.
- **Pantallas y vistas:** se eliminan las que ya no se utilizan.
- **Modificación masiva de horas:** se retira el botón del balance.
