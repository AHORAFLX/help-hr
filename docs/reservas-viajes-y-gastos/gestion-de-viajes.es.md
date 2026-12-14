---
title: Gestión de viajes
---
# Gestión de viajes

Los empleados piden sus viajes de trabajo desde **Viajes**. Indican las fechas, el cliente y si necesitan transporte, hotel o coche de alquiler. Una persona de la empresa, el **gestor de viajes**, recibe el aviso y hace las reservas. También sube los billetes y los bonos. Cuando todo está listo, cierra el viaje, y en ese momento todos los viajeros reciben un correo con la documentación adjunta.

En este artículo verás cómo dejarlo configurado y cómo se organiza un viaje desde que se pide hasta que se cierra. Lo que hace el empleado está explicado en su ayuda, en [Viajes](https://ayuda.ahora.es/sebastian-hr-empleados/reservas-viajes-y-gastos/viajes/).

!!! info "Un viaje no se aprueba"
    Los viajes no pasan por los [flujos de aprobación](../solicitudes-e-instancias/flujos-de-aprobacion.md): no tienen validadores y no se aprueban ni se deniegan. El estado **Abierto** quiere decir que el viaje está pendiente de organizar, no pendiente de aprobar.

## Cómo funciona

1. El empleado pide el viaje desde el calendario de **Viajes**. El viaje queda en estado **Abierto**, y el empleado ya figura como viajero.
2. El gestor de viajes recibe un aviso en la aplicación y un correo con el enlace al viaje.
3. El gestor abre la ficha de gestión del viaje y añade las reservas de hotel, transporte y coche de alquiler. También añade a los demás viajeros y sube la documentación.
4. Cuando el viaje está organizado, el gestor lo pasa a **Cerrado**. Todos los viajeros reciben un correo con los documentos del viaje adjuntos.
5. Si el viaje no se hace, lo pasa a **Cancelado**.

Un viaje puede estar en uno de estos estados:

| Estado | Significado |
| --- | --- |
| Abierto | Recién pedido o en preparación. Es el estado con el que se crea. |
| Cerrado | Las reservas están hechas. Al pasar a este estado se envía el correo con la documentación a los viajeros. |
| Cancelado | El viaje no se va a hacer. No se avisa a nadie. |

## Configuración

### Gestor de viajes

El gestor de viajes es la persona que recibe las solicitudes. Se indica en `Mantenimiento > Parámetros > Configuración`, grupo **Organización**, en el parámetro **Gestor de viajes**. Ahí se escribe el Id. del empleado, no su nombre.

Solo puede haber un gestor de viajes. Esa persona:

- Recibe un aviso en la aplicación y un correo cada vez que un empleado pide un viaje. El aviso se ve durante 7 días.
- Ve, edita y puede borrar todos los viajes, tenga el rol que tenga (ver [Quién ve cada viaje](#quien-ve-cada-viaje)).

Para que le lleguen los avisos y los correos, el gestor de viajes tiene que cumplir estas condiciones:

- Tener usuario en la aplicación, para recibir el aviso.
- Tener un correo electrónico en su ficha de empleado, para recibir el correo.
- La aplicación tiene que tener configurado el correo saliente. Si no lo está, no se envía ningún correo de viajes, ni al gestor ni a los viajeros.

!!! warning "Revisa el gestor de viajes al poner en marcha la aplicación"
    El parámetro puede traer un valor que no corresponde a ningún empleado de tu empresa. Si el Id. no es el de un empleado tuyo, los avisos no le llegan a nadie. Si el parámetro está vacío, la solicitud del empleado se guarda igualmente, pero no avisa a nadie y el empleado ve el mensaje *Gestor de viajes no encontrado. Indicalo en los parámetros generales*.

### Hoteles, compañías de alquiler y tipos de transporte

Las reservas se hacen sobre listas de hoteles, compañías de alquiler y tipos de transporte. Estas listas no tienen una pantalla propia en el menú. Para añadir un elemento, usa el botón de nuevo que hay junto al desplegable, en la propia reserva:

| Lista | Viene con | Datos de un elemento nuevo |
| --- | --- | --- |
| Hoteles | Vacía | **Nombre**, **Dirección**, **Estado** y **Estrellas** |
| Empresas de alquiler de coches | Hertz, Goldcar, Sixt, Europcar y Avis | **Nombre** |
| Tipos de transporte | Vuelo y Tren | **Descripción** e **Icono** |

El hotel que des de alta queda guardado para las reservas siguientes.

!!! note "Revisa el nombre antes de guardar"
    Lo que añades desde una reserva no se puede corregir ni borrar después desde el menú de la aplicación.

Hay otras dos listas que no se pueden ampliar:

- **Régimen de alojamiento**: sin comida, solo desayuno, media pensión y pensión completa.
- **Política de combustible**: lleno / lleno, lleno / vacío y servicio de devolución rápida.

### Cliente del viaje

El campo **Cliente** es un texto libre. Con la [integración con Ahora ERP](../integraciones/integracion-con-ahora-erp.md) activada pasa a ser un desplegable con los clientes del ERP, igual que en los partes de gastos.

## Cómo pide un viaje el empleado

El empleado entra en `Información > Viajes`. Ahí ve un calendario anual con los viajes en los que participa y pulsa el día de salida. Se abre el formulario **Solicita un viaje**, con la salida ya puesta ese día a las 9:00:

| Campo | Descripción |
| --- | --- |
| Descripción | Nombre del viaje. Obligatorio. |
| Cliente | Cliente al que se visita, si lo hay. |
| Fecha de salida / Fecha de llegada | Día y hora de ida y de vuelta. Las dos son obligatorias. |
| Transporte, Hotel, Coche de alquiler | Una casilla por cada cosa que necesita que le reserven. Junto a cada una escribe los detalles: horarios, categoría, número de plazas. |
| Comentarios | El resto de la información del viaje. Obligatorio. |

El formulario también enseña **Solicitante**, **Estado** y **Creado**, que vienen rellenos. El viaje queda siempre a nombre del usuario que lo pide.

Antes de guardar, la aplicación comprueba dos cosas:

- La fecha de llegada no puede ser anterior a la de salida.
- El empleado no puede tener otro viaje en esas fechas, ni como solicitante ni como viajero. Si lo tiene, ve el mensaje *Ya estas de viaje en esas fechas* y la solicitud no se guarda.

## Dónde ve el gestor los viajes

Hay tres formas de llegar a los viajes:

- **Lista Gestión de viajes de la pantalla de inicio.** La ven los administradores y los roles de Recursos Humanos. Cada línea muestra el nombre y las fechas del viaje, el cliente, el estado y unos iconos con lo que se ha pedido (transporte, hotel o coche). Al pulsar un viaje se abre su ficha en un panel lateral, y el botón **Administrar** lleva a la ficha de gestión.
- **Aviso o correo de una solicitud nueva.** Los dos abren directamente la ficha de gestión del viaje.
- **`Información > Viajes`.** El calendario solo enseña los viajes en los que viajas tú, también al gestor. No sirve para gestionar los de los demás.

!!! info "Gestor de viajes sin rol de Recursos Humanos"
    Si el gestor de viajes no es administrador ni tiene un rol de Recursos Humanos, no tiene la lista **Gestión de viajes** en su pantalla de inicio. En ese caso entra en cada viaje desde el aviso o desde el correo.

### Quién ve cada viaje

Un empleado ve los viajes que ha pedido y aquellos en los que va como viajero, y solo puede editar los que ha pedido él. El resto depende del rol del usuario:

| Rol | Lista Gestión de viajes | Viajes que ve y edita | Puede borrar viajes |
| --- | --- | --- | --- |
| `Admins` | Sí | Todos | Sí |
| `Human Resources Supervisor (High)` | Sí | Todos | Sí |
| `Human Resources Manager (Low)` | Sí, con sus viajes | Los suyos, como un empleado | No |
| `Manager` | No | Todos | Sí |
| Resto de usuarios | No | Los suyos | No |

El gestor de viajes ve, edita y puede borrar todos los viajes, sea cual sea su rol.

## Organizar el viaje en la ficha de gestión

La ficha de gestión reúne todo el viaje. En la cabecera hay varios elementos:

- El **estado**, las **fechas** de salida y llegada y el **cliente**.
- Lo que pidió el empleado: **Transporte solicitado**, **Hotel solicitado** y **Coche solicitado**, con los **comentarios** de la solicitud debajo.
- Arriba a la izquierda, dos botones: el de cambiar el estado (icono de actualizar) y **Ver correos enviados**.
- Arriba a la derecha, la fecha de la última actualización.

Debajo están los bloques de hoteles, transportes, coches de alquiler, viajeros y documentación. Los bloques de hoteles, transportes y coches solo aparecen si en el viaje está marcada la casilla correspondiente. En cada uno, el recuadro gris repite lo que escribió el empleado en la solicitud.

### Editar los datos del viaje

Pulsa el nombre del viaje (lleva un lápiz al lado) para abrir la edición. Puedes cambiar la descripción, el cliente, las fechas, las casillas de transporte, hotel y coche con sus detalles, y los comentarios. El estado no se cambia aquí, sino con su botón.

- Si el empleado olvidó pedir algo, marca aquí la casilla, y aparecerá el bloque para hacer la reserva.
- Si cambias las fechas, el viaje se mueve en el calendario de los viajeros.
- La fecha de llegada no puede ser anterior a la de salida. Si lo es, el cambio no se guarda.

### Reservas de hotel

En el bloque **Hoteles**, el botón **+** (*Añadir nueva reserva de hotel*) abre el formulario de la reserva:

| Campo | Descripción |
| --- | --- |
| Hotel | Hotel de la lista. Si no está, dalo de alta con el botón de nuevo del desplegable. Obligatorio. |
| Régimen de alojamiento | Sin comida, solo desayuno, media pensión o pensión completa. |
| Fecha de llegada | Día y hora de entrada al hotel. Obligatoria. |
| Fecha de salida | Día y hora de salida del hotel. Obligatoria. |

Cada reserva se ve con el nombre del hotel, sus estrellas, el régimen y las fechas. La dirección es un enlace que la abre en Google Maps. Pulsa una reserva para modificarla o borrarla.

Un viaje puede tener varias reservas de hotel, por ejemplo si el viajero cambia de ciudad a mitad del viaje.

### Reservas de transporte

En el bloque **Transportes**, el botón **+** (*Añadir nueva reserva de transporte*):

| Campo | Descripción |
| --- | --- |
| Tipo | Vuelo, tren o el tipo que hayas añadido. |
| ¿Viaje ida y vuelta? | Márcalo si la reserva incluye la vuelta. |
| Fecha de salida | Día y hora de la ida. Obligatoria. |
| Fecha de regreso | Día y hora de la vuelta, si la hay. |

### Reservas de coche de alquiler

En el bloque **Coches de alquiler**, el botón **+** (*Añadir nueva reserva de coche de alquiler*):

| Campo | Descripción |
| --- | --- |
| Empresa de alquiler de coches | Compañía de la lista. Obligatoria. |
| Coche | Modelo o categoría del coche. |
| Política de combustible | Lleno / lleno, lleno / vacío o servicio de devolución rápida. |
| Fecha de recogida | Día y hora en que se recoge el coche. Obligatoria. |
| Fecha de devolución | Día y hora en que se devuelve. Obligatoria. |

!!! tip "Lo que no cabe en la reserva, en un documento"
    Las reservas no tienen campos para el localizador, el número de vuelo o el asiento. Sube el billete o el bono en **Documentación**: así le llega al viajero con el correo de cierre.

### Viajeros

En el bloque **Viajeros** están todas las personas que van al viaje. Quien lo pidió aparece desde el principio. Para añadir a otra persona, usa el botón **+** (*Añadir nuevo viajero*) y elige al **Empleado**. Para quitarla, pulsa sobre ella.

Cada viajero ve el viaje en su calendario y en su ficha, y recibe el correo de cierre.

!!! note "Al añadir viajeros no se comprueban las fechas"
    La comprobación de viajes que coinciden solo se hace cuando el empleado pide el viaje. Si añades a alguien que ya tiene otro viaje en esas fechas, la aplicación no avisa.

### Documentación

En el bloque **Documentación**, el botón del clip (*Agregar nuevos documentos*) abre los documentos del viaje, donde puedes subir billetes, bonos, reservas o cualquier otro fichero. Cada documento se descarga con su botón.

Los viajeros ven los mismos documentos en su ficha del viaje y también pueden añadir los suyos.

## Cerrar o cancelar el viaje

El estado se cambia con el botón de actualizar que hay arriba a la izquierda de la ficha de gestión. Se abre **Cambiar estado de viaje**: elige el nuevo **Estado** y confírmalo.

- **Cerrado**: cada viajero que tenga correo en su ficha recibe el correo *Tu viaje ha sido cerrado*, con un enlace al viaje y con todos los documentos de **Documentación** adjuntos. Por eso conviene subir la documentación antes de cerrarlo.
- **Cancelado**: solo cambia el estado; no se avisa a los viajeros. El viaje sigue apareciendo en su calendario, con el estado *Cancelado* en la ficha.
- **Abierto**: vuelve a abrir un viaje cerrado o cancelado, por ejemplo para cambiar una reserva.

!!! tip "Volver a enviar la documentación"
    Cada vez que un viaje pasa a **Cerrado** se envía otra vez el correo. Si después de cerrarlo cambias una reserva o subes un documento nuevo, ábrelo y vuelve a cerrarlo para que los viajeros reciban la versión buena.

### Correos enviados

El botón **Ver correos enviados** muestra los correos de ese viaje: el aviso al gestor cuando se pidió y los correos de cierre. Sirve para comprobar que han salido y a quién.

## Borrar un viaje

Un viaje se borra desde su edición (pulsando el nombre del viaje en la ficha de gestión). Pueden borrarlo el gestor de viajes y los roles que lo indican en [Quién ve cada viaje](#quien-ve-cada-viaje). Con el viaje se borran sus reservas de hotel, transporte y coche y la lista de viajeros, y desaparece del calendario de los viajeros.

Si el viaje no se va a hacer pero quieres que quede constancia, cancélalo en vez de borrarlo.

## Artículos relacionados

- [Viajes](https://ayuda.ahora.es/sebastian-hr-empleados/reservas-viajes-y-gastos/viajes/), en la ayuda del empleado: cómo se pide un viaje y qué ve el empleado.
- [Integración con Ahora ERP](../integraciones/integracion-con-ahora-erp.md): clientes del ERP en viajes y gastos.
- [Flujos de aprobación de instancias](../solicitudes-e-instancias/flujos-de-aprobacion.md): las solicitudes que sí se aprueban (vacaciones, fichajes, datos personales).
