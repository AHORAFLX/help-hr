---
title: Calificación del exceso de jornada
---
# Calificación del exceso de jornada <span class="fh-version-tag hr-pro-mode" title="Disponible en modo pro">Pro</span>

!!! info "Novedad en la versión 10.1"

    Ahora puedes revisar los excesos en **Gestión de horas extras**: la lista muestra el turno, el fichaje real, el estado y quién y cuándo calificó cada exceso. Filtra por estado, destino, equipo, periodo o empleado, consulta los totales de los resultados y califica los pendientes desde **Acciones > Calificar como**. Cada exceso incluye un historial de cambios. Una vez calificado, no se puede editar ni borrar. Para descartarlo, usa **Desvalidar** y **No reconocer**, e indica un motivo.

    En modo PRO, cada responsable solo ve y califica a los empleados de su control de acceso. En **Mantenimiento > Registros de tiempo** también puedes configurar el contador, el máximo mensual de horas extra y los motivos para los excesos no reconocidos.

    ![Novedad en la versión 10.1](../docs_assets/images/calificacion-del-exceso.es/calificacion-del-exceso.png)

    ![Novedad en la versión 10.1](../docs_assets/images/calificacion-del-exceso.es/revision-del-exceso.png)

Cuando un empleado trabaja más tiempo del que marca su horario, ese tiempo de más es un **exceso de jornada**. Hasta ahora Sebastian HR lo convertía directamente en horas extra y el contrato decidía a dónde iban: al balance para pagarlas o a la bolsa de horas.

Pero no todo exceso es una hora extra. Puede ser una hora extra que se paga, una hora extra que se compensa con descanso, tiempo ordinario que se recupera otro día o, simplemente, tiempo que no es trabajo (alguien que llegó antes sin que nadie se lo pidiera, un olvido al fichar la salida...).

La **calificación del exceso** permite que un responsable decida qué es cada exceso:

- Todo exceso **nace pendiente** de calificar.
- Un responsable lo **califica**: entero o repartido en varias partes, cada una con su destino.
- Cada decisión queda registrada con **quién**, **cuándo** y, si no se reconoce, **por qué**.
- El **fichaje no se toca nunca**: calificar es una anotación aparte sobre el tiempo fichado.

<!-- TODO:captura: calificacion-del-exceso-lista-calificada.png · lista "Gestión de horas extras" con excesos pendientes y calificados: columna "Estado" con "Generado (Pago)", "Validado / Pago", "Validado / Descanso", "Rechazado / motivo" -->

## Por qué es importante

El registro de jornada obliga a guardar la hora real de entrada y de salida de cada día (art. 34.9 del Estatuto de los Trabajadores), pero no obliga a decir qué es cada minuto. El problema llega en una inspección: si el registro no distingue qué tiempo es trabajo efectivo, se presume que **todo** el tiempo fichado lo es, y es la empresa quien tiene que demostrar lo contrario.

Además, las horas extra tienen sus propias reglas (art. 35 del Estatuto de los Trabajadores):

- Hay que identificarlas, totalizarlas en cada nómina y dar copia del resumen al trabajador.
- Tienen un tope de 80 horas al año. No cuentan para el tope las compensadas con descanso dentro de los cuatro meses siguientes.
- Un exceso que se compensa dentro del periodo de referencia (flexibilidad, distribución irregular de la jornada) es jornada redistribuida, no hora extra.

La calificación da respuesta a todo esto: deja constancia de qué es cada exceso, con su autor y su motivo, sin modificar lo que se fichó.

!!! warning "El fichaje no cambia"
    Calificar, repartir o no reconocer un exceso nunca modifica los fichajes ni las horas trabajadas del día. La jurisprudencia es clara en que una validación no puede alterar lo que consta como trabajado: lo que se guarda es una decisión sobre ese tiempo, aparte del registro.

## Qué cambia respecto a la gestión de horas extra

La calificación es una capa encima de la [gestión de tiempo extra](gestion-de-tiempo-extra.es.md) que ya conoces. El cálculo no cambia: el exceso se sigue calculando al validar la jornada, con las mismas reglas del convenio (minutos mínimos, redondeo, cálculo sobre totales o por tramos) y con la regla de horas extras del contrato (factor y tipo de hora).

Lo que cambia es **qué pasa después del cálculo**:

| | Sin calificar el exceso (como hasta ahora) | Con **Calificar el exceso** activado en el convenio |
| --- | --- | --- |
| Cómo nace el exceso | **Validado** si está activada la validación automática o si el contrato es de balance diario; si no, **Generado** | Siempre **Generado** (pendiente), aunque haya validación automática o balance diario |
| A dónde va | Lo decide el contrato: balance diario → se paga; bolsa de horas → bolsa | Lo decide quien califica, registro a registro: pago, descanso o a compensar |
| Un mismo exceso a varios sitios | No | Sí, con **Repartir** |
| Tiempo que no es trabajo | Se rechaza con un comentario | Se marca como **no reconocido**, con un motivo de catálogo |
| Tiempo que se recupera otro día | No existe como tal; los contadores del turno que solo cuentan el exceso suman todo el exceso | Se califica **a compensar** y va al contador que indica el convenio |
| Nómina | Se calcula | No se calcula mientras haya excesos pendientes de calificar en el periodo |

## Si no activas la calificación

Sin **Calificar el exceso** en el convenio, el exceso se gestiona como hasta ahora:

- nace validado o pendiente, según la validación automática y el contrato;
- se paga en el balance o va a la bolsa de horas, según el contrato;
- la nómina no espera a que se califique nada.

Lo que sí cambia es la pantalla: **Gestión de horas extras** es la misma para todas las empresas, con las mismas acciones, califique o no el convenio. No hay un ajuste para ocultar las acciones de la calificación.

### A qué equivale cada botón de antes

