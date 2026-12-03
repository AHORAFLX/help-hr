# Versión 10.1

Sebastian HR 10.1 incorpora nuevas opciones de acceso, notificaciones y mantenimiento, y amplía lo que puedes hacer mediante la WebAPI. También ajusta la gestión de ausencias, fichajes y nóminas, y corrige cálculos y procesos de uso diario.

## Otras novedades

### Acceso y plataforma

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin necesidad de terminales Kapri.
- **Juegos de temporada:** la página de mantenimiento muestra juegos en el idioma del usuario y permite configurar las temporadas.

### Notificaciones y comunicación

- **Notificaciones:** la aplicación incorpora notificaciones push con las personalizaciones necesarias. Al leer un mensaje en la aplicación, su notificación también queda marcada como leída. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)

### Ausencias y fichajes

- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones y se aplican únicamente a los empleados seleccionados que pueden ver. [Más información](../ausencias-y-vacaciones/restricciones-de-ausencias.es.md)
- **Resumen de fichajes:** el resumen mensual distingue los días en que la salida se generó automáticamente.

### Nóminas y jornadas

- **Fechas propuestas:** los nuevos ajustes de nómina y los periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Inserción de fichajes:** el servidor cancela la inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)

### WebAPI: ausencias y opciones

- **Documentos de ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta mediante la WebAPI qué opciones están disponibles para la aplicación. [Más información](../integraciones/web-api.es.md)

### WebAPI: consultas y contenido

- **Teletrabajo:** consulta el cumplimiento mensual de las reglas de teletrabajo por empleado mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona mediante la WebAPI usuarios con permisos limitados para los puntos de acceso. [Más información](../integraciones/web-api.es.md)
- **Noticias y sugerencias:** añade imágenes al crear o actualizar noticias y sugerencias mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento y resúmenes:** la WebAPI responde negativamente durante el mantenimiento y ofrece un resumen anual de jornada con los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** los cambios personales solo actualizan los campos solicitados; las solicitudes se asignan y validan correctamente, y la gestión masiva omite las que no te corresponden.
    - **Ausencias y vacaciones:** se corrigen la gestión de adjuntos, justificantes, límites de días pasados, compensaciones de horas y el cálculo del derecho anual.
    - **Empleados y contratos:** se conservan las fechas de fin, se muestran los empleados según los permisos y, en caso de empate, se prioriza el contrato más antiguo.
    - **Fichajes:** vuelven a funcionar correctamente los avisos, las restricciones por IP y ubicación, los turnos nocturnos, las cargas masivas y el registro simultáneo.
    - **Jornadas y contadores:** se corrigen los cálculos semanales y nocturnos, las horas extra, los días de standby, los balances y las operaciones de bolsa de horas.
    - **Nóminas:** se corrigen la limpieza de datos, los balances, embargos, finiquitos, nóminas extra y complementarias, y la valoración de horas y ausencias.
    - **Planificación:** se respetan los descansos elegidos, se reconocen los días libres y especiales, y los turnos y reglas mantienen sus días y horas correctos.
    - **Informes:** se corrigen la selección del mes, las semanas ISO de fin de año y la validación de NIE que empiezan por X, Y o Z.
    - **WebAPI e integraciones:** se corrigen consultas, recuentos y accesos a datos; también se gestionan correctamente los identificadores y motivos con comillas.
    - **Plataforma, importación y gastos:** se corrigen traducciones, listas de días, la vista con coordenadas, la actualización, la importación de fichajes y la eliminación de recibos con sus documentos.

## Obsoleto

- Se retira el botón «Recalcular precios» de fichajes, ya que la acción no estaba disponible; no se indica una alternativa.
- Se eliminan las pantallas y vistas que ya no se utilizan; no se indica una alternativa.
- Se retira del balance el botón «Modificación masiva de horas»; no se indica una alternativa.
