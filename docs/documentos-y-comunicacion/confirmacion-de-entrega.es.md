# Confirmación de entrega de documentos

!!! info "Novedad en la versión 10.1"

    Al subir documentos personales vinculados a empleados, puedes activar **Request read confirmation** en **Link selected to employees** o en **Upload PDF** del **Intelligent PDF Splitter**. Cada documento se envía para firmar o para confirmar su lectura, pero no para ambas cosas.

    Los empleados confirman cada documento con un clic y consultan su estado y la fecha y hora de confirmación. Ven los documentos pendientes en **My folder** y en su área personal. RR. HH. y Administración pueden consultar **Read confirmations** en **Maintenance > Employee Documents**, filtrar los documentos pendientes o confirmados y exportar la lista. También pueden activar **Personal documents pending confirmation** en **Maintenance > Master Tables > Notification Settings** para avisar de los documentos pendientes al empleado y a los destinatarios elegidos. El aviso se envía tras los días configurados (7 por defecto) y está desactivado inicialmente.

    Cómo se pide, cómo se confirma y cómo se sigue está explicado en [Confirmación de lectura de documentos personales](confirmacion-de-lectura-de-documentos-personales.md).

    ![Novedad en la versión 10.1](../docs_assets/images/confirmacion-de-entrega.es/personal-documents-read-confirmation.png)

La funcionalidad de Confirmación de Entrega de Documentos permite a la empresa gestionar la entrega de información y documentos importantes a sus empleados, así como obtener una confirmación de que dicha información ha sido recibida y revisada por el empleado.

## Crear una publicación

En el menú principal lateral podemos acceder al nodo _Documentación_ mediante el cual accedemos a la lista de _Artículos_ (objeto que engloba la información de las distintas publicaciones) agrupadas en las distintas categorías de documentos.

Para crear una nueva publicación accedemos a la categoría en la que englobamos esa información y clicamos en _Nueva Publicación_

![](../docs_assets/images/Rbh0c-vKumlrNQZwXaA-KiaUPDJAXCBdog.png)

Para que la publicación gestione la confirmación de entrega marcamos la opción correspondiente desde la edición del Objeto:

![](../docs_assets/images/XdVdHw6UKpBdhntTmEJ16yfFyYkQ2FddRQ.png)

## Aspectos de una publicación

Al guardar visualizamos la vista de la publicación en la que observamos los siguientes aspectos relacionados con la funcionalidad actual:

![](../docs_assets/images/QE3XzmZbtP1oc4_d3tIOTCxTs2XPLk5ZsA.png)

1. Cuando una publicación tenga activada la opción Confirmar Entrega aparecerá junto al nombre el icono que se visualiza en la imagen.
2. En el botón Visibilidad podemos definir los empleados a los que se le debe mostrar la publicación, los cuales deben también poder confirmar su entrega.

    Puedes seleccionar:

    - **Empleados** uno por uno.
    - **Áreas**, para que la publicación llegue a todos los empleados de esa área.
    - **Equipos**, para que la vean todos los miembros de ese equipo.
    - **Oficinas**, para que la reciban todos los empleados de esa oficina.
    - **Compañías**, para que la vean todos los empleados de esa compañía.
    - **No seleccionar nada**, con lo que se mostrará a todos los empleados que no estén bloqueados.

    ![](../docs_assets/images/Z-lQrXPPzUsOv_dFHcNQRGRlci8Is1OZMg.png)

3. El botón `Confirmar Entrega` les aparecerá a los empleados que tengan visibilidad sobre una publicación con confirmación de entrega y que no hayan confirmado. Tras confirmarla el botón no se mostrará y en el módulo de lectores de la publicación aparecerá la fecha de confirmación de entrega, además el empleado ya no se mostrará en el módulo de empleados pendientes de confirmar.

    ![](../docs_assets/images/hCuqMsZB40yhdmNRThdTqdAUS88pgzZp1g.png)

    ![](../docs_assets/images/IY0QupRzScGrN3DSc6Qiopz9oMxMbJbFaQ.png)

4. Lo habitual en este tipo publicaciones con confirmación de entrega es que se anexen documentación en ficheros, que el empleado deba examinar para dar su conformidad a la entrega.
5. El módulo pendiente de confirmar, muestra los empleados que tienen habilitada la visualización de la publicación y todavía no han confirmado su entrega mediante el botón de Confirmar Entrega. Este módulo solo es visible por usuarios con roles de admin o de RRHH.

## ¿Cómo ver las publicaciones pendientes de confirmar?

Desde el panel de control general de HR se ha añadido un apartado dentro del módulo de gestión pendiente, en el que vemos el número de publicaciones en la que existen empleados pendientes de confirmar la entrega de la publicación.

![](../docs_assets/images/17A4lMjysz63Jqr8PEM52Y0dA5V3PCiZaw.png)

Al clicar se nos muestra la lista con el nombre de los distintos documentos y al seleccionar cualquiera de ellos entramos a la vista de la publicación en la que podemos ver los empleados que todavía no han confirmado la entrega.

Podemos añadir un mensaje en la publicación hacia alguno de los empleados pendientes de confirmar:

![](../docs_assets/images/jInNHetjF6ZlYfitI755cn23JG5dGRFd0g.png)

Además de quedar registrado el requerimiento, esta acción envía un aviso que aparece en la gestión de avisos del empleado en cuestión:

![](../docs_assets/images/Ef_pA1Jk5pRbcEncSqrRKRy16YmYXm937A.png)

El empleado al pinchar en el aviso es dirigido a la publicación para que pueda confirmar su entrega.

## ¿Cómo ven los empleados las publicaciones que tienen pendientes de confirmar?

En el dashboard general del empleado, en el módulo de documentación, disponen de un apartado "Para confirmar"

![](../docs_assets/images/rg11VP-s-ClAIrpRANT4ocfqQXC9qCKwLg.png)

Al seleccionar la opción nos abre la lista de publicaciones pendientes de confirmar entrega por parte del usuario actual. Al seleccionar la publicación nos abre la vista de la publicación para poder revisar el contenido y confirmar la entrega si así lo considera pertinente el usuario.

![](../docs_assets/images/6jiTGOrH_zk16EMZlNE3aHtylNThxUuQvw.png)