| Antes | Ahora | Qué hace |
| --- | --- | --- |
| Validar | `Acciones > Calificar como > Destino del contrato` | Lo mismo que **Validar**: valida con el destino del contrato, pago si es de balance diario y descanso si es de bolsa de horas. |
| Rechazar | `Acciones > No reconocer` | Deja el exceso sin efecto. Ahora pide un motivo del catálogo; si ninguno encaja, elige **Otro** y escribe el comentario, como antes. |
| Desvalidar | `Acciones > Desvalidar` | Lo mismo que antes. Además, devuelve a pendiente lo no reconocido. |
| Anular | `Acciones > Desvalidar` y después `Acciones > No reconocer` | **Anular** ya no existe. Lo que se anuló antes se sigue viendo como **Anulado**. |
| Generar Bolsa de Horas | `Acciones > Generar Bolsa de Horas` | Lo mismo que antes: pasa a una bolsa lo validado con destino Descanso, que es el que da **Destino del contrato** en los contratos de bolsa de horas. |

**Pago**, **Descanso**, **A compensar** y **Repartir** son nuevos. No hace falta usarlos: sirven para dar a un exceso un destino distinto del que marca su contrato. **A compensar**, además, necesita un convenio con **Contador del tiempo a compensar**; sin él, avisa y no cambia nada.

### Qué hacer para trabajar como hasta ahora

1. Deja **Calificar el exceso** sin marcar en los convenios (`Mantenimiento > Contratos > Convenios colectivos`). Viene sin marcar.
2. Deja la **Validación automática del registro de horas extra** como la tenías (`Mantenimiento > Parámetros > Configuración`, grupo **App**). Con ella activada, el exceso sigue naciendo validado, con el destino del contrato.
3. En **Gestión de horas extras**, usa los botones de la tabla anterior en lugar de los de antes.

Así, cada exceso va donde iba: al balance del día si el contrato es de balance diario y a la bolsa de horas si es de bolsa.

### Lo que cambia aunque no califiques

Estas mejoras son para todas las empresas que gestionan horas extra, activen o no la calificación:

