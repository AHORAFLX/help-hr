# Versión 10.0

Sebastian HR 10.0 amplía la gestión de ausencias y reservas, y facilita el acceso a la ayuda y la conexión con asistentes de IA. También renueva la plataforma y mejora el control horario, los informes y la experiencia de uso.

## Lo más destacado

### Permisos por horas

Ahora puedes configurar cada tipo de permiso para solicitarlo por días, por horas o de ambas formas. Las horas no se descuentan como días y, tanto si son retribuidas como si no, se incluyen en la exportación de nómina y en el cálculo de la jornada.

[Más información: horas de vacaciones](../horas/horas-de-vacaciones.es.md)

### Ayuda dentro de la aplicación

Abre la ayuda desde el botón de la barra superior y consulta las instrucciones sin salir de la pantalla en la que estás. La guía adapta el contenido a tu perfil: empleado, o personal de RR. HH. y responsable.

### Visibilidad de noticias

Decide quién puede ver las noticias de cada categoría mediante reglas por área, empresa, oficina, equipo o empleado. Si una categoría no tiene reglas, seguirá siendo visible para todos; si las tiene, bastará con cumplir una de ellas.

### Reservas periódicas de recursos

Reserva varios recursos en una sola operación y repite la reserva cada cierto número de días, semanas, meses o años. Puedes elegir fechas concretas o una posición del mes, excluir fines de semana y festivos, y revisar los conflictos antes de corregirlos sin volver a rellenar el formulario.

### Conexión con asistentes de IA

Conecta un asistente compatible con MCP para consultar datos y realizar gestiones con instrucciones en lenguaje natural, siempre dentro de los permisos de tu perfil. Un administrador debe habilitar MCP en la WebAPI y autorizar a los usuarios; después, cada persona conecta su asistente e inicia sesión.

[Más información: WebAPI e integraciones](../integraciones/web-api.es.md)

### Actualización de la plataforma

Sebastian HR funciona ahora sobre Flexygo 10. Esta actualización renueva, entre otros elementos, los calendarios anuales de vacaciones y ausencias, para que puedas seguir gestionando estos periodos en una plataforma actualizada.

## Otras novedades

### Ausencias y solicitudes

- **Gestión de ausencias:** asigna desde la lista de ausencias no planificadas el tipo de ausencia que corresponda.
- **Límites de solicitud:** establece un mínimo y un máximo de días para cada solicitud de ausencia.
- **Horas teóricas:** indica si una ausencia no remunerada debe descontarse de las horas teóricas.
- **Cancelaciones:** las cancelaciones de ausencias tienen su propio tipo de solicitud, separado del de vacaciones.
- **Avisos de solicitud:** los correos de vacaciones y ausencias incluyen las fechas solicitadas y el tipo de solicitud.

### Fichajes y jornadas

- **Descansos:** una nueva incidencia avisa si el descanso fichado supera el previsto en el turno.
- **Gestión diaria:** ignora o reactiva varios fichajes a la vez y filtra los días con fin de turno automático.
- **Terminales Kapri:** conecta terminales Kapri de Kimaldi para fichar con tarjetas NFC o códigos QR. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/terminales-kapri.es.md)
- **Inserciones de fichaje:** al aceptar una inserción, se actualizan al momento la jornada y sus incidencias.
- **Punto de acceso:** puedes mostrar el código que estás escribiendo aunque normalmente aparezca oculto. [Más información](../fichajes-y-jornadas/donde-fichan-los-empleados/punto-de-acceso.es.md)

### Turnos y planificación

- **Incidencias de turno:** respetan las tolerancias y permiten comparar las horas trabajadas con las previstas. [Más información](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/incidencias-en-el-dashboard.es.md)
- **Detección de descansos:** los descansos entre jornadas y las pausas tras más de seis horas se detectan sin esperar a validar la jornada. [Más información](../turnos-y-planificacion/descanso-minimo-de-turno.es.md)
- **Modo LITE:** consulta los tipos de patrón desde el menú Mantenimiento. [Más información](../introduccion/ediciones-lite-y-pro.es.md)

### Gastos e informes

