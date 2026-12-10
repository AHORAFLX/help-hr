---
title: Cambio de oficina del contrato
---
# Cambio de oficina del contrato <span class="fh-version-tag hr-pro-mode" title="Disponible en modo pro">Pro</span>

La oficina del contrato decide el calendario de festivos del empleado. Cuando un empleado se traslada a otra oficina, el cambio se hace con una fecha: los días anteriores conservan la oficina y los festivos de antes, y la oficina nueva se aplica desde esa fecha. Así, un festivo local de la oficina anterior sigue siendo festivo en las jornadas, la planificación, las horas teóricas, las vacaciones y la nómina de los días anteriores al traslado.

Cada contrato guarda su historial de oficinas. Un traslado no obliga a cerrar el contrato y abrir otro.

## Cambiar la oficina de un contrato

1. Abre el contrato y, en `Acciones`, elige **Cambiar oficina**.
2. En el panel se ven la **Oficina actual** y la fecha desde la que se puede hacer el cambio (**Se puede cambiar desde**).
3. Elige la **Oficina nueva** y la fecha en **Rige desde**. Por defecto, hoy.
4. Pulsa **Cambiar oficina**.

La oficina nueva rige desde esa fecha hasta el siguiente cambio de oficina del contrato, si lo hay. Para corregir una oficina mal puesta, haz el cambio con la fecha en que empezó esa oficina; por ejemplo, la de inicio del contrato.

Hay tres límites:

- **Solo oficinas de la empresa del contrato.** Un cambio de empresa es un contrato nuevo.
- **Nada a futuro.** La fecha tiene que ser hoy o anterior: un traslado se registra el día que empieza.
- **Nada que ya esté en balance o en nómina.** No se puede cambiar la oficina desde una fecha si algún día posterior del contrato ya está en un balance o en una nómina. **Se puede cambiar desde** dice la primera fecha permitida, y si eliges una anterior, el aviso también la dice.

Si el contrato ya tiene esa oficina en esa fecha, no se cambia nada.

## Historial de oficinas

En el contrato, la lista **Historial de oficinas** tiene una línea por tramo: la oficina con la que se creó el contrato y cada cambio, con las fechas desde y hasta y la oficina anterior.

El último cambio se puede borrar con la papelera, con los mismos límites de balance y nómina: si ya no se puede borrar, la papelera no aparece. Al borrarlo, el contrato vuelve a la oficina del tramo anterior.

## Empresa y oficina en la edición del contrato

La empresa y la oficina se eligen al crear el contrato. Después, en la edición del contrato están bloqueadas: la oficina se cambia con **Cambiar oficina** y la empresa, con un contrato nuevo.

## Cambiar la oficina de varios contratos

En `Contratos`, selecciona los contratos y pulsa **Modificar datos contratos**. Si eliges una **Oficina**, indica también desde cuándo rige en **Oficina nueva desde**.

- Se aplican los mismos límites a cada contrato.
- Es todo o nada: si algún contrato no se puede cambiar, no se guarda ninguno, y un aviso dice cuáles son y por qué.
- Los contratos que ya tienen esa oficina en esa fecha se quedan como están.
- La empresa no se cambia desde aquí.

## Qué pasa con las jornadas

Al cambiar la oficina, o al borrar un cambio, se revisan las jornadas del empleado desde la fecha del cambio. Solo se tocan las que cambian de oficina; las anteriores a esa fecha se quedan como estaban.

- **Las jornadas sin validar se recalculan en el momento** con el calendario de la oficina de cada día: los festivos de la oficina anterior dejan de serlo desde el cambio y se aplican los de la oficina nueva.
- **Las jornadas validadas no se recalculan solas.** Quedan pendientes de recalcular y en sus **Cambios post validación** aparece *Oficina del contrato cambiada (modo PRO)*, con la oficina anterior, la nueva y un botón para abrir el contrato.

!!! warning "Las vacaciones ya pedidas no se recalculan"
    Si con el cambio un día pasa a ser festivo, o deja de serlo, las vacaciones que ya estaban pedidas para ese día no cambian. Pasa lo mismo cuando se añade un festivo o se cambia el calendario de una oficina. Revisa las vacaciones de esas fechas.

!!! info "Con muchas jornadas puede tardar"
    El recálculo tarda unos 15 segundos por cada mil jornadas. Cambiar la oficina de cientos de empleados desde una fecha de hace meses puede llevar unos minutos.

## Importar contratos desde Excel

La plantilla de la importación de contratos lleva las columnas **CompanyId** y **Office**, las dos obligatorias, y la oficina tiene que ser de esa empresa. Con una plantilla antigua, sin esas columnas, la importación avisa de que falta la empresa: descarga la plantilla nueva desde la pantalla de importación.

## Artículos relacionados

- [Ediciones LITE y PRO](../introduccion/ediciones-lite-y-pro.md): en LITE no hay contratos y la oficina está en la ficha del empleado.
- [Gestión de vacaciones](../ausencias-y-vacaciones/gestion-de-vacaciones.md): cómo se descuentan los festivos de las vacaciones.
- [Suplementos de contrato](suplementos-de-contrato.md).
