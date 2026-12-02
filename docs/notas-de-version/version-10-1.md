# Versión 10.1

Sebastian HR 10.1 incorpora notificaciones push y nuevas opciones para la WebAPI, y añade ajustes para nóminas y temporadas. También mejora la gestión de ausencias y fichajes, y corrige cálculos y procesos en distintas áreas.

## Otras novedades

### Notificaciones y noticias

- **Notificaciones push:** recibe avisos push con las personalizaciones necesarias. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Lectura de mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Imágenes en noticias:** las integraciones pueden añadir imágenes al crear o actualizar noticias y sugerencias. [Más información](../integraciones/web-api.es.md)

### Ausencias y WebAPI

- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y solo afectan a los empleados seleccionados que pueden ver.
- **Documentos de ausencia:** la WebAPI permite adjuntar documentos a las ausencias y consultar parte de su configuración. [Más información](../integraciones/web-api.es.md)

### Nóminas y fichajes

- **Fechas propuestas:** los nuevos ajustes de nómina y los periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Resumen mensual:** identifica los días en que el fichaje de salida se generó automáticamente.

### Plataforma y acceso

- **Página de mantenimiento:** ofrece temas y juegos de temporada, y permite a los administradores configurar las temporadas.
- **Acceso con QR:** el inicio de sesión con códigos QR de empleados es más seguro y ya no depende de terminales Kapri. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/punto-de-acceso.es.md)

### Opciones de la WebAPI

- **Teletrabajo:** consulta el cumplimiento mensual de las reglas por empleado. [Más información](../integraciones/web-api.es.md)
- **Opciones de aplicaciones:** consulta las opciones disponibles para una aplicación. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona mediante la WebAPI usuarios con permisos limitados. [Más información](../integraciones/web-api.es.md)

### Informes y operaciones de la WebAPI

- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que el resumen de Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** la WebAPI tramita en el servidor la cancelación de una inserción. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** las solicitudes se asignan y validan correctamente; las aprobaciones masivas respetan tus permisos y actualizan solo los datos solicitados.
    - **Ausencias:** se corrigen la gestión de documentos, los justificantes, las vacaciones y los cálculos de compensaciones y derechos anuales.
    - **Empleados y contratos:** se conservan las fechas de fin, se muestran los empleados adecuados y se resuelven correctamente los empates entre contratos.
    - **Fichajes:** vuelven a funcionar correctamente el registro, la edición y la importación de fichajes, junto con sus restricciones, turnos y cálculos horarios.
    - **Gastos e importación:** al borrar recibos se eliminan sus documentos asociados, y la importación desde Excel conserva registros e interpreta bien las fechas.
    - **Informes e integraciones:** se corrigen la selección de periodos, las semanas ISO, la validación de NIE y el tratamiento de identificadores y comillas.
    - **Jornadas y horas extra:** se corrigen cálculos, balances, bolsas de horas y validaciones, incluidos los turnos nocturnos y las jornadas con varios contratos.
    - **Nóminas:** se corrigen la limpieza de datos, los balances, las horas extra, los suplementos y los cálculos de embargos, finiquitos y pagas.
    - **Planificación:** los descansos elegidos se aplican al cambiar horarios, y se reconocen correctamente los días libres, especiales y los turnos que cruzan la medianoche.
    - **Plataforma y WebAPI:** se corrigen la visualización de textos traducidos y listas de días, además de consultas y datos expuestos por la WebAPI.