- **Justificantes de gastos:** desde el móvil, añade líneas a un parte de gastos con un formulario y adjunta los justificantes.
- **Foto de ticket:** el asistente puede adjuntar la foto de un ticket a una línea de gasto.
- **Informes de fichajes:** genera informes desde la gestión agrupada mensual o semanal. [Más información](../informes/catalogo-de-informes.es.md)
- **Libro de Registro de Jornada:** incluye un desglose diario de ausencias y permisos, con un resumen por tipo. [Más información](../informes/informes-de-control-horario.es.md)

### Plataforma y experiencia de uso

- **Modo mantenimiento:** los administradores pueden activarlo desde el menú superior.
- **Aplicación instalable:** instala Sebastian HR en el ordenador o el móvil desde el navegador.
- **Inicio de sesión:** la pantalla de acceso tiene un diseño renovado.
- **Avisos y cuadros de diálogo:** muestran un diseño nuevo con un color y un icono para cada tipo.

### WebAPI

- **Notificaciones:** las integraciones pueden consultar el listado y marcar notificaciones como leídas. [Más información](../integraciones/web-api.es.md)
- **Noticias:** las integraciones pueden marcar una noticia como leída y consultar su estado de lectura. [Más información](../integraciones/web-api.es.md)
- **Permisos de procesos:** las llamadas a procesos requieren la colección y aplican los permisos del usuario. [Más información](../integraciones/web-api.es.md)

### En actualizaciones posteriores

- **Ausencias:** Consulta con el asistente las vacaciones y los permisos de tu equipo y de las personas a tu cargo.
- **WebAPI:** La documentación de la Web API incluye información sobre ausencias no planificadas y parámetros de MCP.
- **WebAPI:** Los asistentes de IA pueden identificar quién tenía que fichar y no lo hizo.
- **Ausencias:** Puedes modificar las vacaciones y ausencias directamente desde su ficha.
- **Ausencias:** Puedes definir si el cómputo de cada tipo de permiso incluye fines de semana y festivos.
- **Contratos:** Puedes finalizar contratos LITE desde la lista o la ficha y bloquear a la vez al empleado y a sus usuarios.
- **Contratos:** Puedes cambiar la oficina de un contrato desde una fecha y consultar el historial de oficinas.
- **Empleados:** La página del código QR y el correo que lo incluye ofrecen acceso directo a Google Play y App Store.
- **Empleados:** La lista de empleados de LITE permite bloquear los usuarios asociados a empleados bloqueados.
- **Empleados:** Puedes solicitar confirmación de lectura de documentos personales y consultar el estado de cada empleado.
- **Fichajes:** Consulta y descarga el resumen mensual de horas extra, con información de su calificación y avisos actualizados sobre excesos y topes.
- **Fichajes:** La app valida los permisos, la IP y la secuencia al registrar fichajes, y permite consultar incidencias de empleados.
- **Fichajes:** El resumen mensual identifica los días en que la salida se ha generado automáticamente.
- **Herramientas internas:** El asistente de datos de prueba genera más contenidos y evita crear fichajes posteriores a la hora de ejecución.
- **Informes:** Consulta las horas extra en un resumen PDF que admite nombres y convenios largos.
- **Inicio de sesión:** Accede a la aplicación con un código QR recibido al confirmar tu email, con mayor seguridad y sin depender de terminales Kapri.
- **Jornadas:** Gestiona los excesos de jornada desde una lista y clasifícalos por convenio antes de calcular la nómina.
- **Noticias:** Al leer un mensaje en la aplicación, su notificación también queda marcada como leída.
- **Notificaciones:** Las notificaciones de solicitudes aceptadas ahora llevan a la vista de la solicitud.
- **Notificaciones:** La aplicación incorpora notificaciones push para dispositivos.
- **Nóminas:** Los nuevos ajustes de nómina y los periodos de turno proponen la fecha correcta.
- **Plataforma:** La base de datos de Sebastian HR vuelve a ser compatible con SQL Server 2016.
- **Plataforma:** La página de mantenimiento ofrece temas y juegos estacionales en el idioma del usuario, con opciones para que los administradores configuren las temporadas.
- **WebAPI:** Puedes consultar el listado actualizado de la WebAPI y su colección de Postman.
- **WebAPI:** La API permite buscar clientes por subcadena, sin distinguir mayúsculas ni tildes.
- **WebAPI:** La WebAPI aplica las reglas de los formularios al crear y actualizar gastos.
- **WebAPI:** La WebAPI devuelve una respuesta negativa cuando Sebastian HR está en mantenimiento.
- **WebAPI:** Puedes adjuntar documentos a las ausencias y consultar parte de su configuración mediante la WebAPI.
- **WebAPI:** La WebAPI permite añadir imágenes al crear o actualizar noticias y sugerencias.
- **WebAPI:** La WebAPI permite consultar el cumplimiento de las reglas de teletrabajo por empleado y mes.
- **WebAPI:** El resumen anual de jornada de la WebAPI ofrece los mismos datos que el de Sebastian HR.
- **WebAPI:** Al insertar fichajes mediante la WebAPI, el servidor se encarga de cancelar la operación cuando corresponde.
- **WebAPI:** La WebAPI permite consultar qué opciones están disponibles para la aplicación.
- **WebAPI:** La WebAPI permite gestionar usuarios de puntos de acceso con permisos limitados.

