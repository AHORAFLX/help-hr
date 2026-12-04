# Versión 10.1

Sebastian HR 10.1 mejora la gestión de documentos de empleados y amplía las opciones de acceso, notificaciones y WebAPI. También incorpora ajustes para nóminas y turnos, junto con correcciones en fichajes, jornadas y otros procesos.

## Lo más destacado

### Confirmación de documentos

Pide a los empleados que confirmen con un clic que han recibido y leído sus documentos, y consulta quién ha confirmado y quién tiene tareas pendientes. Puedes filtrar y exportar el estado, y enviar avisos para recordarlo. Cada documento se envía para firmar o para confirmar su lectura, no para ambas cosas.

![Confirmación de documentos](../docs_assets/images/notas-de-version/version-10-1/personal-documents-read-confirmation.png)

[Más información: confirmación de entrega](../documentos-y-comunicacion/confirmacion-de-entrega.es.md)

## Otras novedades

### Acceso y notificaciones

- **Acceso con QR:** inicia sesión con un código QR más seguro, incluido en el correo de confirmación y sin depender de terminales Kapri.
- **Notificaciones push:** recibe notificaciones push en la aplicación. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Mensajes leídos:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)

### Ausencias

- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones y solo afectan a los empleados seleccionados que pueden ver.

### Fichajes y nóminas

- **Resumen mensual de fichajes:** identifica los días en que la salida se generó automáticamente. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/cierre-automatico-de-fichajes-pendientes.es.md)
- **Fechas de nómina y turnos:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)

### Plataforma

- **Juegos de mantenimiento:** la página de mantenimiento muestra juegos estacionales en el idioma del usuario y permite configurar sus temporadas.

### WebAPI

- **Ausencias:** adjunta documentos a las ausencias y consulta parte de su configuración mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Teletrabajo:** consulta por empleado el cumplimiento mensual de las reglas de teletrabajo. [Más información](../integraciones/web-api.es.md)
- **Opciones de la aplicación:** consulta mediante la WebAPI qué opciones están disponibles. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** gestiona usuarios con permisos limitados mediante la WebAPI. [Más información](../integraciones/web-api.es.md)
- **Noticias e imágenes:** añade imágenes al crear o actualizar noticias y sugerencias. [Más información](../integraciones/web-api.es.md)
- **Mantenimiento e informes:** la WebAPI responde negativamente durante el mantenimiento y ofrece un resumen anual de jornada con los mismos datos que la aplicación. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** el servidor cancela la inserción cuando corresponde. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** vuelven a funcionar correctamente la asignación y validación de solicitudes, la gestión masiva y las aprobaciones de cambios personales y fichajes.
    - **Ausencias:** se corrigen la eliminación de documentos asociados, la aprobación con justificantes, el borrado de vacaciones y los cálculos de bolsas y días anuales.
    - **Empleados y contratos:** se corrigen las sugerencias de usuario, las fechas de fin, la visibilidad según permisos y la elección del contrato en caso de empate.
    - **Fichajes:** vuelven a funcionar correctamente los avisos, restricciones, turnos nocturnos, carga masiva, cambios de jornada y registro simultáneo; también se evita perder fichajes por errores de configuración.
    - **Jornadas y horas:** se corrigen los límites semanales, los cálculos de horas nocturnas y extra, las validaciones, los balances, las bolsas y el traspaso de saldos.
    - **Nóminas:** se corrigen la limpieza de datos, los balances y compensaciones, embargos, finiquitos, nóminas extra, precios por hora y suplementos.
    - **Planificación:** vuelven a aplicarse los descansos elegidos y se reconocen correctamente los días libres, especiales y las reglas que cruzan la medianoche.
    - **Informes e importaciones:** se corrigen el periodo de los informes de ubicación, las semanas ISO y la validación de NIE; la importación Excel conserva registros e interpreta las fechas ISO.
    - **Plataforma y actualización:** se resuelve un bloqueo de actualización y vuelven a mostrarse correctamente las traducciones, las listas de días y las coordenadas.
    - **Integraciones y otros procesos:** se corrigen notificaciones a responsables, documentos de recibos, valores con comillas en Kapri y correos, y varias consultas de la WebAPI.

## Obsoleto

- **Fichajes:** se retira «Recalcular precios» porque la acción ya no estaba disponible; no se indica una alternativa.
- **Navegación:** se eliminan pantallas y vistas que ya no se utilizan; no se indica una alternativa.
- **Nóminas:** se retira del balance «Modificación masiva de horas»; no se indica una alternativa.
