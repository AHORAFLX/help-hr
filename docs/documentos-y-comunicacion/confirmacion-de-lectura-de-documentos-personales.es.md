---
title: Confirmación de lectura de documentos personales
---
# Confirmación de lectura de documentos personales

Cuando Recursos Humanos sube a un empleado una nómina, un contrato o cualquier otro documento personal, puede pedirle que confirme que lo ha recibido y leído. El empleado lo confirma desde su carpeta y la aplicación guarda cuándo lo hizo, así la empresa tiene constancia de la entrega (por ejemplo, para el Esquema Nacional de Seguridad).

Es lo mismo que la [confirmación de entrega](confirmacion-de-entrega.md) de las publicaciones de **Documentación**, pero para los documentos del área personal de cada empleado.

## Pedir la confirmación al subir los documentos

La confirmación se pide en las dos subidas masivas, con la opción **Pedir confirmación de lectura**:

- **Vincular seleccionados**, en la lista de empleados, `Acciones > Documentos de empleados`: los ficheros se suben con **Agregar documentos** y se enlazan con cada empleado por su Id, su nombre o su DNI. Se explica en [Documentos de empleados y ABH Sign](documentos-y-abh-sign.md).
- **Subir PDF**, en el [Separador inteligente de PDFs](separacion-inteligente-de-pdfs.md): un PDF con las nóminas de toda la plantilla se parte por empleado. En la ficha de cada subida se ve si se pidió confirmación.

Cada documento que queda vinculado a un empleado le queda pendiente de confirmar. Los que no se pueden vincular no piden nada.

!!! info "Firmar o confirmar, una cosa o la otra"
    Un documento firmado con ABH Sign ya es la prueba de que el empleado lo ha recibido. Por eso, al marcar **Enviar para firmar** desaparece la opción **Pedir confirmación de lectura**, y no se puede pedir las dos cosas para el mismo documento.

Los documentos que se suben uno a uno desde el gestor documental de la ficha del empleado no piden confirmación.

## Qué tiene que hacer el empleado

El empleado ve el aviso *Tienes X documentos pendientes de confirmar* encima de sus documentos y, en la línea de cada uno, un botón naranja para confirmarlo. Al pulsarlo, la aplicación le pregunta si confirma que lo ha recibido y leído. En la pantalla de inicio, el acceso **Mi carpeta** lleva un contador con los que le quedan.

No hace falta que abra el documento antes. Solo puede confirmarlo el propio empleado: Recursos Humanos no puede hacerlo en su nombre. Una confirmación no se deshace.

Cómo lo ve el empleado está explicado en su ayuda, en [Área personal](https://ayuda.ahora.es/sebastian-hr-empleados/tus-paginas-personales/area-personal/#los-documentos-que-tienes-que-confirmar).

## Seguir las confirmaciones

En las listas de documentos (la de todos los empleados, en `Mantenimiento > Documentos del empleado > Documentos del empleado`, y la del área personal de cada empleado), los documentos con confirmación llevan un icono:

- Un reloj gris si el empleado todavía no lo ha confirmado.
- El icono del documento en verde si ya lo ha confirmado. Al dejar el ratón encima se ve la fecha y la hora.

Para ver todas juntas está la lista `Mantenimiento > Documentos del empleado > Confirmaciones de lectura`. Cada línea es un documento de un empleado, con su categoría, quién pidió la confirmación y cuándo, y si está confirmado o pendiente.

- Se abre con los **pendientes**. Con el botón de filtros predefinidos de la barra se cambia a **Confirmado** o se quita el filtro para verlos todos.
- Se puede filtrar por empleados, nombre del documento, categoría y fecha de solicitud, y exportar la lista.
- La ven los administradores y Recursos Humanos, cada uno con los empleados de su ámbito de visibilidad. El resto de usuarios no la ve.

!!! warning "Si borras un documento, su confirmación deja de verse"
    La lista y los iconos solo enseñan los documentos que siguen en la carpeta del empleado. Si necesitas conservar la prueba de que un empleado confirmó un documento, no lo borres.

## Recordatorio automático <span class="fh-version-tag hr-pro-mode" title="Disponible en modo pro">Pro</span>

La notificación **Documentos personales pendientes de confirmación** recuerda los documentos que llevan días sin confirmar. Llega desactivada: para usarla, ve a `Mantenimiento > Tablas Maestras > Configuración de notificaciones`, ábrela y quita la marca de **Deshabilitado**. Los campos son los de cualquier notificación y están explicados en [Configuración de notificaciones](configuracion-de-notificaciones.md); estos son los que cambian en esta:

| Campo | Qué hace en esta notificación |
| --- | --- |
| Días sin confirmar antes de recordarlo | Cuántos días tienen que pasar desde que se pidió la confirmación para empezar a recordarla. Por defecto, 7. Con 0 se recuerdan también las pedidas ese mismo día. |
| Notificar al empleado | El empleado recibe un correo con los nombres de los documentos que tiene pendientes y un aviso que le lleva a **Mi carpeta**. |
| Enviar correo | Los destinatarios reciben un correo con una línea por empleado: la fecha de la petición más antigua y los documentos que tiene pendientes. |
| Enviar aviso | Los destinatarios reciben un aviso que abre **Confirmaciones de lectura** con los pendientes notificados. |

La envía cada día el cron job `HR_SendNotifications_Cron`, junto con el resto de notificaciones. Mientras un documento siga pendiente, el recordatorio se repite cada día. No se avisa de los empleados bloqueados ni de los documentos que ya no están en su carpeta.

!!! info "Los responsables no ven la lista de confirmaciones"
    Si pones responsables en **Gestores/as**, les llega el correo con sus empleados, pero el aviso abre **Confirmaciones de lectura**, que solo ven administradores y Recursos Humanos.

## Artículos relacionados

- [Documentos de empleados y ABH Sign](documentos-y-abh-sign.md): subir documentos y vincularlos con los empleados.
- [Separación inteligente de PDFs](separacion-inteligente-de-pdfs.md): partir un PDF con los documentos de varios empleados.
- [Confirmación de entrega de documentos](confirmacion-de-entrega.md): lo mismo para las publicaciones de **Documentación**.
- [Configuración de notificaciones](configuracion-de-notificaciones.md): todos los campos de las notificaciones.