## Correcciones

??? note "Ver las correcciones de esta versión"

    - **Aprobaciones:** se guardan los flujos para todos los tipos de solicitud, se unifican los comentarios y las listas filtran por tipo; también se resuelven correctamente las validaciones.
    - **Ausencias y vacaciones:** vuelven a funcionar los cálculos de horas, las solicitudes y cancelaciones, la inserción de fichajes planificados y las opciones de cada fila.
    - **Empleados:** se corrigen la edición de empleados y contratos, los permisos de acceso, los cursos, las notificaciones, los documentos y la información visible en las fichas.
    - **Fichajes:** vuelven a funcionar el punto de acceso y las acciones de gestión; se corrigen las solicitudes, las zonas horarias, los turnos nocturnos y la actualización de pantalla.
    - **Incidencias y jornadas:** se corrigen el cálculo de jornadas, los descansos, los días libres, la planificación, los festivos y la resolución de incidencias.
    - **Informes:** vuelven a respetarse los periodos y filtros elegidos, y se muestran correctamente las fechas y las ausencias en los informes y calendarios.
    - **Navegación:** se corrigen los formularios y menús en ventanas deslizantes y en dispositivos móviles, y vuelve a funcionar la apertura de acciones disponibles.
    - **Instalación e integraciones:** funcionan las importaciones de Excel y las conexiones con AHORA ERP y el Canal de Denuncias; los paquetes ya no incluyen documentos subidos.
    - **Contratos y nóminas:** la lista de contratos muestra correctamente todos los salarios.
    - **WebAPI y traducciones:** se corrigen los datos de las sugerencias y las traducciones de tipos de solicitud y fichaje.
    - **Ausencias:** Al eliminar una solicitud o días de ausencia, también se eliminan sus documentos asociados.
    - **Empleados:** La fecha de fin de un contrato ya no queda vacía al modificarlo.
    - **Fichajes:** El teclado numérico del punto de acceso ya no abre el teclado en pantalla de la tablet.
    - **Fichajes:** Los fichajes de entrada anteriores al turno y fuera de la tolerancia ya no se redondean al cuarto superior cuando corresponde aplicar el redondeo del turno.
    - **Fichajes:** Puedes enviar a la bolsa las horas extra validadas aunque el convenio no las calcule.
    - **Informes:** Los informes cuentan solo las horas extra validadas y muestran las horas fichadas reales.
    - **Aprobaciones:** Al aprobar cambios personales, solo se actualizan los campos solicitados; además, se mantienen las validaciones de ausencias y se aclara el arrastre de vacaciones.
    - **Aprobaciones:** La gestión masiva omite las solicitudes que no te corresponde validar, en lugar de aceptarlas o dejarlas sin validador.
    - **Aprobaciones:** Las solicitudes se asignan correctamente a responsables de departamento, supervisores y líderes de grupo.
    - **Aprobaciones:** Las solicitudes genéricas admiten tipos identificados mediante texto.
    - **Aprobaciones:** Puedes aprobar una modificación de fichaje aunque no hayas cambiado la hora.
    - **Aprobaciones:** Las solicitudes se aprueban automáticamente si el paso no tiene ningún validador asignado.
    - **Ausencias:** Los empleados solo pueden solicitar cancelaciones de ausencias en su propio nombre.
    - **Ausencias:** Al eliminar una solicitud o días de ausencia, también se eliminan sus documentos adjuntos.
    - **Ausencias:** Las opciones para registrar ausencias no planificadas y generar fichajes relacionados quedan limitadas a los gestores.
    - **Ausencias:** Un justificante adjunto a un día basta para aprobar una solicitud de ausencia de varios días.
    - **Ausencias:** Al borrar una solicitud de vacaciones se comprueban todos sus días y se respeta la opción de no limitar días pasados.
    - **Ausencias:** La primera compensación del año ya tiene en cuenta el saldo de la bolsa de horas.
    - **Ausencias:** El derecho anual de vacaciones ya no suma días duplicados cuando coinciden dos contratos.
    - **Contratos:** Los avisos al cerrar contratos PRO o bloquear usuarios reflejan correctamente si la operación se ha realizado.
    - **Contratos:** Los contratos discontinuos con varios periodos muestran los datos correctos para cada fecha.
    - **Despliegue:** La actualización ya no se detiene por un error en el registro del proceso de generación de QR.
    - **Empleados:** Las sugerencias de nombre de usuario funcionan también con SQL Server 2016.
    - **Empleados:** Al editar un contrato, la fecha de fin se conserva y el empleado no permanece activo por error.
    - **Empleados:** Un control de acceso deshabilitado ya no oculta empleados a responsables ni a usuarios de RR. HH.
    - **Empleados:** En caso de empate, se da prioridad al contrato más antiguo.
    - **Fichajes:** El acceso al Libro de Registro de Jornada se limita a los registros propios o de las personas que gestiona cada responsable.
    - **Fichajes:** Puedes cambiar la fecha de los fichajes seleccionados desde la lista.
    - **Fichajes:** El aviso de fichaje no guardado abre los fichajes del mes correspondiente al empleado.
    - **Fichajes:** El recuadro para fichar del inicio deja de recargarse repetidamente al recibir avisos.
    - **Fichajes:** La restricción por IP al fichar comprueba la IP real del empleado y valida las direcciones y rangos configurados.
    - **Fichajes:** Los fichajes de madrugada y los turnos que cruzan la medianoche contabilizan correctamente las horas nocturnas.
    - **Fichajes:** Las reglas de localización requerida o desactivada se aplican correctamente al fichar.
    - **Fichajes:** Los fichajes nuevos en una jornada consolidada reciben el turno que les corresponde.
    - **Fichajes:** Los pares de fichajes y el balance tienen en cuenta correctamente el destajo.
    - **Fichajes:** Al mover un fichaje a otro día, se le asigna el turno correspondiente a la nueva fecha.
    - **Fichajes:** La carga masiva avisa si incluye fichajes de empleados inexistentes y guarda la misma información que un fichaje individual.
    - **Fichajes:** Los fichajes movidos manualmente a otra jornada ya no vuelven a la anterior al registrar otro fichaje.
    - **Fichajes:** Los fichajes simultáneos de empleados distintos ya no se pierden por bloqueos.
    - **Fichajes:** Los fichajes ya no se pierden por valores vacíos o decimales con coma en los ajustes de jornada.
    - **Gastos:** Las líneas de gasto respetan las reglas del tipo de gasto y kilometraje y pernocta solo admiten «Sin pago».
    - **Gastos:** Al eliminar un recibo, también se eliminan sus documentos asociados.
    - **Importación:** La importación de empleados desde Excel interpreta correctamente las fechas de nacimiento.
    - **Importación:** La importación de contratos desde Excel interpreta correctamente la fecha de inicio y avisa si está vacía o no es válida.
    - **Importación:** La importación de fichajes desde Excel conserva los registros ignorados e interpreta correctamente las fechas en formato ISO.
    - **Informes:** El Libro de Registro de Jornada muestra correctamente los nombres largos.
    - **Informes:** Los informes de incumplimiento de localización solicitan el mes antes de generarse.
    - **Informes:** El pulso de clima muestra las semanas ISO correctas y la validación de documentos reconoce los NIE con X, Y o Z.
    - **Integraciones:** Los fichajes de Kapri y los correos de aprobación gestionan correctamente identificadores y motivos con comillas.
    - **Jornadas:** El recálculo de guardias incluye los periodos de contratos discontinuos que empiezan y terminan dentro del intervalo.
    - **Jornadas:** El límite semanal de incidencias se calcula de lunes a domingo, también en las semanas que cruzan de año.
    - **Jornadas:** La generación y el recálculo de jornadas funcionan correctamente con varios contratos o cambios de horario.
    - **Jornadas:** El cálculo de horas extra fuera del turno respeta el mínimo de minutos por tramo y la exclusión de tramos ajenos al turno.
    - **Jornadas:** Los días de standby se pueden validar aunque no tengan fichajes.
    - **Jornadas:** Al deshacer la validación de una jornada, las solicitudes de horas extra vuelven al estado solicitado.
    - **Jornadas:** Las solicitudes de horas extra pendientes, rechazadas o anuladas ya no se incluyen en el balance.
    - **Jornadas:** El traspaso de saldo de un contador ya no permite importes negativos.
    - **Jornadas:** Deshacer una bolsa de horas conserva los días y las horas, y evita liquidarla dos veces.
    - **Jornadas:** Las horas planificadas y teóricas ya no pueden resultar negativas por exceso de ausencias.
    - **Jornadas:** Se calculan correctamente las horas nocturnas cuando un par de fichajes abarca toda la franja nocturna.
    - **Navegación:** Se corrigen las traducciones de varias pantallas, incluidos los informes Excel de fichajes y el menú de mantenimiento.
    - **Notificaciones:** El envío de notificaciones llega ahora a todos los responsables indicados.
    - **Nóminas:** La limpieza de nóminas conserva los datos existentes y las columnas de corrección.
    - **Nóminas:** El balance mensual y la compensación de bolsas procesan correctamente los días y las descripciones.
    - **Nóminas:** Los cálculos de embargos y finiquitos tienen en cuenta los contratos, la vigencia y los periodos aplicables.
    - **Nóminas:** Las horas extra descuentan el destajo y el selector de nómina solo ofrece el tipo ordinario.
    - **Nóminas:** Los suplementos condicionales ya no incluyen horas extra rechazadas o anuladas.
    - **Nóminas:** El precio de las horas conserva el valor del contrato o del puesto si la categoría no tiene un coste configurado.
    - **Nóminas:** El balance calcula correctamente el importe de las horas extra, también en jornadas parciales.
    - **Nóminas:** Los días validados sin contrato solo pasan a balanceados si tienen una fila de balance.
    - **Nóminas:** El balance valora también las ausencias computables de día completo.
    - **Planificación:** Al cambiar el horario de un día, se aplican los descansos elegidos en el diálogo.
    - **Planificación:** Los días sin tramo de un turno de grupo se reconocen como días libres.
    - **Planificación:** Los días especiales de un turno cuentan aunque no tengan un tramo semanal definido.
    - **Planificación:** Los turnos y las reglas ya no se desplazan de día cuando cambia el idioma del sistema.
    - **Planificación:** Las reglas de horario que cruzan la medianoche ahora terminan al día siguiente.
    - **Plataforma:** Se corrige la inicialización de contadores creados manualmente.
    - **Plataforma:** El título «Configuration» de los módulos ya aparece traducido al catalán, francés e italiano.
    - **Plataforma:** Los textos traducidos vuelven a mostrar correctamente los acentos y los signos.
    - **Plataforma:** Las listas de días admiten periodos más largos y unas coordenadas sin coma ya no provocan un error en la vista.
    - **Seguridad:** Los empleados solo pueden consultar sus propias bolsas de horas y horas extras; RR. HH. y responsables conservan las acciones de gestión.
    - **Seguridad:** La gestión de usuarios queda limitada a RR. HH. y administradores, que no pueden modificar cuentas administradoras.
    - **WebAPI:** Se abren los incrementos por atributo de un coste de categoría y la WebAPI devuelve los recuentos correctos.
    - **WebAPI:** El asistente solo muestra las vacaciones de equipos privados a su responsable.
    - **WebAPI:** La WebAPI puede consultar el control anual de incumplimientos de ubicación en SQL Server 2016.

## Obsoleto

- **Fichajes:** Se retira el botón «Recalcular precios», que ya no estaba disponible.
- **Navegación:** Se eliminan pantallas y vistas que ya no se utilizan.
- **Nóminas:** Se retira del balance el botón «Modificación masiva de horas».