- **Cada hora extra validada guarda su destino**: Pago o Descanso, según el contrato del día. Las horas extra que ya estaban validadas recibieron el suyo automáticamente al actualizar.
- **El pago y la bolsa siguen al destino**, no al contrato. Si a un empleado con bolsa de horas se le valida un exceso como **Pago**, ese exceso se paga en el balance, y al revés.
- **Si el día ya tiene balance**, al validar o desvalidar un pago el balance de ese día se vuelve a generar solo. Si ese balance ya está en una nómina, la aplicación no deja hacer el cambio.
- **Solo se edita o se borra lo pendiente.** Una línea ya validada o no reconocida no se abre para editar: primero hay que desvalidarla.
- **La lista enseña más datos**: el turno y lo fichado de cada día, el tiempo en horas y minutos ("1h 38m"), el estado con su destino, quién lo decidió y cuándo, los totales de lo filtrado y el historial de cambios de cada línea. Ver [La lista de gestión de horas extras](#la-lista-de-gestion-de-horas-extras).
- **Cada responsable trabaja con su control de acceso.** Gestionan las horas extra los roles de administración, de Recursos Humanos y de Manager, y en la lista solo salen los empleados que cada uno puede ver. Ver [Quién puede calificar](#quien-puede-calificar).
- **Incidencias del tope.** Si el convenio tiene **Máximo de horas extras anuales** o **Máximo de horas extras mensuales**, la jornada del día en que se pasa del tope lleva una incidencia, y al validar por encima del tope sale un aviso. No bloquean nada. Ver [Incidencias del exceso y del tope](#incidencias-del-exceso-y-del-tope).
- **Lo que ve el empleado.** Ve sus horas extra en su Área personal, y en **Totales** de su jornada lo pendiente y lo no reconocido salen aparte de las horas ordinarias. Ver [Lo que ve el empleado](#lo-que-ve-el-empleado).
- **Resumen mensual de horas extra.** El empleado y RRHH pueden sacar el resumen del mes que pide el art. 35.5 del Estatuto de los Trabajadores. Ver [Resumen mensual de horas extra](#resumen-mensual-de-horas-extra).

Lo demás de este artículo (la nómina que espera, el margen de la incidencia del turno, el tiempo a compensar y los contadores del turno) solo se aplica a los convenios que califican.

## Conceptos

### Exceso de jornada

Es el tiempo que el empleado trabaja por encima de lo previsto en su jornada, calculado al validar el día. En la lista de horas extra se ve con dos tiempos:

| Tiempo | Qué es |
| --- | --- |
| Tiempo extra | Los minutos reales de exceso. En contratos a tiempo parcial son horas complementarias. |
| Computado | Los minutos reales multiplicados por el factor de la regla de horas extras (por ejemplo, ×1,5 en festivo). Es lo que se paga o se lleva a la bolsa. A tiempo parcial no hay factor. |

### Destinos

Calificar es elegir el destino de un exceso:

| Destino | Qué es | A dónde va | ¿Es hora extra? |
| --- | --- | --- | --- |
| **Pago** | Hora extra que se paga | Al balance del día y, con él, a la nómina | Sí: cuenta para el tope anual y para el resumen de la nómina |
| **Descanso** | Hora extra que se compensa con tiempo libre | A la bolsa de horas | Sí. Si se compensa en cuatro meses, no cuenta para el tope |
| **A compensar** | Tiempo ordinario que se recupera otro día (flexibilidad, distribución irregular) | A una línea del contador de horas que indica el convenio | No |

Y una cuarta salida, que no es un destino: **no reconocido**. Es tiempo fichado que no se considera trabajo y no va a ningún sitio, pero queda el motivo.

### Estados

| Estado | Qué significa en la calificación |
| --- | --- |
| **Generado** | Exceso calculado y pendiente de calificar. |
| **Solicitado** | Horas extra pedidas por el empleado o por su responsable, pendientes de calificar. |
| **Validado** | Calificado. Debajo del estado se ve el destino: Pago, Descanso o A compensar. |
| **Rechazado** | No reconocido. Debajo del estado se ve el motivo. |
| **Anulado** | Una calificación que se dejó sin efecto con **Anular**, una acción que ya no existe. Conserva el destino que tenía, para que se vea qué se anuló. |

Mientras un exceso está pendiente, debajo del estado aparece en gris y entre paréntesis el destino que le correspondería según su contrato, por ejemplo **(Pago)**. Es el que aplica `Calificar como > Destino del contrato`.

## Configuración

### Activar la calificación en el convenio

La calificación se activa por convenio colectivo, en `Mantenimiento > Contratos > Convenios colectivos`. Los campos nuevos aparecen debajo del bloque de horas extras y solo se ven con **Activar extras** marcado.

<!-- TODO:captura: calificacion-del-exceso-convenio.png · formulario del convenio con "Activar extras" marcado y los campos "Calificar el exceso", "Contador del tiempo a compensar" y "Máximo de horas extras mensuales" -->

| Campo | Descripción |
| --- | --- |
| Calificar el exceso | Si está marcado, el exceso de los empleados de este convenio nace pendiente de calificar. Si no, todo funciona como hasta ahora. |
| Contador del tiempo a compensar | Tipo de contador de horas al que van los excesos calificados **A compensar**. Sin él, la aplicación no deja calificar nada como "a compensar" para este convenio. |
| Máximo de horas extras mensuales | Límite mensual de horas extra pactado en el convenio (opcional). Al pasarlo, la jornada lleva la incidencia **Exceso horas extra mensuales**; ver [Incidencias del exceso y del tope](#incidencias-del-exceso-y-del-tope). Funciona también en los convenios que no califican. |

!!! warning "A quién afecta"
    La calificación se aplica a los empleados que tienen, en el contrato de ese día:

    - un convenio con **Activar extras** y **Calificar el exceso**;
    - tipo de salario **mensual** (el cálculo de horas extra solo se hace para el salario mensual);
    - en **Gestión de horas extras**, **Balance diario** o **Bolsa de horas**.

    Los contratos con **No gestionar** siguen sin generar horas extra, aunque el convenio califique.

### Motivos de exceso no reconocido

Cuando un exceso no se reconoce hay que decir por qué. Los motivos están en `Mantenimiento > Registros de tiempo > Motivos de exceso no reconocido`.

<!-- TODO:captura: calificacion-del-exceso-motivos.png · lista "Motivos de exceso no reconocido" con los cinco motivos de serie y las columnas "Código", "Descripción", "Comentario obligatorio" y "Activo" -->

La aplicación trae estos motivos de serie:

| Motivo | Cuándo usarlo |
| --- | --- |
| Entrada anticipada sin autorización | El empleado entró antes de su hora sin que se le pidiera. |
| Salida posterior sin autorización | El empleado se quedó después de su hora sin que se le pidiera. |
| Error de fichaje | El exceso viene de un fichaje mal hecho, por ejemplo una salida que se fichó tarde. |
| Tiempo no efectivo (pausas o asuntos personales sin fichar) | El empleado estaba en el centro, pero no trabajando. |
| Otro | Cualquier otro caso. Exige escribir un comentario. |

Cada motivo tiene dos marcas:

- **Comentario obligatorio**: si está marcada, al usar ese motivo hay que escribir un comentario.
- **Activo**: los motivos desactivados no se ofrecen al calificar, pero se conservan en lo ya calificado.

Puedes añadir tus propios motivos con el botón de nuevo de la lista, y desactivar los de serie que no uses. Las actualizaciones de la aplicación no tocan los motivos que añadas ni lo que desactives.

### Contador del tiempo a compensar

El tiempo calificado **A compensar** se anota en un contador de horas del empleado, del tipo que indique el convenio. Si el empleado no tiene un contador abierto de ese tipo, la aplicación lo crea. Los contadores funcionan como se explica en [Contadores de horas](contadores-de-horas.es.md).

!!! note "Contadores del turno que cuentan solo el exceso"
    Si un turno tiene un tipo de contador con **Contar sólo el exceso de trabajo**, hasta ahora ese contador sumaba todo el exceso del día. Con la calificación activada, ese contador ya no suma el exceso: al contador solo llega lo que se califica **A compensar**. Así el mismo tiempo no se cuenta dos veces. Los contadores del turno que cuentan todo el tiempo o solo el déficit no cambian.

### Validación automática del registro de horas extra

El ajuste **Validación automática del registro de horas extra** (`Mantenimiento > Parámetros > Configuración`, grupo **App**) sigue igual para quien no califica. Para los empleados de un convenio que califica no se tiene en cuenta: su exceso siempre nace pendiente.

## Cómo se califica

Todo se hace desde **Gestión de horas extras**, en el menú lateral. Las acciones están en el menú **Acciones** de la lista, en dos grupos:

| Grupo | Acción | Para qué |
| --- | --- | --- |
| Calificar como | Destino del contrato | Calificar con el destino que marca el contrato (antes, **Validar**). |
| Calificar como | Pago | Calificar como hora extra que se paga. |
| Calificar como | Descanso | Calificar como hora extra que se compensa con descanso en la bolsa de horas. |
| Calificar como | A compensar | Calificar como tiempo que se recupera otro día, en el contador del convenio. |
| Otros | Repartir | Dividir un exceso en varias partes, cada una con su destino. |
| Otros | No reconocer | Marcar uno o varios excesos como tiempo no reconocido, con su motivo. |
| Otros | Desvalidar | Devolver a pendiente algo ya calificado o no reconocido. |
| Otros | Generar Bolsa de Horas | Pasar a una bolsa de horas lo calificado como Descanso. |

![Menú Acciones de Gestión de horas extras desplegado, con los grupos Calificar como y Otros](../docs_assets/images/calificacion-del-exceso-menu-acciones.png)

!!! note "Los botones siempre están activos"
    Las acciones no se deshabilitan según lo que tengas marcado. Si eliges registros que no corresponden (por ejemplo, **Repartir** con dos registros, o **Pago** sobre algo ya calificado), la aplicación avisa y no cambia nada.

### Quién puede calificar

Califican los roles de administración, de Recursos Humanos y de Manager, cada uno sobre los empleados de su **control de acceso**:

- en la lista solo salen los excesos de los empleados que puede ver;
- si entre los registros marcados hay alguno de un empleado que no puede gestionar, la acción avisa con "Hay registros de empleados que no puede gestionar. No se ha cambiado nada." y no cambia ninguno;
- quien no está en ningún control de acceso ve a todos los empleados.

Solo se pueden editar o borrar los excesos pendientes. Para cambiar uno ya calificado o no reconocido, primero hay que desvalidarlo.

### La lista de gestión de horas extras

Al entrar, la lista se abre con el preajuste **Pendientes**, de lo más reciente a lo más antiguo. Cada línea enseña todo lo necesario para decidir sin salir de la lista:

| Columna | Qué enseña |
| --- | --- |
| Empleado | El empleado y, debajo, la gestión de horas extras de su contrato (balance diario o bolsa de horas). Si el exceso lo solicitó alguien, también quién. |
| Día | La fecha, con el día de la semana, y debajo el tipo de registro. Si el día tiene más de una línea (por ejemplo, porque se repartió), también **Línea 1**, **Línea 2**... |
| Turno / Fichado | El horario del turno de ese día, con su alias, y la primera entrada y la última salida que se ficharon. |
| Exceso | El tiempo real del exceso y si es hora extra o complementaria. Debajo, el tiempo computado con el factor de la regla y la regla aplicada. |
| Estado | El estado y, debajo, la calificación: el destino, el motivo si no se reconoce o, si está pendiente, el destino del contrato entre paréntesis. Después, la fecha de la decisión y quién la tomó. El icono de información enseña el comentario. |
| Bolsa | La bolsa de horas a la que pasó el exceso, si ya está en una. |
| Historial de cambios | Abre el historial de ese día del empleado (ver [Trazabilidad](#trazabilidad)). |

Al pie, **Totales** suma todo lo filtrado, también lo que no cabe en la página: cuántos excesos quedan **Pendientes** y su tiempo, y el tiempo calificado como **Pago**, **Descanso**, **A compensar** y **No reconocidas**. Los tiempos de los totales son siempre reales, sin factor. Lo validado sin destino guardado cuenta en el destino de su contrato.

<!-- TODO:captura: calificacion-del-exceso-totales.png · pie "Totales" de la lista con Pendientes, Pago, Descanso, A compensar y No reconocidas -->

Para ver otra parte de los excesos, usa los preajustes:

| Preajuste | Qué enseña |
| --- | --- |
| Pendientes | Lo que falta por calificar: **Generado** y **Solicitado**. Es el que se abre al entrar. |
| Pago | Lo calificado como Pago. |
| Descanso | Lo calificado como Descanso. |
| A compensar | Lo calificado como A compensar. |
| No reconocidas | Lo no reconocido, con su motivo. |
| Bolsa pendiente | Lo calificado como Descanso que todavía no está en ninguna bolsa de horas. |

Con el botón **Filtro** se puede acotar además por **Estado**, **Destino** y **Equipo**, y por fecha, empleado, tipo, departamento o quién lo validó.

### Encontrar lo pendiente

1. Valida las jornadas como siempre (por ejemplo, desde **Gestión Mensual**, con `Acciones > Validar > Marcar como validado`). Al validar se calcula el exceso.
2. Entra en **Gestión de horas extras**. Se abre con el preajuste **Pendientes**.
3. Revisa cada exceso: el turno y lo fichado, el tiempo real y el computado, la regla y el factor. Debajo de **Generado** verás en gris el destino que le daría el contrato.

<!-- TODO:captura: calificacion-del-exceso-pendientes.png · preajuste "Pendientes" con varios excesos en "Generado", el destino por defecto en gris entre paréntesis y las columnas "Turno / Fichado" -->

!!! tip "Recomendación"
    Antes de decidir, compara el turno con lo fichado: un exceso a primera hora suele ser una entrada anticipada; uno al final, una salida tardía o un olvido al fichar. Si necesitas ver todos los fichajes del día, pulsa en el empleado para abrir su ficha.

### Calificar como

Califica de una vez todos los excesos pendientes que marques, con el mismo destino, en un solo clic.

1. Marca los excesos.
2. Pulsa `Acciones > Calificar como` y elige **Destino del contrato**, **Pago**, **Descanso** o **A compensar**.
3. Confirma. Por ejemplo, con **Pago** la aplicación pregunta "¿Calificar como pago las horas extra pendientes seleccionadas?".

Los excesos pasan a **Validado** y debajo del estado aparece el destino, con la fecha y quién lo calificó. Solo se califica lo pendiente (**Generado** o **Solicitado**); lo que ya estaba calificado no cambia. Para cambiar un destino, primero hay que desvalidar.

Si con lo que acabas de calificar algún empleado pasa del tope de horas extra de su convenio, la calificación se hace igual y después sale el aviso **Tope de horas extra superado**, con una línea por empleado, por ejemplo "Laura Martín Ruiz: 15h 45m en 10/2026 (tope 14h 0m)". Lo mismo pasa con **Repartir**. Ver [Incidencias del exceso y del tope](#incidencias-del-exceso-y-del-tope).

**Destino del contrato** es la forma rápida de aceptar lo que marca el contrato, el destino que se ve en gris entre paréntesis mientras el exceso está pendiente: **Pago** si el contrato es de balance diario y **Descanso** si es de bolsa de horas. Hace lo que antes hacía **Validar**.

### Desde la ficha del día

En la ficha de un día de un empleado (por ejemplo, desde **Gestión Mensual**, pulsando en el empleado y abriendo el día en sus fichajes), el bloque **Tiempo Extra** enseña cada línea del exceso con su estado y su calificación, por ejemplo "Validado · Pago". Tiene dos botones:

- **Historial**: abre el historial del día, el mismo que **Historial de cambios** de la lista.
- **Calificar**: abre **Gestión de horas extras** con las líneas de ese día, aunque ya no estén pendientes, y con su menú **Acciones** para calificarlas sin buscarlas en la lista.

Las líneas pendientes se pueden abrir para editarlas; las calificadas o no reconocidas, no.

<!-- TODO:captura: calificacion-del-exceso-ficha-dia.png · bloque "Tiempo Extra" de la ficha del día con dos líneas calificadas y los botones "Historial" y "Calificar" -->

### Repartir

Divide un exceso pendiente en varias partes. Es lo que hay que usar cuando un mismo exceso tiene varias explicaciones: por ejemplo, una parte se autorizó y se paga, otra se recupera otro día y otra no se reconoce.

1. Marca **un solo** exceso pendiente.
2. Pulsa `Acciones > Repartir`.
3. Reparte sus minutos entre los destinos y ejecuta.

<!-- TODO:captura: calificacion-del-exceso-repartir.png · formulario de "Repartir" con los cuatro campos de minutos, el motivo y el comentario rellenos -->

| Campo | Descripción |
| --- | --- |
| Pago (min) | Minutos que se pagan. |
| Descanso (min) | Minutos que van a la bolsa de horas. |
| A compensar (min) | Minutos que van al contador del tiempo a compensar. |
| No reconocido (min) | Minutos que no se reconocen. |
| Motivo por el que no se reconoce | Obligatorio si hay minutos no reconocidos. |
| Comentario (no reconocido) | Comentario de la parte no reconocida. Obligatorio si el motivo lo exige. |

Reglas del reparto:

- Se reparten los **minutos reales** (la columna **Tiempo extra**), no los computados.
- La suma tiene que ser **exactamente** el exceso. Si no cuadra, la aplicación avisa con el total que hay que repartir, por ejemplo "Los minutos repartidos tienen que sumar el exceso: 98 min".
- Las partes vacías se ignoran. Si solo rellenas una, es como calificar el exceso entero.
- Cada parte se convierte en una línea del mismo día, ya calificada. La primera parte (en el orden Pago, Descanso, A compensar, No reconocido) se queda en el registro original y el resto son líneas nuevas.
- Cada línea calcula sus minutos computados con el mismo factor que el exceso original. Todas guardan los minutos de partida, para saber de dónde vienen.

!!! example "Ejemplo"
    Un empleado con una regla de factor 1,5 tiene un exceso de 98 minutos (147 computados). Su responsable sabe que 30 minutos fueron un cierre autorizado que se paga, 30 se compensarán con descanso, 20 se recuperarán otro día dentro del calendario flexible y los 18 primeros fueron una entrada anticipada sin orden. Reparte así: **Pago** 30, **Descanso** 30, **A compensar** 20, **No reconocido** 18, con el motivo **Entrada anticipada sin autorización**.

    El día queda en cuatro líneas:

    | Línea | Estado | Calificación | Tiempo extra | Computado |
    | --- | --- | --- | --- | --- |
    | 1 | Validado | Pago | 0h 30m | 0h 45m |
    | 2 | Validado | Descanso | 0h 30m | 0h 45m |
    | 3 | Validado | A compensar | 0h 20m | 0h 30m |
    | 4 | Rechazado | Entrada anticipada sin autorización | 0h 18m | 0h 27m |

    Lo que pasa con cada línea:

    - el balance del día paga 45 minutos computados;
    - la línea de Descanso aparece en la bolsa pendiente con 45 minutos;
    - el contador del convenio recibe 0,33 horas (los 20 minutos reales, sin factor);
    - los 18 minutos no reconocidos no van a ningún sitio, pero queda el motivo.

<!-- TODO:captura: calificacion-del-exceso-repartido.png · lista "Gestión de horas extras" con las cuatro líneas del ejemplo: Pago, Descanso, A compensar y el no reconocido -->

### No reconocer

Marca como no reconocidos uno o varios excesos pendientes: el tiempo queda fichado, pero no se considera trabajo y no se paga, no va a la bolsa ni al contador.

1. Marca los excesos.
2. Pulsa `Acciones > No reconocer`.
3. Elige el motivo y, si hace falta, escribe el comentario.

<!-- TODO:captura: calificacion-del-exceso-no-reconocer.png · formulario de "No reconocer" con el combo de motivos desplegado -->

| Campo | Descripción |
| --- | --- |
| Motivo por el que no se reconoce | Obligatorio. Solo se ofrecen los motivos activos. |
| Comentario | Obligatorio si el motivo lo exige (por ejemplo, **Otro**). |

El exceso pasa a **Rechazado** y debajo del estado aparece el motivo. Si el comentario no está y el motivo lo exige, la aplicación avisa con "Este motivo exige un comentario." y no cambia nada.

### Corregir una decisión con Desvalidar

**Desvalidar** devuelve a pendiente lo calificado (**Validado**) o lo no reconocido (**Rechazado**), para volver a decidir. Al desvalidar se deshace lo que hizo el destino:

| Destino | Qué se deshace |
| --- | --- |
| Pago | Si el día ya tiene balance, el balance se vuelve a generar sin ese pago. |
| Descanso | Nada que deshacer mientras no se haya generado la bolsa. |
| A compensar | Se borra su línea del contador. |
| No reconocido | Se quita el motivo. |

Hay tres casos en los que la aplicación **no** deja desvalidar, para no descuadrar lo que ya está cerrado:

- **El pago ya está en una nómina.** Primero hay que deshacer la nómina.
- **El descanso ya está en una bolsa de horas.** Primero hay que quitar el registro de la bolsa.
- **La línea a compensar está en un contador cerrado.** Primero hay que desbloquear el contador.

En los casos de la nómina y del contador cerrado sale el aviso **No se ha hecho el cambio**, con la lista de empleados y días afectados. En el de la bolsa sale el aviso "No se puede desvalidar un registro que ya ha sido traspasado a una bolsa de horas.". En todos, no se cambia nada.

<!-- TODO:captura: calificacion-del-exceso-aviso-nomina.png · aviso "No se ha hecho el cambio" con "El balance ya está en una nómina. Deshaga la nómina primero:" y la lista de empleados y días -->

!!! tip "Si el tiempo en realidad no era trabajo"
    Si una calificación fue un error y ese tiempo no es trabajo, usa **Desvalidar** y después **No reconocer** con el motivo adecuado. Queda un motivo del catálogo, más fácil de justificar que un comentario libre, y el historial guarda los dos pasos. Por eso ya no existe **Anular**: lo que se anuló antes se sigue viendo como **Anulado**.

## Qué pasa con cada destino

### Pago: balance y nómina

Los minutos computados de los excesos calificados como **Pago** se pasan al balance del día cuando se genera (`Gestión Mensual > Acciones > Balance > Generar balance`) y se valoran al precio de hora extra del contrato o al tipo de hora de la regla, como se explica en [Gestión de tiempo extra](gestion-de-tiempo-extra.es.md). Del balance pasan a la nómina.

No importa la gestión de horas extras del contrato: un exceso calificado como Pago se paga aunque el contrato sea de bolsa de horas.

!!! note "El balance se rehace solo"
    Si calificas, desvalidas o repartes un pago en un día que ya tiene el balance generado, la aplicación vuelve a generar el balance de ese día. Si ese balance ya está en una nómina, no deja hacer el cambio.

### Descanso: bolsa de horas

Los excesos calificados como **Descanso** se quedan esperando a pasar a una bolsa de horas. Para verlos, usa el preajuste **Bolsa pendiente** de **Gestión de horas extras**; para pasarlos a una bolsa, márcalos y pulsa `Acciones > Generar Bolsa de Horas`. A partir de ahí funcionan como se explica en [Bolsa de horas](bolsa-de-horas.es.md).

No importa la gestión de horas extras del contrato: un exceso calificado como Descanso va a la bolsa aunque el contrato sea de balance diario.

<!-- TODO:captura: calificacion-del-exceso-bolsa-pendiente.png · preajuste "Bolsa pendiente" con excesos calificados como Descanso -->

### A compensar: contador de horas

Cada exceso calificado **A compensar** crea una línea en el contador del tipo que indica el convenio en **Contador del tiempo a compensar**:

- con los **minutos reales**, en horas (20 minutos son 0,33): es tiempo ordinario, así que no se le aplica el factor de las horas extra;
- con la descripción **Exceso de jornada a compensar**;
- enlazada con su exceso y con la jornada: si se desvalida el exceso, o se deshace la validación del día, la línea desaparece.

Las líneas se ven en **Contadores de horas**, en el contador del empleado.

<!-- TODO:captura: calificacion-del-exceso-contador.png · contador de horas del empleado con la línea "Exceso de jornada a compensar" -->

### No reconocido

No va a ningún sitio: no se paga, no va a la bolsa ni al contador, y no cuenta como hora extra en ningún informe. Queda el registro con su motivo y su comentario.

## La nómina espera a que todo esté calificado

Para que nada se pague o se deje de pagar sin decidirlo, **la nómina no se calcula** si algún empleado de la nómina, con un convenio que califica, tiene excesos pendientes (**Generado** o **Solicitado**) en el periodo.

Al pulsar `Acciones > Calcular` en `Ejecución de nómina`, sale el aviso **No se ha calculado la nómina**, con la lista de empleados y los días que tienen pendientes. Hay que calificarlos y volver a calcular.

<!-- TODO:captura: calificacion-del-exceso-nomina-bloqueada.png · aviso "No se ha calculado la nómina" con la lista de empleados y días pendientes -->

!!! tip "Recomendación"
    Antes del cierre de mes, abre **Gestión de horas extras** con el preajuste **Pendientes** y filtra la fecha por el periodo de la nómina. Si la lista sale vacía, la nómina no se bloqueará por esto.

Las nóminas complementarias tampoco se generan con excesos pendientes.

## Incidencias del exceso y del tope

Tres incidencias de la jornada avisan del exceso y del tope de horas extra. Se ven en el bloque **Incidencias** de la ficha del día, y cómo se resolvió cada una, en **Histórico de incidencias**. Ninguna bloquea la validación de la jornada.

| Incidencia | Cuándo sale | Cómo se resuelve |
| --- | --- | --- |
| Superadas horas del turno | El empleado trabajó más de lo que marca su turno. | Con el convenio calificando, sola: ver abajo. Si no, a mano, como siempre. |
| Exceso horas extra anuales (convenio) | El día en que las horas extra del año pasan del **Máximo de horas extras anuales** del convenio. | Sola, cuando deja de darse. |
| Exceso horas extra mensuales | El día en que las horas extra del mes pasan del **Máximo de horas extras mensuales** del convenio. | Sola, cuando deja de darse. |

### Superadas horas del turno

En los convenios que califican, esta incidencia cambia en dos cosas:

- **Tiene margen.** Solo sale si el exceso del día llega a los **Minutos mínimos para activar** del convenio, el mismo umbral a partir del cual nace el registro de horas extra. Con 0, sale con cualquier minuto, como antes.
- **Se resuelve al calificar.** Cuando ya no queda ninguna línea pendiente en el día, la incidencia pasa a resuelta, con el tipo de resolución **Exceso calificado**, quien calificó como autor y la fecha. Si después se desvalida alguna línea del día o se deshace la validación de la jornada, vuelve a pendiente.

Las que se resolvieron a mano (justificadas, ignoradas o resueltas) no cambian. En los convenios que no califican, la incidencia funciona como siempre: sale con cualquier minuto de exceso y se resuelve a mano.

### Tope anual y mensual de horas extra

Las incidencias del tope salen en todos los convenios que tienen **Máximo de horas extras anuales** o **Máximo de horas extras mensuales**, califiquen o no. Sin máximo, no se evalúan.

- **Qué cuenta:** las horas extra validadas como **Pago** o **Descanso**, en horas reales (sin el factor de la regla), del año natural o del mes. No cuentan lo **A compensar**, lo no reconocido, lo anulado, lo pendiente ni las horas complementarias del tiempo parcial.
- **Qué día sale:** solo el día en que el acumulado pasa del tope, no todos los siguientes. Si después se valida un día anterior y el tope se pasa antes, la incidencia se mueve a ese día.
- **Cuándo desaparece:** se resuelve sola cuando deja de darse; por ejemplo, si se desvalida una línea y el empleado baja del tope. Una incidencia que se resolvió a mano no vuelve a abrirse.

Si una calificación hace pasar a alguien del tope, se hace igual y sale el aviso **Tope de horas extra superado** (ver [Calificar como](#calificar-como)).

!!! note "Control anual"
    El tope anual es el mismo que usa el **Control anual** de horas extra. Antes solo se veía allí; ahora también avisa en la jornada.

## Lo que ve el empleado

El empleado ve sus horas extra y cómo se calificó cada una, pero no puede calificar nada. Lo ve en todos los convenios, califiquen o no.

- **En su Área personal**, en **Horas extra**, detrás de **Nómina y ajustes**: sus líneas de exceso agrupadas por mes, de lo más reciente a lo más antiguo. En la cabecera de cada mes salen los totales (horas extra, horas complementarias, a compensar, no reconocido y pendiente de calificar; solo los que tienen algo) y el enlace **Resumen mensual**. Cada línea enseña el día, el turno y lo fichado, el tiempo y la calificación, con quién la decidió y cuándo. Pulsando una línea se abre el día.
- **En la ficha del día**, el bloque **Tiempo extra** con las mismas líneas, en solo lectura: sin **Historial** ni **Calificar**.
- **En Totales de su jornada laboral**, las casillas **Pendiente de calificar** y **No reconocido**, cuando las hay. **Ordinarias** ya no cuenta ese tiempo: entre todas las casillas suman lo fichado.

De cada línea ve si está **Pendiente de calificar**, si es **Pago**, **Descanso** o **A compensar**, o si está **No reconocido**, con el motivo y el comentario. No ve el destino por defecto del contrato ni el historial de cambios.

!!! note "Pendiente en los convenios que no califican"
    En un convenio que no califica, **Pendiente de calificar** es lo que todavía no se ha validado: por ejemplo, el exceso de un contrato de bolsa de horas sin validación automática, o las horas extra solicitadas.

<!-- TODO:captura: calificacion-del-exceso-area-personal.png · Área personal > Horas extra de un empleado, con la cabecera de un mes (totales y "Resumen mensual") y líneas en Pago, Descanso, No reconocido y Pendiente de calificar -->

## Resumen mensual de horas extra

El art. 35.5 del Estatuto de los Trabajadores obliga a registrar las horas extra día a día, totalizarlas en el periodo de pago y dar copia del resumen al trabajador. El **Resumen mensual de horas extra** es ese resumen, en PDF, con una sección por empleado:

- la empresa con su CIF, el mes y los datos del empleado (nombre, código, contrato y convenio);
- una fila por día con exceso: el turno, la entrada y la salida reales, el exceso y su calificación (Pago, Descanso, A compensar, No reconocido o Pendiente), en horas reales;
- el total del mes. **Horas extraordinarias** son Pago más Descanso; lo demás es informativo. Las horas complementarias del tiempo parcial van en su propio total;
- lo no reconocido, con su motivo y su comentario;
- el acumulado del año frente al **Máximo de horas extras anuales** del convenio;
- las firmas del trabajador y de la empresa.

Las líneas anuladas no salen. Si en el mes no hay exceso, sale el mensaje "No hay horas extra en el mes seleccionado.".

Quién lo saca y dónde:

| Quién | Dónde | Qué sale |
| --- | --- | --- |
| El empleado | `Área personal > Horas extra`, enlace **Resumen mensual** de cada mes, o `Informes > Resumen mensual de horas extra` en su jornada laboral | Su resumen. Nunca el de otro empleado. |
| Administración y Recursos Humanos | `Empleados > Informes > Horas extra y banco de horas > Resumen mensual de horas extra`, eligiendo el **Periodo** | Un PDF con los empleados marcados que tienen exceso ese mes, solo los de su control de acceso. |
| Administración, Recursos Humanos y Manager | `Informes > Resumen mensual de horas extra` en la jornada laboral de un empleado | El resumen de ese empleado, del mes del filtro, si está en su control de acceso. |

<!-- TODO:captura: calificacion-del-exceso-resumen-mensual.png · PDF "Resumen mensual de horas extraordinarias · art. 35.5 ET" de un empleado, con la tabla de días, los totales y el acumulado del año -->

## Trazabilidad

Cada decisión queda guardada en el historial del exceso:

- quién la tomó y cuándo;
- el estado de antes y el de después;
- los minutos, también los de partida si se repartió;
- el destino o el motivo;
- el comentario.

El fichaje y las horas trabajadas no cambian nunca. Así se puede demostrar, ante una inspección, qué se decidió sobre cada exceso, quién lo decidió y por qué.

El historial se consulta desde dos sitios:

- en **Gestión de horas extras**, con **Historial de cambios**, a la derecha de cada línea;
- en la ficha del día, con el botón **Historial** del bloque **Tiempo Extra** (ver [Desde la ficha del día](#desde-la-ficha-del-dia)).

Los dos abren a la derecha el historial de **todo el día** de ese empleado, con todas sus líneas: así, si un exceso se repartió, se ven juntas la línea original y las que salieron del reparto. Es de solo lectura.

| Columna | Qué enseña |
| --- | --- |
| Fecha | Cuándo se hizo, con la hora. |
| Línea | La línea del día a la que afecta. |
| Acción | Qué se hizo: **Calculado al validar la jornada**, **Alta manual**, **Solicitado**, **Calificado como** con el destino, **Validado**, **Repartido** con el destino o el motivo de cada parte, **No reconocido** con su motivo, **Desvalidado**, **Anulado** o **Minutos computados modificados**. Debajo, los minutos (los de antes → los de después, si cambian) y el comentario. |
| Realizado por | Quién lo hizo. |

La primera fila de cada línea es su nacimiento: cuándo se calculó, se dio de alta a mano o se solicitó.

<!-- TODO:captura: calificacion-del-exceso-historial.png · panel "Historial" de un día con un exceso calculado, desvalidado y repartido en dos líneas (Pago y Descanso) -->

## Efectos en informes y recuentos

- **Lo a compensar no es hora extra.** No cuenta en el tope anual de horas extra, ni en las horas extra del **Libro de Registro de Horas de Trabajo**, del Excel **Horas trabajadas y extras**, de los **Totales** de la pantalla de fichajes o de la gestión diaria, ni genera el plus de horas extra de la nómina.
- **Lo no reconocido y lo anulado** no cuentan en ningún recuento de horas extra.
- **Lo pendiente** sale como pendiente en el Excel **Horas trabajadas y extras**, separado de lo validado.
- **El desglose por calificación** (Pago, Descanso, A compensar, No reconocido y Pendiente) de cada empleado y mes está en el [Resumen mensual de horas extra](#resumen-mensual-de-horas-extra). El Excel **Registro de horas extras** lista cada línea con su estado.

## Casos de uso

### Entradas antes de hora sin autorización

Un empleado llega todos los días un cuarto de hora antes y ficha al llegar, pero nadie le ha pedido que empiece antes. Califica esos excesos con **No reconocer** y el motivo **Entrada anticipada sin autorización**. El fichaje sigue mostrando la hora real de llegada, pero queda constancia de que ese tiempo no se reconoce como trabajo.

### Cierre de mes autorizado que se paga

El equipo de administración se queda dos horas más el último día del mes, con autorización. Marca esos excesos y pulsa `Acciones > Calificar como > Pago`. Se pagarán en el balance del día y en la nómina, al precio de hora extra.

### Empresa que compensa con descanso

La empresa no paga horas extra: las compensa con días u horas libres. Califica los excesos autorizados como **Descanso** y, cuando toque, pásalos a una bolsa desde el preajuste **Bolsa pendiente**.

### Calendario flexible: lo que se hace de más se recupera otro día

El convenio permite flexibilidad horaria: lo que se trabaja de más un día se recupera otro. Configura en el convenio un **Contador del tiempo a compensar** y califica esos excesos **A compensar**. No son horas extra, así que no cuentan para el tope anual, y el saldo se ve en el contador del empleado.

### Un mismo día con varias explicaciones

Un exceso de casi dos horas tiene parte autorizada, parte que se recupera y parte sin autorizar. Usa **Repartir** (ver el ejemplo del apartado [Repartir](#repartir)).

### Me he equivocado al calificar

Si el día todavía no está en una nómina, usa **Desvalidar** y vuelve a calificar. Si ya está en una nómina y lo que hay que cambiar es un pago, primero hay que deshacer la nómina.

### Una empresa que no quiere calificar

No actives **Calificar el exceso** en el convenio. El exceso sigue funcionando como hasta ahora: nace validado o pendiente según la validación automática y el contrato, y va al balance o a la bolsa según el contrato. En **Gestión de horas extras**, usa **Destino del contrato** donde antes usabas **Validar** y **No reconocer** donde antes usabas **Rechazar** (ver [A qué equivale cada botón de antes](#a-que-equivale-cada-boton-de-antes)).

## Preguntas frecuentes

### ¿Calificar cambia los fichajes?

No. Los fichajes y las horas trabajadas del día no cambian. Calificar solo decide qué es el exceso y a dónde va (por ejemplo, si se paga en el balance del día).

### ¿Puedo seguir trabajando como antes de la calificación?

Sí. Deja los convenios sin **Calificar el exceso** y la validación automática como la tenías, y en **Gestión de horas extras** usa los botones nuevos que equivalen a los de antes. Los pasos están en [Qué hacer para trabajar como hasta ahora](#que-hacer-para-trabajar-como-hasta-ahora).

### ¿Dónde están "Validar" y "Rechazar"?

**Validar** es ahora `Acciones > Calificar como > Destino del contrato`, y hace lo mismo. **Rechazar** es `Acciones > No reconocer`, que pide un motivo; si ninguno encaja, usa **Otro** con un comentario. Ver [A qué equivale cada botón de antes](#a-que-equivale-cada-boton-de-antes).

### ¿Por qué sale una incidencia de tope si no califico?

Porque el convenio tiene **Máximo de horas extras anuales** o **Máximo de horas extras mensuales**, y las incidencias del tope salen en todos los convenios que tienen máximo, califiquen o no. Son un aviso y no bloquean nada. Si el convenio no tiene un tope pactado, deja esos campos vacíos.

### ¿Dónde ve el empleado sus horas extra?

En su Área personal, en **Horas extra**, y en el bloque **Tiempo extra** de cada día. También puede descargar su resumen mensual. Ver [Lo que ve el empleado](#lo-que-ve-el-empleado).

### ¿Qué pasa con las horas extra que ya estaban validadas antes de activar la calificación?

Al actualizar, cada hora extra validada recibió su destino según el contrato de ese día: Pago si era de balance diario y Descanso si era de bolsa de horas. Las que ya estaban en una bolsa quedaron como Descanso. No cambia nada de lo que ya se había pagado o llevado a la bolsa.

### Si cambio la gestión de horas extras del contrato, ¿cambia lo ya calificado?

No. El destino se fija al calificar. El cambio de contrato solo afecta al destino por defecto de lo que esté pendiente.

### ¿Por qué no puedo desvalidar un pago?

Porque su balance ya está en una nómina. Desvalidarlo cambiaría lo que se pagó. Deshaz primero la nómina, haz el cambio y vuelve a calcularla.

### ¿Por qué está activo "Repartir" si tengo varios registros marcados?

Los botones de la lista no se activan o desactivan según lo que tengas marcado. **Repartir** comprueba al ejecutarse que hay un solo exceso pendiente; si no, avisa con "Seleccione un solo registro de horas extra para repartirlo." y no cambia nada.

### ¿Por qué no veo los excesos de algunos empleados?

Porque no están en tu control de acceso. Cada responsable solo ve y califica a los empleados que puede ver; quien no está en ningún control de acceso ve a todos. Los controles de acceso se explican en [Ámbitos de visibilidad de empleado](../empleados-y-organizacion/ambitos-de-visibilidad.es.md).

### ¿Por qué no puedo editar una línea?

Porque ya está calificada o no reconocida. Solo se editan y se borran los excesos pendientes, para que una decisión no cambie sin dejar rastro. Desvalídala primero: vuelve a pendiente y queda anotado en el historial.

### ¿Dónde está "Anular"?

Ya no existe. Para corregir una calificación, usa **Desvalidar** y vuelve a calificar; si el tiempo no era trabajo, **Desvalidar** y después **No reconocer** con su motivo. Lo que se anuló antes se sigue viendo como **Anulado**.

### ¿Cómo funciona con empleados a tiempo parcial?

Igual. Sus excesos son horas complementarias: se califican con los mismos destinos, pero no llevan factor, así que el tiempo computado es igual al real.

### ¿Y las horas extra que solicita el empleado?

Las solicitudes nacen en estado **Solicitado** y se califican igual que los excesos calculados. Si se desvalidan, vuelven a **Solicitado**.

### ¿Qué pasa si deshago la validación de un día?

Al deshacer la validación de la jornada se borra el exceso calculado de ese día y, con él, su calificación y su línea de contador. Al volver a validar, el exceso nace otra vez pendiente. Las horas extra manuales y las solicitudes validadas de ese día no se borran: vuelven a pendiente, sin destino.

### ¿Se aplica a los empleados con salario por horas?

No. El cálculo de horas extra solo se hace para el salario mensual, como se explica en [Gestión de tiempo extra](gestion-de-tiempo-extra.es.md).
