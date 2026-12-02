# Versión 10.1

Sebastian HR 10.1 añade opciones para las notificaciones, la gestión de ausencias y la WebAPI. También mejora el acceso y el control horario, y corrige cálculos y gestiones de jornadas, nóminas y contratos.

## Otras novedades

### Comunicación y avisos

- **Notificaciones push:** la aplicación incorpora notificaciones push con las personalizaciones necesarias. [Más información](../documentos-y-comunicacion/configuracion-de-notificaciones.es.md)
- **Mensajes:** al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Imágenes en noticias:** la WebAPI permite añadir imágenes al crear o actualizar noticias y sugerencias. [Más información](../integraciones/web-api.es.md)

### Ausencias y teletrabajo

- **Documentos de ausencia:** la WebAPI permite adjuntar documentos a las ausencias y consultar parte de su configuración. [Más información](../integraciones/web-api.es.md)
- **Reglas de teletrabajo:** la WebAPI permite consultar su cumplimiento mensual por empleado. [Más información](../integraciones/web-api.es.md)
- **Ausencias no planificadas:** solo los gestores pueden usar estas opciones, y se aplican únicamente a los empleados seleccionados que pueden ver. [Más información](../ausencias-y-vacaciones/restricciones-de-ausencias.es.md)

### Plataforma y acceso

- **Juegos estacionales:** la página de mantenimiento ofrece juegos en el idioma del usuario y permite configurar sus temporadas. [Más información](../sabias-que/puedes-cerrar-el-calendario-en-temporada-alta.es.md)
- **Acceso con QR:** el acceso mediante códigos QR de empleados es más seguro y ya no depende de terminales Kapri.

### Nóminas y control horario

- **Fechas propuestas:** los nuevos ajustes de nómina y periodos de turno proponen la fecha correcta. [Más información](../nominas/ajustes-de-nomina.es.md)
- **Resumen mensual de fichajes:** identifica los días en que la hora de salida se generó automáticamente.

### WebAPI para administración

- **Opciones de aplicación:** la WebAPI permite consultar las opciones disponibles para una aplicación. [Más información](../integraciones/web-api.es.md)
- **Usuarios de puntos de acceso:** la WebAPI permite gestionarlos con permisos limitados. [Más información](../integraciones/web-api.es.md)

### Informes y operaciones de la WebAPI

- **Resumen anual de jornada:** la WebAPI ofrece los mismos datos que Sebastian HR. [Más información](../integraciones/web-api.es.md)
- **Inserción de fichajes:** la WebAPI delega en el servidor la cancelación de la inserción. [Más información](../integraciones/web-api.es.md)

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se corrigen la asignación de solicitudes, la validación masiva y la aprobación de cambios de datos personales, fichajes y solicitudes genéricas.
    - **Ausencias y vacaciones:** se corrigen la eliminación de documentos, la aprobación con justificantes, los días pasados, las compensaciones y el cálculo del derecho anual.
    - **Empleados y contratos:** se conserva la fecha de fin del contrato, se mantiene la visibilidad de empleados y se resuelven correctamente los empates entre contratos.
    - **Fichajes:** vuelven a funcionar correctamente los avisos, las restricciones de IP y localización, los turnos nocturnos, los movimientos entre jornadas y la carga masiva.
    - **Jornadas y horas:** se corrigen los cálculos de incidencias, horas extra, noches, saldos y bolsas, además de la validación y el recálculo de jornadas.
    - **Nóminas:** se corrigen la limpieza de datos, los balances, los embargos, los finiquitos, los complementos y la valoración de horas y ausencias.
    - **Turnos y planificación:** los descansos elegidos, los días libres y especiales, los días de la semana y los turnos que cruzan medianoche se gestionan correctamente.
    - **Informes, importaciones y gastos:** se corrigen la selección de periodos, las semanas ISO, la validación de NIE, las fechas de Excel y la eliminación de documentos asociados.
    - **Plataforma e integraciones:** se corrigen traducciones, listas de días, coordenadas, identificadores y motivos con comillas; también mejora la compatibilidad de la WebAPI. [Más información](../integraciones/web-api.es.md)

## Obsoleto

- Se retira el botón «Recalcular precios» de fichajes porque la acción ya no estaba disponible. No se indica una alternativa.
- Se eliminan pantallas y vistas que ya no se utilizan. No se indica una alternativa.
- Se retira del balance el botón «Modificación masiva de horas». No se indica una alternativa.
