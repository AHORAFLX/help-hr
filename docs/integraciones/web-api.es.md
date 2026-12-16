# Web API

La Web API de Sebastian HR permite que otros sistemas (un ERP, un terminal de fichaje, una herramienta de BI, un portal propio...) lean y modifiquen datos de Sebastian HR mediante peticiones HTTP con cuerpo y respuesta en JSON. Está disponible a partir de Sebastian HR 10.

Este artículo explica cómo autenticarse, cómo se construyen las llamadas, qué puede hacer cada usuario y qué operaciones ofrece la API, agrupadas por área funcional.

!!! tip "Integraciones con terminales de fichaje"
    Si vas a conectar un terminal o un quiosco de fichaje compartido, empieza por [Puntos de acceso](#puntos-de-acceso): es la forma prevista para que un dispositivo identifique al empleado por su código o tarjeta y registre el fichaje con la hora del terminal, sin dar acceso al resto de datos. Está disponible a partir de Sebastian HR 10.1.

## Conceptos

La API expone dos tipos de operaciones:

| Tipo | Para qué sirve | Método y URL |
| --- | --- | --- |
| Proceso | Acciones que crean, modifican o devuelven algo concreto: crear un empleado, insertar un fichaje, aprobar una solicitud, descargar un documento... | `POST {url}/webapi/exec/{Proceso}/{Colección}/0` |
| Consulta | Lecturas de datos: listar empleados, consultar jornadas, ver contratos... | `GET {url}/webapi/list/{Objeto}/{Vista}` |

- `{url}` es la dirección base de tu instalación de Sebastian HR (por ejemplo, `https://rrhh.miempresa.com`).
- Todos los procesos y consultas públicos empiezan por `API_` (por ejemplo, `API_EmployeeCreate` o `API_EmployeeList`). Las excepciones son las consultas `vHR_EmployeesCombo` y `EmployeeLocationsControlMonth`, documentadas en [Empleados](#empleados).
- Las consultas cuyo nombre empieza por `API_Aux_` son **catálogos auxiliares**: devuelven los valores válidos de un campo (países, categorías, tipos de ausencia...) para que puedas rellenar o validar los parámetros de los procesos.
- Todo lo que hace la API lo hace con la identidad y los permisos del usuario que se autentica (ver [Seguridad](#seguridad)).

## Autenticación

Todas las llamadas requieren un token de acceso de tipo *Bearer*. Para obtenerlo, envía el usuario y la contraseña de Sebastian HR al endpoint `/token` como formulario (`application/x-www-form-urlencoded`):

```http
POST {url}/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=usuario&password=contraseña
```

La respuesta incluye el token en el campo `access_token`. Añádelo en la cabecera `Authorization` de todas las peticiones siguientes:

```http
Authorization: Bearer {access_token}
```

!!! warning "Un usuario por integración"
    Crea en Sebastian HR un usuario para cada sistema que se conecte, con el rol que necesite y nada más: la API solo deja ver y hacer lo que ese usuario puede ver y hacer en la aplicación. Para un terminal de fichaje, un usuario de punto de acceso por terminal (ver [Puntos de acceso](#puntos-de-acceso)). Para una integración que carga datos de toda la plantilla (un ERP), un usuario de RRHH.

## Ejecutar un proceso

Los procesos se invocan con `POST`. La URL lleva el nombre del proceso, la **colección** a la que pertenece y un `0`; los parámetros van como un objeto JSON en el cuerpo de la petición:

```http
POST {url}/webapi/exec/API_MarkingInsert/emp_Markings/0
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "employeeId": 7,
  "markingTypeId": "E",
  "deviceLocalTime": "2026-12-15T08:02:00",
  "deviceTimeZoneId": "Europe/Madrid"
}
```

- **La colección es obligatoria.** Sin ella, la llamada responde con un error del tipo `Process API_MarkingInsert is defined on emp_Markings: send the object and the record (id or filter) to run it on`. La colección de cada proceso está en la tabla siguiente y en el apartado de cada proceso.
- El `0` final es obligatorio, pero no selecciona nada: el proceso recibe todo lo que necesita en el cuerpo y se ejecuta una sola vez.
- Tres procesos no pertenecen a ninguna colección y se llaman sin ella: `API_AppCompatibilityGet`, `API_CompanyConfigGet` y `API_InstanceDelete` (`POST {url}/webapi/exec/API_InstanceDelete`).
- Los nombres de los parámetros se escriben como en este artículo. Los opcionales se pueden omitir o enviar como `null`.
- Las fechas se envían en formato ISO (`yyyy-MM-dd` o `yyyy-MM-ddTHH:mm:ss`) y las horas como `HH:mm`.

### Colección de cada proceso

| Colección | Procesos |
| --- | --- |
| `emp_Employees` | `API_EmployeeCreate`, `API_EmployeeUpdate`, `API_EmployeePhotoGet`, `API_EmployeeQRGet`, `API_EmployeeDocumentDownload`, `API_NotificationMarkRead`, `API_NotificationMarkAllRead`, `API_NotificationPreferencesSave`, `API_PushTokenRegister`, `API_PushTokenUnregister` |
| `emp_Markings` | `API_MarkingInsert`, `API_MarkingInsertBulk`, `API_MarkingPendingUndo`, `API_MarkingPendingLocation`, `API_MarkingReport` |
| `emp_AccessPoints` | `API_AccessPointConfigGet`, `API_AccessPointEmployeeGet`, `API_AccessPointMarkingInsert`, `API_AccessPointPulseSubmit`, `API_AccessPointPulseDismiss` |
| `Instances` | `API_InstancePersonalDataChange`, `API_InstanceAddMarking`, `API_InstanceModifyMarking`, `API_InstanceHolidaysRequest`, `API_InstanceCancelHolidays`, `API_InstanceRequest`, `API_InstanceManage`, `API_InstanceManageByType`, `API_InstanceHolidaysDocumentUploadLink`, `API_InstanceHolidaysDocumentUpload`, `API_InstanceHolidaysDocumentDownload`, `API_InstanceHolidaysDocumentDelete`, `API_InstanceMessageSend`, `API_InstanceMessageEdit`, `API_InstanceMessageDelete`, `API_InstanceMessageMarkRead`, `API_InstanceMessageAttachmentDownload` |
| `emp_Shifts` | `API_ShiftInsert` |
| `emp_Parts_Expenses` | `API_ExpenseHeaderInsert`, `API_ExpenseHeaderUpdate`, `API_ExpenseDelete`, `API_ExpenseLineInsert`, `API_ExpenseLineUpdate`, `API_ExpenseLineDelete`, `API_ExpenseReceiptUpload`, `API_ExpenseReceiptUploadLink`, `API_ExpenseReceiptDownload`, `API_ExpenseReceiptDelete` |
| `emp_Reserves` | `API_ReserveInsert`, `API_ReserveCancel`, `API_ResourceBlock` |
| `emp_News_Articles` | `API_NewsInsert`, `API_NewsUpdate`, `API_NewsReact`, `API_NewsMarkRead`, `API_NewsCategoryInsert` |
| `emp_Courses` | `API_CourseInsert`, `API_CourseFolderInsert`, `API_CourseSubscribe`, `API_CourseUnsubscribe`, `API_CourseDocumentDownload` |
| `emp_Documents_Articles` | `API_DocumentRead`, `API_DocumentReact`, `API_DocumentFavoriteSet`, `API_DocumentAttachmentDownload` |
| `emp_Suggestions_Mailbox` | `API_SuggestionInsert`, `API_SuggestionManage`, `API_SuggestionReact` |
| `emp_Health_Surveillances` | `API_HealthSurveillanceSubscribe`, `API_HealthSurveillanceUnsubscribe`, `API_HealthSurveillanceDocumentDownload` |
| Sin colección | `API_AppCompatibilityGet`, `API_CompanyConfigGet`, `API_InstanceDelete` |

### Respuesta de un proceso

Todos los procesos responden con el mismo objeto JSON:

```json
{
  "Success": true,
  "SuccessMessage": "Marking 231748 recorded: 2026-12-15 08:02.",
  "WarningMessage": "",
  "LastException": null,
  "Data": {
    "RegId": 231748,
    "CheckTime": "2026-12-15T08:02:00",
    "CheckTimeUtc": "2026-12-15T07:02:00",
    "IncidentTypeId": 0
  }
}
```

| Campo | Contenido |
| --- | --- |
| `Success` | `true` si el proceso se ha ejecutado; `false` si ha fallado. |
| `SuccessMessage` | Mensaje para el usuario, en su idioma. Los procesos que crean algo incluyen en él su identificador (`Expense 7766 created.`). |
| `WarningMessage` | Aviso cuando el proceso se ha ejecutado, pero con alguna salvedad (por ejemplo, una solicitud que se ha denegado sola por no tener validador). |
| `LastException` | Si `Success` es `false`, el error, con el motivo en `Message`. |
| `Data` | Lo que devuelve el proceso: el registro creado, el fichero pedido, el estado... Cada proceso indica su contenido en su apartado. |

Los errores de la propia llamada (token caducado o incorrecto, proceso inexistente, falta la colección, el rol no puede usar el proceso) responden con un código HTTP de error (`400`, `401`, `403`...) y el motivo en el cuerpo.

## Ejecutar una consulta

Las consultas se invocan con `GET`. El objeto y la vista forman parte de la URL, y el resto de opciones se pasan como parámetros de la *query string*:

```http
GET {url}/webapi/list/emp_Employee/API_EmployeeList?filter=Blocked=0&page=0&pageSize=100
Authorization: Bearer {access_token}
```

### Parámetros de la URL

| Parámetro | Descripción |
| --- | --- |
| `filter` | Condición adicional para acotar los resultados, con sintaxis SQL (por ejemplo, `Employees_Holidays.EmployeeId=1 AND StatusId=1`). Opcional. |
| `page` | Número de página, empezando en `0`. |
| `pageSize` | Número de registros por página. |
| `orderBy` | Ordenación de los resultados (por ejemplo, `Date DESC`). Si no se indica, se usa el orden por defecto de la vista. |
| `defaults` | Objeto JSON con los parámetros obligatorios de la vista. Solo lo usan algunas consultas (ver apartado siguiente). |

!!! tip "Recomendación"
    Codifica los valores de `filter` y `defaults` en la URL (espacios, comillas, llaves...) antes de enviar la petición. La mayoría de clientes HTTP lo hacen automáticamente.

### Parámetros de vista obligatorios

Algunas consultas necesitan datos que se envían en el parámetro `defaults`: normalmente un empleado y un periodo, o el identificador del registro del que se piden los detalles. En ellas, todos los parámetros de `defaults` son obligatorios y ninguno se puede omitir:

```http
GET {url}/webapi/list/emp_Marking/API_MarkingList?defaults={"EmployeeId":7,"StartDate":"20260901","EndDate":"20260930"}&page=0&pageSize=100
```

- Las fechas de `defaults` van en formato `yyyyMMdd` (o `yyyyMM` en las consultas mensuales).
- `defaults` y `filter` se pueden combinar: `defaults` fija el empleado y el periodo, y `filter` acota los resultados dentro de ese periodo.
- Cada consulta que usa `defaults` lo indica en su apartado, con la tabla de sus parámetros y ejemplos.

### Uso del filtro

El valor de `filter` se añade a la condición `WHERE` de la consulta. Por eso:

- Solo admite **columnas reales** de las tablas de la consulta, no los alias de las columnas devueltas. Por ejemplo, en `API_WorkdayList` se puede filtrar por `EDD.BalanceMinutes`, pero no por `BalanceHoursText`; un alias produce el error `El nombre de columna '...' no es válido`.
- Cuando una columna existe en varias tablas, hay que cualificarla con el nombre de la tabla (`Markings.EmployeeId`, `Employees.Department`...). Los ejemplos de cada consulta indican la forma correcta.
- En las consultas que devuelven totales, el filtro se aplica **antes de agrupar**, así que no se puede filtrar por las columnas calculadas.
- Para condiciones sobre tablas relacionadas se puede usar una subconsulta `EXISTS` (ver los ejemplos de [Listar cursos](#listar-cursos) o [Listar equipos](#listar-equipos)).

!!! warning "Acota las consultas grandes"
    Las consultas de fichajes y jornadas trabajan sobre las tablas más grandes del sistema. Acota siempre el rango de fechas y usa la paginación.

### Catálogos auxiliares

Cada área incluye, cuando aplica, un apartado de catálogos con las vistas `API_Aux_` que devuelven los valores válidos de los parámetros de sus procesos. Se consultan igual que cualquier otra vista:

```http
GET {url}/webapi/list/emp_Employee/API_Aux_Countries?filter=IsoCode='ES'&page=0&pageSize=100
```

Muchos catálogos devuelven solo los valores activos, por lo que es posible que un registro histórico contenga un valor que ya no aparece en el catálogo.

## Seguridad

La API aplica la misma seguridad que la aplicación, con el usuario del token: sus roles, su [ámbito de visibilidad](../empleados-y-organizacion/ambitos-de-visibilidad.es.md) y el empleado al que está vinculado. No hay ningún parámetro que la salte: un proceso que recibe un empleado comprueba que el usuario puede actuar sobre él, y una consulta devuelve solo lo que el usuario puede ver.

### Qué datos devuelven las consultas

| Usuario | Datos de empleados que ve |
| --- | --- |
| Empleado | Solo los suyos. |
| Responsable, RRHH o administrador | Los de los empleados de su ámbito de visibilidad (o de toda la plantilla si no tiene ninguno asignado) y los suyos. |

Hay algunas excepciones, igual que en la aplicación:

- **Vacaciones y ausencias**: además de lo anterior, cada usuario ve completas las de las personas de las que es responsable, directa o indirectamente; y de los compañeros de sus equipos, solo las vacaciones y permisos aceptados o pendientes, sin motivo ni saldo.
- **Nombres de la plantilla**: la consulta `vHR_EmployeesCombo` devuelve el nombre y el identificador de los empleados que el usuario puede elegir en la aplicación (toda la plantilla, o la de su ámbito de visibilidad si tiene uno), también a un empleado (ver [Buscar un empleado por su nombre](#buscar-un-empleado-por-su-nombre)).
- **Equipos**: los miembros de los equipos en los que está el usuario o que ha creado, con su correo y teléfono de empresa.
- **Contenido compartido**: reservas, noticias, documentación, sugerencias públicas y sus reacciones se ven como en la aplicación.

Si una consulta no devuelve los datos de un empleado, normalmente es porque el usuario no puede verlo: la respuesta llega vacía, no con un error.

### Sobre qué empleados actúan los procesos

| Regla | Procesos | Quién |
| --- | --- | --- |
| El propio empleado o los de su ámbito | Las altas de solicitudes, sus justificantes, gastos y líneas de gasto, fichajes (`API_MarkingInsert`), registro de jornada (`API_MarkingReport`), inscripción en cursos y revisiones médicas, reservas, bloqueos de recursos con empleado, descarga de documentos del empleado y modificación de empleados | Un empleado, solo sobre sí mismo. Un responsable, RRHH o un administrador, sobre los empleados de su ámbito de visibilidad (o toda la plantilla si no tiene ninguno). |
| Solo el propio empleado | Reacciones, favoritos y lecturas de noticias, documentos y sugerencias, autor de una sugerencia, aprobación de solicitudes por tipo, mensajes de las solicitudes y notificaciones | Cualquier usuario, sobre el empleado vinculado a su usuario. Nadie reacciona ni aprueba en nombre de otro. |
| Reservados a RRHH | `API_EmployeeCreate`, `API_EmployeeUpdate`, `API_MarkingInsertBulk`, `API_ShiftInsert`, `API_CourseFolderInsert`, `API_NewsCategoryInsert` y `API_ResourceBlock` | Usuarios de RRHH y administradores. El resto recibe el error `Unauthorized process ... for role ...`. |

Además:

- Un empleado no puede registrar con `API_MarkingInsert` fichajes propios manuales o importados (`isManualEntry` o `isDeferredImport`): para un fichaje olvidado, crea una solicitud con `API_InstanceAddMarking`.
- Los usuarios de punto de acceso solo pueden usar los procesos `API_AccessPoint...` (ver [Puntos de acceso](#puntos-de-acceso)); cualquier otro proceso o consulta les está denegado.

## Modo mantenimiento

Mientras el modo mantenimiento de Sebastian HR está activo, los procesos que modifican datos no se ejecutan (salvo para los administradores): fallan como cualquier otro error, con el motivo `Maintenance mode is on (HR_MaintenanceMode): no changes are accepted until it ends.` Las consultas y los procesos que solo leen o descargan siguen funcionando.

Un cliente puede saber antes de enviar si el modo está activo con [`API_AppCompatibilityGet`](#aplicacion-movil). Cuando reciba ese error, conviene que deje de enviar y reintente más tarde.

## Subir documentos con un enlace de un solo uso

Algunos documentos (los tiques de una línea de gasto o el justificante de una ausencia) se pueden subir de dos formas:

- En base64, en un parámetro del proceso de subida (`API_ExpenseReceiptUpload`, `API_InstanceHolidaysDocumentUpload`).
- Con un **enlace de un solo uso**, cuando quien tiene el fichero no puede enviarlo en la llamada al proceso. Un proceso crea el enlace (`API_ExpenseReceiptUploadLink`, `API_InstanceHolidaysDocumentUploadLink`) y después se le envía el fichero, sin autenticación.

El proceso devuelve en `Data` la dirección (`Url`) y su caducidad (`ExpiresAt`). El enlace vale **una sola vez** y durante **15 minutos**. El fichero se envía así:

```http
POST {Url}
Content-Type: application/json

{
  "FileName": "ticket.jpg",
  "FileBase64": "<contenido en base64 o data URL>"
}
```

- Tamaño máximo: 10 MB.
- Si todo va bien, responde con `DocGuid`, `Name`, `Target` y `TargetId` del documento creado.
- Si falla, responde con un código HTTP y el motivo: `400` (falta el token o el cuerpo no es válido), `410` (el enlace no existe, ha caducado o ya se ha usado), `413` (más de 10 MB), `422` (quien pidió el enlace ya no puede adjuntar documentos a ese registro), `500` (no se ha podido guardar) y `503` (modo mantenimiento).
- Un cuerpo no válido no gasta el enlace, y si falla al guardar vuelve a quedar libre mientras no caduque.
- El documento se guarda en nombre del usuario que pidió el enlace, con sus permisos.

## Empleados

Los procesos de esta área se ejecutan sobre la colección `emp_Employees`. Las consultas cuelgan del objeto `emp_Employee`, salvo algunos catálogos, que tienen su propio objeto.

### Crear un empleado

```text
POST {url}/webapi/exec/API_EmployeeCreate/emp_Employees/0
```

Da de alta un empleado con sus datos personales y, en la misma llamada, puede crear también su contrato y su cuenta bancaria. Solo funciona en modo PRO <span class="fh-version-tag hr-pro-mode" title="Disponible en modo pro">Pro</span>.

!!! note "Quién puede usarlo"
    Solo RRHH y los administradores. El resto de roles recibe un error de proceso no autorizado.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Name`, `Surname` | Sí | Nombre y apellidos. |
| `Gender` | Sí | `M` (hombre) o `F` (mujer). |
| `BirthDate` | Sí | Fecha de nacimiento (`yyyy-MM-dd`). |
| `CountryOfBirth` | Sí | País de nacimiento: código ISO de dos letras (`IsoCode` de `API_Aux_Countries`, por ejemplo `ES`). |
| `IdentificationDocTypeId` | Sí | Tipo de documento identificativo: `DNI`, `NIE`, `passport`... (`TypeId` de `API_Aux_IdentificationDocTypes`). |
| `IDNumber` | Sí | Número del documento identificativo. No puede estar repetido. |
| `NSS` | Sí | Número de afiliación a la Seguridad Social. No puede estar repetido. |
| `CurrentReference` | Sí | `EmployeeId` del usuario que hace el alta. Solo queda guardado como autor del registro: no se comprueba contra el usuario del token ni cambia nada del empleado. |
| `InsertDate` | Sí | Fecha y hora de creación del registro (`yyyy-MM-ddTHH:mm:ss`). No es la fecha de inicio del contrato, que va en `StartDate`. |
| `WithoutContract` | Sí | `true` = crea solo el empleado. `false` = crea también su contrato, y entonces son obligatorios los datos del contrato. |
| `CompanyId` | Si `WithoutContract = false` | Empresa del contrato (`API_Aux_Companies`). |
| `Office` | Si `WithoutContract = false` | Oficina o centro de trabajo del contrato (`API_Aux_Offices`). |
| `ContractType` | Si `WithoutContract = false` | Tipo de contrato (`API_Aux_ContractTypes`). |
| `StartDate` | Si `WithoutContract = false` | Fecha de inicio del contrato (`yyyy-MM-dd`). |
| `PositionId`, `CategoryId` | Si `WithoutContract = false` | Puesto de trabajo y categoría profesional (`API_Aux_Positions`, `API_Aux_Categories`). |
| `CollectiveAgreementId` | Si `WithoutContract = false` | Convenio colectivo (`API_Aux_CollectiveAgreements`). |
| `RegimeId` | Si `WithoutContract = false` | Régimen de cotización a la Seguridad Social (`API_Aux_Regimes`). |
| `QuoteTypeId` | Si `WithoutContract = false` | Tipo de cotización: `0` = por hora, `1` = mensual (`API_Aux_QuoteTypes`). |
| `AnualSalary` | Si `WithoutContract = false` | Salario bruto anual. |
| `EndDate` | No | Fecha de fin del contrato (`yyyy-MM-dd`). Sin enviar = indefinido. |
| `EndTrialPeriod` | No | Fecha de fin del periodo de prueba (`yyyy-MM-dd`). |
| `WorkDayPercentage` | No | Porcentaje de jornada: `100` = jornada completa, `50` = media jornada. |
| `HourPrice`, `MonthPrice` | No | Precio por hora (cotización por hora) y precio mensual (cotización mensual). |
| `Payments` | No | Número de pagas al año (`12`, `14`...). |
| `Justification` | No | Texto que justifica la contratación, por ejemplo la causa de un contrato temporal. |
| `Tea`, `TeaId` | No | `Tea = true` si el empleado trabaja a través de una empresa de trabajo temporal (ETT); `TeaId` indica cuál (`API_Aux_TemporaryEmploymentAgencies`). |
| `TerminationReasonId` | No | Motivo de fin del contrato (`API_Aux_TerminationReasons`). |
| `FillTotalHolidays` | No | `true` = calcula los días de vacaciones del año en curso tras crear el empleado. |
| `RoundHolidaysValue` | No | `true` = redondea los días calculados con `FillTotalHolidays`. |
| `IBAN` | No | IBAN completo de la cuenta del empleado. Si se envía y se crea el contrato, se crea la cuenta bancaria y se asocia al contrato. |
| `Alias`, `CountryControl`, `BankNumberEntity`, `BankNumberOffice`, `CD`, `AccountNumber` | No | Nombre de la cuenta, país del IBAN (`ES`), entidad, oficina, dígitos de control y número de cuenta. Solo se guardan junto con `IBAN`. |
| `EmployeeMail`, `EmployeePhone` | No | Email y teléfono de empresa. |
| `PersonalEmail`, `PersonalPhone` | No | Email y teléfono personales. |
| `Address`, `PostalCode`, `City`, `ProvinceState`, `Country` | No | Dirección. `Country` es el `IsoCode` de `API_Aux_Countries`; `ProvinceState` es texto libre. |
| `Address_Google` | No | Dirección con el formato de Google Maps. Se admite, pero no se guarda en la ficha. |
| `IdentificationDocRenovationDate` | No | Fecha de renovación (caducidad) del documento identificativo (`yyyy-MM-dd`). |
| `EmergContactName`, `EmergContactPhone` | No | Persona de contacto en caso de emergencia y su teléfono. |
| `PersonalObservations` | No | Observaciones personales, hasta 1000 caracteres. |

**Devuelve** en `Data`: `EmployeeId`, el id del empleado creado. `SuccessMessage` también lo indica (`Empleado 125 creado.`, en el idioma del usuario).

!!! warning "Comprueba que el empleado se ha creado"
    - Si ya existe un empleado con el mismo `IDNumber` o el mismo `NSS`, no se crea: la respuesta llega con `Success = true`, pero `Data.EmployeeId` vale `0`.
    - En modo LITE el proceso no da de alta al empleado: la respuesta llega con `Success = true`, pero sin `EmployeeId` en `Data`.

    Da por creado el empleado solo cuando `Data.EmployeeId` es mayor que `0`.

Si la [integración con Ahora ERP](integracion-con-ahora-erp.es.md) de empleados está activa, el empleado se sincroniza con el ERP tras crearlo. Si la sincronización falla, el empleado queda creado en Sebastian HR y la respuesta no lo indica.

!!! example "Ejemplo"
    Alta de un empleado con contrato y cuenta bancaria:

    ```json
    {
      "Name": "María",
      "Surname": "García López",
      "Gender": "F",
      "BirthDate": "1990-03-15",
      "CountryOfBirth": "ES",
      "IdentificationDocTypeId": "DNI",
      "IDNumber": "12345678Z",
      "NSS": "281234567890",
      "CurrentReference": 3,
      "InsertDate": "2026-12-15T09:00:00",
      "EmployeeMail": "maria.garcia@miempresa.com",
      "PersonalPhone": "612345678",
      "Address": "Calle Mayor, 12, 3.º A",
      "PostalCode": "46001",
      "City": "Valencia",
      "ProvinceState": "Valencia",
      "Country": "ES",
      "WithoutContract": false,
      "CompanyId": 1,
      "Office": 1,
      "ContractType": 1,
      "StartDate": "2027-01-04",
      "EndTrialPeriod": "2027-04-04",
      "PositionId": 3,
      "CategoryId": 2,
      "CollectiveAgreementId": 1,
      "RegimeId": 1,
      "QuoteTypeId": 1,
      "AnualSalary": 25200.00,
      "MonthPrice": 1800.00,
      "Payments": 14,
      "WorkDayPercentage": 100,
      "FillTotalHolidays": true,
      "RoundHolidaysValue": true,
      "IBAN": "ES9121000418450200051332",
      "Alias": "Cuenta nómina",
      "CountryControl": "ES",
      "BankNumberEntity": "2100",
      "BankNumberOffice": "0418",
      "CD": "45",
      "AccountNumber": "0200051332"
    }
    ```

!!! example "Ejemplo sin contrato"
    ```json
    {
      "Name": "Juan",
      "Surname": "Pérez Fernández",
      "Gender": "M",
      "BirthDate": "1985-07-22",
      "CountryOfBirth": "ES",
      "IdentificationDocTypeId": "DNI",
      "IDNumber": "87654321X",
      "NSS": "281111111111",
      "CurrentReference": 3,
      "InsertDate": "2026-12-15T09:00:00",
      "WithoutContract": true,
      "PersonalPhone": "655443322",
      "PersonalEmail": "juan.perez@gmail.com"
    }
    ```

### Modificar un empleado

```text
POST {url}/webapi/exec/API_EmployeeUpdate/emp_Employees/0
```

Modifica la ficha y los datos personales de un empleado. Solo cambia los parámetros que se envían; los que no se envían o van a `null` se quedan como están.

!!! note "Quién puede usarlo"
    Solo RRHH y los administradores, y solo sobre los empleados que ven (en modo PRO, los de su [ámbito de visibilidad](../empleados-y-organizacion/ambitos-de-visibilidad.es.md)). Con otro empleado responde `You cannot act on behalf of this employee`; con uno que no existe, `Employee not found`.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado que se modifica (`EmployeeId` de [Listar empleados](#listar-empleados)). |
| `name`, `surname` | No | Nombre y apellidos. |
| `gender` | No | `M` (hombre) o `F` (mujer). |
| `mail`, `phone`, `phoneExtension`, `shortNumber` | No | Email y teléfono de empresa, extensión y número corto. |
| `office`, `positionId`, `category` | No | Oficina, puesto y categoría profesional (`API_Aux_Offices`, `API_Aux_Positions`, `API_Aux_Categories`). |
| `department`, `group`, `unitId`, `employeeLevelId` | No | Id del departamento, del grupo, de la unidad organizativa y del nivel del empleado. |
| `blocked` | No | `true` = empleado bloqueado (dado de baja en la aplicación); `false` = activo. |
| `observations`, `alert` | No | Observaciones de la ficha y texto de alerta que se muestra en ella. |
| `accessId` | No | Identificador del empleado en un sistema de acceso externo. |
| `experience`, `studies` | No | Experiencia profesional y estudios (texto). |
| `photo` | No | Ruta de una foto ya guardada en el servidor. La API no sube imágenes. |
| `gprd` | No | `true` = ha dado su consentimiento de protección de datos (RGPD). |
| `wellValued` | No | `true` = empleado bien valorado. |
| `headOfUnit` | No | `true` = es el responsable de su unidad organizativa. |
| `hideSalary` | No | `true` = oculta su salario en la aplicación. |
| `disableWebMarking` | No | `true` = no puede fichar desde la web ni desde la aplicación móvil. |
| `officeLocId`, `remoteLocId` | No | Ubicación por defecto para fichar en la oficina y en remoto (`LocId` de `API_Aux_Locations`). |
| `timeZoneMode` | No | De dónde se toma la zona horaria al fichar: `0` = oficina, `1` = ubicación, `2` = dispositivo. |
| `requiresPlanningBeforeSigning` | No | `true` = solo puede fichar si tiene el día planificado. |
| `requiresSigningToShiftLimits` | No | `true` = solo puede fichar dentro de los límites de su turno. |
| `ignoreIntermediateMarkings` | No | `true` = en el cálculo de la jornada solo cuentan el primer y el último fichaje del día. |
| `notControlPresence` | No | `true` = no se le controla la presencia (no genera incidencias por falta de fichajes). |
| `groupMarkingsModeId` | No | Cómo se agrupan sus fichajes en jornadas: `0` = según lo planificado, `1` = sin planificación. |
| `autoShiftReassignment` | No | `true` = se le reasigna el turno automáticamente según sus fichajes. |
| `rangeOfReassignment` | No | Entre qué turnos se reasigna: `0` = todos, `1` = oficina, `2` = unidad, `3` = jerarquía, `4` = ámbito. |
| `plannedByProject` | No | `true` = su planificación se hace por proyectos. |
| `nss` | No | Número de afiliación a la Seguridad Social. |
| `idNumber`, `identificationDocTypeId` | No | Número y tipo del documento identificativo (`TypeId` de `API_Aux_IdentificationDocTypes`). |
| `identificationDocRenovationDate` | No | Fecha de renovación (caducidad) del documento (`yyyy-MM-dd`). |
| `previousNie` | No | NIE anterior, si el empleado ha pasado de NIE a DNI. |
| `birthDate`, `countryOfBirth` | No | Fecha (`yyyy-MM-dd`) y país de nacimiento (`IsoCode` de `API_Aux_Countries`). |
| `address`, `postalCode`, `city`, `provinceState`, `country` | No | Dirección. `country` es el `IsoCode` de `API_Aux_Countries`; `provinceState` es texto libre. |
| `latitude`, `longitude` | No | Coordenadas de la dirección. |
| `personalEmail`, `personalPhone` | No | Email y teléfono personales. |
| `emergContactName`, `emergContactPhone` | No | Persona de contacto en caso de emergencia y su teléfono. |
| `status` | No | Estado civil (`StatusId` de `API_Aux_CivilStatuses`). |
| `familySituationId`, `children` | No | Situación familiar (`API_Aux_FamilySituations`) y número de hijos. |
| `drivingLicense` | No | Carnet de conducir (texto libre, por ejemplo `B`). |
| `studiesLevel` | No | Nivel de estudios (`API_Aux_StudiesLevels`). |
| `personalObservations` | No | Observaciones personales. |

**Devuelve** `Data` vacío. Si no se envía ningún parámetro aparte de `employeeId`, no cambia nada y responde igualmente con éxito.

Si la [integración con Ahora ERP](integracion-con-ahora-erp.es.md) de empleados está activa, los cambios se replican en el ERP. Si entonces no se puede conectar con el ERP, no cambia nada y responde con el error `Invalid ERP connection string. Please check your ERP connection string`.

!!! example "Ejemplo"
    ```json
    {
      "employeeId": 12,
      "mail": "maria.garcia@miempresa.com",
      "office": 2,
      "positionId": 4,
      "address": "Calle Colón, 22, 4.º B",
      "city": "Valencia",
      "postalCode": "46004",
      "disableWebMarking": false
    }
    ```

### Foto de un empleado

```text
POST {url}/webapi/exec/API_EmployeePhotoGet/emp_Employees/0
```

Devuelve la foto de perfil de un empleado. Es solo de lectura: la foto no se puede subir ni cambiar por la API.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `EmployeeId` | Sí | Empleado (`EmployeeId` de [Listar empleados](#listar-empleados)). |

**Devuelve** en `Data`: `EmployeeId` y `PhotoBase64`, la imagen como data URI (`data:image/jpeg;base64,...`, con el tipo según la extensión del fichero).

- Un empleado sin foto no es un error: responde con éxito y `PhotoBase64 = null`.
- Responde con error si el empleado no existe o si no se encuentra el fichero de su foto.

!!! example "Ejemplo"
    ```json
    {
      "EmployeeId": 7
    }
    ```

    `Data` de la respuesta:

    ```json
    {
      "EmployeeId": 7,
      "PhotoBase64": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEASABIAAD..."
    }
    ```

### QR de fichaje del empleado

```text
POST {url}/webapi/exec/API_EmployeeQRGet/emp_Employees/0
```

Crea un código QR nuevo del empleado del usuario del token. Sirve para fichar en un [terminal Kapri](kapri.es.md), si allí está activo el fichaje por QR, y para iniciar sesión en la aplicación móvil de Sebastian HR. No tiene parámetros: se envía un cuerpo vacío (`{}`).

!!! note "Quién puede usarlo"
    Cualquier usuario vinculado a un empleado, y siempre para sí mismo: no se puede pedir el QR de otro empleado. Un usuario que no es un empleado recibe el error `The current user is not linked to an employee`.

**Devuelve** en `Data`:

| Campo | Descripción |
| --- | --- |
| `EmployeeId` | Empleado del QR. |
| `QRCode` | El texto que va en la imagen. Es un JSON con `url` (dirección de Sebastian HR), `user` (usuario que lo ha pedido) y `code` (código de un solo uso). La imagen la genera quien llama a partir de este texto. |
| `ExpiresAt` | Fecha y hora de caducidad, en UTC (ISO 8601). |
| `LifetimeSeconds` | Segundos que vale el código: `60`. |

`SuccessMessage` también trae el texto del QR (`Tu código QR es {...}.`).

- Cada código vale **60 segundos y una sola vez**. Cada llamada crea uno nuevo; los anteriores siguen valiendo hasta que caducan o se usan. Pide otro un poco antes de `ExpiresAt` y no lo guardes.
- El terminal Kapri ficha con `code`. La aplicación móvil usa `url` y `user` para iniciar sesión y pide la contraseña: el QR no da acceso por sí solo.
- Se puede pedir aunque el fichaje por QR no esté activo. Para saber si los terminales Kapri lo aceptan, consulta `ActiveQR` en [Configuración de fichaje de un empleado](#configuracion-de-fichaje-de-un-empleado).

!!! example "Ejemplo"
    `Data` de la respuesta:

    ```json
    {
      "EmployeeId": 7,
      "QRCode": "{\"url\":\"https://rrhh.miempresa.com\",\"user\":\"mgarcia\",\"code\":\"9f1c2e7a4b3d4c5e8f6a7b8c9d0e1f2a\"}",
      "ExpiresAt": "2026-12-15T09:31:00.0000000Z",
      "LifetimeSeconds": 60
    }
    ```

### Listar empleados

```text
GET {url}/webapi/list/emp_Employee/API_EmployeeList
```

Lista la ficha de los empleados con sus datos básicos, organizativos, personales y del contrato vigente.

!!! note "Qué empleados devuelven las consultas de empleados"
    Esta consulta y las siguientes de esta área solo devuelven los empleados que el usuario del token puede ver:

    - **Un empleado**: solo a sí mismo. Si pide otro `EmployeeId`, la respuesta llega vacía.
    - **Un responsable, RRHH o un administrador**: a sí mismo y a los empleados que ve (en modo PRO, los de su [ámbito de visibilidad](../empleados-y-organizacion/ambitos-de-visibilidad.es.md); todos si no está en ninguno).

    Para buscar a cualquier persona de la plantilla por su nombre, usa [Buscar un empleado por su nombre](#buscar-un-empleado-por-su-nombre). Más detalles en [Seguridad](#seguridad).

| Filtro de ejemplo | Resultado |
| --- | --- |
| `Employees.EmployeeId=5` | Un empleado. |
| `Employees.Blocked=0` | Solo empleados no bloqueados. |
| `Employees.Department=6` | Solo los empleados de un departamento. |
| `vHR_Employee.CurrentMode=1` | Solo empleados con contrato vigente y sin baja. |

**Devuelve**:

- **Ficha**: `EmployeeId`, `Name`, `Surname`, `FullName`, `Gender`, `Mail`, `Phone`, `Blocked` (empleado bloqueado, es decir, dado de baja en la aplicación), `Discharge` (fecha de bloqueo), `Inserted`, `LastUpdate`.
- **Organización**: `Office`/`OfficeDescrip`, `Department`/`DepartmentDescrip`, `Category`/`CategoryDescrip`, `PositionId`/`PositionDescrip`, `Group`/`GroupDescrip`, `UnitId`/`OrgUnitName`, `ScopeId`/`ScopeDescrip`.
- **Datos personales**: `NSS`, `IDNumber`, `IdentificationDocTypeId`, `BirthDate`, `Country`, `CountryOfBirth`, `Address`, `City`, `PostalCode`, `ProvinceState`, `PersonalEmail`, `PersonalPhone`.
- **Contrato vigente**: `ContractId`, `ContractStartDate`, `ContractEndDate`, `ContractType`/`ContractTypeDescrip`, `CompanyId`/`CompanyDescrip`, `RegimeId`/`RegimeDescrip`, `CollectiveAgreementId`/`CollectiveAgreementDescrip`, `TeaId`/`TeaDescrip` (ETT), `Locked` (igual que `Blocked`).
- **Situación contractual**: `CurrentMode` (`1` = operativo, `2` = de baja, `0` = contrato interrumpido, `-1` = sin contrato) y `ContractualStatus` (`1` = operativo, `0` = de baja o con el contrato interrumpido, `-1` = sin contrato).

En modo LITE, `CompanyId` es la empresa de la oficina del empleado.

### Buscar un empleado por su nombre

```text
GET {url}/webapi/list/emp_Employee/vHR_EmployeesCombo
```

Lista corta con el id y el nombre de los empleados, para buscar a alguien por su nombre y obtener su `EmployeeId`. A diferencia de [Listar empleados](#listar-empleados), devuelve los nombres de toda la plantilla (o de su ámbito de visibilidad, si el usuario está en uno), también a un empleado: así puede elegir a un compañero.

- Buscar por nombre: `filter=Employees.FullName LIKE '%García%'`
- Ordenar por nombre: `orderBy=FullName`

**Devuelve**: `EmployeeId`, `Name`, `Surname`, `FullName`, `IdFullnamecombo` (el id y el nombre juntos como texto, `7  María García López`) e `IdFullnamec` (lo mismo en HTML).

### Datos personales de un empleado

```text
GET {url}/webapi/list/emp_Employee/API_EmployeePersonalData?defaults={defaults}
```

Devuelve los datos personales de un empleado, sin la foto (se pide con [Foto de un empleado](#foto-de-un-empleado)). Una fila. Un empleado no puede cambiar sus datos directamente: los pide con la solicitud de cambio de información personal (`API_InstancePersonalDataChange`).

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |

- `defaults={"EmployeeId":7}`

**Devuelve**:

- **Ficha**: `EmployeeId`, `Name`, `Surname`, `FullName`, `Gender`, `Mail`, `Phone`.
- **Documento**: `NSS`, `IDNumber`, `IdentificationDocTypeId`/`IdentificationDocTypeDescrip`, `IdentificationDocRenovationDate`, `PreviousNie`.
- **Nacimiento y dirección**: `BirthDate`, `CountryOfBirth`/`CountryOfBirthName`, `Country`/`CountryName`, `Address`, `City`, `PostalCode`, `ProvinceState`, `Latitude`, `Longitude`.
- **Contacto**: `PersonalEmail`, `PersonalPhone`, `EmergContactName`, `EmergContactPhone`.
- **Familia y estudios**: `Status`/`StatusDescrip` (estado civil), `FamilySituationId`/`FamilySituationDescrip`, `Children`, `DrivingLicense`, `StudiesLevel`/`StudiesLevelDescrip`.
- **Otros**: `PersonalObservations`, `Inserted`, `LastUpdate` (fechas de alta y de última modificación de los datos personales).

### Configuración de fichaje de un empleado

```text
GET {url}/webapi/list/emp_Employee/API_EmployeeMarkingConfig?defaults={defaults}
```

Indica desde qué tipos de ubicación puede fichar un empleado y cuál fue su último fichaje: si está dentro de su jornada, para ofrecerle fichar la entrada o la salida. Una fila.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |

- `defaults={"EmployeeId":7}`

**Devuelve**:

| Columna | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |
| `ActiveOffice`, `ActiveRemote`, `ActiveOther` | `1` si se puede fichar en la oficina, en remoto o en otras ubicaciones, según la configuración de los tipos de ubicación. Valen `0` si el empleado tiene desactivado el fichaje web. |
| `ActiveQR` | `1` si los terminales Kapri aceptan el QR del empleado para fichar. |
| `DisableWebMarking` | `1` = el empleado no puede fichar desde la web ni desde la aplicación móvil. |
| `IsWorking` | `1` si su último fichaje válido es una entrada, es decir, si está dentro de su jornada. Si la jornada en curso no tiene fichajes, también vale `1` cuando su último fichaje válido de las últimas 12 horas es una entrada, para que pueda fichar la salida de un turno de noche. |
| `LastMarkingTypeId` | Tipo del último fichaje válido: `E` = entrada, `S` = salida. |
| `LastCheckTimeUtc` | Fecha y hora del último fichaje válido, en UTC. |
| `LastTime` | Hora local del último fichaje válido (`HH:mm`). |
| `LastLocationDescrip` | Ubicación del último fichaje válido. |

Sin ningún fichaje válido, `IsWorking` vale `0` y las cuatro columnas `Last...` van a `null`.

### Incidencias de fichaje de un empleado

```text
GET {url}/webapi/list/emp_Employee/API_EmployeeIncidentList?defaults={defaults}
```

Lista las incidencias de las jornadas de uno o de todos los empleados que ve el usuario, con su tipo, su estado y la pista para resolverlas. Son las mismas que el empleado ve en la aplicación. Ordenadas por fecha, de la más reciente a la más antigua.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. `0` = todos los que ve el usuario. |
| `StartDate`, `EndDate` | Rango de fechas de jornada (`yyyyMMdd`, ambos inclusive). |
| `OnlyPending` | `1` = solo las pendientes; `0` = también las resueltas y las ignoradas. |

- Pendientes de un empleado en un mes: `defaults={"EmployeeId":7,"StartDate":"20261101","EndDate":"20261130","OnlyPending":1}`
- Solo los días laborables sin fichajes: `filter=I.IncidenceTypeId=18`
- Solo las incidencias de fichajes: `filter=T.Category='MARKING'`

**Devuelve** una fila por empleado, fecha y tipo de incidencia:

- **Incidencia**: `EmployeeId`, `Date`, `IncidenceTypeId`, `DetectedAt`, `Source`.
- **Tipo**: `TypeCode`, `TypeDescription`, `TypeCategory` (`MARKING` = fichajes, `PLANNING` = planificación, `WORKDAY` = jornada, `COMPLIANCE` = límites legales y de convenio, `INTEGRITY` = cambios en días cerrados), `TypeSeverity` (`1` = informativa, `2` = aviso, `3` = crítica), `TypeIconClass`, `ResolutionHint` (pista para resolverla), `AllowManualResolution` (se puede resolver a mano), `BlocksValidation` (impide validar la jornada).
- **Estado**: `StatusCode` (`PENDING`, `RESOLVED` o `IGNORED`), `StatusName`, `IsPending`, `ResolvedAt`, `ResolutionType`.
- **Aviso de incidencias**: `CountsInBadge` vale `1` si la incidencia cuenta en el número del [aviso de incidencias](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/incidencias-en-el-dashboard.es.md) de la página de inicio del empleado: pendiente, de fichaje y de los últimos días configurados, sin contar hoy.

`TypeDescription`, `ResolutionHint` y `StatusName` llegan traducidos al idioma del usuario cuando hay traducción.

### Número de incidencias pendientes de un empleado

```text
GET {url}/webapi/list/emp_Employee/API_EmployeeIncidentCount?defaults={defaults}
```

Devuelve el número que muestra el [aviso de incidencias](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/incidencias-en-el-dashboard.es.md) de la página de inicio del empleado: sus incidencias de fichaje pendientes de los últimos días configurados (30 por defecto), hasta ayer. Una fila.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |

- `defaults={"EmployeeId":7}`

**Devuelve**: `EmployeeId`, `PrevDays` (días hacia atrás que se cuentan), `StartDate` y `EndDate` (el rango contado) y `NumberPendingIncidents` (cada tipo de incidencia cuenta una vez por día).

### Control de ubicaciones de un empleado en un mes

```text
GET {url}/webapi/list/emp_Employee/EmployeeLocationsControlMonth?defaults={defaults}
```

Indica si un empleado ha incumplido en un mes natural las [reglas de control de localizaciones](../fichajes-y-jornadas/gestion-de-fichajes-y-jornadas/reglas-de-control-de-localizaciones.es.md) que tiene asignadas, y cuántos días lleva en la ubicación controlada. Una fila. Esta consulta no lleva el prefijo `API_`.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |
| `Month` | Mes, de `1` a `12`. |
| `Year` | Año. |

- `defaults={"EmployeeId":7,"Month":9,"Year":2026}`

**Devuelve**:

| Columna | Descripción |
| --- | --- |
| `EmployeeId`, `Month`, `Year` | Empleado y mes consultados. |
| `ControlType` | Tipo de control de la regla: `0` = sin regla activa en el mes, `1` = por días mensuales, `2` = localización requerida en horario, `3` = localización no permitida en horario. |
| `MaxDays` | Máximo de días que permite la regla. `null` sin regla. |
| `ControlledDays` | Días acumulados en la ubicación controlada. |
| `NonCompliance` | `1` si algún día del mes incumple la regla. |

Sin regla activa en el mes: `ControlType = 0`, `MaxDays = null`, `ControlledDays = 0` y `NonCompliance = 0`.

### Control de ubicaciones de un empleado en un año

```text
GET {url}/webapi/list/emp_Employee/API_EmployeeLocationsControlYear?defaults={defaults}
```

Devuelve lo mismo que [Control de ubicaciones de un empleado en un mes](#control-de-ubicaciones-de-un-empleado-en-un-mes) para el mes pedido y, además, el acumulado del año: cuántos meses y cuáles ha incumplido entre el 1 de enero y el final del mes pedido (incluido, aunque esté en curso). Evita consultar el año mes a mes. Una fila.

Los parámetros de `defaults` son los mismos: `EmployeeId`, `Month` y `Year`.

- `defaults={"EmployeeId":7,"Month":11,"Year":2026}`

**Devuelve** las columnas de la consulta mensual (`EmployeeId`, `Month`, `Year`, `ControlType`, `MaxDays`, `ControlledDays`, `NonCompliance`) más:

| Columna | Descripción |
| --- | --- |
| `ControlledLocationTypeId` | Tipo de ubicación que controla la regla del mes pedido: `0` = oficina, `1` = remoto, `2` = otros. `null` sin regla. |
| `NonComplianceCount` | Número de meses del año, hasta el mes pedido, con `NonCompliance = 1`. |
| `NonComplianceMonths` | Esos meses en número, de menor a mayor y separados por comas (`"3,7"`). Vacío si no hay ninguno. |

Un mes sin regla cuenta como cumplido.

### Días en remoto de un empleado en un mes

```text
GET {url}/webapi/list/emp_Employee/API_EmployeeRemoteDaysMonth?defaults={defaults}
```

Lista los días de un mes natural en los que el empleado trabajó en remoto y que cuentan para su límite de días en remoto: son los que suman en `ControlledDays` de [Control de ubicaciones de un empleado en un mes](#control-de-ubicaciones-de-un-empleado-en-un-mes). Una fila por día, ordenadas por fecha.

Los parámetros de `defaults` son los mismos: `EmployeeId`, `Month` y `Year`.

- `defaults={"EmployeeId":7,"Month":10,"Year":2026}`

Un día cuenta si ese día el empleado tiene asignada una regla activa por días mensuales sobre la ubicación remota y su ubicación predominante del día es remoto. Si no tiene esa regla en el mes, la respuesta llega vacía.

**Devuelve**: `EmployeeId`, `Date`.

### Cumplimiento del teletrabajo por empleado y mes

```text
GET {url}/webapi/list/emp_Employee/API_EmployeeTeleworkComplianceYear?defaults={defaults}
```

Devuelve los incumplimientos del teletrabajo de un año, con una fila por empleado y mes: los días en remoto, si ese mes incumplió sus reglas de ubicación y cuántos meses las ha incumplido en el año. Pensada para RRHH: de todos los empleados que ve o de uno. Usa el mismo criterio que el informe [Cumplimiento del teletrabajo](../informes/informes-de-control-horario.es.md#cumplimiento-del-teletrabajo).

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `Year` | Año. |
| `EmployeeId` | Empleado. `0` = todos los que ve el usuario. |

- Todos los empleados: `defaults={"Year":2026,"EmployeeId":0}`
- Solo los meses incumplidos: `filter=TW.NonCompliance=1`
- Solo los empleados con algún incumplimiento en el año: `filter=TW.YearNonCompliantMonths>0`

**Devuelve**, ordenado por nombre y mes:

| Columna | Descripción |
| --- | --- |
| `EmployeeId`, `FullName` | Empleado. |
| `Year`, `Month` | Año y mes. |
| `TeleworkDays` | Días del mes con ubicación predominante remoto. |
| `CountedTeleworkDays` | Los que cuentan para el máximo de su regla por días mensuales en remoto. No cuentan los de un periodo de desactivación de la regla. |
| `MaxTeleworkDays` | Ese máximo. `null` si ninguna regla del mes limita los días en remoto. |
| `NonCompliantDays` | Días que incumplen alguna regla: los que pasan del máximo o los que tienen fichajes fuera de la ubicación que pide su horario. |
| `NonCompliance` | `1` si el mes tiene algún día incumplido. |
| `YearNonCompliantMonths` | Meses del año con `NonCompliance = 1`. Es el mismo valor en todas las filas del empleado y no cambia aunque se filtren meses. |
| `RuleNames` | Reglas aplicadas ese mes, separadas por comas. `null` si todas estuvieron desactivadas el mes entero. |

- Solo salen los empleados con alguna regla de ubicación que controle algo en el año, y un mes por cada mes en que la tuvieron asignada. En el año en curso, hasta el mes actual; un año futuro no devuelve nada.
- Un mes con la regla desactivada entero sale con sus días en remoto, `RuleNames = null` y sin incumplimiento.

!!! tip "Recomendación"
    Con muchos empleados la consulta puede tardar varios segundos, y cada página se vuelve a calcular. Usa páginas grandes o filtra por empleado o por los meses incumplidos.

### Catálogos de empleados

Valores válidos para los parámetros de [Crear un empleado](#crear-un-empleado) y [Modificar un empleado](#modificar-un-empleado):

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Employee/API_Aux_Countries` | `CountryOfBirth`, `Country`, `CountryControl`, `countryOfBirth`, `country` (solo países activos) | `IsoCode`, `Iso3`, `Name`, `IsoName`, `Active` |
| `emp_Employee/API_Aux_IdentificationDocTypes` | `IdentificationDocTypeId`, `identificationDocTypeId` (solo tipos activos) | `TypeId`, `Descrip`, `Active` |
| `emp_Category/API_Aux_Categories` | `CategoryId`, `category` | `Category`, `Descrip` |
| `emp_Collective_Agreement/API_Aux_CollectiveAgreements` | `CollectiveAgreementId` | `CollectiveAgreementId`, `CollectiveAgreementCode`, `Descrip` |
| `emp_Company/API_Aux_Companies` | `CompanyId` | `CompanyId`, `Company`, `CIF` |
| `emp_Contract_Type/API_Aux_ContractTypes` | `ContractType` | `ContractType`, `Descrip` |
| `emp_Contract_TerminationReason/API_Aux_TerminationReasons` | `TerminationReasonId` (solo activos) | `TerminationReasonId`, `Descrip`, `Active` |
| `emp_Office/API_Aux_Offices` | `Office`, `office` | `Office`, `Descrip`, `CompanyId`, `City`, `Province`, `Country` |
| `emp_Position/API_Aux_Positions` | `PositionId`, `positionId` | `PositionId`, `Position` |
| `emp_Quote_Type/API_Aux_QuoteTypes` | `QuoteTypeId` (`0` = por hora, `1` = mensual) | `QuoteTypeId`, `Descrip` |
| `emp_Regime/API_Aux_Regimes` | `RegimeId` | `RegimeId`, `Code`, `Descrip` |
| `emp_TemporaryEmploymentAgency/API_Aux_TemporaryEmploymentAgencies` | `TeaId` (solo agencias activas) | `TeaId`, `Name`, `Email`, `Phone`, `Disabled` |

Los valores de `status`, `familySituationId`, `studiesLevel`, `officeLocId` y `remoteLocId` de [Modificar un empleado](#modificar-un-empleado) salen de `API_Aux_CivilStatuses`, `API_Aux_FamilySituations`, `API_Aux_StudiesLevels` y `API_Aux_Locations`, que están en los catálogos de instancias.

## Documentos de empleado

Son los documentos de la ficha del empleado, los mismos que muestra su ficha en la aplicación, incluidas las nóminas repartidas. El listado no trae el contenido: cada documento se descarga aparte con su `DocGuid`.

### Listar los documentos de un empleado

```text
GET {url}/webapi/list/Document_Object/API_EmployeeDocumentList?defaults={defaults}
```

Lista los documentos de la ficha de un empleado con los datos de su última revisión, sin el contenido. Ordenados por fecha de creación, del más reciente al más antiguo.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |

- `defaults={"EmployeeId":7}`
- Solo las nóminas: `filter=D.CategoryId='Payroll'`
- Solo los creados desde una fecha: `filter=D.CreationDate>='20260101'`

!!! note "Qué documentos devuelve"
    Un empleado y un responsable solo ven sus propios documentos; RRHH, los de los empleados que ve. Con otro empleado la respuesta llega vacía.

**Devuelve**: `DocGuid`, `EmployeeId`, `Name`, `Description`, `CategoryId`/`CategoryDescrip`, `CreationDate`, `Revision`, `FileType` (`PDF`, `DOCX`...), `Extension`, `StorageType` (dónde se guarda el fichero: `DiskFile` en el servidor), `InProgress`.

### Descargar un documento de un empleado

```text
POST {url}/webapi/exec/API_EmployeeDocumentDownload/emp_Employees/0
```

Descarga el contenido de un documento de la ficha de un empleado, en su última revisión.

!!! note "Quién puede usarlo"
    Un empleado solo puede descargar sus propios documentos; RRHH, los de los empleados que ve.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `EmployeeId` | Sí | Empleado. |
| `DocGuid` | Sí | Documento (`DocGuid` de [Listar los documentos de un empleado](#listar-los-documentos-de-un-empleado)). Tiene que ser de ese empleado. |

**Devuelve** en `Data`: `DocGuid`, `Name`, `FileName`, `ContentType` (según la extensión; `application/octet-stream` si no se reconoce), `Revision` y `FileBase64` (el fichero en base64).

Responde con error si `DocGuid` no es un GUID válido, si el documento no es de ese empleado (`Document not found for this employee`), si el fichero no está guardado en el servidor o si no se encuentra.

!!! example "Ejemplo"
    ```json
    {
      "EmployeeId": 7,
      "DocGuid": "3f2b8c1e-5a4d-4c7e-9b1a-2d6e8f0a1b2c"
    }
    ```

## Fichajes

Procesos para registrar fichajes desde otro sistema (una aplicación propia, un ERP, una carga de datos) y consultas de fichajes, jornadas y horas. Si vas a conectar un terminal de fichaje compartido, usa los procesos de [Puntos de acceso](#puntos-de-acceso).

### Insertar un fichaje

```text
POST {url}/webapi/exec/API_MarkingInsert/emp_Markings/0
```

Registra una entrada o una salida de un empleado. Calcula la hora oficial del fichaje con la zona horaria que corresponde al empleado (la de su oficina, la de la ubicación o la del dispositivo, según su modo de zona horaria).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado que ficha (`EmployeeId` de `API_EmployeeList`). |
| `markingTypeId` | Sí | `E` = entrada, `S` = salida (catálogo `API_Aux_MarkingTypes`). |
| `deviceLocalTime` | Sí | Fecha y hora local del dispositivo al fichar, sin zona horaria (`2026-12-15T08:02:00`). Es la hora del fichaje. |
| `deviceTimeZoneId` | No | Zona horaria del dispositivo, en formato Windows (`Romance Standard Time`) o IANA (`Europe/Madrid`). Sin ella, la hora se interpreta en la zona horaria de la oficina del empleado. |
| `locId` | No | Ubicación del fichaje (`LocId` del catálogo `API_Aux_Locations`). Con `-1` se usa la ubicación por defecto del empleado que indique `locTypeField`. |
| `locTypeField` | Si `locId = -1` | `OfficeLocId` (ubicación de oficina) o `RemoteLocId` (ubicación de teletrabajo). Si el empleado no tiene esa ubicación configurada, devuelve error. Se ignora con cualquier otro `locId`. |
| `terminalCode` | No | Código del terminal o dispositivo desde el que se ficha. |
| `location` | No | Posición `latitud,longitud`. |
| `comments` | No | Comentario del fichaje. |
| `markClassId` | No | Clase del fichaje: `0` = trabajo efectivo (por defecto), `1` = disponibilidad. |
| `ip` | No | IP de origen. Solo se guarda en los fichajes manuales o importados; en los demás se guarda la IP de la conexión. |
| `isManualEntry` | No | `true` = fichaje introducido a mano (correcciones, carga de fichajes pasados). No pasa por el control de desfase horario ni por las comprobaciones de fichaje en vivo. Por defecto `false`. |
| `isDeferredImport` | No | `true` = fichaje real que llega más tarde desde otro sistema, por ejemplo un ERP. Igual que el anterior, no pasa por el control de desfase ni por las comprobaciones, pero el fichaje se guarda como no manual. Por defecto `false`. |
| `undoSeconds` | No | Segundos (máximo 60) de margen para deshacer el fichaje antes de guardarlo. Sin enviar o `0`, se guarda al momento. No admite `isManualEntry` ni `isDeferredImport`. |
| `locationWaitSeconds` | No | Solo con `undoSeconds`: segundos (máximo 60) que el fichaje espera, además, a la posición GPS si no llega en `location`. |
| `pendingId` | No | Solo con `undoSeconds`: identificador (GUID) que el cliente da al fichaje pendiente, para poder deshacerlo sin esperar a la respuesta. Sin enviar, lo crea el servidor. |

**Devuelve** en `Data`: `RegId` (identificador del fichaje), `CheckTime` (hora oficial del fichaje, en la zona horaria del empleado), `CheckTimeUtc` (la misma hora en UTC) e `IncidentTypeId` (`19` si el fichaje ha quedado marcado por desfase horario; `0` si no). `SuccessMessage` lleva el identificador y la hora: `Marking 231748 recorded: 2026-12-15 08:02.`

!!! note "Quién puede usarlo"
    Un empleado, solo para sus propios fichajes en vivo: un fichaje propio manual o importado (`isManualEntry` o `isDeferredImport`) solo lo puede registrar quien tiene permiso para [insertar fichajes en bloque](#insertar-fichajes-en-bloque), es decir, RRHH. Para un fichaje olvidado, el empleado crea una solicitud con `API_InstanceAddMarking`. Un responsable, RRHH o un administrador puede fichar por los empleados de su ámbito de visibilidad. Ver [Seguridad](#seguridad).

**Comprobaciones de los fichajes en vivo.** Si el fichaje no es manual ni importado, Sebastian HR hace antes de guardarlo las mismas comprobaciones que el botón de fichar de la aplicación. Si alguna falla, no lo guarda: `Success` es `false` y el motivo de `LastException.Message` empieza por `[HR_PunchRefused:código]`, seguido del texto en el idioma del usuario.

| Código | Motivo |
| --- | --- |
| `not_allowed` | El empleado no puede fichar ahora: por ejemplo, no tiene contrato en vigor <span class="fh-version-tag hr-pro-mode" title="Disponible en modo pro">Pro</span>, no tiene planificación para hoy y se le exige, o está fuera de los límites de su turno. |
| `sequence` | El fichaje no es el que toca: una entrada después de otra entrada, una salida después de otra salida o una salida sin entrada. También cuenta un fichaje del mismo empleado que esté pendiente de guardar (ver margen para deshacer). |
| `ip` | La ubicación solo deja fichar desde ciertas IP y la de la conexión no es una de ellas. |

- La salida de un turno de noche se acepta aunque la entrada sea del día anterior, si es de las últimas 12 horas.
- En los fichajes en vivo, la IP que se comprueba y se guarda es siempre la de la conexión, nunca la del parámetro `ip`.
- Si la ubicación restringe por IP pero deja fichar desde otras, el fichaje se guarda con una incidencia de IP no permitida. Con IP no permitida, se avisa a quien la ubicación tenga configurado para recibir el aviso, tanto si se guarda como si se rechaza.

!!! warning "Control de desfase horario"
    Si la hora del fichaje (`deviceLocalTime` en su zona horaria) se aparta más de 8 minutos de la hora actual del servidor, hacia atrás o hacia delante, el fichaje se guarda con la hora enviada, pero queda marcado con la incidencia **Desfase horario dispositivo** para que RRHH lo revise, e `IncidentTypeId` vale `19`. No se aplica a los fichajes manuales ni a los importados. Según el caso:

    - **Correcciones o cargas de fichajes pasados**: envía `"isManualEntry": true`. El fichaje queda como manual.
    - **Fichajes reales que llegan con retraso desde otro sistema** (por ejemplo, una sincronización periódica con el ERP): envía `"isDeferredImport": true`. El retraso es de la importación, no del dispositivo, y el fichaje se conserva como no manual.

**Margen para deshacer.** Con `undoSeconds`, el fichaje se comprueba al momento, pero se guarda pasados esos segundos; hasta entonces se puede anular con [Deshacer un fichaje pendiente](#deshacer-un-fichaje-pendiente). Es lo que hace la aplicación móvil de Sebastian HR con su botón **Deshacer**:

- `Data` trae entonces `PendingId` (texto), `RecordAfterSeconds` y `Undone`, en lugar de `RegId`. `SuccessMessage`: `Marking {PendingId} pending: it is recorded in {n} seconds unless undone.`
- Con `pendingId`, el identificador lo pone el cliente: puede deshacer sin esperar a esta respuesta. Si la anulación llega antes que el fichaje, el fichaje no se guarda y la respuesta trae `Undone = true`. Repetir el envío con el mismo `pendingId` no duplica el fichaje. Un `pendingId` que no es un GUID, o que ya usa otro usuario, devuelve error.
- Con `locationWaitSeconds`, si no se envía `location`, el fichaje espera además a la posición que se mande con [Enviar la posición de un fichaje pendiente](#enviar-la-posicion-de-un-fichaje-pendiente); pasado ese tiempo, se guarda sin ella.
- La hora del fichaje es siempre `deviceLocalTime`, no la del momento de guardarlo.
- Si al guardarlo falla (por ejemplo, porque entre tanto el empleado ha fichado lo mismo en otro sitio), el error ya no llega en la respuesta: quien fichó recibe una notificación de que el fichaje no se ha guardado.

!!! example "Ejemplo"
    Fichaje en vivo desde una aplicación propia, con la hora actual del dispositivo:

    ```json
    {
      "employeeId": 7,
      "markingTypeId": "E",
      "deviceLocalTime": "2026-12-15T08:02:00",
      "deviceTimeZoneId": "Europe/Madrid",
      "terminalCode": "APP-PROPIA",
      "location": "39.4699,-0.3763"
    }
    ```

    Respuesta:

    ```json
    {
      "Success": true,
      "SuccessMessage": "Marking 231748 recorded: 2026-12-15 08:02.",
      "WarningMessage": "",
      "LastException": null,
      "Data": {
        "RegId": 231748,
        "CheckTime": "2026-12-15T08:02:00",
        "CheckTimeUtc": "2026-12-15T07:02:00",
        "IncidentTypeId": 0
      }
    }
    ```

!!! example "Ejemplo de corrección de RRHH"
    ```json
    {
      "employeeId": 7,
      "markingTypeId": "S",
      "deviceLocalTime": "2026-12-12T17:00:00",
      "locId": 2,
      "comments": "Olvidó fichar la salida",
      "isManualEntry": true
    }
    ```

!!! example "Ejemplo de fichaje real importado a posteriori"
    ```json
    {
      "employeeId": 7,
      "markingTypeId": "E",
      "deviceLocalTime": "2026-12-14T08:01:00",
      "deviceTimeZoneId": "Romance Standard Time",
      "terminalCode": "ERP",
      "isDeferredImport": true
    }
    ```

!!! example "Ejemplo con margen para deshacer"
    Se guarda a los 5 segundos, salvo que se anule antes; sin `location`, espera hasta 15 segundos más a la posición:

    ```json
    {
      "employeeId": 7,
      "markingTypeId": "E",
      "deviceLocalTime": "2026-12-15T08:02:00",
      "deviceTimeZoneId": "Europe/Madrid",
      "undoSeconds": 5,
      "locationWaitSeconds": 15,
      "pendingId": "3f2b8c1e-6a4d-4e2b-9c71-0d5a8e7f1b23"
    }
    ```

    `Data` de la respuesta:

    ```json
    {
      "PendingId": "3f2b8c1e-6a4d-4e2b-9c71-0d5a8e7f1b23",
      "RecordAfterSeconds": 5,
      "Undone": false
    }
    ```

### Deshacer un fichaje pendiente

```text
POST {url}/webapi/exec/API_MarkingPendingUndo/emp_Markings/0
```

Anula un fichaje enviado con margen para deshacer (`undoSeconds` en [Insertar un fichaje](#insertar-un-fichaje)) si aún no se ha guardado.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `pendingId` | Sí | El `PendingId` que devolvió el fichaje, o el `pendingId` que le dio el cliente. |

**Devuelve** en `Data`: `Undone` y, si el fichaje ya estaba guardado, su `RegId`. `SuccessMessage`: `Marking {0} undone.` o `Marking {0} was already recorded and can no longer be undone.`

- `Undone = false` con `RegId`: el margen ya había pasado y el fichaje queda guardado. Para quitarlo hay que pedirlo como cualquier otro fichaje.
- Llamarlo dos veces no es un error: la segunda vez también responde `Undone = true`.
- Si el servidor aún no conoce el fichaje (la anulación llega antes que el fichaje), apunta el identificador como anulado durante unos 2 minutos y responde `Undone = true`: si el fichaje llega en ese tiempo, no se guarda.
- Solo lo puede anular el usuario que lo envió. Con el identificador de otro usuario, o uno que no es un GUID, responde con el error `Pending marking not found`.

!!! example "Ejemplo"
    ```json
    {
      "pendingId": "3f2b8c1e-6a4d-4e2b-9c71-0d5a8e7f1b23"
    }
    ```

### Enviar la posición de un fichaje pendiente

```text
POST {url}/webapi/exec/API_MarkingPendingLocation/emp_Markings/0
```

Da la posición GPS a un fichaje pendiente que la está esperando (enviado con `undoSeconds` y `locationWaitSeconds`). El fichaje deja de esperar y se guarda con ella en cuanto pasa su margen para deshacer.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `pendingId` | Sí | El `PendingId` del fichaje pendiente. |
| `location` | No | Posición `latitud,longitud` (máximo 200 caracteres). Sin ella, avisa de que no habrá posición (sin permiso o sin señal): el fichaje se guarda sin ella, sin esperar más. |

**Devuelve** en `Data`: `Applied`. Es `false` si el fichaje ya se había guardado o anulado: un fichaje guardado no se modifica desde aquí.

Se llama después de que el fichaje haya respondido. Responde con el error `Pending marking not found` si el servidor no conoce el fichaje (aún no ha llegado, ya lo ha olvidado o se ha reiniciado), si es de otro usuario o si el identificador no es un GUID.

!!! example "Ejemplo"
    ```json
    {
      "pendingId": "3f2b8c1e-6a4d-4e2b-9c71-0d5a8e7f1b23",
      "location": "39.4699,-0.3763"
    }
    ```

### Insertar fichajes en bloque

```text
POST {url}/webapi/exec/API_MarkingInsertBulk/emp_Markings/0
```

Inserta muchos fichajes en una sola llamada, por ejemplo en una sincronización periódica con otro sistema. Como referencia, unos 500 fichajes tardan entre 15 y 30 segundos, y 5.000 o más, entre 1 y 4 minutos.

!!! note "Quién puede usarlo"
    Reservado a RRHH (usuarios de RRHH y administradores).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `markingsJson` | Sí | Array JSON con los fichajes, **serializado como texto**. Campos de cada fichaje en la tabla siguiente. |
| `sourceApi` | Sí | Nombre del sistema de origen (por ejemplo, `ERP` o `ScheduledSync`). |
| `apiUserId` | No | Usuario que hace la importación. Vacío = el usuario del token. |
| `apiIp` | No | IP de origen de la importación. |

Campos de cada fichaje del array. Los nombres distinguen mayúsculas y minúsculas: escríbelos exactamente así.

| Campo | Obligatorio | Descripción |
| --- | --- | --- |
| `deviceLocalTime` | Sí | Fecha y hora local del fichaje (`yyyy-MM-ddTHH:mm:ss`). |
| `employeeId` | Sí | Empleado. |
| `markingTypeId` | No | `E` o `S`. Por defecto `E`. |
| `deviceTimeZoneId`, `locId`, `terminalCode`, `location`, `ip`, `markClassId` | No | Igual que en [Insertar un fichaje](#insertar-un-fichaje). `markClassId` es `0` por defecto. |
| `isManualEntry`, `isDeferredImport` | No | Igual que en [Insertar un fichaje](#insertar-un-fichaje). Por defecto `false`. |
| `externalId` | No | Identificador del fichaje en el sistema de origen (número). |
| `employeeExternalCode` | No | Código del empleado en el sistema de origen. |

- Los fichajes se guardan tal cual: no pasan por las comprobaciones de fichaje en vivo de [Insertar un fichaje](#insertar-un-fichaje) (secuencia, si puede fichar, IP). El control de desfase horario sí se aplica a cada fichaje: usa `isManualEntry` o `isDeferredImport` según el caso.
- O se guardan todos o ninguno. Si algún `employeeId` no existe, no se guarda nada y el error dice cuáles faltan.
- No devuelve nada en `Data`.

!!! example "Ejemplo"
    Importación desde el ERP de una entrada y una salida reales:

    ```json
    {
      "markingsJson": "[{\"deviceLocalTime\":\"2026-12-14T08:00:00\",\"deviceTimeZoneId\":\"Europe/Madrid\",\"markingTypeId\":\"E\",\"employeeId\":7,\"isDeferredImport\":true},{\"deviceLocalTime\":\"2026-12-14T17:00:00\",\"deviceTimeZoneId\":\"Europe/Madrid\",\"markingTypeId\":\"S\",\"employeeId\":7,\"isDeferredImport\":true}]",
      "sourceApi": "ERP"
    }
    ```

### Libro de registro de jornada

```text
POST {url}/webapi/exec/API_MarkingReport/emp_Markings/0
```

Genera en PDF el Libro de Registro de Jornada (registro de fichajes del artículo 34.9 del Estatuto de los Trabajadores) de un empleado entre dos fechas. Es el mismo informe que se saca desde la aplicación, pero con cualquier rango de fechas en lugar de un mes natural.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `EmployeeId` | Sí | Empleado. |
| `StartDate` | Sí | Primer día del periodo (`yyyy-MM-dd`), incluido. |
| `EndDate` | Sí | Último día del periodo (`yyyy-MM-dd`), incluido. No puede ser anterior a `StartDate`. |

**Devuelve** en `Data`: `FileName` (por ejemplo, `Workday_Register_7_20260901_20260930.pdf`), `ContentType` (`application/pdf`) y `FileBase64` (el PDF en base64).

- Los textos del informe salen en el idioma del usuario del token.
- Si el periodo abarca varios meses, la columna del día se muestra como `dd/MM`. Un mes natural completo sale con la misma cabecera que el informe mensual.
- Sin jornadas en el periodo devuelve el error `No workdays found for the selected period`.

!!! note "Quién puede usarlo"
    Un empleado, solo el suyo. Un responsable, RRHH o un administrador, el de los empleados de su ámbito de visibilidad.

!!! example "Ejemplo"
    ```json
    {
      "EmployeeId": 7,
      "StartDate": "2026-09-01",
      "EndDate": "2026-09-30"
    }
    ```

### Listar fichajes

```text
GET {url}/webapi/list/emp_Marking/API_MarkingList?defaults={defaults}
```

Devuelve los fichajes individuales (entradas y salidas, sin emparejar) de un empleado o de todos los que ve el usuario, en un rango de fechas de jornada. Lleva [parámetros de vista obligatorios](#parametros-de-vista-obligatorios).

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. `0` = todos los empleados que ve el usuario. |
| `StartDate`, `EndDate` | Rango de fechas de jornada (`yyyyMMdd`, ambos incluidos). |

- Un empleado en un mes: `defaults={"EmployeeId":7,"StartDate":"20260901","EndDate":"20260930"}`
- Todos los empleados en un día: `defaults={"EmployeeId":0,"StartDate":"20261215","EndDate":"20261215"}`
- Solo entradas no ignoradas: `filter=Markings.MarkingTypeId='E' AND Markings.Ignore=0`

**Devuelve**, ordenado por hora del fichaje: `RegId`, `EmployeeId`/`EmployeeFullName`, `CheckTime` (hora oficial), `CheckTimeUtc`, `DateJourney` (jornada a la que pertenece el fichaje), `MarkingTypeId`/`MarkingTypeDescrip`, `TerminalCode`, `LocId`/`LocationDescrip`, `Ignore` (`1` = fichaje ignorado, no cuenta), `Comments`, `MarkClassId`, `IsManualEntry`, `Inserted`, `LastUpdate`.

- El rango va sobre la fecha de jornada, no sobre la del fichaje: la salida de un turno de noche sale en la jornada del día en que empezó. Los fichajes que aún no tienen jornada asignada no aparecen.
- Es la tabla más grande del sistema: acota el rango y pagina.

### Jornadas día a día

```text
GET {url}/webapi/list/emp_vHR_Employee_Daydate/API_WorkdayList?defaults={defaults}
```

Devuelve las horas trabajadas y el estado de la jornada, con una fila por empleado y día. Los parámetros de `defaults` son los mismos que en [Listar fichajes](#listar-fichajes) (`EmployeeId` con `0` = todos los que ve el usuario).

- Un empleado, una semana: `defaults={"EmployeeId":7,"StartDate":"20260831","EndDate":"20260906"}`
- Todos los empleados, una semana: `defaults={"EmployeeId":0,"StartDate":"20260803","EndDate":"20260809"}` (devuelve empleados × días: pagina).

| Filtro de ejemplo | Resultado |
| --- | --- |
| `Employees.Department=6` | Solo empleados de un departamento. |
| `vHR_Employee_Daydate.StatusId=1` | Solo jornadas validadas. |
| `EDD.BalanceMinutes<0` | Días por debajo de la jornada teórica. |
| `EDD.FullLeaveDay=1` | Solo días de baja. |

**Devuelve**, ordenado por día y empleado:

- **Empleado y contexto**: `EmployeeId`/`EmployeeFullName`, `DateJourney`, `DayOfWeekName`, `Department`/`DepartmentName`, `CompanyId`, `Office`, `ContractId`, `CategoryId`, `PositionId`, `CalendarId`, `GroupMarkingsModeId`.
- **Turno**: `ShiftId`, `ShiftDescrip`, `ShiftAlias`, `ShiftColour`, `ShiftTextColour`, `ShiftTypeId`, `ShiftTypeDescrip`, `ShiftStart`, `ShiftEnd`, `RawShiftStart`, `RawShiftEnd`, `RawShiftChanged`.
- **Fichajes**: `FirstInput`, `LastOutput`.
- **Horas decimales**: `WorkHours`, `TheoryHours`, `PlannedHours`, `ComputedHours`, `AbsenceHours`.
- **Minutos**: `WorkedMinutes`, `TheoryMinutes`, `PlannedMinutes`, `ComputableMinutes`, `AbsenceMinutes`, `AvailabilityMinutes`, `StopWorkedMinutes`, `BalanceMinutes`, `ScheduleMinutes`, y su versión en `HH:mm` (`WorkedHoursText`, `TheoryHoursText`, `PlannedHoursText`, `ComputedHoursText`, `AbsenceHoursText`, `AvailabilityHoursText`, `StopWorkedHoursText`, `BalanceHoursText`). También `RatioWork`.
- **Estado**: `StatusId`/`StatusDescrip` (`0` = generada, `1` = validada, `2` = en balance), `StatusDay`, `DayTypeId`, `CalculatedDayTypeId`/`CalculatedDayTypeDescrip`.
- **Tipo de día**: `FreeDay`, `FullAbsenceDay`, `FullHolidayDay`, `FullLeaveDay`, `WorkFestiveDay`, `FestiveCalendar`, `WorkOnFestive`, `ShowFestive`, `HasComputedPartialAbsence`.
- **Ubicación**: `LastLocation`/`LocationDescrip`, `LocTypeId`/`LocationTypeDescrip`, `LastLatitude`, `LastLongitude`.
- **Origen**: `Origin`, `TimePlanned`, `HasOnlineModification`, `DirtyFlag`, `DirtyReason`, `IdDoc`.
- **Horas extra e incidencias**: `ExtraComputeMinutes`, `ExtraComputeHoursText`, `Incidences` (incidencias pendientes del día), `IncidencesBlocked` (`1` si alguna impide validar la jornada).

`BalanceMinutes` es el saldo del día (tiempo trabajado + paradas computadas − horas teóricas). Un valor negativo indica que el empleado no ha llegado a su jornada.

!!! note "Hoy solo salen quienes ya han fichado"
    La consulta devuelve las jornadas que ya existen. La jornada se crea al fichar; las de los días sin fichajes (vacaciones, bajas, festivos, ausencias) se crean por la noche, hasta el día anterior. Para saber quién falta hoy, usa [Ausencias no planificadas de un día](#ausencias-no-planificadas-de-un-dia).

### Ausencias no planificadas de un día

```text
GET {url}/webapi/list/emp_Employee/API_UnplannedAbsenceList?defaults={"DayDate":"20261215"}
```

Devuelve quién tenía que trabajar un día y no ha fichado, sin vacaciones, permiso ni baja que lo cubra. Responde a "quién falta hoy", que no se puede sacar de [Jornadas día a día](#jornadas-dia-a-dia). Es el mismo cálculo que la lista de ausencias no planificadas de la vista diaria de la aplicación.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `DayDate` | Día que se consulta (`yyyyMMdd`). |

Filtro de ejemplo, solo un departamento: `filter=Employees.Department=6`.

**Devuelve**, ordenado por nombre: `EmployeeId`/`EmployeeFullName`, `DayDate`, `Department`/`DepartmentName`, `Position`, `TeamName`, `OrgUnitName`, `ShiftId`, `ShiftAlias`, `ShiftDescrip`, `ShiftStart`, `ShiftEnd`, `ExpectedPresenceHours` (horas que tenía que estar, ya descontadas las ausencias parciales aceptadas), `PendingRequestInsId`/`PendingRequestTypeDescrip` (una solicitud de vacaciones o ausencia de ese día pendiente de aprobar, si la hay) y `PartialAbsenceText` (ausencias parciales aceptadas de ese día, como `Tipo HH:mm-HH:mm`).

Sale un empleado cuando se cumple todo esto:

- No está bloqueado, controla su presencia fichando y no está de baja.
- Ese día tiene turno con horas de presencia previstas (sin vacaciones ni ausencia aceptada de día completo) y es laborable en su calendario, o festivo si su turno trabaja los festivos.
- No tiene jornada ese día, o la tiene sin fichajes válidos.

- Para hoy incluye también a quien aún no ha empezado su turno, porque no mira la hora: compara `ShiftStart` con la hora actual. Para un día futuro sale todo el que tiene turno.
- Una solicitud pendiente (`PendingRequestInsId`) se puede aprobar o denegar con `API_InstanceManage`.
- Calcula la planificación de toda la plantilla para ese día: con unos 300 empleados tarda alrededor de 2 segundos.

### Totales de jornada por empleado

```text
GET {url}/webapi/list/emp_vHR_Employee_Daydate/API_WorkdayTotals?defaults={defaults}
```

Devuelve los mismos datos que [Jornadas día a día](#jornadas-dia-a-dia), pero sumados para todo el rango: una fila por empleado. Los parámetros de `defaults` son los mismos (`EmployeeId` con `0` = todos los que ve el usuario).

- Un empleado en un mes: `defaults={"EmployeeId":7,"StartDate":"20260801","EndDate":"20260831"}`
- Todos los empleados, primera semana de agosto: `defaults={"EmployeeId":0,"StartDate":"20260801","EndDate":"20260807"}`

**Devuelve**, ordenado por nombre del empleado:

- **Empleado**: `EmployeeId`/`EmployeeFullName`, `Department`/`DepartmentName`, `TotalDays`.
- **Minutos sumados**: `WorkedMinutes`, `TheoryMinutes`, `PlannedMinutes`, `ComputableMinutes`, `AbsenceMinutes`, `AvailabilityMinutes`, `StopWorkedMinutes`, `BalanceMinutes`, `ScheduleMinutes`.
- **Horas**: en decimal (`WorkedHours`, `TheoryHours`, `PlannedHours`, `ComputedHours`, `AbsenceHours`, `BalanceHours`) y en `HH:mm` (`WorkedHoursText`, `TheoryHoursText`, `PlannedHoursText`, `ComputedHoursText`, `AbsenceHoursText`, `AvailabilityHoursText`, `StopWorkedHoursText`, `BalanceHoursText`). `RatioWork` es el porcentaje de horas computadas sobre las teóricas del periodo.
- **Días por estado**: `DaysStatusGenerated`, `DaysStatusValidated`, `DaysStatusBalance`.
- **Días por tipo**: `TotalAbsences`, `TotalHolidays`, `TotalLeaves`, `TotalFreeDays`, `TotalFestiveDays`, `DaysWithPartialAbsence`.
- **Horas extra e incidencias**: `ExtraComputeMinutes`, `ExtraComputeHoursText`, `TotalIncidences`, `TotalIncidencesBlocked`.

!!! tip "Recomendación"
    Con todos los empleados y rangos largos, la consulta tarda: calcula en el momento las jornadas aún no validadas. Pide los totales por empleado o por meses.

### Totales de jornada por mes

```text
GET {url}/webapi/list/emp_vHR_Employee_Daydate/API_WorkdayMonthlyTotals?defaults={defaults}
```

Devuelve los mismos totales que [Totales de jornada por empleado](#totales-de-jornada-por-empleado), agrupados por empleado y mes natural.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. `0` = todos los empleados que ve el usuario. |
| `StartMonth`, `EndMonth` | Rango de meses en formato `yyyyMM`. Se consulta desde el día 1 de `StartMonth` hasta el último día de `EndMonth`. |

- Un empleado, de junio a septiembre: `defaults={"EmployeeId":7,"StartMonth":"202606","EndMonth":"202609"}`
- Todos los empleados, dos meses: `defaults={"EmployeeId":0,"StartMonth":"202608","EndMonth":"202609"}`

**Devuelve** las mismas columnas que [Totales de jornada por empleado](#totales-de-jornada-por-empleado) más `Year`, `Month`, `MonthKey` (`yyyyMM`) y `MonthName`, ordenadas por empleado y mes.

### Resumen de jornada de un mes

```text
GET {url}/webapi/list/emp_vHR_Employee_Daydate/API_WorkdayMonthSummary?defaults={defaults}
```

Devuelve las cuatro cifras del resumen mensual de un empleado (horas teóricas, trabajadas, porcentaje y diferencia), con el mismo cálculo que la aplicación. Es una consulta ligera, pensada para mostrar el resumen de un mes.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. Tiene que ser uno concreto: no admite `0`. |
| `Year` | Año (número). |
| `Month` | Mes (número, de `1` a `12`). |

- `defaults={"EmployeeId":7,"Year":2026,"Month":9}`

**Devuelve** una fila como mucho: `EmployeeId`, `Year`, `Month`, `TheoryHours` (horas teóricas), `WorkedHours`, `Percentage` (`WorkedHours` / `TheoryHours` × 100; `0` si no hay teóricas) y `DifferenceHours` (saldo del mes; negativo = por debajo de la jornada). Horas en decimal, con 2 decimales.

- `WorkedHours` son las horas **computables**: trabajadas, más ausencias computables y paradas computadas. Es lo que la aplicación muestra como "Trabajadas", no solo las horas fichadas.
- No devuelve ninguna fila si el empleado no tiene jornadas ese mes o si el usuario no puede verlo.

### Resumen de jornada de un año

```text
GET {url}/webapi/list/emp_vHR_Employee_Daydate/API_WorkdayYearSummary?defaults={defaults}
```

Devuelve las horas de un empleado en un año natural, con una fila por mes, con el mismo cálculo que el indicador anual de horas de la aplicación, y el objetivo de horas de cada mes.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. Tiene que ser uno concreto. |
| `Year` | Año (número). |

- `defaults={"EmployeeId":7,"Year":2026}`
- Solo el primer semestre: `filter=Y.[Month]<=6`

**Devuelve** una fila por mes, ordenadas por mes: `EmployeeId`, `Year`, `Month` (`1` a `12`), `PlannedHours`, `TheoryHours`, `MarkedHours` (horas fichadas en pares entrada-salida), `AbsenceHours` y `GoalHours`. Horas en decimal, con 2 decimales.

- `PlannedHours`, `TheoryHours`, `MarkedHours` y `AbsenceHours` cuentan hasta hoy (incluido). `GoalHours` son las horas planificadas del mes entero: hasta hoy, las de las jornadas; después, las de la planificación. Por eso también salen los meses que faltan del año en curso.
- Solo cuentan los días con un contrato cuyo tipo genera vacaciones, como en el indicador de la aplicación.
- Cumplimiento = `MarkedHours` × 100 / `TheoryHours`; el del año, con las sumas de los meses. Saldo = `MarkedHours` − `TheoryHours`. Objetivo del año = suma de `GoalHours`.
- Si el empleado no tiene ninguna jornada, o el usuario no puede verlo, no devuelve filas.

## Puntos de acceso

Un punto de acceso es un terminal de fichaje compartido, a la entrada de un centro, en el que fichan todos los empleados: una tablet, un PC con pantalla o un terminal con lector de tarjetas. Sebastian HR lo ofrece como pantalla web (ver [Configurar un Punto de Acceso](../fichajes-y-jornadas/donde-fichan-los-empleados/punto-de-acceso.es.md)); con estos procesos, un terminal propio hace lo mismo por la API, sin imitar la web.

Así funciona:

- **Un usuario por terminal.** Cada terminal se conecta con su propio usuario de Sebastian HR, un usuario de punto de acceso, y con él pide su token. Un mismo usuario no puede estar en dos puntos de acceso.
- **El empleado se identifica con su código de acceso**: el campo **Código de acceso** de su ficha. Puede ser un número que teclea o el número de su tarjeta, si el terminal tiene lector. Es único por empleado. La API lo compara tal cual (sin los espacios del principio y del final); los empleados bloqueados no se identifican.
- **La ubicación y el código de terminal del fichaje salen de la configuración del punto de acceso** en Sebastian HR, no de la llamada. La llamada nunca lleva ni recibe un identificador de empleado: el terminal solo conoce el código.
- **Ese usuario no puede usar nada más de la API**: solo estos cinco procesos. Cualquier otro proceso o consulta le está denegado (ver [Seguridad](#seguridad)).
- **Límite de intentos.** Tras 5 códigos equivocados en un minuto, el punto de acceso no identifica a nadie durante un minuto (`Status = locked`). Un código correcto pone la cuenta a cero.

### Preparar un punto de acceso para la API

1. Crea un usuario con el rol **Access Points** y el perfil **Access Points** en `Mantenimiento > Parámetros > Gestión de usuarios`. Uno por terminal.
2. En `Mantenimiento > Registros de tiempo > Puntos de acceso`, crea un punto de acceso con ese **Usuario** y rellena la **Ubicación** y el **Código de terminal** que llevarán sus fichajes. Los dos son opcionales; el código de terminal tiene que existir antes en `Mantenimiento > Registros de tiempo > Terminales`.
3. Rellena el **Código de acceso** de cada empleado con lo que enviará el terminal (por ejemplo, el número de su tarjeta, tal como lo lee el lector).
4. Configura en el terminal la dirección de Sebastian HR y el usuario y la contraseña del paso 1.

El resto de campos del punto de acceso (**Skin**, **Ver Teclado**, **Ver código**, **Ver ubicación**) son para la pantalla web. La API los devuelve en [Leer la configuración del punto de acceso](#leer-la-configuracion-del-punto-de-acceso) por si el terminal quiere usarlos.

### Flujo de fichaje en un punto de acceso

1. **Al arrancar**, el terminal pide su token y lee su configuración con [Leer la configuración del punto de acceso](#leer-la-configuracion-del-punto-de-acceso). Si `Configured` es `false`, el usuario no está dado de alta como punto de acceso.
2. **Cuando el empleado pasa la tarjeta** (o teclea su código), lo identifica con [Identificar al empleado en el punto de acceso](#identificar-al-empleado-en-el-punto-de-acceso) y le muestra su nombre (`FullName`), su foto si quiere (`PhotoBase64`) y si le toca entrada o salida (`NextMarkingTypeId`), con su último fichaje (`LastTime`, `LastLocationDescrip`).
3. **El empleado confirma** y el terminal ficha con [Fichar en el punto de acceso](#fichar-en-el-punto-de-acceso): `MarkingTypeId` = el `NextMarkingTypeId` que le ha mostrado, y `DeviceLocalTime` = la hora local del terminal en el momento de fichar.
4. **Con `Status = ok`**, muestra la confirmación con la hora (`CheckTime`). Si tras una salida la respuesta trae una encuesta de clima en `Pulse`, la muestra y la responde o la descarta.

Si el terminal tiene teclas de entrada y salida, puede fichar directamente con la que pulse el empleado, sin identificarlo antes: si no es la que toca, no ficha y responde `sequence` con su estado.

Los procesos responden `Success = true` en todas las situaciones normales de un terminal, y `Data.Status` dice cuál es:

| `Status` | Qué significa | Qué hacer |
| --- | --- | --- |
| `ok` | Todo correcto. | Mostrar al empleado o confirmar el fichaje. |
| `not_found` | Ningún empleado activo tiene ese código. Cuenta como intento fallido. | Avisar de que el código no se reconoce. |
| `locked` | Demasiados códigos equivocados: el punto de acceso no identifica a nadie durante `RetryAfterSec` segundos. | Avisar y no volver a llamar hasta que pase ese tiempo. |
| `sequence` | Solo al fichar. El fichaje enviado ya no es el que toca (el empleado ha fichado en otro sitio entre medias). No se ha fichado. `Data` trae su estado actual, como al identificarlo. | Mostrar el estado actualizado y pedir que confirme otra vez. |
| `not_allowed` | Solo al fichar. Sebastian HR no deja fichar ahora al empleado: por ejemplo, no tiene contrato en vigor <span class="fh-version-tag hr-pro-mode" title="Disponible en modo pro">Pro</span>, no tiene planificación para hoy y se le exige, o está fuera de los límites de su turno. El motivo viene en `Message`, en el idioma del usuario del punto de acceso. | Mostrar `Message`. No reintentar. |
| `license` | Solo al fichar. La licencia de Sebastian HR no permite fichar. | Avisar al administrador. |

`Success = false` queda para los errores reales, con el motivo en `LastException.Message`: el usuario no está configurado como punto de acceso (`The current user is not configured as an access point`), el código lo tienen dos empleados (`This access code is assigned to more than one employee`, RRHH tiene que corregirlo), falta un parámetro, el [modo mantenimiento](#modo-mantenimiento) está activo o el servidor ha fallado. Si el token ha caducado, la llamada responde `401`: pide otro token y repite la llamada.

### Fichajes del punto de acceso guardados sin conexión

Si el terminal se queda sin conexión (o el servidor no responde, o está en modo mantenimiento), puede guardar los fichajes y enviarlos después con [Fichar en el punto de acceso](#fichar-en-el-punto-de-acceso), con la hora a la que se hicieron en `DeviceLocalTime`.

!!! warning "Fichajes enviados con retraso"
    - **Se guardan con la hora enviada**, pero si esa hora se aparta más de 8 minutos de la hora actual del servidor, el fichaje queda marcado con la incidencia **Desfase horario dispositivo** en la jornada del empleado, para que RRHH lo revise. La respuesta no dice si ha quedado marcado.
    - **El fichaje marcado cuenta igual que los demás**: para saber qué fichaje toca después y para las horas trabajadas. La incidencia no lo bloquea ni lo corrige; solo lo señala. RRHH la ve en la jornada del empleado, donde puede revisar la hora del dispositivo y la del servidor de cada fichaje.
    - **Las comprobaciones se hacen con la situación del momento en que llega la llamada**, no con la del momento del fichaje: si es el fichaje que toca y si el empleado puede fichar ahora. Un fichaje pendiente se puede rechazar (`sequence` o `not_allowed`) aunque fuera correcto cuando se hizo: por ejemplo, si después el empleado ha fichado en otro dispositivo, o si debe fichar dentro de los límites de su turno y ahora está fuera de ellos.
    - **Para decidir qué fichaje toca, Sebastian HR solo mira la jornada en curso del empleado.** Un fichaje pendiente de una jornada ya terminada no cambia lo que toca: si envías la entrada y la salida de ayer por la mañana, la entrada se puede guardar, pero la salida se rechaza con `sequence`, porque la entrada de ayer ya no cuenta como el último fichaje.

!!! tip "Recomendación"
    - Mantén el reloj del terminal sincronizado (NTP) y envía `DeviceTimeZoneId`: con el reloj o la zona mal, todos sus fichajes quedan marcados por desfase.
    - En cuanto vuelva la conexión, envía los pendientes **en orden**, del más antiguo al más reciente, **de uno en uno**, esperando cada respuesta, y antes que los fichajes nuevos de esos empleados.
    - Para cada pendiente, identifica antes al empleado con [Identificar al empleado en el punto de acceso](#identificar-al-empleado-en-el-punto-de-acceso). Si `NextMarkingTypeId` coincide con el tipo guardado, envíalo con ese tipo. Si no coincide, no lo cambies para forzarlo: apártalo.
    - Si un pendiente responde `sequence`, `not_allowed` o `not_found`, no lo reintentes: apártalo y entrégaselo a RRHH (código de acceso, fecha y hora y tipo) para que lo registre a mano. El empleado también puede pedirlo con una solicitud de fichaje.
    - No envíes por el punto de acceso los pendientes de jornadas ya terminadas (por ejemplo, de días anteriores): entrégaselos a RRHH directamente.
    - Si responde `locked`, espera `RetryAfterSec` antes de seguir: varios códigos desconocidos seguidos bloquean el terminal también para los empleados que están fichando.
    - Ante un error de conexión, un `401` o el modo mantenimiento, conserva el pendiente y vuelve a intentarlo más tarde.

### Ejemplo completo de un punto de acceso

Un terminal con lector de tarjetas, en el almacén. Su usuario de punto de acceso es `pa-almacen-01` y su configuración en Sebastian HR tiene la ubicación "Almacén Paterna" y el código de terminal `TERM-ALM-01`. La empleada Laura Martín Ruiz tiene en su ficha el código de acceso `0004521873`, el número de su tarjeta.

**1. Pedir el token** (al arrancar y cada vez que caduque):

```http
POST {url}/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=pa-almacen-01&password=********
```

La respuesta trae el token en `access_token`:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJwYS1hbG1hY2VuLTAxIn0.c2lnbmF0dXJl"
}
```

**2. Leer la configuración** (al arrancar):

```http
POST {url}/webapi/exec/API_AccessPointConfigGet/emp_AccessPoints/0
Authorization: Bearer {access_token}
Content-Type: application/json

{}
```

```json
{
  "Success": true,
  "SuccessMessage": "",
  "WarningMessage": "",
  "LastException": null,
  "Data": {
    "Configured": true,
    "PointId": 3,
    "LocationId": 12,
    "LocationDescrip": "Almacén Paterna",
    "TerminalCode": "TERM-ALM-01",
    "SeeKeyboard": false,
    "SeeCode": false,
    "SeeLocation": true,
    "IdentityCheck": false
  }
}
```

**3. Identificar a la empleada** cuando pasa la tarjeta:

```http
POST {url}/webapi/exec/API_AccessPointEmployeeGet/emp_AccessPoints/0
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "AccessId": "0004521873"
}
```

```json
{
  "Success": true,
  "SuccessMessage": "",
  "WarningMessage": "",
  "LastException": null,
  "Data": {
    "FullName": "Laura Martín Ruiz",
    "LastMarkingTypeId": null,
    "LastCheckTimeUtc": null,
    "LastTime": null,
    "LastLocationDescrip": null,
    "NextMarkingTypeId": "E",
    "WorkedHours": 0,
    "PlannedHours": 8,
    "Status": "ok",
    "PhotoBase64": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD..."
  }
}
```

El terminal muestra "Laura Martín Ruiz · Entrada".

**4. Fichar la entrada** cuando confirma, con la hora del terminal:

```http
POST {url}/webapi/exec/API_AccessPointMarkingInsert/emp_AccessPoints/0
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "AccessId": "0004521873",
  "MarkingTypeId": "E",
  "DeviceLocalTime": "2026-12-15T07:58:41",
  "DeviceTimeZoneId": "Europe/Madrid"
}
```

```json
{
  "Success": true,
  "SuccessMessage": "",
  "WarningMessage": "",
  "LastException": null,
  "Data": {
    "Status": "ok",
    "RegId": 231750,
    "MarkingTypeId": "E",
    "CheckTime": "2026-12-15T07:58:41",
    "CheckTimeUtc": "2026-12-15T06:58:41",
    "FullName": "Laura Martín Ruiz"
  }
}
```

El fichaje queda en Sebastian HR con la ubicación "Almacén Paterna" y el terminal `TERM-ALM-01`. Si entre el paso 3 y el 4 la empleada hubiera fichado la entrada en otro sitio, la respuesta sería esta, sin fichar:

```json
{
  "Success": true,
  "SuccessMessage": "",
  "WarningMessage": "",
  "LastException": null,
  "Data": {
    "FullName": "Laura Martín Ruiz",
    "LastMarkingTypeId": "E",
    "LastCheckTimeUtc": "2026-12-15T06:57:02",
    "LastTime": "07:57",
    "LastLocationDescrip": "Oficina Valencia",
    "NextMarkingTypeId": "S",
    "WorkedHours": 0,
    "PlannedHours": 8,
    "Status": "sequence"
  }
}
```

### Leer la configuración del punto de acceso

```text
POST {url}/webapi/exec/API_AccessPointConfigGet/emp_AccessPoints/0
```

Devuelve la configuración del punto de acceso del usuario del token. No lleva parámetros (cuerpo `{}`): cada terminal solo lee la suya.

**Devuelve** en `Data`: `Configured` y, si es `true`, `PointId`, `LocationId`, `LocationDescrip`, `TerminalCode`, `SeeKeyboard` (mostrar el teclado numérico en pantalla), `SeeCode` (mostrar el código mientras se teclea), `SeeLocation` (mostrar la ubicación) e `IdentityCheck` (sin uso por ahora). `Configured = false` indica que el usuario no está dado de alta como punto de acceso.

!!! note "Quién puede usarlo"
    Los cinco procesos de este apartado solo los puede usar un usuario de punto de acceso.

### Identificar al empleado en el punto de acceso

```text
POST {url}/webapi/exec/API_AccessPointEmployeeGet/emp_AccessPoints/0
```

Identifica al empleado de un código de acceso y devuelve su estado de fichaje, para enseñarle quién es y qué fichaje le toca antes de fichar.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `AccessId` | Sí | Código de acceso del empleado: el que teclea o el que lee el lector de su tarjeta. |

**Devuelve** en `Data`: `Status` (`ok`, `not_found` o `locked` con `RetryAfterSec`) y, con `ok`:

| Campo | Contenido |
| --- | --- |
| `FullName` | Nombre del empleado. |
| `PhotoBase64` | Foto del empleado como data URL (`data:image/jpeg;base64,...`), o `null` si no tiene. |
| `LastMarkingTypeId` | Tipo de su último fichaje de la jornada en curso (`E`/`S`), o `null` si no tiene. |
| `LastCheckTimeUtc`, `LastTime` | Hora de ese fichaje en UTC y en hora oficial (`HH:mm`). |
| `LastLocationDescrip` | Ubicación de ese fichaje. |
| `NextMarkingTypeId` | El fichaje que le toca ahora: `E` o `S`. |
| `WorkedHours`, `PlannedHours` | Horas fichadas y horas planificadas de la jornada en curso, en decimal. |

El último fichaje y el que toca son los mismos que ve el empleado en el botón de fichar de la aplicación.

!!! example "Ejemplo"
    ```json
    {
      "AccessId": "0004521873"
    }
    ```

    `Data` cuando se ha superado el límite de intentos:

    ```json
    {
      "Status": "locked",
      "RetryAfterSec": 60
    }
    ```

### Fichar en el punto de acceso

```text
POST {url}/webapi/exec/API_AccessPointMarkingInsert/emp_AccessPoints/0
```

Ficha la entrada o la salida del empleado de un código de acceso, con la ubicación y el código de terminal del punto de acceso. Antes comprueba, como la pantalla web del punto de acceso, la licencia, que el empleado puede fichar ahora y que `MarkingTypeId` sigue siendo el fichaje que le toca.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `AccessId` | Sí | Código de acceso del empleado. |
| `MarkingTypeId` | Sí | `E` = entrada, `S` = salida: el `NextMarkingTypeId` que se le ha mostrado al empleado. Si ya no es el que toca, no ficha y responde `sequence`. |
| `DeviceLocalTime` | Sí | Fecha y hora local del terminal al fichar, sin zona horaria (`2026-12-15T07:58:41`). Es la hora del fichaje. |
| `DeviceTimeZoneId` | No | Zona horaria del terminal, IANA (`Europe/Madrid`) o Windows (`Romance Standard Time`). Sin ella, la de la ubicación del punto de acceso o la de la oficina del empleado. |

**Devuelve** en `Data`: `Status` (ver la tabla de [Flujo de fichaje en un punto de acceso](#flujo-de-fichaje-en-un-punto-de-acceso)) y, según el caso:

- Con `ok`: `RegId`, `MarkingTypeId`, `CheckTime` (hora oficial), `CheckTimeUtc` y `FullName`. Tras una salida, si el empleado tiene una encuesta de clima pendiente para puntos de acceso, también `Pulse`.
- Con `sequence`: el estado actual del empleado, con los mismos campos que [Identificar al empleado en el punto de acceso](#identificar-al-empleado-en-el-punto-de-acceso) salvo la foto.
- Con `not_allowed`: `Message`, el motivo.
- Con `locked`: `RetryAfterSec`.

Contenido de `Pulse`:

| Campo | Contenido |
| --- | --- |
| `PulseId` | Encuesta, para responderla o descartarla. |
| `QuestionText`, `SecondaryQuestionText` | Pregunta principal y pregunta secundaria. |
| `PrivacyMode` | `0` = anónima, `1` = nominal (la ven sus responsables). |
| `TimeoutSec` | Segundos que se muestra la encuesta antes de cerrarse (15 por defecto). |
| `Factors` | Lista de factores que el empleado puede marcar, con `FactorId` y `Name`. |

!!! warning "Fichajes enviados con retraso"
    Si `DeviceLocalTime` se aparta más de 8 minutos de la hora actual del servidor, el fichaje se guarda, pero queda marcado por desfase horario. Lee [Fichajes del punto de acceso guardados sin conexión](#fichajes-del-punto-de-acceso-guardados-sin-conexion) antes de enviar fichajes guardados en el terminal.

!!! example "Ejemplo"
    Salida, sin zona horaria:

    ```json
    {
      "AccessId": "0004521873",
      "MarkingTypeId": "S",
      "DeviceLocalTime": "2026-12-15T17:02:40"
    }
    ```

    `Data` de la respuesta, con una encuesta pendiente:

    ```json
    {
      "Status": "ok",
      "RegId": 231802,
      "MarkingTypeId": "S",
      "CheckTime": "2026-12-15T17:02:40",
      "CheckTimeUtc": "2026-12-15T16:02:40",
      "FullName": "Laura Martín Ruiz",
      "Pulse": {
        "PulseId": 815,
        "QuestionText": "¿Qué tal ha ido el día?",
        "SecondaryQuestionText": "¿Qué ha influido más?",
        "PrivacyMode": 0,
        "TimeoutSec": 15,
        "Factors": [
          { "FactorId": 3, "Name": "Carga de trabajo" },
          { "FactorId": 7, "Name": "Equipo" }
        ]
      }
    }
    ```

### Responder la encuesta de clima del punto de acceso

```text
POST {url}/webapi/exec/API_AccessPointPulseSubmit/emp_AccessPoints/0
```

Responde la encuesta de clima que devolvió [Fichar en el punto de acceso](#fichar-en-el-punto-de-acceso) tras una salida.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `AccessId` | Sí | Código de acceso del empleado que ha fichado. |
| `PulseId` | Sí | La encuesta (`Pulse.PulseId`). Tiene que ser una encuesta pendiente de ese empleado. |
| `ResponseValue` | Sí | Respuesta: `3` = bien, `2` = normal, `1` = difícil. |
| `FactorIds` | No | Factores elegidos (`FactorId` de `Pulse.Factors`), separados por comas. Se ignoran los que no son de la encuesta. |

**Devuelve** en `Data`: `Status` (`ok`, `not_found` o `locked`). Si la encuesta no es una pendiente de ese empleado (o ya está respondida), responde con el error `Pulse not found or already processed`.

!!! example "Ejemplo"
    ```json
    {
      "AccessId": "0004521873",
      "PulseId": 815,
      "ResponseValue": 1,
      "FactorIds": "3,7"
    }
    ```

### Descartar la encuesta de clima del punto de acceso

```text
POST {url}/webapi/exec/API_AccessPointPulseDismiss/emp_AccessPoints/0
```

Descarta la encuesta sin responderla, por ejemplo cuando se acaba su tiempo o el empleado la cierra. Cuenta como un aplazamiento: la encuesta se vuelve a ofrecer hasta que se descarta las veces que diga su configuración. Por defecto es una, así que se cierra al primer descarte.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `AccessId` | Sí | Código de acceso del empleado que ha fichado. |
| `PulseId` | Sí | La encuesta (`Pulse.PulseId`). Tiene que ser una encuesta pendiente de ese empleado. |

**Devuelve** en `Data`: `Status` (`ok`, `not_found` o `locked`). Misma comprobación de la encuesta que al responderla.

!!! example "Ejemplo"
    ```json
    {
      "AccessId": "0004521873",
      "PulseId": 815
    }
    ```

## Instancias

Una instancia es una **solicitud** que un empleado hace y que otros validan: un cambio de datos personales, un fichaje que olvidó o que quiere corregir, unas vacaciones o una ausencia, la cancelación de unas vacaciones o ausencias ya pedidas, o una petición (material, llaves, EPIs...). Cada tipo de solicitud tiene su propio proceso de alta; la aprobación, el borrado y la conversación son comunes a todos. Quién valida cada solicitud lo decide su circuito de aprobación: consulta [Flujos de aprobación de instancias](../solicitudes-e-instancias/flujos-de-aprobacion.es.md).

Todos los procesos de esta sección, salvo [Borrar una solicitud](#borrar-una-solicitud), se llaman con la colección `Instances`: `POST {url}/webapi/exec/API_X/Instances/0`.

### Tipos y estados de las solicitudes

Cada solicitud tiene un identificador `InsId` (un GUID), un tipo (`TypeId`) y un estado (`StatusId`). El tipo dice con qué proceso se crea y con qué consulta se lee lo que pide:

| `TypeId` | Solicitud | Se crea con | Su detalle se lee con |
| --- | --- | --- | --- |
| `0` | Cambio de datos personales | `API_InstancePersonalDataChange` | `API_InstancePersonalDataDetail` |
| `1` | Añadir un fichaje | `API_InstanceAddMarking` | `API_InstanceAddMarkingDetail` |
| `2` | Modificar un fichaje | `API_InstanceModifyMarking` | `API_InstanceModifyMarkingDetail` |
| `3` y `5` | Vacaciones (`3`) o ausencias y permisos (`5`), según el grupo del tipo pedido | `API_InstanceHolidaysRequest` | `API_InstanceHolidaysDetail` |
| `6` y `-1` | Cancelar vacaciones (`6`) o ausencias (`-1`) | `API_InstanceCancelHolidays` | `API_InstanceRemoveHolidaysDetail` |
| Los que defina cada empresa | Peticiones | `API_InstanceRequest` | Sin detalle propio: lo pedido va en `Comments` |

Los estados son `0` (pendiente), `1` (aprobada) y `2` (denegada). No escribas en tu integración los textos de tipos y estados: las listas traen `TypeDescrip` y `StatusDescrip` en el idioma del usuario, y los tipos activos, incluidas las peticiones propias de la empresa, se leen del catálogo `API_Aux_InstanceTypes` (ver [Catálogos de solicitudes](#catalogos-de-solicitudes)).

Cuando una solicitud llega a un paso de su circuito, sus validadores reciben un correo y un aviso (`TargetType = approval` en `API_NotificationList`); cuando se aprueba o se deniega, el empleado recibe el suyo (`TargetType = my_request`).

!!! warning "Una solicitud puede quedar denegada o aprobada al crearla"
    Al crear una solicitud se calcula quién valida su primer paso. Si el circuito no encuentra validador (por ejemplo, el empleado no tiene responsable), la solicitud **se deniega sola**: `Success` llega a `true` porque la solicitud existe, `SuccessMessage` va vacío y `WarningMessage` dice el motivo:

    ```json
    {
      "Success": true,
      "SuccessMessage": null,
      "WarningMessage": "La solicitud se ha denegado automáticamente. No hay ningún validador para este paso."
    }
    ```

    Si la empresa ha configurado que los pasos sin validador se salten, o el circuito no pide validación, la solicitud **queda aprobada** al momento, y en la mayoría de los casos `SuccessMessage` lo dice (`La solicitud se ha aprobado automáticamente.`). Comprueba siempre `WarningMessage` además de `Success`. El estado en que ha quedado la solicitud (`StatusId`, `AutoAccepted`) se lee en [Listar mis solicitudes](#listar-mis-solicitudes). Ver también [Respuesta de un proceso](#respuesta-de-un-proceso).

!!! note "Quién puede crear solicitudes"
    Un empleado solo puede crear solicitudes para sí mismo. Un responsable, RRHH o un administrador puede crearlas también para los empleados que puede ver. Si `employeeId` es de otro empleado al que no ve, la llamada falla con `You cannot act on behalf of this employee`. Ver [Seguridad](#seguridad).

Salvo [Solicitar vacaciones o ausencias](#solicitar-vacaciones-o-ausencias), los procesos de alta no devuelven el `InsId` de la solicitud creada. Si lo necesitas y la solicitud es del empleado del token, sale la primera en [Listar mis solicitudes](#listar-mis-solicitudes) ordenando por `Instances.Inserted DESC`.

### Solicitar un cambio de datos personales

```text
POST {url}/webapi/exec/API_InstancePersonalDataChange/Instances/0
```

Pide cambiar uno o varios datos personales del empleado. Solo se proponen los campos que envías; al aprobarse la solicitud, esos valores pasan a su ficha.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado cuyos datos cambian (`EmployeeId` de `API_EmployeeList`). |
| `comments` | No | Comentarios para el validador. |
| `status` | No | Nuevo estado civil (`StatusId` de `API_Aux_CivilStatuses`). |
| `nss` | No | Nuevo número de afiliación a la Seguridad Social. |
| `birthDate` | No | Nueva fecha de nacimiento (`yyyy-MM-dd`). |
| `country` | No | Nuevo país de residencia: código ISO de dos letras (`IsoCode` de `API_Aux_Countries`). |
| `address` | No | Nueva dirección postal. |
| `provinceState` | No | Nueva provincia o estado (texto libre). |
| `city` | No | Nueva localidad. |
| `postalCode` | No | Nuevo código postal. |
| `idNumber` | No | Nuevo número de documento identificativo (DNI, NIE, pasaporte...). |
| `identificationDocTypeId` | No | Nuevo tipo de documento identificativo (`TypeId` de `API_Aux_IdentificationDocTypes`). |
| `identificationDocRenovationDate` | No | Nueva fecha de renovación (caducidad) del documento (`yyyy-MM-dd`). |
| `countryOfBirth` | No | Nuevo país de nacimiento: código ISO de dos letras (`IsoCode` de `API_Aux_Countries`). |
| `personalEmail` | No | Nuevo email personal. |
| `personalPhone` | No | Nuevo teléfono personal o móvil. |
| `familySituationId` | No | Nueva situación familiar (`FamilySituationId` de `API_Aux_FamilySituations`). |
| `children` | No | Nuevo número de hijos. |
| `drivingLicense` | No | Nuevo tipo de carnet de conducir (texto libre, por ejemplo `B`). |
| `emergContactName` | No | Nuevo nombre de la persona de contacto en caso de emergencia. |
| `emergContactPhone` | No | Nuevo teléfono de la persona de contacto en caso de emergencia. |
| `studiesLevel` | No | Nuevo nivel de estudios (`StudiesLevel` de `API_Aux_StudiesLevels`). |

**Devuelve** en `Data`: nada. `SuccessMessage` confirma el envío.

!!! example "Ejemplo"
    ```json
    {
      "employeeId": 7,
      "comments": "Me he mudado de domicilio",
      "address": "Avenida del Puerto, 45, 2º B",
      "city": "Valencia",
      "postalCode": "46023",
      "personalPhone": "699112233"
    }
    ```

### Solicitar añadir un fichaje

```text
POST {url}/webapi/exec/API_InstanceAddMarking/Instances/0
```

Pide registrar un fichaje que el empleado no hizo (una entrada o salida olvidada). El fichaje se crea al aprobarse la solicitud.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado que pide el fichaje. |
| `checktime` | Sí | Fecha y hora local del fichaje (`yyyy-MM-ddTHH:mm:ss`). |
| `markingTypeId` | Sí | `E` = entrada, `S` = salida (catálogo `API_Aux_MarkingTypes`). Si no existe: `The marking type does not exist.` |
| `comments` | No | Motivo o comentarios para el validador. |
| `terminalCode` | No | Código del terminal o dispositivo, hasta 50 caracteres. |
| `locId` | No | Ubicación del fichaje (`LocId` de `API_Aux_Locations`), un número. |

**Devuelve** en `Data`: nada. `SuccessMessage` confirma el envío.

!!! example "Ejemplo"
    ```json
    {
      "employeeId": 7,
      "checktime": "2026-09-01T17:30:00",
      "markingTypeId": "S",
      "comments": "Se me olvidó fichar la salida",
      "locId": "1"
    }
    ```

### Solicitar modificar un fichaje

```text
POST {url}/webapi/exec/API_InstanceModifyMarking/Instances/0
```

Pide corregir un fichaje existente (su hora, su tipo, su terminal o su ubicación) o anularlo para que no cuente en la jornada. Basta con enviar lo que cambia: lo que no envías se guarda en la solicitud con el valor actual del fichaje. El cambio se aplica al aprobarse la solicitud.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado dueño del fichaje. |
| `regId` | Sí | Fichaje que se quiere cambiar (`RegId` de `API_Aux_Markings` o `API_MarkingList`). Tiene que ser de `employeeId`; si no existe o es de otro empleado, responde `Marking not found`. |
| `ignore` | Sí | `true` = el fichaje deja de contar en el cálculo de la jornada (se anula); `false` = se mantiene y se corrigen sus datos. Se aplica siempre tal como lo envías. |
| `checktime` | No | Nueva fecha y hora (`yyyy-MM-ddTHH:mm:ss`). |
| `markingTypeId` | No | Nuevo tipo: `E` = entrada, `S` = salida. |
| `terminalCode` | No | Nuevo código de terminal o dispositivo. |
| `locId` | No | Nueva ubicación (`LocId` de `API_Aux_Locations`). |
| `comments` | No | Motivo o comentarios para el validador. |

**Devuelve** en `Data`: nada. `SuccessMessage` confirma el envío.

!!! example "Ejemplo"
    Corregir la hora de una entrada:

    ```json
    {
      "employeeId": 7,
      "regId": 231748,
      "ignore": false,
      "checktime": "2026-09-01T08:00:00",
      "comments": "La hora registrada no era correcta"
    }
    ```

    Anular un fichaje duplicado:

    ```json
    {
      "employeeId": 7,
      "regId": 231749,
      "ignore": true,
      "comments": "Fichaje duplicado"
    }
    ```

### Solicitar vacaciones o ausencias

```text
POST {url}/webapi/exec/API_InstanceHolidaysRequest/Instances/0
```

Pide vacaciones, una ausencia o un permiso entre dos fechas, por días completos o solo unas horas. El tipo pedido (`holidayType`) decide si la solicitud es de vacaciones (`TypeId = 3`) o de ausencias (`TypeId = 5`) y, con ello, su circuito de aprobación. Los días quedan pendientes hasta que se aprueba.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado que hace la solicitud. |
| `date1` | Sí | Primer día solicitado (`yyyy-MM-dd`). |
| `date2` | Sí | Último día solicitado (`yyyy-MM-dd`). |
| `holidayType` | Sí | Tipo de vacaciones, ausencia o permiso (`Type` de `API_Aux_HolidaysTypes`). |
| `reason` | Sí | Motivo de la solicitud. |
| `notContribution` | Sí | `true` = el periodo no computa a efectos de cotización. |
| `time1` | No | Hora de inicio (`HH:mm`) para pedir solo unas horas. Vacío = días completos. |
| `time2` | No | Hora de fin (`HH:mm`) para pedir solo unas horas. Vacío = días completos. |

Cómo funcionan las horas:

- Sin `time1` ni `time2`, se piden días completos.
- Con horas, se pide ese horario en cada día de `date1` a `date2`. Si `date1` y `date2` son el mismo día, `time2` tiene que ser posterior a `time1`.
- En ausencias (no en vacaciones), dos días seguidos con `time2` anterior a `time1` se guardan como una sola ausencia nocturna, de `time1` del primer día a `time2` del segundo.
- Qué admite cada tipo lo dice `Duration` en `API_Aux_HolidaysTypes`: `1` o vacío, solo días completos; `2`, solo por horas (`time1` y `time2` obligatorias); `3`, las dos. El servidor no lo comprueba: respétalo en tu integración.

**Devuelve** en `Data`: `ReturnData`, un **texto** con un JSON que tienes que leer aparte, con estos campos:

| Campo | Descripción |
| --- | --- |
| `success` | `true` si la solicitud se ha creado. |
| `insId` | `InsId` de la solicitud creada; vacío si no se ha creado. |
| `autoValidated` | `true` si ha quedado aprobada al crearla. |
| `warningMessage` | El mismo aviso que `WarningMessage`. |
| `lastException`, `jsCode` | Motivo del rechazo en algunos casos (ver más abajo). |

Si la solicitud se crea, `SuccessMessage` empieza por su id: `Solicitud 84ec0ff4-9deb-4490-9b53-90eeec156bce creada.` Con ese `InsId` puedes adjuntarle después el justificante (ver [Adjuntar un justificante a una solicitud de ausencia](#adjuntar-un-justificante-a-una-solicitud-de-ausencia)).

!!! warning "Comprueba `success` dentro de `ReturnData`"
    Cuando la solicitud no se puede crear, `Success` llega igualmente a `true`. Pasa, por ejemplo, si se piden más días de vacaciones de los disponibles, si ningún día es laborable para ese tipo, si hay restricciones o un periodo bloqueado, o si el tipo no tiene circuito de aprobación. Entonces `ReturnData.success` es `false`, `insId` va vacío y el motivo llega en `WarningMessage` o, según el caso, solo dentro de `ReturnData`: en `lastException` o en `jsCode` (un texto con la forma `flexygo.msg.alert('<motivo>')`).

    Una solicitud que se deniega sola por falta de validador sí se ha creado: `ReturnData.success` es `true` y trae su `insId`, pero `SuccessMessage` va vacío y `WarningMessage` dice el motivo.

!!! warning "Requisito previo"
    El tipo pedido tiene que pertenecer a un grupo con tipo de solicitud asignado, y ese tipo de solicitud tiene que tener un circuito de aprobación configurado. Si no, la solicitud no se crea.

!!! example "Ejemplo"
    Una semana de vacaciones:

    ```json
    {
      "employeeId": 7,
      "date1": "2026-09-01",
      "date2": "2026-09-05",
      "reason": "Vacaciones de verano",
      "holidayType": 0,
      "notContribution": false
    }
    ```

    Una ausencia de unas horas en un día, con un tipo cuyo `Duration` es `2` o `3`:

    ```json
    {
      "employeeId": 7,
      "date1": "2026-09-10",
      "date2": "2026-09-10",
      "time1": "09:00",
      "time2": "13:00",
      "reason": "Cita médica",
      "holidayType": 3,
      "notContribution": false
    }
    ```

    Respuesta cuando la solicitud se crea:

    ```json
    {
      "Success": true,
      "SuccessMessage": "Solicitud 84ec0ff4-9deb-4490-9b53-90eeec156bce creada. Solicitud de vacaciones enviada correctamente.",
      "Data": {
        "ReturnData": "{\"success\":true,\"insId\":\"84ec0ff4-9deb-4490-9b53-90eeec156bce\",\"lastException\":\"\",\"autoValidated\":false,\"jsCode\":\"\",\"warningMessage\":\"\"}"
      }
    }
    ```

### Solicitar la cancelación de vacaciones o ausencias

```text
POST {url}/webapi/exec/API_InstanceCancelHolidays/Instances/0
```

Pide anular días de vacaciones o ausencias del empleado que ya están aprobados o pendientes. Los días de vacaciones van a una solicitud de cancelación de vacaciones (`TypeId = 6`) y los de ausencias a otra de cancelación de ausencias (`TypeId = -1`), cada una con su circuito: una misma llamada puede crear dos solicitudes. Al aprobarse, los días pasan a estado cancelado.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado de los días. |
| `date1` | Sí | Primer día del rango (`yyyy-MM-dd`). |
| `date2` | Sí | Último día del rango (`yyyy-MM-dd`). |
| `allIds` | Sí | `true` = cancela todos los días de vacaciones y ausencias del empleado entre `date1` y `date2`; `false` = solo los de `holidaysIds`. |
| `holidaysIds` | Si `allIds = false` | Días a cancelar (`RegId` de `API_HolidaysList`) separados por comas, por ejemplo `501,502`. |
| `comments` | No | Motivo o comentarios para el validador. |

- Los días que ya están en otra cancelación pendiente se dejan fuera. Si no queda ningún día que cancelar, no se crea ninguna solicitud y la respuesta llega sin error y sin mensaje.
- Cada tipo de cancelación necesita su circuito de aprobación. Si falta alguno, la llamada falla con `Instance type has no associated approval flow. Cannot request instance.` y no se crea nada.

**Devuelve** en `Data`: nada. A diferencia de las demás altas, `SuccessMessage` suele ir vacío y no avisa en `WarningMessage` si la solicitud se deniega sola: comprueba el resultado en [Listar mis solicitudes](#listar-mis-solicitudes).

!!! example "Ejemplo"
    Cancelar todo lo que hay en un rango:

    ```json
    {
      "employeeId": 7,
      "date1": "2026-09-01",
      "date2": "2026-09-05",
      "allIds": true,
      "comments": "Ya no voy a poder tomarme esos días"
    }
    ```

    Cancelar solo dos días:

    ```json
    {
      "employeeId": 7,
      "date1": "2026-09-01",
      "date2": "2026-09-05",
      "allIds": false,
      "holidaysIds": "501,502",
      "comments": "Solo cancelo el lunes y el martes"
    }
    ```

### Crear una solicitud genérica

```text
POST {url}/webapi/exec/API_InstanceRequest/Instances/0
```

Crea una petición de uno de los tipos que define cada empresa (material, llaves, EPIs...). La solicitud se crea con el tipo de solicitud asociado a ese tipo de petición (`InstanceTypeId` de `API_Aux_RequestTypes`) y sigue su circuito.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `employeeId` | Sí | Empleado para el que se hace la petición. |
| `requestTypeId` | Sí | Tipo de petición (`TypeId` de `API_Aux_RequestTypes`). Si no existe: `The request type does not exist or has no instance type.` |
| `deadline` | No | Fecha en la que se necesita resuelta (`yyyy-MM-dd`). |
| `comments` | No | Detalle de lo que se pide. |

**Devuelve** en `Data`: nada. `SuccessMessage` confirma el envío.

!!! example "Ejemplo"
    ```json
    {
      "employeeId": 7,
      "requestTypeId": "2",
      "deadline": "2026-09-15",
      "comments": "Petición de material de oficina"
    }
    ```

### Adjuntar un justificante a una solicitud de ausencia

```text
POST {url}/webapi/exec/API_InstanceHolidaysDocumentUpload/Instances/0
```

Adjunta un justificante (del médico, de un juzgado...) a una solicitud de vacaciones o ausencia ya creada, con el fichero en la llamada. El justificante queda en todos los días de la solicitud. Vale en cualquier estado de la solicitud.

Los tipos que piden justificante salen en `API_Aux_HolidaysTypes` con `ProofRequired` a `true` (`ProofDescrip` dice cuál). Una solicitud de uno de esos tipos no se puede aprobar mientras no tenga al menos uno.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `InsId` | Sí | Solicitud a la que se adjunta (el `insId` de [Solicitar vacaciones o ausencias](#solicitar-vacaciones-o-ausencias) o `InsId` de [Listar mis solicitudes](#listar-mis-solicitudes)). |
| `FileName` | Sí | Nombre del fichero con su extensión, por ejemplo `justificante.pdf`. |
| `FileBase64` | Sí | Contenido del fichero en base64, puro o como data URL (`data:application/pdf;base64,...`). Hasta 10 MB. |

**Devuelve** en `Data`: `DocGuid` y `Name` del justificante. `SuccessMessage` lleva el `DocGuid`: `Justificante 3f2a1c9e-6b7d-4e8a-9c1f-2d5b8a7e4c10 adjuntado.`

Errores: `Instance not found` (la solicitud no existe, no tiene días o no puedes actuar por su empleado), `You do not have permission to attach documents to this request`, `FileName must include its extension`, `The file is larger than 10 MB`, `FileBase64 must be valid base64`, `File extension not accepted.` y `The document could not be saved`.

!!! note "Quién puede usarlo"
    El empleado de la solicitud o quien puede actuar por él (su responsable, RRHH o un administrador, si lo ven). Un validador que no ve al empleado no puede adjuntar justificantes.

!!! example "Ejemplo"
    ```json
    {
      "InsId": "84ec0ff4-9deb-4490-9b53-90eeec156bce",
      "FileName": "justificante-medico.pdf",
      "FileBase64": "data:application/pdf;base64,JVBERi0xLjQKJcOkw7zDtsOfCjIgMCBvYmoK..."
    }
    ```

### Enlace para subir el justificante de una solicitud de ausencia

```text
POST {url}/webapi/exec/API_InstanceHolidaysDocumentUploadLink/Instances/0
```

Crea un enlace de un solo uso para subir el justificante de una solicitud de vacaciones o ausencia sin pasar el fichero por la llamada. Cómo se usa el enlace: [Subir documentos con un enlace de un solo uso](#subir-documentos-con-un-enlace-de-un-solo-uso). El fichero que se envía al enlace queda en todos los días de la solicitud, igual que con [Adjuntar un justificante a una solicitud de ausencia](#adjuntar-un-justificante-a-una-solicitud-de-ausencia), y vale para cualquier estado de la solicitud.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `insId` | Sí | Solicitud a la que se adjuntará el justificante. |

**Devuelve** en `Data`: `Url` (el enlace, válido una sola vez durante 15 minutos) y `ExpiresAt`. `SuccessMessage` también lleva la URL.

Errores: `Instance not found`, `You cannot act on behalf of this employee` y `You do not have permission to attach documents to this request`. Pueden usarlo las mismas personas que [Adjuntar un justificante a una solicitud de ausencia](#adjuntar-un-justificante-a-una-solicitud-de-ausencia).

!!! example "Ejemplo"
    ```json
    {
      "insId": "84ec0ff4-9deb-4490-9b53-90eeec156bce"
    }
    ```

### Listar los justificantes de una solicitud de ausencia

```text
GET {url}/webapi/list/Document_Object/API_InstanceHolidaysDocumentList?defaults={"InsId":"<GUID>"}
```

Justificantes de una solicitud de vacaciones o ausencia, sin el contenido: una fila por documento, aunque esté en varios días. Se descargan con [Descargar un justificante de una solicitud de ausencia](#descargar-un-justificante-de-una-solicitud-de-ausencia). Solo devuelve filas al empleado de la solicitud y a sus validadores; para cualquier otro, ninguna.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `InsId` | Solicitud. Obligatorio (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)). |

Filtro de ejemplo, solo los PDF: `filter=DV.Origin='PDF'`.

**Devuelve**, el más antiguo primero: `DocGuid`, `InsId`, `Name`, `Description`, `CategoryId`/`CategoryDescrip`, `CreationDate`, `Revision`, `FileType` (`PDF`, `DOCX`, `PNG`...), `Extension`, `StorageType`, `InProgress`.

### Descargar un justificante de una solicitud de ausencia

```text
POST {url}/webapi/exec/API_InstanceHolidaysDocumentDownload/Instances/0
```

Devuelve en base64 la última revisión de un justificante de una solicitud de vacaciones o ausencia. Pueden descargarlo el empleado de la solicitud y sus validadores.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `InsId` | Sí | Solicitud. |
| `DocGuid` | Sí | Justificante (`DocGuid` de [Listar los justificantes de una solicitud de ausencia](#listar-los-justificantes-de-una-solicitud-de-ausencia)). |

**Devuelve** en `Data`: `DocGuid`, `Name`, `FileName`, `ContentType`, `Revision` y `FileBase64`.

Errores: `Instance not found` (no existe o no participas en ella) y `Document not found` (el documento no está en esa solicitud).

!!! example "Ejemplo"
    ```json
    {
      "InsId": "84ec0ff4-9deb-4490-9b53-90eeec156bce",
      "DocGuid": "3f2a1c9e-6b7d-4e8a-9c1f-2d5b8a7e4c10"
    }
    ```

### Quitar un justificante de una solicitud de ausencia

```text
POST {url}/webapi/exec/API_InstanceHolidaysDocumentDelete/Instances/0
```

Quita un justificante de una solicitud de vacaciones o ausencia que sigue **pendiente**. Lo desvincula de todos los días de la solicitud y, si no está en ningún otro sitio, lo borra. Pueden usarlo las mismas personas que [Adjuntar un justificante a una solicitud de ausencia](#adjuntar-un-justificante-a-una-solicitud-de-ausencia); los validadores no.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `InsId` | Sí | Solicitud. |
| `DocGuid` | Sí | Justificante que se quita (de [Listar los justificantes de una solicitud de ausencia](#listar-los-justificantes-de-una-solicitud-de-ausencia) o el que devolvió la subida). |

**Devuelve** en `Data`: nada.

Errores: `Instance not found`, `Only pending requests can have their documents deleted` y `Document not found`.

!!! example "Ejemplo"
    ```json
    {
      "InsId": "84ec0ff4-9deb-4490-9b53-90eeec156bce",
      "DocGuid": "3f2a1c9e-6b7d-4e8a-9c1f-2d5b8a7e4c10"
    }
    ```

### Aprobar o denegar una solicitud

```text
POST {url}/webapi/exec/API_InstanceManage/Instances/0
```

Aprueba o deniega una solicitud en el paso de aprobación que tiene asignado el usuario del token: el validador es siempre el empleado del token, nunca se envía. Las solicitudes que le tocan salen en [Listar solicitudes como validador](#listar-solicitudes-como-validador). Si con esta aprobación se completa el circuito, se aplica lo pedido (se crea o corrige el fichaje, se actualizan los datos personales, se aprueban o cancelan los días...) y se avisa al empleado.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `insId` | Sí | Solicitud, un GUID (`InsId` de [Listar solicitudes como validador](#listar-solicitudes-como-validador)). |
| `action` | Sí | `1` = aprobar, `2` = denegar. |
| `comments` | No | Comentarios de la validación. En una denegación, el motivo que verá el empleado (`RejectReason` en [Listar mis solicitudes](#listar-mis-solicitudes)). |

**Devuelve** en `Data`: nada. Si el usuario del token no es validador de la solicitud, la llamada falla; otros errores: `insId is not a valid GUID` y `The current user is not linked to an employee`.

!!! note "Ausencias que piden justificante"
    Una solicitud de un tipo con `ProofRequired` a `true` en `API_Aux_HolidaysTypes` no se aprueba mientras no tenga al menos un justificante adjunto. La llamada no da error, pero la solicitud sigue pendiente: comprueba su estado antes de dar la aprobación por hecha.

!!! example "Ejemplo"
    ```json
    {
      "insId": "3f2a9c1e-8b7d-4e3a-9c2b-1a2b3c4d5e6f",
      "action": 2,
      "comments": "No procede: faltan días disponibles"
    }
    ```

### Aprobar o denegar solicitudes por tipo

```text
POST {url}/webapi/exec/API_InstanceManageByType/Instances/0
```

Aprueba o deniega de una vez todas las solicitudes pendientes de un tipo que tiene que validar el usuario del token, con los mismos efectos que [Aprobar o denegar una solicitud](#aprobar-o-denegar-una-solicitud). Si una falla, sigue con las demás.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `typeId` | Sí | Tipo de las solicitudes (`TypeId` de `API_Aux_InstanceTypes`). |
| `validatorEmployeeId` | Sí | Empleado validador. Tiene que ser el del token; si no, `EmployeeId does not match the current user`. |
| `action` | Sí | `1` = aprobar, `2` = denegar; se aplica a todas. |
| `comments` | No | Comentarios de la validación, los mismos para todas. |

**Devuelve** en `Data`: `Processed` (solicitudes gestionadas) y `Errors` (las que no se han podido gestionar). `SuccessMessage` dice cuántas se han gestionado (`3 solicitudes gestionadas.`); si alguna ha fallado, el recuento va en `WarningMessage` (`3 solicitudes gestionadas; 1 no se pudieron gestionar.`). Si no hay ninguna pendiente, `Processed` y `Errors` valen `0`.

!!! example "Ejemplo"
    Aprobar todas las solicitudes de vacaciones pendientes:

    ```json
    {
      "typeId": 3,
      "validatorEmployeeId": 12,
      "action": 1
    }
    ```

### Borrar una solicitud

```text
POST {url}/webapi/exec/API_InstanceDelete
```

Borra una solicitud de cualquier tipo con todo lo que cuelga de ella: su detalle, su circuito de aprobación y sus avisos. En las de vacaciones, ausencias y sus cancelaciones, borra los días que siguen pendientes y deja como están los ya aprobados, denegados o cancelados. Este proceso se llama **sin colección**.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `InsId` | Sí | Solicitud a borrar (`InsId` de [Listar mis solicitudes](#listar-mis-solicitudes) o de [Listar solicitudes como validador](#listar-solicitudes-como-validador)). |

**Devuelve** en `Data`: nada.

Errores: `Instance not found` (no existe, o no es tuya y no eres de RRHH), `Only pending instances can be deleted` y `The current user is not linked to an employee`.

!!! note "Quién puede usarlo"
    Un empleado solo puede borrar sus propias solicitudes, y solo mientras están pendientes. RRHH o un administrador pueden borrar las de cualquier empleado y en cualquier estado. Se decide con el rol del token.

!!! example "Ejemplo"
    ```json
    {
      "InsId": "8ab346ce-de20-45fd-99bc-388a7331e519"
    }
    ```

### Conversación de una solicitud

Cada solicitud tiene una conversación entre el empleado y sus validadores: la misma que se ve en la ficha de la solicitud en la web de Sebastian HR y en la aplicación móvil de Sebastian HR. Solo pueden leerla y escribir en ella **el empleado de la solicitud y sus validadores**. A cualquier otro se le responde como si no existiera: `Instance not found` en los procesos que reciben `InsId`, `Message not found` en los que reciben `MessageId`, y ninguna fila en las consultas.

- Los mensajes son texto plano y pueden llevar ficheros adjuntos. Los adjuntos solo se añaden al enviar el mensaje: después no se pueden añadir ni quitar, solo desaparecen borrando el mensaje entero.
- Cada mensaje avisa al otro lado: si escribe el empleado, a todos los validadores; si escribe un validador, al empleado.
- Las listas de solicitudes traen `UnreadMessages`, los mensajes del otro lado que aún no has leído. Se ponen a cero con [Marcar como leída la conversación de una solicitud](#marcar-como-leida-la-conversacion-de-una-solicitud).

El orden habitual es: [Listar los mensajes de una solicitud](#listar-los-mensajes-de-una-solicitud), marcar la conversación como leída, contestar con [Enviar un mensaje en una solicitud](#enviar-un-mensaje-en-una-solicitud) y, si un mensaje trae adjuntos, listarlos y descargarlos.

### Enviar un mensaje en una solicitud

```text
POST {url}/webapi/exec/API_InstanceMessageSend/Instances/0
```

Escribe un mensaje en la conversación de una solicitud, con ficheros adjuntos si hace falta. O se guarda todo o nada: si un adjunto falla, no se guardan ni el mensaje ni los demás adjuntos.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `InsId` | Sí | Solicitud de la conversación (`InsId` de [Listar mis solicitudes](#listar-mis-solicitudes) o de [Listar solicitudes como validador](#listar-solicitudes-como-validador)). |
| `Message` | Sí | Texto del mensaje, en texto plano. Obligatorio también cuando lleva adjuntos. |
| `Attachments` | No | Ficheros a adjuntar: un **texto** con un array JSON de objetos con `FileName` (con extensión) y `FileBase64` (base64 puro o data URL). |

El límite de los adjuntos es el tamaño máximo de una petición al servidor: unos 20 MB de ficheros por mensaje con la configuración por defecto.

**Devuelve** en `Data`: `MessageId` (un GUID) y `CreatedAt` (fecha y hora ISO 8601 con zona horaria). `SuccessMessage` lleva el id: `Mensaje 09587631-5e5f-4e13-8687-152b396525d6 enviado.` Si el mensaje se guarda pero no se puede avisar al otro lado, `SuccessMessage` va vacío y `WarningMessage` lo dice.

Errores: `Instance not found`, `Empty message`, `Attachments must be a valid JSON array`, `Each attachment requires FileName and FileBase64`, `Attachment FileName must include its extension`, `File extension not accepted.` y `The attachment could not be saved`.

!!! example "Ejemplo"
    Mensaje sin adjuntos:

    ```json
    {
      "InsId": "7957a9da-9fe4-4a02-9552-0dc98b93f3f5",
      "Message": "¿Puedes adjuntar una copia del nuevo DNI?"
    }
    ```

    Mensaje con dos adjuntos (`FileBase64` recortado):

    ```json
    {
      "InsId": "7957a9da-9fe4-4a02-9552-0dc98b93f3f5",
      "Message": "Aquí van las dos caras del DNI.",
      "Attachments": "[{\"FileName\":\"dni-anverso.png\",\"FileBase64\":\"iVBORw0KGgoAAAANSUhEUg...\"},{\"FileName\":\"dni-reverso.png\",\"FileBase64\":\"data:image/png;base64,iVBORw0KGgoAAAANSUhEUg...\"}]"
    }
    ```

### Editar un mensaje de una solicitud

```text
POST {url}/webapi/exec/API_InstanceMessageEdit/Instances/0
```

Cambia el texto de un mensaje propio. Los adjuntos no se tocan. No cambia la fecha del mensaje, así que no genera un aviso nuevo ni vuelve a marcar la conversación como no leída.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `MessageId` | Sí | Mensaje propio (`MessageId` de [Listar los mensajes de una solicitud](#listar-los-mensajes-de-una-solicitud)). |
| `Message` | Sí | Nuevo texto, en texto plano. No puede quedar vacío. |

**Devuelve** en `Data`: `MessageId`.

Errores: `Message not found`, `Not the author of this message` y `Empty message`.

!!! example "Ejemplo"
    ```json
    {
      "MessageId": "09587631-5e5f-4e13-8687-152b396525d6",
      "Message": "Adjunto la copia del nuevo DNI."
    }
    ```

### Borrar un mensaje de una solicitud

```text
POST {url}/webapi/exec/API_InstanceMessageDelete/Instances/0
```

Borra un mensaje propio con todos sus adjuntos. Si el otro lado no lo había leído, deja de contar en su `UnreadMessages`.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `MessageId` | Sí | Mensaje propio a borrar. |

**Devuelve** en `Data`: nada.

Errores: `Message not found` (también si ya estaba borrado: puedes tratarlo como borrado correcto) y `Not the author of this message`.

!!! example "Ejemplo"
    ```json
    {
      "MessageId": "09587631-5e5f-4e13-8687-152b396525d6"
    }
    ```

### Marcar como leída la conversación de una solicitud

```text
POST {url}/webapi/exec/API_InstanceMessageMarkRead/Instances/0
```

Marca la conversación como leída hasta este momento para el usuario del token: su `UnreadMessages` vuelve a `0` en las listas de solicitudes. Marca también como leídos sus avisos sobre esa solicitud (los de `API_NotificationList` con `TargetId` igual al `InsId`).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `InsId` | Sí | Solicitud de la conversación. |

**Devuelve** en `Data`: `MarkedNotices`, el número de avisos marcados como leídos (`0` si no había ninguno sin leer). Si la conversación se marca pero los avisos no, `WarningMessage` dice el motivo.

!!! example "Ejemplo"
    ```json
    {
      "InsId": "7957a9da-9fe4-4a02-9552-0dc98b93f3f5"
    }
    ```

### Listar los mensajes de una solicitud

```text
GET {url}/webapi/list/Instance/API_InstanceMessageList?defaults={"InsId":"<GUID>"}
```

Mensajes de la conversación de una solicitud, incluidas las respuestas escritas desde la web. Los mensajes borrados no salen.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `InsId` | Solicitud. Obligatorio (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)). |

**Devuelve**, el más antiguo primero: `MessageId`, `InsId`, `EmployeeId` (autor; `null` si el usuario que escribió no es un empleado), `EmployeeFullName`, `Message`, `CreatedAt` (ISO 8601 con zona horaria), `IsMine` (lo ha escrito el empleado del token) y `AttachmentsCount` (número de adjuntos).

### Listar los adjuntos de los mensajes de una solicitud

```text
GET {url}/webapi/list/Document_Object/API_InstanceMessageAttachmentList?defaults={"InsId":"<GUID>"}
```

Ficheros adjuntos de todos los mensajes de la conversación de una solicitud, en una sola llamada y sin el contenido. Se descargan con [Descargar un adjunto de un mensaje de una solicitud](#descargar-un-adjunto-de-un-mensaje-de-una-solicitud).

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `InsId` | Solicitud. Obligatorio. |

Filtro de ejemplo, los adjuntos de un mensaje: `filter=Chatters.MessageId='09587631-5e5f-4e13-8687-152b396525d6'`.

**Devuelve**, por mensaje (el más antiguo primero) y fecha de creación: `MessageId`, `DocGuid`, `InsId`, `Name`, `Description`, `CategoryId`/`CategoryDescrip`, `CreationDate`, `Revision`, `FileType` (`PDF`, `DOCX`, `PNG`...), `Extension`, `StorageType`, `InProgress`.

### Descargar un adjunto de un mensaje de una solicitud

```text
POST {url}/webapi/exec/API_InstanceMessageAttachmentDownload/Instances/0
```

Devuelve en base64 la última revisión de un fichero adjunto a un mensaje de la conversación.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `InsId` | Sí | Solicitud de la conversación. |
| `DocGuid` | Sí | Fichero adjunto (`DocGuid` de [Listar los adjuntos de los mensajes de una solicitud](#listar-los-adjuntos-de-los-mensajes-de-una-solicitud)). |

**Devuelve** en `Data`: `DocGuid`, `Name`, `FileName`, `ContentType`, `Revision` y `FileBase64`.

Errores: `Instance not found`, `DocGuid is not a valid GUID` y `Attachment not found` (el fichero no es de un mensaje de esa conversación).

!!! example "Ejemplo"
    ```json
    {
      "InsId": "7957a9da-9fe4-4a02-9552-0dc98b93f3f5",
      "DocGuid": "f28fd32a-44ea-47d6-9677-cdfbfd75d892"
    }
    ```

### Listar mis solicitudes

```text
GET {url}/webapi/list/Instance/API_InstanceList
```

Solicitudes del empleado del token, de todos los tipos y estados. Solo devuelve las suyas, también para un responsable o RRHH.

Filtros de ejemplo: solo pendientes, `filter=Instances.StatusId=0`; solo denegadas, `filter=Instances.StatusId=2`. No tiene un orden fijo: usa, por ejemplo, `orderBy=Instances.Inserted DESC`.

**Devuelve**: `InsId`, `TypeId`/`TypeDescrip`, `Date`, `EmployeeId`, `Description`, `StatusId`/`StatusDescrip`, `Comments`, `AutoAccepted` (aprobada sin validador), `Inserted`, `LastUpdate`, `RejectReason`, `RejectedByFullName`, `RejectedDate` y `UnreadMessages`.

- `RejectReason`, `RejectedByFullName` y `RejectedDate`: quién denegó la solicitud, cuándo y con qué comentario. Solo vienen en las denegadas; `RejectReason` es `null` si se denegó sin comentario. En una denegación automática por falta de validador, `RejectReason` dice el motivo y las otras dos van a `null`.
- `UnreadMessages`: mensajes de los validadores en la conversación que aún no has leído.

### Listar solicitudes como validador

```text
GET {url}/webapi/list/Instance/API_InstanceValidatorList
```

Solicitudes en las que el usuario del token valida algún paso, pendientes o ya resueltas. Sale una fila por cada paso en el que valida.

Filtro de ejemplo, las pendientes: `filter=Instances.StatusId=0`. En circuitos de varios pasos, una solicitud que ya aprobaste en tu paso sigue pendiente (y sigue saliendo) mientras espera al siguiente validador.

**Devuelve**: `InsId`, `TypeId`/`TypeDescrip`, `Date`, `EmployeeId`, `EmployeeFullName`, `Description`, `StatusId`/`StatusDescrip`, `Comments`, `Step` (paso en el que validas), `Inserted`, `LastUpdate` y `UnreadMessages` (mensajes del empleado de la solicitud que aún no has leído; los de otros validadores no cuentan).

### Detalle de una solicitud

Las listas no dicen qué pide cada solicitud: eso se lee con la consulta de detalle de su tipo, según el `TypeId` de la solicitud. Cada detalle tiene dos versiones, con los mismos datos:

| Consulta | Cómo se elige la solicitud | Qué devuelve |
| --- | --- | --- |
| Sin `List` (`API_InstanceHolidaysDetail`...) | `defaults={"InsId":"<GUID>"}`, obligatorio (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)) | Solo esa solicitud. |
| Con `List` (`API_InstanceHolidaysDetailList`...) | Sin `defaults`; para una sola, `filter=Instances.InsId='<GUID>'`, con la tabla delante (ver [Uso del filtro](#uso-del-filtro)) | Todas las solicitudes de ese tipo del usuario y las que valida, las más recientes primero. |

| `TypeId` de la solicitud | Consultas |
| --- | --- |
| `0` | [Detalle de una solicitud de cambio de datos personales](#detalle-de-una-solicitud-de-cambio-de-datos-personales) |
| `1` | [Detalle de una solicitud de añadir un fichaje](#detalle-de-una-solicitud-de-anadir-un-fichaje) |
| `2` | [Detalle de una solicitud de modificar un fichaje](#detalle-de-una-solicitud-de-modificar-un-fichaje) |
| `3`, `4` y `5` | [Detalle de una solicitud de vacaciones o ausencias](#detalle-de-una-solicitud-de-vacaciones-o-ausencias) |
| `6` y `-1` | [Detalle de una solicitud de cancelación de vacaciones o ausencias](#detalle-de-una-solicitud-de-cancelacion-de-vacaciones-o-ausencias) |

- Solo devuelven filas al empleado de la solicitud y a sus validadores. Para cualquier otro, o si el `InsId` es de otro tipo, ninguna.
- No repiten lo que ya traen las listas (empleado, paso, estado, comentarios, motivo de denegación).
- Formatos: fechas `yyyy-MM-dd`, fecha y hora `yyyy-MM-ddTHH:mm` (hora local, sin zona), horas `HH:mm`, todas como texto; sí o no como `true`/`false`; los catálogos ya traducidos a su descripción; `null` si no hay valor.
- Las peticiones (`API_InstanceRequest`) no tienen consulta de detalle: lo pedido va en `Comments` de las listas.

### Detalle de una solicitud de cambio de datos personales

```text
GET {url}/webapi/list/Instance/API_InstancePersonalDataDetail?defaults={"InsId":"<GUID>"}
GET {url}/webapi/list/Instance/API_InstancePersonalDataDetailList?filter=Instances.InsId='<GUID>'
```

Una fila por cada dato que pide cambiar la solicitud (`TypeId = 0`); los que no se pidieron no salen.

**Devuelve**, en el orden de `SortOrder`: `InsId`, `Field`, `NewValue`, `OldValue` y `SortOrder`.

- `Field` es el nombre del parámetro de [Solicitar un cambio de datos personales](#solicitar-un-cambio-de-datos-personales), en este orden: `status`, `nss`, `birthDate`, `country`, `address`, `provinceState`, `city`, `postalCode`, `idNumber`, `identificationDocTypeId`, `identificationDocRenovationDate`, `countryOfBirth`, `personalEmail`, `personalPhone`, `familySituationId`, `children`, `drivingLicense`, `emergContactName`, `emergContactPhone`, `studiesLevel` (`SortOrder` de 1 a 20).
- `NewValue` es lo pedido y `OldValue`, el valor que tiene ahora la ficha del empleado (`null` si está vacío). Una vez aprobada la solicitud, los dos coinciden.
- El estado civil, el tipo de documento, la situación familiar y el nivel de estudios salen con su descripción, y los países con su nombre; si el código no está en el catálogo, sale el código.

!!! example "Ejemplo"
    ```json
    [
      { "InsId": "195eacd6-02da-4a8f-aecb-f4b7c9d26da5", "Field": "address", "NewValue": "Avenida del Puerto, 45, 2º B", "OldValue": "Calle Colón, 12", "SortOrder": 5 },
      { "InsId": "195eacd6-02da-4a8f-aecb-f4b7c9d26da5", "Field": "postalCode", "NewValue": "46023", "OldValue": "46004", "SortOrder": 8 }
    ]
    ```

### Detalle de una solicitud de añadir un fichaje

```text
GET {url}/webapi/list/Instance/API_InstanceAddMarkingDetail?defaults={"InsId":"<GUID>"}
GET {url}/webapi/list/Instance/API_InstanceAddMarkingDetailList?filter=Instances.InsId='<GUID>'
```

El fichaje que pide añadir una solicitud (`TypeId = 1`), una fila por solicitud.

**Devuelve**: `InsId`, `CheckTime` (fecha y hora), `MarkingTypeId` (`E` o `S`), `TerminalDescrip` y `LocationDescrip`.

### Detalle de una solicitud de modificar un fichaje

```text
GET {url}/webapi/list/Instance/API_InstanceModifyMarkingDetail?defaults={"InsId":"<GUID>"}
GET {url}/webapi/list/Instance/API_InstanceModifyMarkingDetailList?filter=Instances.InsId='<GUID>'
```

El fichaje antes y después del cambio que pide una solicitud (`TypeId = 2`), una fila por solicitud. No trae indicadores de qué ha cambiado: compara los valores.

**Devuelve**: `InsId`, `NewCheckTime`/`OldCheckTime`, `NewMarkingTypeId`/`OldMarkingTypeId`, `NewTerminalDescrip`/`OldTerminalDescrip`, `NewLocationDescrip`/`OldLocationDescrip` y `NewIgnore`/`OldIgnore`.

- `Old*` es el fichaje antes del cambio. Mientras la solicitud está pendiente o denegada, es el fichaje tal como está. Una vez aprobada, se recupera del historial de cambios del fichaje; si el historial ya no lo tiene, `Old*` repite los valores actuales, iguales a `New*`. Todo `null` si el fichaje ya no existe.
- `New*` es lo pedido. En lo que la solicitud no cambia, repite el valor de `Old*`.

### Detalle de una solicitud de vacaciones o ausencias

```text
GET {url}/webapi/list/Instance/API_InstanceHolidaysDetail?defaults={"InsId":"<GUID>"}
GET {url}/webapi/list/Instance/API_InstanceHolidaysDetailList?filter=Instances.InsId='<GUID>'
```

Lo que pide una solicitud de vacaciones o ausencias (`TypeId` `3`, `5` o `4`, este último en solicitudes antiguas de bajas), una fila por solicitud.

**Devuelve**: `InsId`, `HolidayTypeId`, `TypeDescrip`, `StartDate`, `EndDate`, `StartTime`/`EndTime` (`HH:mm` si se pidieron horas; `null` en días completos) y `Days` (número de días de la solicitud; `null` si ya no tiene ninguno).

### Detalle de una solicitud de cancelación de vacaciones o ausencias

```text
GET {url}/webapi/list/Instance/API_InstanceRemoveHolidaysDetail?defaults={"InsId":"<GUID>"}
GET {url}/webapi/list/Instance/API_InstanceRemoveHolidaysDetailList?filter=Instances.InsId='<GUID>'
```

Los días que anula una solicitud de cancelación (`TypeId` `6` o `-1`), una fila por día.

**Devuelve**, por fecha: `InsId`, `Date`, `HolidayTypeId`, `TypeDescrip` y `StartDate`/`EndDate` (rango de la solicitud, igual en todas las filas; puede ser `null`).

Si la solicitud ya no tiene días (por ejemplo, porque se borraron), o es una solicitud antigua hecha por rango de fechas y ya está aprobada, devuelve una sola fila con `Date`, `HolidayTypeId` y `TypeDescrip` a `null` y el rango en `StartDate`/`EndDate`.

### Catálogos de solicitudes

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Employee/API_Aux_CivilStatuses` | `status` en [Solicitar un cambio de datos personales](#solicitar-un-cambio-de-datos-personales) | `StatusId`, `Descrip` |
| `emp_Employee/API_Aux_FamilySituations` | `familySituationId` | `FamilySituationId`, `Descrip` |
| `StudiesLevel/API_Aux_StudiesLevels` | `studiesLevel` (solo activos) | `StudiesLevel`, `Descrip` |
| `emp_Markings_Type/API_Aux_MarkingTypes` | `markingTypeId` | `MarkingTypeId`, `Descrip` |
| `Location/API_Aux_Locations` | `locId` (solo ubicaciones activas) | `LocId`, `Descrip`, `TypeId`, `Disabled`, `InstancesDisabled` |
| `emp_Holidays_Type/API_Aux_HolidaysTypes` | `holidayType` (solo tipos activos y solicitables) | `Type`, `Descrip`, `Code`, `GroupId`, `Duration`, `ProofRequired`, `ProofDescrip`, `Requestable`, `Disabled` |
| `emp_Request_Type/API_Aux_RequestTypes` | `requestTypeId` | `TypeId`, `Descrip`, `InstanceTypeId` |
| `Instance_Type/API_Aux_InstanceTypes` | `typeId` en [Aprobar o denegar solicitudes por tipo](#aprobar-o-denegar-solicitudes-por-tipo) y `TypeId` de las listas (solo tipos activos) | `TypeId`, `Descrip`, `Disabled`, `Active` |
| `emp_Marking/API_Aux_Markings` | `regId` en [Solicitar modificar un fichaje](#solicitar-modificar-un-fichaje) | `RegId`, `EmployeeId`, `EmployeeFullName`, `CheckTime`, `CheckTimeUtc`, `DateJourney`, `MarkingTypeId`/`MarkingTypeDescrip`, `TerminalCode`, `LocId`/`LocationDescrip`, `Ignore`, `Comments`, `MarkClassId`, `IsManualEntry`, `Inserted`, `LastUpdate` |

- `API_Aux_Locations`: `InstancesDisabled` a `true` indica que Sebastian HR no ofrece esa ubicación en sus formularios de solicitud de fichaje; la API no lo comprueba.
- `API_Aux_HolidaysTypes`: `Duration` dice cómo se pide el tipo (ver [Solicitar vacaciones o ausencias](#solicitar-vacaciones-o-ausencias)) y `ProofRequired` si pide justificante (`ProofDescrip` dice cuál).
- `API_Aux_RequestTypes`: `InstanceTypeId` es el `TypeId` con el que saldrá la petición en las listas de solicitudes.
- `API_Aux_InstanceTypes` sale en el orden en que Sebastian HR muestra los tipos de solicitud.
- `API_Aux_Markings` solo devuelve fichajes de los empleados que el usuario puede ver. Fíltrala siempre por empleado y fecha, por ejemplo: `filter=Markings.EmployeeId=7 AND Markings.CheckTime>='20260901' AND Markings.CheckTime<'20260902'`.
- Los países (`country`, `countryOfBirth`) y los tipos de documento identificativo (`identificationDocTypeId`) usan los catálogos `API_Aux_Countries` y `API_Aux_IdentificationDocTypes` del área de empleados.

## Turnos

### Crear un turno

```text
POST {url}/webapi/exec/API_ShiftInsert/emp_Shifts/0
```

Crea un turno con el horario de cada día de la semana y sus paradas. Se crea como turno global (sin oficina, unidad organizativa, ámbito ni empleado) y de tipo Diario; el resto de su configuración (color, límites, contadores...) se completa después en Sebastian HR.

!!! note "Quién puede usarlo"
    Solo RRHH y los administradores. Al resto de usuarios responde con el error `Unauthorized process ... for role ...`. Ver [Seguridad](#seguridad).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Name` | Sí | Nombre del turno. |
| `Days` | Sí | Array JSON enviado como texto, con al menos un día. Ver la tabla siguiente. |
| `Alias` | No | Nombre corto del turno, el que se ve en las etiquetas y en el planificador. |

Cada elemento de `Days`:

| Campo | Obligatorio | Descripción |
| --- | --- | --- |
| `DayId` | Sí | Día de la semana: 1 = lunes ... 7 = domingo. |
| `StartTime`, `EndTime` | Sí | Hora de inicio y de fin (`HH:mm`). Si `EndTime` es anterior a `StartTime`, el turno acaba al día siguiente. |
| `Stops` | No | Paradas del día: lista de objetos con `StartTime` y `EndTime` (`HH:mm`). |

- Cada día crea una línea del turno, con la duración que hay entre `StartTime` y `EndTime`.
- Las paradas se crean como descansos que el empleado ficha (sale y vuelve a entrar), sin minutos retribuidos. Sus minutos se descuentan de las horas computadas del día.

**Devuelve** en `Data`: `ShiftId`. El `SuccessMessage` también lleva el id del turno creado.

!!! warning "Importante"
    Comprueba `Days` antes de enviarlo. Si un día o una parada no es válido (`DayId` fuera de 1 a 7, horas que faltan o mal escritas), el proceso responde con error, pero el turno puede haber quedado creado con los días anteriores: búscalo en [Listar turnos](#listar-turnos). Si lo que falla es guardar una línea o una parada, el turno se borra entero.

!!! example "Ejemplo"
    Turno partido el lunes y el martes, de 08:00 a 17:00 con una parada de 13:00 a 14:00. El contenido de `Days` es:

    ```json
    [
      { "DayId": 1, "StartTime": "08:00", "EndTime": "17:00", "Stops": [ { "StartTime": "13:00", "EndTime": "14:00" } ] },
      { "DayId": 2, "StartTime": "08:00", "EndTime": "17:00", "Stops": [ { "StartTime": "13:00", "EndTime": "14:00" } ] }
    ]
    ```

    Y se envía como texto en el cuerpo:

    ```json
    {
      "Name": "Partido de mañana y tarde",
      "Alias": "PMT",
      "Days": "[{\"DayId\":1,\"StartTime\":\"08:00\",\"EndTime\":\"17:00\",\"Stops\":[{\"StartTime\":\"13:00\",\"EndTime\":\"14:00\"}]},{\"DayId\":2,\"StartTime\":\"08:00\",\"EndTime\":\"17:00\",\"Stops\":[{\"StartTime\":\"13:00\",\"EndTime\":\"14:00\"}]}]"
    }
    ```

!!! example "Ejemplo"
    Turno de noche los fines de semana, que cruza la medianoche:

    ```json
    {
      "Name": "Turno de noche fin de semana",
      "Alias": "TN-FDS",
      "Days": "[{\"DayId\":6,\"StartTime\":\"22:00\",\"EndTime\":\"06:00\"},{\"DayId\":7,\"StartTime\":\"22:00\",\"EndTime\":\"06:00\"}]"
    }
    ```

### Listar turnos

```text
GET {url}/webapi/list/emp_Shift/API_ShiftList
```

Lista los turnos con su cabecera y, en la columna `DaysJson`, el horario de cada día y sus paradas.

Un empleado ve los turnos que no son exclusivos de ningún empleado y los suyos. RRHH, los responsables y los administradores ven todos.

Filtro de ejemplo, solo turnos activos: `filter=Shifts.Disabled=0`.

**Devuelve**: `ShiftId`, `Descrip`, `Alias`, `Colour`, `TextColour`, `TypeId`/`TypeDescrip`, `UnitId`/`OrgUnitName`, `Office`/`OfficeDescrip`, `ScopeId`/`ScopeDescrip`, `EmployeeId`/`EmployeeFullName`, `Order`, `Flextime`, `BreakSigned`, `Disabled`, `Inserted`, `LastUpdate` y `DaysJson`.

- `Colour` y `TextColour`: colores de fondo y de texto de la etiqueta del turno.
- `TypeId`/`TypeDescrip`: tipo de turno (mañana, tarde, noche, partido, diario o guardia).
- `UnitId`, `Office`, `ScopeId` y `EmployeeId`: la unidad organizativa, la oficina, el ámbito o el empleado al que está limitado el turno. Van vacíos en un turno global.
- `DaysJson`: texto con un array JSON, una entrada por línea del turno, o `null` si no tiene líneas. Cada línea trae `Line` (id de la línea), `StartDay` y `EndDay` (días de la semana que cubre, 1 = lunes ... 7 = domingo; las creadas con [Crear un turno](#crear-un-turno) cubren un solo día), `StartTime` (`HH:mm`), `Duration` (horas, en decimal), `BreakMinutes` (minutos de descanso) y, si tiene paradas, `Stops`, con `Stop` (id de la parada), `StopTypeId`, `StartTime`, `DurationMinutes` y `Signing` (`true` si el empleado ficha la parada). A diferencia de [Crear un turno](#crear-un-turno), cada línea trae la duración y no la hora de fin.

!!! example "Ejemplo"
    `DaysJson` de un turno de lunes de 08:00 a 17:00 con una parada de una hora, una vez leído como JSON:

    ```json
    [
      {
        "Line": 812,
        "StartDay": 1,
        "EndDay": 1,
        "StartTime": "08:00",
        "Duration": 9.00,
        "BreakMinutes": 60,
        "Stops": [
          { "Stop": 455, "StopTypeId": 0, "StartTime": "13:00", "DurationMinutes": 60.00, "Signing": true }
        ]
      }
    ]
    ```

## Planificación

### Consultar la planificación

```text
GET {url}/webapi/list/Emp_Month_PlannerNoFilter/API_PlanningList?defaults={defaults}
```

Devuelve la planificación de un empleado día a día en un rango de fechas: turno, horas teóricas, planificadas y trabajadas, y todo lo que altera el día (festivo, día libre, vacaciones, baja, ausencia o permiso), con el detalle de sus ausencias y bajas. Es el mismo cálculo que el calendario semanal del empleado en Sebastian HR.

Un empleado solo puede consultar la suya. RRHH, los responsables y los administradores, la de los empleados que pueden ver. Con un empleado que no puede ver, la consulta no devuelve filas.

Lleva parámetros obligatorios en `defaults` (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)):

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |
| `StartDate`, `EndDate` | Primer y último día del rango (`yyyyMMdd`). |

- Hoy: `defaults={"EmployeeId":7,"StartDate":"20261215","EndDate":"20261215"}`
- Esta semana: `defaults={"EmployeeId":7,"StartDate":"20261214","EndDate":"20261220"}`
- Este mes: `defaults={"EmployeeId":7,"StartDate":"20261201","EndDate":"20261231"}` (con `pageSize=31`)

| Filtro de ejemplo | Resultado |
| --- | --- |
| `vEmployeeMonthPlannerNoFilter.NoShift=0` | Solo días con turno planificado. |
| `vEmployeeMonthPlannerNoFilter.FullLeaveDay=1` | Solo días de baja. |
| `vEmployeeMonthPlannerNoFilter.FullHoliday=1` | Solo días de vacaciones. |
| `vEmployeeMonthPlannerNoFilter.Permit=1` | Solo días de permiso. |

**Devuelve** una fila por día, ordenadas por fecha:

- **Día**: `EmployeeId`/`EmployeeFullName`, `DateValue`, `Today` (1 si es hoy), `DayOfWeekName`, `DayNumber`, `MonthName`.
- **Turno**: `ShiftId`, `ShiftDescrip`, `ShiftAlias`, `ShiftColour`, `ShiftTextColour`, `ShiftStart`, `ShiftEnd`, `StartPlanHour`, `EndPlanHour`, `ShiftDurationHours`, `ShiftBreakHours`, `ShiftEffectiveHours`, `WorkOnFestive`, `PlanningOrigin`, `ScheduleId`, `PlanningGroupId`, `UnitId`, `NoShift`.
- **Horas**: en decimal (`TheoreticalHours`, `PlannedHours`, `WorkedHours`, `AbsenceHours`, `HolidayHours`, `DiffHours`) y en `HH:mm` (`TheoreticalHoursText`, `PlannedHoursText`, `WorkedHoursText`, `AbsenceHoursText`, `HolidayHoursText`, `DiffHoursText`). `DiffHours` son las trabajadas menos las teóricas, y `DiffStatus` dice si el empleado está por debajo (0), exacto (1) o en exceso (2).
- **Tipo de día**: `Festive`, `FreeDay`, `FullAbsenceDay`, `FullHolidayDay`, `FullLeaveDay`, `FullPendingExcusedAbsenceDay`, `PermitDay`, `HasHolidaysHours`.
- **Ausencias y bajas**: `HasAbsences`, `AbsenceCount`, `AbsenceHoursTotal`, `PermitCount`, `HasPendingAbsence`, `AbsencesJson`, `HasLeave`, `LeaveCount`, `LeavesJson`.
- **Contexto**: `Office`, `CalendarId`, `ContractId`, `GroupMarkingsModeId`.

`AbsencesJson` es un texto con un array JSON de las ausencias, vacaciones y permisos aceptados del día: `RegId`, `Type`/`TypeDescrip`, `GroupId`/`GroupDescrip`, `StartTime`, `EndTime`, `PartialDay`, `HoursAbsent`, `HoursAbsentProductive`, `Holidays`, `HolidaysHours`, `PendingAbsence`, `ProductiveAbsence`, `NoProductiveAbsence`, `NoExcusedAbsence`, `Permit`, `Unpaid`, `Reason`.

`LeavesJson` es un texto con un array JSON de las bajas que abarcan ese día, en cualquier estado (míralo en `StatusId`): `RegId`, `StartDate`, `EndDate`, `LeaveId`/`LeaveCauseDescrip`, `LeaveTypeId`/`LeaveTypeDescrip`, `LeaveGroupId`/`LeaveGroupDescrip`, `StatusId`/`StatusDescrip`, `LeaveDeclared`, `LeaveLiquidated`, `Reason`.

Los dos valen `null` si no hay registros.

!!! note "Horas teóricas y planificadas"
    `TheoreticalHours` ya descuenta las ausencias parciales y las vacaciones por horas, y vale 0 en los días completos de vacaciones, baja, ausencia, ausencia pendiente de justificar, permiso o festivo. `PlannedHours` mantiene siempre las horas planificadas por el turno.

## Vacaciones y ausencias

Las vacaciones, ausencias y permisos se piden y se cancelan con solicitudes: ver [Instancias](#instancias). Aquí están las consultas.

### Qué vacaciones y ausencias ve cada usuario

Las consultas de vacaciones y ausencias enseñan más que la regla general de [Seguridad](#seguridad): además de lo propio, lo de las personas que el usuario tiene a su cargo y, en parte, lo de sus compañeros de equipo.

| De quién | En [Listar vacaciones y ausencias](#listar-vacaciones-y-ausencias) | En [Totales de vacaciones](#totales-de-vacaciones) |
| --- | --- | --- |
| Él mismo | Todo, con el motivo | Sí |
| Las personas de las que es responsable, directa o indirectamente (también las de quienes dependen de él, y así hacia abajo) | Todo, con el motivo | Sí |
| Si es RRHH, responsable o administrador: los empleados que puede ver | Todo, con el motivo | Sí |
| Sus compañeros de equipo | Solo vacaciones, permisos y vacaciones por horas aceptados o pendientes, sin motivo (`Reason`, `DenyReason` y `HHRRDenyReason` van vacíos) | No |

- Son compañeros de equipo los miembros de los equipos activos en los que está, salvo los equipos privados, y los miembros de los equipos activos de los que es responsable, privados o no.
- Si una persona encaja en varias filas, se aplica la que más deja ver.
- En [Listar vacaciones y ausencias](#listar-vacaciones-y-ausencias), si el usuario tiene rol de RRHH, de responsable o de administrador, todo se limita además a los empleados que puede ver.

Para "las vacaciones de mi equipo", consulta [Listar vacaciones y ausencias](#listar-vacaciones-y-ausencias) sin filtrar por empleado.

### Listar vacaciones y ausencias

```text
GET {url}/webapi/list/emp_Employee_Holiday/API_HolidaysList
```

Lista las vacaciones, ausencias y permisos, con una fila por día. Los días de una misma solicitud comparten `GroupingCode` e `InsId`, así que se pueden reagrupar. `InsId` es la solicitud de la que vienen (ver [Instancias](#instancias)).

| Caso | Filtro |
| --- | --- |
| Vacaciones aceptadas de un empleado | `Employees_Holidays.EmployeeId=7 AND Employees_Holidays.StatusId=1 AND Holidays_Types.GroupId=1` |
| Todo lo de diciembre de 2026 | `Employees_Holidays.date>='20261201' AND Employees_Holidays.date<'20270101'` |
| Pendientes de aprobar | `Employees_Holidays.StatusId=2` |

En `filter`, el día se llama `Employees_Holidays.date` (en la respuesta sale como `StartDate`), y `StatusId`, `Type` y `GroupId` van siempre con su tabla delante.

**Devuelve**: `RegId`, `EmployeeId`, `StartDate`, `EndDate`, `PartialDay`, `StartTime`, `EndTime`, `Type`/`TypeDescrip`, `GroupId`/`GroupDescrip`, `StatusId`/`StatusDescrip`, `Reason`, `DenyReason`, `ApprovedBy`, `ApprovedDate`, `NotContribution`, `HHRRValidated`, `HHRRApprovedBy`, `HHRRApprovedDate`, `HHRRDenyReason`, `InsId`, `GroupingCode`, `HolidayPeriodId`, `Inserted`, `LastUpdate`.

- `PartialDay`, `StartTime` y `EndTime`: si es solo una parte del día, y de qué hora a qué hora.
- `Type`/`TypeDescrip`: tipo de ausencia. `GroupId`/`GroupDescrip`: su grupo (tabla siguiente).
- `StatusId`/`StatusDescrip`: 1 = aceptada, 2 = pendiente, 3 = denegada, 4 = cancelada.
- `Reason` y `DenyReason`: motivo de la solicitud y de la denegación.
- `ApprovedBy` y `ApprovedDate`: quién la aprobó y cuándo. Los campos `HHRR...`: la validación de RRHH, cuando la pide el circuito de aprobación.
- `NotContribution`: día no cotizable.
- `HolidayPeriodId`: periodo vacacional.

| `GroupId` | Grupo |
| --- | --- |
| 1 | Vacaciones |
| 2 | Absentismo pendiente de justificar |
| 4 | Absentismo justificado |
| 5 | Absentismo no justificado |
| 6 | Permisos |
| 7 | Vacaciones por horas |
| 8 | Otros |

### Totales de vacaciones

```text
GET {url}/webapi/list/emp_Employee_Holiday_Total/API_HolidaysTotals
```

Devuelve el saldo de vacaciones por empleado y año: días asignados, disfrutados, pendientes y disponibles, y el recuento de ausencias y permisos. Nunca trae el de los compañeros de equipo (ver [Qué vacaciones y ausencias ve cada usuario](#que-vacaciones-y-ausencias-ve-cada-usuario)).

Filtro de ejemplo por empleado y año: `filter=Employees_Holidays_Totals.EmployeeId=7 AND Employees_Holidays_Totals.[Year]=2026`.

**Devuelve** una fila por empleado y año: `EmployeeId`, `LastYearLimitDate`, `IsLastYearLimitExpired`, `Year`, `Acepted`, `Pending`, `Denied`, `JustifAbsences`, `NoJustifAbsences`, `OtherAbsences`, `Permissions`, `TotalAbsences`, `HolidaysLastYears`, `Holidays`, `DayTypeId`, `BagCompensationDays`, `BagCompensationHours`, `Adjust`, `BankHolidaysRecognition`, `Other`, `Remaining`, `TotalCount`, `TotalNoHolidayCount`, `RemainingNoLastYear`, `LastYearUsedOnPeriod`, `LastYearRemainingOrExpired`.

Las cantidades son días y pueden llevar decimales.

| Columna | Qué es |
| --- | --- |
| `Holidays` | Días de vacaciones del año. |
| `HolidaysLastYears` | Días que vienen de años anteriores. |
| `DayTypeId` | Cómo se cuentan: 0 = días laborables, 1 = días naturales. |
| `BagCompensationDays`, `BagCompensationHours` | Compensación de la bolsa de horas, en días y en horas. |
| `Adjust`, `BankHolidaysRecognition`, `Other` | Ajuste, reconocimiento de festivos y otros días asignados. |
| `Acepted`, `Pending`, `Denied` | Días de vacaciones del año aceptados, pendientes y denegados. |
| `Permissions` | Días completos de permiso aceptados en el año. |
| `JustifAbsences`, `NoJustifAbsences`, `OtherAbsences`, `TotalAbsences` | Días de absentismo justificado, no justificado y de otros tipos aceptados en el año, y su suma. |
| `Remaining` | Días disponibles: todo lo asignado, con los días de años anteriores, menos las vacaciones aceptadas y pendientes. |
| `TotalCount` | Todo lo asignado; sin los días de años anteriores si su plazo ya ha pasado. |
| `TotalNoHolidayCount` | Lo asignado que no son días de vacaciones: permisos, compensación de la bolsa, ajuste, reconocimiento de festivos y otros. |
| `RemainingNoLastYear` | Días disponibles sin contar los de años anteriores. |
| `LastYearUsedOnPeriod` | Días de años anteriores ya disfrutados dentro de su plazo. |
| `LastYearRemainingOrExpired` | Días de años anteriores no disfrutados en su plazo: los que quedan o, si el plazo ya ha pasado, los perdidos. |
| `LastYearLimitDate` | Fecha límite para disfrutar los días de años anteriores, como texto `dd/MM/yyyy`; `null` si no hay plazo. |
| `IsLastYearLimitExpired` | 1 si esa fecha ya ha pasado. |

### Festivos de un empleado

```text
GET {url}/webapi/list/emp_BankHoliday/API_EmployeeBankHolidays?defaults={defaults}
```

Devuelve los festivos que se aplican a un empleado en un año (no sus vacaciones ni ausencias): los del calendario laboral de la oficina que tiene en cada fecha. Si cambia de oficina durante el año, cada festivo sale del calendario de la oficina de ese día. En el modo PRO la oficina es la de su contrato, así que los días sin contrato no tienen festivos; en el modo LITE, la de su ficha.

Un empleado solo puede consultar los suyos. RRHH, los responsables y los administradores, los de los empleados que pueden ver.

Lleva parámetros obligatorios en `defaults` (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)):

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. |
| `Year` | Año (número). |

Ejemplo: `defaults={"EmployeeId":7,"Year":2026}`. Filtro de ejemplo, solo los que quedan desde una fecha: `filter=BankHolidays.[Date]>='20261001'`.

**Devuelve**, ordenado por fecha: `EmployeeId`, `RegId`, `Date`, `Descrip`, `CalendarId`/`CalendarDescrip`, `Type`/`TypeDescrip` (nacional, autonómico, local o semanal), `Paid` (festivo retribuido).

### Catálogos de vacaciones

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Employee_Holiday/API_Aux_HolidaysStatuses` | `StatusId` en `API_HolidaysList` (1 = aceptada, 2 = pendiente, 3 = denegada, 4 = cancelada) | `StatusId`, `Descrip` |

Los tipos de ausencia (`Type` en `API_HolidaysList`) están en el catálogo `API_Aux_HolidaysTypes`, en los catálogos de solicitudes de [Instancias](#instancias). Solo trae los tipos activos y solicitables, así que un registro antiguo puede tener un tipo que ya no sale en él.

## Contratos <span class="fh-version-tag hr-pro-mode" title="Disponible en modo pro">Pro</span> { #contratos }

En el modo LITE no hay contratos. La Web API solo los consulta.

Un empleado solo ve los suyos. RRHH, los responsables y los administradores, los de los empleados que pueden ver. Según su rol, un usuario de RRHH puede no ver los contratos de los empleados que tienen el salario oculto.

### Contrato actual

```text
GET {url}/webapi/list/emp_Employee_ContractData/API_ContractCurrent
```

Devuelve el contrato en vigor hoy del usuario del token (una fila por contrato si tiene más de uno a la vez). No sirve para consultar el de otro empleado: para eso, [Listar contratos](#listar-contratos).

**Devuelve**: `ContractId`, `EmployeeId`, `CompanyId`/`CompanyDescrip`, `Office`/`OfficeDescrip`, `ContractType`/`ContractTypeDescrip`, `StartDate`, `EndDate`, `InitialEndDate`, `EndTrialPeriod`, `WorkdayPercentage`, `AnualSalary`, `Incentive`, `Plus`, `Paymentes`, `HolidaysNumber`, `CollectiveAgreementId`/`CollectiveAgreementDescrip`, `QuoteTypeId`/`QuoteTypeDescrip`, `HourPrice`, `MonthPrice`, `MonthlyPayment`, `RegimeId`/`RegimeDescrip`, `Tea`, `TeaId`/`TeaDescrip`, `Justification`, `TerminationReasonId`/`TerminationReasonDescrip`, `Iban`, `BankNumberEntity`, `BankNumberOffice`, `BankNumberCD`, `BankNumber`, `Inserted`, `LastUpdate`.

!!! warning "Importante"
    En esta consulta, `AnualSalary`, `Paymentes`, `QuoteTypeId`/`QuoteTypeDescrip`, `HourPrice`, `MonthPrice` y `MonthlyPayment` pueden estar desfasados: los cambios de salario se guardan en el histórico del contrato y esta consulta no los lee. Las cifras vigentes están en [Listar contratos](#listar-contratos), en la fila del contrato con `IsCurrent = 1`.

### Listar contratos

```text
GET {url}/webapi/list/emp_Employee_ContractData/API_ContractList
```

Lista los contratos, en vigor o no, de los empleados que el usuario puede ver. Calcula los datos y los precios igual que la ficha del contrato en Sebastian HR.

Filtro de ejemplo por empleado: `filter=Employees_ContractData.EmployeeId=7`.

**Devuelve**: `ContractId`, `EmployeeId`, `CompanyId`/`CompanyDescrip`, `Office`/`OfficeDescrip`, `ContractType`/`ContractTypeDescrip`, `StartDate`, `EndDate`, `InitialEndDate`, `EndTrialPeriod`, `WorkdayPercentage`, `AnualSalary`, `Incentive`, `Plus`, `Paymentes`, `HolidaysNumber`, `CollectiveAgreementId`/`CollectiveAgreementDescrip`, `QuoteTypeId`/`QuoteTypeDescrip`, `HourPrice`, `MonthPrice`, `MonthlyPayment`, `ContractPrice`, `RegimeId`/`RegimeDescrip`, `Tea`, `TeaId`/`TeaDescrip`, `Justification`, `TerminationReasonId`/`TerminationReasonDescrip`, `Iban`, `BankNumberEntity`, `BankNumberOffice`, `BankNumberCD`, `BankNumber`, `Inserted`, `LastUpdate`, `Overtime_TypeId`/`OvertimeManagementDescrip`, `WeeklyHours`, `CategoryId`/`CategoryDescrip`, `PositionId`/`PositionDescrip`, `IsCurrent`.

- `IsCurrent`: 1 si es el contrato en vigor hoy del empleado.
- `AnualSalary`, `Paymentes`, `QuoteTypeId`/`QuoteTypeDescrip` (0 = por horas, 1 = mensual), `HourPrice`, `MonthPrice`, `MonthlyPayment`, `CategoryId` y `PositionId` son los vigentes hoy según el histórico del contrato (en uno terminado, los últimos). La categoría y el puesto son los del contrato, no los actuales del empleado.
- `HourPrice` y `MonthPrice` son solo los precios fijados en el propio contrato: van vacíos si el precio viene del puesto o de la categoría, y entonces `AnualSalary` también.
- `ContractPrice` es el precio efectivo, el que hay que mostrar: el de la hora normal si `QuoteTypeId = 0`, el sueldo mensual sin prorratear si `QuoteTypeId = 1` y 0 en otro caso. Lo toma del contrato, del puesto o de la categoría, por este orden.
- `WeeklyHours`: horas semanales, el máximo semanal del convenio por `WorkdayPercentage` / 100. `null` si el contrato no tiene convenio o el convenio no tiene máximo.
- `Overtime_TypeId`/`OvertimeManagementDescrip`: cómo se gestionan sus horas extra (0 = no se gestionan, 1 = balance diario, 2 = bolsa de horas).
- `Iban`: el de la cuenta bancaria del contrato.
- `Tea`, `TeaId`/`TeaDescrip`: si el contrato es a través de una ETT, y cuál.

### Histórico de contratos

```text
GET {url}/webapi/list/emp_Employee_ContractData_ModHistory/API_ContractHistory
```

Devuelve los cambios de los contratos con el valor anterior y el nuevo de cada uno, de los empleados que el usuario puede ver.

| Caso | Filtro |
| --- | --- |
| Un contrato | `Employees_ContractData_ModHistory.ContractId=12` |
| Los contratos de un empleado | `ECD.EmployeeId=7` |

**Devuelve**: `ModId`, `ContractId`, `EmployeeId`, `TypeModId`/`TypeModDescrip`, `DateFrom`, `CategoryId`/`CategoryDescrip`, `OldCategoryId`/`OldCategoryDescrip`, `PositionId`/`PositionDescrip`, `OldPositionId`/`OldPositionDescrip`, `QuoteTypeId`, `OldQuoteTypeId`, `HourPrice`, `OldHourPrice`, `MonthPrice`, `OldMonthPrice`, `MonthlyPayment`, `AnualSalary`, `Paymentes`, `RegimeId`, `OldRegime`, `EndDate`, `OldEndDate`, `TerminationReasonId`/`TerminationReasonDescrip`, `OldTerminationReasonId`/`OldTerminationReasonDescrip`, `ExtendContractReason`, `Inserted`, `LastUpdate`.

- `TypeModId`/`TypeModDescrip`: tipo de cambio. 0 = condiciones iniciales, 1 = cambio de lugar de trabajo, 2 = cambio de salario, 3 = cambio de categoría, 4 = contrato cerrado, 5 = contrato reabierto, 6 = ampliación de contrato.
- `DateFrom`: desde cuándo vale el cambio.
- Las columnas `Old...` traen el valor anterior al cambio.

## Bajas

La Web API solo consulta las bajas. Además de las bajas por incapacidad temporal, pueden incluir sanciones (suspensiones de empleo y sueldo) y excedencias: las distingue su grupo (`LeaveGroupId`).

Un empleado solo ve las suyas. RRHH, los responsables y los administradores, las de los empleados que pueden ver.

### Listar bajas

```text
GET {url}/webapi/list/emp_Employee_Leave/API_LeaveList
```

Lista las bajas con el empleado, la causa, el tipo, el grupo y el estado. Una baja sin fecha de fin (`EndDate` vacía) sigue abierta.

| Caso | Filtro |
| --- | --- |
| Todas las bajas | Sin filtro. |
| Bajas de un empleado | `Employees_Leaves.EmployeeId=7` |
| Empleados de baja hoy | `Employees_Leaves.StatusId=1 AND Employees_Leaves.date<='20261215' AND (Employees_Leaves.dateEnd IS NULL OR Employees_Leaves.dateEnd>='20261215')` |

En `filter`, las fechas se llaman `Employees_Leaves.date` y `Employees_Leaves.dateEnd` (en la respuesta salen como `StartDate` y `EndDate`).

**Devuelve**: `RegId`, `EmployeeId`/`EmployeeFullName`, `StartDate`, `EndDate`, `Reason`, `LeaveId`/`LeaveCauseDescrip`, `LeaveTypeId`/`LeaveTypeDescrip`, `LeaveGroupId`/`LeaveGroupDescrip`, `LeaveDeclared`, `LeaveLiquidated`, `StatusId`/`StatusDescrip` (1 = aceptada, 2 = pendiente, 3 = denegada), `Inserted`, `LastUpdate`.

- `LeaveId`/`LeaveCauseDescrip`: causa de la baja. Cada causa pertenece a un tipo (`LeaveTypeId`) y cada tipo a un grupo (`LeaveGroupId`).
- `LeaveDeclared` y `LeaveLiquidated`: marcas de baja declarada y liquidada.

### Catálogos de bajas

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Employee_Leave/API_Aux_LeaveStatuses` | `StatusId` (1 = aceptada, 2 = pendiente, 3 = denegada) | `StatusId`, `Descrip` |
| `emp_Leave_Types_Group/API_Aux_LeaveGroups` | `LeaveGroupId` (solo grupos activos) | `LeaveGroupId`, `Descrip` |
| `emp_Leave_Type/API_Aux_LeaveTypes` | `LeaveTypeId` (solo tipos activos) | `LeaveTypeId`, `Descrip`, `LeaveGroupId`/`LeaveGroupDescrip`, `ProofRequired`, `Requestable`, `EmployeeEnabled` |
| `emp_LeaveCause/API_Aux_LeaveCauses` | `LeaveId` (solo causas activas) | `LeaveId`, `Descrip`, `LeaveTypeId`/`LeaveTypeDescrip` |

Como solo traen los valores activos, una baja antigua puede tener una causa, un tipo o un grupo que ya no salen en ellos.

## Gastos

Un gasto agrupa lo que un empleado ha gastado un día para un cliente. Tiene una cabecera y una o varias líneas (la comida, el aparcamiento, los kilómetros...), y cada línea puede llevar justificantes: la foto del ticket o la factura.

El orden de las llamadas es siempre el mismo:

1. Crea la cabecera con [Crear la cabecera de un gasto](#crear-la-cabecera-de-un-gasto). Devuelve su `PartId`.
2. Añade las líneas con ese `PartId` con [Añadir una línea de gasto](#anadir-una-linea-de-gasto). Cada una devuelve su `LineId`.
3. Si hace falta, adjunta los justificantes a cada línea con su `LineId`.

Un gasto y sus líneas se crean siempre **sin tramitar** (estado `0`, Generado). Mientras están así, se pueden modificar o eliminar. Cuando el gasto se tramita (pasa a Transferido, Confirmado o Pagado), ya no admite líneas nuevas y sus líneas ya no se pueden modificar ni eliminar. Los justificantes sí se pueden añadir, descargar y eliminar en cualquier estado.

!!! note "Quién puede usarlo"
    - **Crear un gasto y añadirle líneas**: un empleado, en sus propios gastos; un responsable, RRHH o un administrador, también en los de los empleados que puede ver (ver [Seguridad](#seguridad)). Para añadir una línea, el gasto tiene que estar sin tramitar.
    - **Modificar o eliminar un gasto o sus líneas**: con la configuración estándar, solo el propio empleado y mientras el gasto está sin tramitar. Un administrador puede además modificar o eliminar los gastos de los empleados que ve, aunque ya estén tramitados; sus líneas, solo mientras están sin tramitar. Un responsable o RRHH puede crear el gasto de otro empleado y añadirle líneas, pero no modificarlo ni eliminarlo después.
    - **Justificantes**: basta con poder ver el gasto. Eliminarlos solo puede el empleado dueño del gasto.

### Crear la cabecera de un gasto

```text
POST {url}/webapi/exec/API_ExpenseHeaderInsert/emp_Parts_Expenses/0
```

Crea la cabecera de un gasto, sin tramitar. Después se le añaden las líneas con su `PartId`.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `EmployeeId` | Sí | Empleado que hace el gasto (`EmployeeId` de `API_EmployeeList`). |
| `Date` | Sí | Fecha del gasto (`yyyy-MM-dd`). |
| `Client` | Sí | Nombre del cliente al que se imputa el gasto. Con la integración con Ahora ERP, el nombre (`Client`) de `API_Aux_Clients`. |
| `IdClient` | No | Código del cliente en Ahora ERP (`IdClient` de `API_Aux_Clients`). Solo con la integración con el ERP. |
| `StartTime`, `EndTime` | No | Hora de inicio y de fin (`HH:mm`). |
| `Billable` | No | `true` = el gasto se factura al cliente. Por defecto, `false`. |
| `Comment` | No | Comentario. |

Con la integración con Ahora ERP, envía los dos datos del cliente: el código en `IdClient` y el nombre en `Client`. La API no rellena uno a partir del otro.

**Devuelve** en `Data`: `PartId`, el id del gasto creado. `SuccessMessage` también lo lleva (`Gasto 7766 creado.`).

!!! example "Ejemplo"
    ```json
    {
      "EmployeeId": 2,
      "Date": "2026-09-01",
      "Client": "Construcciones Levante",
      "StartTime": "09:00",
      "EndTime": "13:30",
      "Billable": true,
      "Comment": "Visita comercial"
    }
    ```

### Modificar la cabecera de un gasto

```text
POST {url}/webapi/exec/API_ExpenseHeaderUpdate/emp_Parts_Expenses/0
```

Modifica la cabecera de un gasto. Solo cambia los campos que envías; los que no envías, o envías como `null`, se quedan como están. No cambia el empleado ni el estado del gasto.

Con la configuración estándar, solo el propio empleado puede modificar su gasto, y solo mientras está sin tramitar (ver [Gastos](#gastos)). Si no, la llamada falla.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `PartId` | Sí | Gasto que se modifica (`PartId` de [Listar gastos](#listar-gastos)). |
| `Date` | No | Fecha del gasto (`yyyy-MM-dd`). |
| `Client`, `IdClient` | No | Nombre del cliente y, con la integración con Ahora ERP, su código (de `API_Aux_Clients`). |
| `StartTime`, `EndTime` | No | Hora de inicio y de fin (`HH:mm`). |
| `Billable` | No | `true` = el gasto se factura al cliente. |
| `Comment` | No | Comentario. |

**Devuelve** en `Data`: nada.

!!! example "Ejemplo"
    ```json
    {
      "PartId": 7766,
      "Date": "2026-09-03",
      "Billable": false,
      "Comment": "Visita reprogramada"
    }
    ```

### Eliminar un gasto

```text
POST {url}/webapi/exec/API_ExpenseDelete/emp_Parts_Expenses/0
```

Elimina un gasto entero: la cabecera, todas sus líneas y los justificantes de esas líneas.

Con la configuración estándar, solo el propio empleado puede eliminar su gasto, y solo mientras está sin tramitar (ver [Gastos](#gastos)). Si no, la llamada falla.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `PartId` | Sí | Gasto que se elimina (`PartId` de [Listar gastos](#listar-gastos)). |

**Devuelve** en `Data`: nada.

!!! example "Ejemplo"
    ```json
    {
      "PartId": 7766
    }
    ```

### Reglas de las líneas de gasto

Al añadir o modificar una línea, la API aplica las mismas reglas que el formulario de líneas de gasto de Sebastian HR. Dependen del tipo de gasto (`ExpensesTypeId`) y de cómo los tenga configurados cada empresa ([Catálogos de gastos](#catalogos-de-gastos)):

- **Lo que no envías lo propone el tipo de gasto**: la descripción (`Descrip`), la forma de pago (`DefaultPaymentTypeId` del tipo) y el precio por unidad (`UnitAmount` del tipo). En los tipos con unidades, si no envías `TotalAmount`, se calcula como `Units` × `UnitAmount`.
- **Lo que el tipo fija no admite otro valor.** Puedes no enviarlo o enviar el mismo valor; si envías otro, la llamada falla.
- **Lo que el tipo no usa no admite valor.** Un `0` o un texto vacío se ignoran; cualquier otro valor hace fallar la llamada.
- **Lo que el tipo hace obligatorio tiene que llegar.**
- Al final, la línea tiene que tener descripción, forma de pago e importe, enviados o propuestos por el tipo.

Así se comportan los tipos de gasto de la configuración estándar:

| Tipo de gasto | `Units` | `UnitAmount` | `TotalAmount` | `PaymentType` |
| --- | --- | --- | --- | --- |
| Kilómetros (coche propio), `2` | Obligatorio | Fijo: el del tipo | Fijo: `Units` × `UnitAmount` | Fija: la del tipo |
| Kilómetros (coche de empresa), `9`, y pernocta, `6` | Opcional | Opcional. Si no se envía, el del tipo | Si no se envía y hay `Units`, `Units` × `UnitAmount`. Sin `Units`, obligatorio | Fija: la del tipo |
| Resto (comida, peaje, aparcamiento, alojamiento...) | No admite | No admite | Obligatorio | Si no se envía, la del tipo. Obligatoria si el tipo no propone ninguna |

Si algo no cumple las reglas, la llamada falla y el mensaje de error, en el idioma del usuario, da todos los motivos juntos. Por ejemplo:

```text
UnitAmount no se puede cambiar cuando ExpensesTypeId es 2: siempre es 0.25. Units es obligatorio cuando ExpensesTypeId es 2.
```

!!! tip "Recomendación"
    Envía solo lo que sabes y deja que el tipo de gasto proponga el resto. En un kilometraje con coche propio basta con los kilómetros (`Units`).

### Añadir una línea de gasto

```text
POST {url}/webapi/exec/API_ExpenseLineInsert/emp_Parts_Expenses/0
```

Añade una línea a un gasto sin tramitar. La línea se crea también sin tramitar y sigue las [Reglas de las líneas de gasto](#reglas-de-las-lineas-de-gasto).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `PartId` | Sí | Gasto al que se añade la línea (`PartId` que devuelve [Crear la cabecera de un gasto](#crear-la-cabecera-de-un-gasto) o de [Listar gastos](#listar-gastos)). |
| `ExpensesTypeId` | Sí | Tipo de gasto (`ExpensesTypeId` de `API_Aux_ExpensesTypes`). |
| `NumPeople` | Sí | Número de personas del gasto (por ejemplo, en una comida). Mayor que `0`. |
| `Descrip` | No | Descripción. Si no se envía, la del tipo de gasto. |
| `PaymentType` | Según el tipo | Forma de pago (`PaymentTypeId` de `API_Aux_PaymentTypes`). Si no se envía, la que propone el tipo; algunos tipos la fijan. Obligatoria si el tipo no propone ninguna. |
| `Units` | Según el tipo | Unidades (kilómetros, noches...). Solo en los tipos que usan unidades; obligatorio en los que lo piden, como el kilometraje con coche propio. |
| `UnitAmount` | No | Precio por unidad. Solo en los tipos que usan unidades. Si no se envía, el del tipo; algunos tipos lo fijan. |
| `TotalAmount` | Según el tipo | Importe total. Obligatorio salvo en los tipos que lo calculan con `Units` × `UnitAmount`. |
| `Factura` | No | `true` = el gasto tiene factura. Por defecto, `false`. |
| `DocumentNumber` | No | Número del ticket o de la factura. |
| `ExternalId` | No | Id de la línea en tu sistema (número entero), para relacionarlas. |

**Devuelve** en `Data`: `LineId`, el id de la línea creada. `SuccessMessage` también lo lleva (`Línea de gasto 14320 añadida.`).

!!! example "Ejemplo"
    Kilometraje con coche propio. La descripción, el precio por kilómetro, el importe y la forma de pago los pone el tipo de gasto:

    ```json
    {
      "PartId": 7766,
      "ExpensesTypeId": 2,
      "NumPeople": 1,
      "Units": 80
    }
    ```

    Comida con factura para dos personas:

    ```json
    {
      "PartId": 7766,
      "ExpensesTypeId": 1,
      "Descrip": "Comida con cliente",
      "NumPeople": 2,
      "TotalAmount": 45.50,
      "PaymentType": 1,
      "Factura": true,
      "DocumentNumber": "F-2026-00456"
    }
    ```

### Modificar una línea de gasto

```text
POST {url}/webapi/exec/API_ExpenseLineUpdate/emp_Parts_Expenses/0
```

Modifica una línea de gasto. Solo cambia los campos que envías; los que no envías, o envías como `null`, se quedan como están. No cambia el gasto al que pertenece la línea ni su estado.

La línea y su gasto tienen que estar sin tramitar, y con la configuración estándar solo puede modificarla el propio empleado (ver [Gastos](#gastos)).

Sigue las [Reglas de las líneas de gasto](#reglas-de-las-lineas-de-gasto) sobre la línea ya modificada: si cambias el tipo de gasto o las unidades, se recalcula lo que depende de ellos y no has enviado (por ejemplo, el importe de un kilometraje al cambiar los kilómetros). Lo que el tipo fija sigue sin admitir otro valor.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `LineId` | Sí | Línea que se modifica (`LineId` de [Listar líneas de gasto](#listar-lineas-de-gasto)). |
| `ExpensesTypeId` | No | Tipo de gasto (`ExpensesTypeId` de `API_Aux_ExpensesTypes`). |
| `Descrip` | No | Descripción. |
| `NumPeople` | No | Número de personas. |
| `PaymentType` | No | Forma de pago (`PaymentTypeId` de `API_Aux_PaymentTypes`). |
| `Units`, `UnitAmount`, `TotalAmount` | No | Unidades, precio por unidad e importe total. |
| `Factura` | No | `true` = el gasto tiene factura. |
| `DocumentNumber` | No | Número del ticket o de la factura. |
| `ExternalId` | No | Id de la línea en tu sistema. |

**Devuelve** en `Data`: nada.

!!! tip "Recomendación"
    Si cambias el tipo de gasto, envía también la forma de pago y los importes que correspondan al tipo nuevo.

!!! example "Ejemplo"
    Cambiar los kilómetros de un kilometraje con coche propio (el importe se recalcula solo):

    ```json
    {
      "LineId": 14320,
      "Units": 120
    }
    ```

### Eliminar una línea de gasto

```text
POST {url}/webapi/exec/API_ExpenseLineDelete/emp_Parts_Expenses/0
```

Elimina una línea de gasto y sus justificantes. El gasto se mantiene aunque se quede sin líneas.

La línea y su gasto tienen que estar sin tramitar, y con la configuración estándar solo puede eliminarla el propio empleado (ver [Gastos](#gastos)).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `LineId` | Sí | Línea que se elimina (`LineId` de [Listar líneas de gasto](#listar-lineas-de-gasto)). |

**Devuelve** en `Data`: nada.

!!! example "Ejemplo"
    ```json
    {
      "LineId": 14320
    }
    ```

### Adjuntar un justificante a una línea de gasto

```text
POST {url}/webapi/exec/API_ExpenseReceiptUpload/emp_Parts_Expenses/0
```

Adjunta un justificante (la foto del ticket o la factura) a una línea de gasto. El fichero va en base64 dentro de la llamada.

Basta con poder ver el gasto: funciona aunque ya esté tramitado. Si el usuario no ve el gasto de la línea, la llamada falla como si la línea no existiera.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `LineId` | Sí | Línea a la que se adjunta (`LineId` de [Listar líneas de gasto](#listar-lineas-de-gasto)). |
| `FileName` | Sí | Nombre del fichero con su extensión, por ejemplo `ticket.jpg`. |
| `FileBase64` | Sí | Contenido del fichero en base64, puro o como data URL (`data:image/jpeg;base64,...`). |

**Devuelve** en `Data`: `DocGuid` (id del justificante) y `Name`. `SuccessMessage` lleva el `DocGuid` (`Justificante 3f2504e0-4f89-11d3-9a0c-0305e82c3301 adjuntado.`).

!!! example "Ejemplo"
    Base64 recortado:

    ```json
    {
      "LineId": 14320,
      "FileName": "ticket-comida.jpg",
      "FileBase64": "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8U..."
    }
    ```

### Crear un enlace para subir un justificante de gasto

```text
POST {url}/webapi/exec/API_ExpenseReceiptUploadLink/emp_Parts_Expenses/0
```

Crea un enlace de un solo uso para subir el justificante de una línea de gasto sin pasar el fichero por la llamada. Cómo se envía el fichero a ese enlace, cuánto dura y qué responde: [Subir documentos con un enlace de un solo uso](#subir-documentos-con-un-enlace-de-un-solo-uso). El documento queda adjunto a la línea, igual que con [Adjuntar un justificante a una línea de gasto](#adjuntar-un-justificante-a-una-linea-de-gasto).

Mismas reglas que al adjuntar: basta con poder ver el gasto, aunque esté tramitado. Además, el rol del usuario tiene que poder adjuntar documentos.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `LineId` | Sí | Línea a la que se adjuntará el justificante (`LineId` de [Listar líneas de gasto](#listar-lineas-de-gasto) o el que devuelve [Añadir una línea de gasto](#anadir-una-linea-de-gasto)). |

**Devuelve** en `Data`: `Url` (el enlace) y `ExpiresAt` (cuándo caduca). `SuccessMessage` también lleva el enlace.

!!! example "Ejemplo"
    ```json
    {
      "LineId": 14320
    }
    ```

### Descargar un justificante de gasto

```text
POST {url}/webapi/exec/API_ExpenseReceiptDownload/emp_Parts_Expenses/0
```

Devuelve en base64 el contenido de un justificante de una línea de gasto, en su última versión. Es una lectura, pero va como proceso porque devuelve el fichero.

Basta con poder ver el gasto. Si el justificante no está adjunto a esa línea, la llamada falla.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `LineId` | Sí | Línea del justificante (`LineId` de [Listar líneas de gasto](#listar-lineas-de-gasto)). |
| `DocGuid` | Sí | Justificante (`DocGuid` de [Listar justificantes de una línea de gasto](#listar-justificantes-de-una-linea-de-gasto) o el que devuelve [Adjuntar un justificante a una línea de gasto](#adjuntar-un-justificante-a-una-linea-de-gasto)). |

**Devuelve** en `Data`: `DocGuid`, `Name`, `FileName`, `ContentType`, `Revision` y `FileBase64` (el contenido).

!!! example "Ejemplo"
    ```json
    {
      "LineId": 14320,
      "DocGuid": "3f2504e0-4f89-11d3-9a0c-0305e82c3301"
    }
    ```

### Eliminar un justificante de gasto

```text
POST {url}/webapi/exec/API_ExpenseReceiptDelete/emp_Parts_Expenses/0
```

Quita un justificante de una línea de gasto. Si el documento no está adjunto a nada más, se borra también el fichero.

Funciona aunque el gasto esté tramitado, pero **solo lo puede usar el empleado dueño del gasto**: un responsable o RRHH que ve el gasto de otro empleado no puede eliminar sus justificantes. Además, el rol del usuario tiene que tener permiso para borrar documentos; si no lo tiene, la llamada falla con ese motivo.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `LineId` | Sí | Línea del justificante (`LineId` de [Listar líneas de gasto](#listar-lineas-de-gasto)). |
| `DocGuid` | Sí | Justificante que se elimina (`DocGuid` de [Listar justificantes de una línea de gasto](#listar-justificantes-de-una-linea-de-gasto)). |

**Devuelve** en `Data`: nada.

!!! example "Ejemplo"
    ```json
    {
      "LineId": 14320,
      "DocGuid": "3f2504e0-4f89-11d3-9a0c-0305e82c3301"
    }
    ```

### Listar gastos

```text
GET {url}/webapi/list/emp_Part_Expenses/API_ExpenseList
```

Lista las cabeceras de los gastos con el empleado, el estado, el importe total de sus líneas y cuántas tiene. Un empleado ve sus gastos; un responsable, RRHH o un administrador, también los de los empleados que puede ver.

| Caso | Filtro |
| --- | --- |
| Gastos de un empleado | `Part_Expenses.EmployeeId=2` |
| Gastos sin tramitar | `Part_Expenses.StatusId=0` |
| Gastos de un mes | `Part_Expenses.Date>='20260901' AND Part_Expenses.Date<'20261001'` |

**Devuelve**, del más reciente al más antiguo (`Date DESC`): `PartId`, `EmployeeId`/`EmployeeFullName`, `Date`, `StartTime`, `EndTime`, `Client`, `IdClient`, `StatusId`/`StatusDescrip` (`-1` = Cancelado, `0` = Generado, `1` = Transferido, `2` = Confirmado, `3` = Pagado), `Billable`, `Comment`, `TotalAmount` (suma de sus líneas), `LinesCount` (número de líneas).

### Listar líneas de gasto

```text
GET {url}/webapi/list/emp_Part_Expenses/API_ExpenseLineList
```

Lista las líneas de gasto con su tipo, importes, forma de pago y estado, y los datos básicos de su gasto. Ve las líneas de los mismos gastos que [Listar gastos](#listar-gastos).

`PartId` y `StatusId` existen en el gasto y en la línea: cualifícalos siempre. El gasto es `Part_Expenses` y la línea, `L`.

| Caso | Filtro |
| --- | --- |
| Líneas de un gasto | `Part_Expenses.PartId=7766` |
| Líneas sin tramitar de un empleado | `Part_Expenses.EmployeeId=2 AND L.StatusId=0` |
| Líneas de un tipo de gasto | `L.ExpensesTypeId=2` |

**Devuelve**, ordenado por `LineId`: `LineId`, `PartId`, `EmployeeId`, `Date`, `Client`, `PartStatusId` (estado del gasto), `ExpensesTypeId`/`ExpensesTypeDescrip`, `Descrip`, `DocumentNumber`, `NumPeople`, `Units`, `UnitAmount`, `TotalAmount`, `PaymentType`/`PaymentTypeDescrip`, `Factura`, `StatusId`/`StatusDescrip` (estado de la línea), `ExternalId`.

### Listar justificantes de una línea de gasto

```text
GET {url}/webapi/list/Document_Object/API_ExpenseReceiptList
```

Lista los justificantes adjuntos a una línea de gasto, sin su contenido: el fichero se pide uno a uno con [Descargar un justificante de gasto](#descargar-un-justificante-de-gasto). Solo devuelve los de las líneas de gastos que el usuario puede ver.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `LineId` | Línea de gasto (`LineId` de [Listar líneas de gasto](#listar-lineas-de-gasto)). Obligatorio. |

```http
GET {url}/webapi/list/Document_Object/API_ExpenseReceiptList?defaults={"LineId":14320}&page=0&pageSize=50
```

Filtro de ejemplo, solo las fotos en JPG: `filter=DV.Origin='JPG'`.

**Devuelve**, del más reciente al más antiguo: `DocGuid`, `LineId`, `Name`, `Description`, `CategoryId`/`CategoryDescrip`, `CreationDate`, `Revision` (última versión), `FileType` (`JPG`, `PDF`...), `Extension`, `StorageType`, `InProgress`.

### Catálogos de gastos

Valores válidos para los parámetros de los procesos de gastos:

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Expenses_Type/API_Aux_ExpensesTypes` | `ExpensesTypeId` | `ExpensesTypeId`, `Descrip`, `UnitAmount` (precio por unidad que propone el tipo), `CodExpenses`, `DefaultPaymentTypeId` (forma de pago que propone el tipo) |
| `emp_Payment_Type/API_Aux_PaymentTypes` | `PaymentType` | `PaymentTypeId`, `Descrip`, `Payroll` (Sebastian HR la ofrece en las líneas de gasto), `Payroll_Advance` (la ofrece en los anticipos de nómina) |
| `emp_Part_Expenses/API_Aux_Clients` | `IdClient` y `Client` en la cabecera del gasto | `IdClient`, `Client`, ordenados por nombre |

`API_Aux_Clients` lee los clientes de Ahora ERP: solo funciona con la integración con el ERP activa. Sin ella, `Client` es un texto libre. Lleva un parámetro de `defaults` obligatorio:

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `Search` | Texto que se busca dentro del nombre del cliente, sin distinguir mayúsculas ni tildes ("perez" encuentra "Pérez"). Los caracteres `%`, `_`, `[` y `'` se buscan tal cual. Vacío (`""`) devuelve todos los clientes. |

```http
GET {url}/webapi/list/emp_Part_Expenses/API_Aux_Clients?defaults={"Search":"levante"}&page=0&pageSize=100
```

!!! tip "Recomendación"
    El catálogo de clientes del ERP puede ser muy grande: busca por una parte del nombre y pagina, en vez de descargarlo entero.

## Reservas

Las reservas son de los recursos de la empresa: salas, coches, portátiles, proyectores... Cada reserva es de un recurso, un día y una franja horaria o el día completo. Un **bloqueo** es una reserva especial (`Type = -1`) que impide reservar el recurso en esa franja, por ejemplo por mantenimiento.

Una reserva o un bloqueo se rechaza si se solapa con otra reserva o bloqueo activo del mismo recurso ese día:

- Dos franjas solo se solapan si se pisan: una que acaba a las 12:00 y otra que empieza a las 12:00 no chocan.
- Una reserva de día completo choca con cualquier otra del mismo recurso ese día.

!!! warning "Importante"
    `InitDate` y `EndDate` son **horas** (`HH:mm`), no fechas. El día va en `ReserveDate` (`yyyy-MM-dd`). Cada llamada crea una reserva de un solo día: para reservar varios días, haz una llamada por día.

### Crear una reserva

```text
POST {url}/webapi/exec/API_ReserveInsert/emp_Reserves/0
```

Reserva un recurso para un empleado un día, en una franja horaria o el día completo. Falla si se solapa con otra reserva o bloqueo activo del recurso (ver [Reservas](#reservas)).

Un empleado reserva para sí mismo; un responsable, RRHH o un administrador, también para los empleados que puede ver (ver [Seguridad](#seguridad)).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `EmployeeId` | Sí | Empleado que hace la reserva (`EmployeeId` de `API_EmployeeList`). |
| `ResourceId` | Sí | Recurso que se reserva (`ResourceId` de `API_Aux_Resources`). |
| `ReserveDate` | Sí | Día de la reserva (`yyyy-MM-dd`). |
| `AllDay` | Sí | `true` = todo el día (`InitDate` y `EndDate` se ignoran); `false` = una franja horaria. |
| `InitDate`, `EndDate` | Si `AllDay = false` | Hora de inicio y de fin (`HH:mm`). |
| `Type` | No | Tipo de reserva (`TypeId` de `API_Aux_ReserveTypes`). No admite `-1`, que es el de los bloqueos: para bloquear usa [Bloquear un recurso](#bloquear-un-recurso). |

**Devuelve** en `Data`: `ReserveId`, el id de la reserva creada. `SuccessMessage` también lo lleva (`Reserva 5120 creada.`).

!!! example "Ejemplo"
    Una sala de 10:00 a 11:00:

    ```json
    {
      "EmployeeId": 2,
      "ResourceId": 5,
      "ReserveDate": "2026-09-10",
      "AllDay": false,
      "InitDate": "10:00",
      "EndDate": "11:00",
      "Type": 1
    }
    ```

    Un coche todo el día:

    ```json
    {
      "EmployeeId": 2,
      "ResourceId": 2,
      "ReserveDate": "2026-09-11",
      "AllDay": true
    }
    ```

### Cancelar una reserva

```text
POST {url}/webapi/exec/API_ReserveCancel/emp_Reserves/0
```

Cancela una reserva o un bloqueo, siempre que no haya empezado: una reserva por horas, hasta su hora de inicio; una de día completo, hasta que empieza ese día. La reserva no se borra: pasa a estado cancelada (`StatusId = 1`) y deja libre el recurso.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `ReserveId` | Sí | Reserva o bloqueo que se cancela (`ReserveId` de [Listar reservas y bloqueos](#listar-reservas-y-bloqueos)). |

**Devuelve** en `Data`: nada. Si la cancela, `SuccessMessage` lo confirma (`Su reserva ha sido cancelada.`).

!!! warning "Importante"
    Si la reserva ya ha empezado, no se cancela, pero la llamada no falla: responde `Success = true` con el aviso en `WarningMessage` (`No se puede cancelar. La reserva ya ha comenzado.`). Comprueba siempre `WarningMessage`.

!!! note "Quién puede usarlo"
    Un empleado solo puede cancelar las reservas que ha creado él, no las que otra persona ha hecho en su nombre. Un responsable, RRHH o un administrador puede cancelar también las de los empleados que ve. Los bloqueos no tienen empleado: los cancela quien tenga permiso para modificar las reservas de otros (con la configuración estándar, responsables, RRHH y administradores).

!!! example "Ejemplo"
    ```json
    {
      "ReserveId": 5120
    }
    ```

### Bloquear un recurso

```text
POST {url}/webapi/exec/API_ResourceBlock/emp_Reserves/0
```

Bloquea un recurso un día, en una franja horaria o el día completo, para que nadie pueda reservarlo. El bloqueo se guarda como una reserva de tipo `-1` y no necesita empleado.

Solo lo pueden usar RRHH y los administradores. Si se indica un empleado, tiene que ser uno que el usuario puede ver.

Igual que una reserva, falla si se solapa con otra reserva o bloqueo activo del recurso: para bloquear una franja ya reservada, cancela antes esas reservas con [Cancelar una reserva](#cancelar-una-reserva).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `ResourceId` | Sí | Recurso que se bloquea (`ResourceId` de `API_Aux_Resources`). |
| `ReserveDate` | Sí | Día del bloqueo (`yyyy-MM-dd`). |
| `AllDay` | Sí | `true` = todo el día (`InitDate` y `EndDate` se ignoran); `false` = una franja horaria. |
| `InitDate`, `EndDate` | Si `AllDay = false` | Hora de inicio y de fin (`HH:mm`). |
| `BlockReasonId` | No | Motivo del bloqueo (`BlockReasonId` de `API_Aux_BlockReasons`). |
| `EmployeeId` | No | Empleado que hace el bloqueo, si aplica (`EmployeeId` de `API_EmployeeList`). |

**Devuelve** en `Data`: `ReserveId`, el id del bloqueo creado. `SuccessMessage` también lo lleva (`Recurso bloqueado (reserva 5121).`).

!!! example "Ejemplo"
    ```json
    {
      "ResourceId": 5,
      "ReserveDate": "2026-09-15",
      "AllDay": true,
      "BlockReasonId": 1
    }
    ```

### Listar reservas y bloqueos

```text
GET {url}/webapi/list/emp_Reserve/API_ReserveList
```

Lista las reservas y los bloqueos de recursos, con el empleado, el recurso, el tipo y el estado. Las reservas son compartidas, como en Sebastian HR: cualquier usuario ve todas, para saber qué recursos están ocupados.

| Caso | Filtro |
| --- | --- |
| Todas las reservas | Sin filtro. |
| Reservas entre dos fechas | `Reserves.ReserveDate>='20260901' AND Reserves.ReserveDate<='20260930'` |
| Reservas activas de un recurso un día | `Reserves.ResourceId=5 AND Reserves.ReserveDate='20260910' AND Reserves.StatusId=0` |
| Recursos bloqueados entre dos fechas | `Reserves.Type=-1 AND Reserves.ReserveDate>='20260901' AND Reserves.ReserveDate<='20260930'` |
| Mis reservas de esta semana | `Reserves.EmployeeId=7 AND Reserves.ReserveDate>='20260831' AND Reserves.ReserveDate<='20260906'` |

No tiene un orden por defecto: usa `orderBy` si lo necesitas (por ejemplo, `orderBy=ReserveDate, InitDate`).

**Devuelve**: `ReserveId`, `EmployeeId`/`EmployeeFullName` (vacío en los bloqueos sin empleado), `ResourceId`/`ResourceDescrip`, `ReserveDate`, `EndReserveDate`, `InitDate`, `EndDate`, `AllDay`, `IgnoreSaturdays`, `IgnoreSundays`, `Type`/`TypeDescrip` (`-1` en los bloqueos), `StatusId`/`StatusDescrip` (`0` = activa, `1` = cancelada), `BlockReasonId`/`BlockReasonDescrip` (solo en los bloqueos), `Inserted`, `LastUpdate`.

### Catálogos de reservas

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Resource/API_Aux_Resources` | `ResourceId` en [Crear una reserva](#crear-una-reserva) y [Bloquear un recurso](#bloquear-un-recurso) (solo recursos activos) | `ResourceId`, `Descrip`, `ClassificationResourceId`/`ClassificationResourceDescrip` (sala, coche, portátil...), `Disabled` |
| `emp_Classification_Resource_Type/API_Aux_ReserveTypes` | `Type` en [Crear una reserva](#crear-una-reserva) (sin el tipo de bloqueo) | `TypeId`, `Type` (nombre), `Duration` (duración habitual en minutos), `ClassificationResourceId`/`ClassificationResourceDescrip` |
| `Reserves_Block_Reason/API_Aux_BlockReasons` | `BlockReasonId` en [Bloquear un recurso](#bloquear-un-recurso) | `BlockReasonId`, `Descrip` |

Cada tipo de reserva pertenece a una clasificación de recurso: usa un tipo de la misma clasificación que el recurso que reservas. `Duration` es orientativa: la API no la aplica, la franja la marcan `InitDate` y `EndDate`.

## Noticias

Las noticias del portal del empleado. Cada noticia es de una categoría, tiene una fecha de publicación y una de fin, y está en borrador (solo la ve quien la creó) o es definitiva (publicada). Una noticia de lectura obligatoria avisa a todos los usuarios.

### Crear una noticia

```text
POST {url}/webapi/exec/API_NewsInsert/emp_News_Articles/0
```

Crea una noticia, en borrador o ya publicada. La imagen se puede enviar en la misma llamada.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Title` | Sí | Título (hasta 500 caracteres). |
| `CategoryId` | Sí | Categoría (catálogo `API_Aux_NewsCategories`). |
| `PubDate` | Sí | Día en que se publica (`yyyy-MM-dd`). |
| `EndDate` | Sí | Último día en que se publica (`yyyy-MM-dd`). |
| `Descrip` | No | Texto de la noticia. |
| `StatusId` | No | `0` = Borrador, `1` = Definitiva (catálogo `API_Aux_NewsStatuses`). Por defecto, `0`. |
| `TypeId` | No | `0` = Normal, `1` = Lectura obligatoria (catálogo `API_Aux_NewsTypes`). Por defecto, `0`. |
| `OnTop` | No | `true` = noticia destacada, fijada arriba del listado. Por defecto, `false`. |
| `ImageFileName` | Con `ImageBase64` | Nombre del fichero de la imagen, con extensión de imagen (`.jpg`, `.jpeg`, `.png`, `.webp`...). |
| `ImageBase64` | Con `ImageFileName` | Imagen en base64, pura o como data URL (`data:image/png;base64,...`). |
| `Image` | No | Ruta de una imagen que ya está en el servidor. No se puede enviar junto con `ImageBase64`. |

- **Imagen**: `ImageFileName` e `ImageBase64` van juntos. La imagen se guarda donde la guarda la aplicación web al subirla, sin sobrescribir otra con el mismo nombre (le añade `_1`, `_2`...), y la noticia queda con su ruta en `Image`. Solo se admiten imágenes. Si la noticia no se puede crear, la imagen se borra.
- **Lectura obligatoria** (`TypeId = 1`): crea un aviso para todos los usuarios, también en la aplicación móvil de Sebastian HR, desde la fecha de publicación hasta la de fin. Cada empleado cierra el suyo al leer la noticia (ver [Marcar una noticia como leída](#marcar-una-noticia-como-leida)).

!!! note "Quién puede usarlo"
    Cualquier usuario cuyo rol tenga permiso para crear noticias, como en la aplicación web.

**Devuelve** en `Data`: `NewsId`, el id de la noticia creada. `SuccessMessage` también lo lleva (`News 12 created.`, en el idioma del usuario).

!!! example "Ejemplo"
    ```json
    {
      "Title": "Nueva política de teletrabajo",
      "Descrip": "A partir del 1 de febrero el teletrabajo se amplía a 3 días semanales.",
      "CategoryId": 1,
      "PubDate": "2027-01-07",
      "EndDate": "2027-02-28",
      "StatusId": 1,
      "TypeId": 0,
      "OnTop": true,
      "ImageFileName": "teletrabajo.png",
      "ImageBase64": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6kgAAAABJRU5ErkJggg=="
    }
    ```

### Modificar una noticia

```text
POST {url}/webapi/exec/API_NewsUpdate/emp_News_Articles/0
```

Modifica una noticia existente. Solo cambian los campos que se envían: los que no se envían o van a `null` se quedan como están. Para publicar un borrador, envía `StatusId = 1`.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `NewsId` | Sí | Noticia que se modifica (`NewsId` de [Listar noticias](#listar-noticias)). |
| `Title`, `Descrip`, `CategoryId`, `PubDate`, `EndDate`, `StatusId`, `TypeId`, `OnTop` | No | Los mismos campos que en [Crear una noticia](#crear-una-noticia). |
| `Image` | No | Ruta de una imagen que ya está en el servidor. Este proceso no recibe la imagen en base64. |

!!! note "Quién puede usarlo"
    Solo el usuario que creó la noticia, como en la aplicación web.

**Devuelve** solo el resultado: `Data` va vacío.

!!! example "Ejemplo"
    ```json
    {
      "NewsId": 12,
      "StatusId": 1,
      "EndDate": "2027-03-15"
    }
    ```

### Crear una categoría de noticias

```text
POST {url}/webapi/exec/API_NewsCategoryInsert/emp_News_Articles/0
```

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Descrip` | Sí | Nombre de la categoría. |

!!! note "Quién puede usarlo"
    Reservado a RRHH.

**Devuelve** en `Data`: `CategoryId`, el id de la categoría creada. `SuccessMessage` también lo lleva (`News category 4 created.`).

!!! example "Ejemplo"
    ```json
    {
      "Descrip": "Eventos internos"
    }
    ```

### Reaccionar a una noticia

```text
POST {url}/webapi/exec/API_NewsReact/emp_News_Articles/0
```

Pone o quita el "me gusta" o el "no me gusta" del empleado en una noticia. Una reacción nueva sustituye a la anterior. Reaccionar no cuenta como lectura: para eso está [Marcar una noticia como leída](#marcar-una-noticia-como-leida).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `EmployeeId` | Sí | Empleado del usuario que llama: nadie reacciona en nombre de otro. |
| `NewsId` | Sí | Noticia. |
| `Reaction` | Sí | `1` = Me gusta, `2` = No me gusta, `3` = Quitar la reacción. |

**Devuelve** solo el resultado: `Data` va vacío.

!!! example "Ejemplo"
    ```json
    {
      "EmployeeId": 7,
      "NewsId": 12,
      "Reaction": 1
    }
    ```

### Marcar una noticia como leída

```text
POST {url}/webapi/exec/API_NewsMarkRead/emp_News_Articles/0
```

Marca una noticia como leída por el empleado del usuario que llama y, si es de lectura obligatoria, le cierra el aviso. Repetirlo no es un error y conserva la fecha de la primera lectura.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `NewsId` | Sí | Noticia. |

El empleado no se envía: es siempre el del usuario del token. Falla si el usuario no está vinculado a un empleado o si no puede ver la noticia (un borrador de otro usuario o una categoría a la que no tiene acceso).

**Devuelve** en `Data`: `NewsId`, `ReadDate` (fecha de la primera lectura) y `ReadersCount` (empleados que la han leído o han reaccionado a ella). Son los mismos valores que `ReadDate` y `ReadersCount` en [Listar noticias](#listar-noticias).

!!! example "Ejemplo"
    ```json
    {
      "NewsId": 12
    }
    ```

### Listar noticias

```text
GET {url}/webapi/list/emp_News_Article/API_NewsList
```

Lista las noticias con su categoría, estado, tipo y el resumen de reacciones y lecturas, y si el usuario que llama las ha leído. Sirve también para el detalle de una noticia: `filter=News_Articles.NewsId=12`.

Cada usuario ve las noticias definitivas de las categorías a las que tiene acceso y sus propios borradores (ver [Seguridad](#seguridad)). La consulta no filtra por fechas: devuelve también las noticias caducadas y las que aún no se han publicado.

| Caso | Filtro |
| --- | --- |
| Noticias vigentes hoy | `News_Articles.StatusId=1 AND News_Articles.PubDate<='20261215' AND News_Articles.EndDate>='20261215'` |
| Noticias de una categoría | `News_Articles.CategoryId=2` |
| Noticias de lectura obligatoria | `News_Articles.TypeId=1` |
| Noticias que no he leído | `MyRead.FirstReadDate IS NULL` |

**Devuelve**, sin un orden fijo (por ejemplo, `orderBy=News_Articles.PubDate DESC`): `NewsId`, `Title`, `Descrip`, `PubDate`, `EndDate`, `Image` (ruta de la imagen en el servidor, relativa a la raíz de la instalación: empieza por `~`), `OnTop`, `CategoryId`/`CategoryDescrip`, `StatusId`/`StatusDescrip` (0 = Borrador, 1 = Definitiva), `TypeId`/`TypeDescrip` (0 = Normal, 1 = Lectura obligatoria), `LikesCount`, `NoLikesCount`, `ReadersCount` (empleados que la han leído o han reaccionado a ella), `IsRead` y `ReadDate` (si el usuario que llama la ha leído y la fecha de su primera lectura; una reacción sola no cuenta), `Inserted`, `LastUpdate`.

### Reacciones a una noticia

```text
GET {url}/webapi/list/emp_News_Read/API_NewsReactionList
```

Lista los "me gusta" y "no me gusta" de los empleados en las noticias. Filtra por noticia: `filter=News_Reads.NewsId=12`. Quien ha leído la noticia sin reaccionar no aparece.

**Devuelve**, sin un orden fijo: `NewsId`, `EmployeeId`/`EmployeeFullName`, `ReactionId` (1 = Me gusta, 2 = No me gusta), `ReactionDescrip` (`Like` o `NoLike`), `Likes`, `NoLikes`, `ReadTimes`, `FirstReadDate`, `LastReadDate`.

### Catálogos de noticias

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_News_Category/API_Aux_NewsCategories` | `CategoryId` (solo las categorías a las que el usuario tiene acceso) | `CategoryId`, `Descrip` |
| `emp_News_State/API_Aux_NewsStatuses` | `StatusId` (0 = Borrador, 1 = Definitiva) | `StatusId`, `Descrip`, `CssClass` |
| `emp_News_Type/API_Aux_NewsTypes` | `TypeId` (0 = Normal, 1 = Lectura obligatoria) | `Type`, `Descrip`, `CssClass` |

## Cursos

Los cursos y eventos de formación se organizan en categorías y, dentro de cada categoría, en carpetas. Un curso tiene un profesor (un empleado), fechas, plazas y, opcionalmente, una fecha límite de inscripción y un certificado que obtienen los asistentes aprobados. Los empleados se apuntan a los cursos y, al terminar, pueden valorarlos.

### Crear un curso

```text
POST {url}/webapi/exec/API_CourseInsert/emp_Courses/0
```

Crea un curso o evento de formación, con su imagen si la envías. El curso nuevo sale ya en [Listar cursos](#listar-cursos) y [Detalle de un curso](#detalle-de-un-curso).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Title` | Sí | Título del curso. |
| `Descrip` | Sí | Descripción corta, en HTML o texto, de 255 caracteres como máximo. |
| `CategoryId` | Sí | Categoría (catálogo `API_Aux_CourseCategories`). |
| `FolderId` | Sí | Carpeta (catálogo `API_Aux_CourseFolders`). Tiene que ser de la categoría `CategoryId`. |
| `TaughtBy` | Sí | Empleado que imparte el curso (`EmployeeId` de `API_EmployeeList`). |
| `StartDate` | Sí | Fecha de inicio (`yyyy-MM-dd`). |
| `EndDate` | Sí | Fecha de fin (`yyyy-MM-dd`). No puede ser anterior a `StartDate`. |
| `TypeId` | No | `0` = Sin definir, `1` = Evento, `2` = Curso (catálogo `API_Aux_CourseTypes`). Por defecto, `0`. |
| `StatusId` | No | `-1` = Cancelado, `0` = Activo, `1` = Cerrado (catálogo `API_Aux_CourseStatuses`). Por defecto, `0`. |
| `CourseContent` | No | Contenido o programa del curso, en HTML o texto. |
| `Address` | No | Dirección donde se imparte. |
| `Link` | No | Enlace del curso (curso en línea, inscripción externa...). |
| `MaxAttendees` | No | Número máximo de asistentes. Vacío = sin límite. |
| `RegistrationDeadline` | No | Fecha límite de inscripción (`yyyy-MM-dd`). Las inscripciones se cierran al empezar ese día. |
| `CertificateId` | No | Certificado que obtienen los asistentes aprobados (catálogo `API_Aux_Certificates`). Vacío = sin certificado. |
| `Price` | No | Precio. |
| `CostType` | No | Tipo de coste, en texto libre (100 caracteres como máximo). |
| `ImageFileName` | Si se envía `ImageBase64` | Nombre del fichero de la imagen, con extensión de imagen (`.png`, `.jpg`, `.jpeg`, `.webp`...). |
| `ImageBase64` | Si se envía `ImageFileName` | Imagen en base64, pura o como data URL (`data:image/png;base64,...`). |

La imagen se guarda tal cual llega (sin la compresión que aplica la web) y nunca sustituye a otra con el mismo nombre: si ya existe, se añade un sufijo (`prl_1.png`). Si el curso no se llega a crear, la imagen se borra.

**Devuelve** en `Data`: `CourseId`. El `SuccessMessage` lleva el id del curso creado (`Curso 57 creado.`, en el idioma del usuario).

!!! note "Quién puede usarlo"
    Quien pueda crear cursos en Sebastian HR, con los mismos permisos que en la web.

!!! example "Ejemplo"
    ```json
    {
      "Title": "Prevención de riesgos laborales",
      "Descrip": "<p>Curso básico de <b>PRL</b> para todo el personal</p>",
      "CategoryId": 1,
      "FolderId": 1,
      "TaughtBy": 2,
      "TypeId": 2,
      "StatusId": 0,
      "StartDate": "2027-02-10",
      "EndDate": "2027-02-12",
      "RegistrationDeadline": "2027-02-01",
      "MaxAttendees": 20,
      "Address": "Sala de formación, planta 1",
      "CourseContent": "<ul><li>Riesgos generales</li><li>Primeros auxilios</li></ul>",
      "Price": 150.50,
      "CostType": "Bonificado",
      "ImageFileName": "prl.png",
      "ImageBase64": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6kgAAAABJRU5ErkJggg=="
    }
    ```

### Crear una carpeta de cursos

```text
POST {url}/webapi/exec/API_CourseFolderInsert/emp_Courses/0
```

Crea una carpeta de cursos dentro de una categoría. La carpeta nueva sale en el catálogo `API_Aux_CourseFolders`.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `CategoryId` | Sí | Categoría en la que se crea la carpeta (catálogo `API_Aux_CourseCategories`). |
| `Descrip` | Sí | Nombre de la carpeta, de 500 caracteres como máximo. |

**Devuelve** en `Data`: `FolderId`. El `SuccessMessage` lleva el id de la carpeta creada (`Carpeta de cursos 12 creada.`).

!!! note "Quién puede usarlo"
    Solo RRHH y los administradores. Ver [Seguridad](#seguridad).

!!! example "Ejemplo"
    ```json
    {
      "CategoryId": 1,
      "Descrip": "Prevención de riesgos"
    }
    ```

### Apuntar a un empleado a un curso

```text
POST {url}/webapi/exec/API_CourseSubscribe/emp_Courses/0
```

Inscribe a un empleado en un curso. Falla si el curso está completo, si ya ha llegado su fecha límite de inscripción o si el empleado ya estaba apuntado.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `CourseId` | Sí | Curso (`CourseId` de [Listar cursos](#listar-cursos)). |
| `EmployeeId` | Sí | Empleado que se apunta. |
| `Confirmed` | No | `true` = la inscripción queda ya confirmada. Por defecto, `false`. |

**Devuelve** solo el resultado: `Data` va vacío.

!!! note "Quién puede usarlo"
    Un empleado solo puede apuntarse a sí mismo. Un responsable, RRHH o un administrador puede apuntar también a los empleados de su ámbito de visibilidad. Ver [Seguridad](#seguridad).

!!! example "Ejemplo"
    ```json
    {
      "CourseId": 1,
      "EmployeeId": 2,
      "Confirmed": true
    }
    ```

### Desapuntar a un empleado de un curso

```text
POST {url}/webapi/exec/API_CourseUnsubscribe/emp_Courses/0
```

Quita la inscripción de un empleado en un curso. Si el empleado no estaba apuntado, no es un error.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `CourseId` | Sí | Curso. |
| `EmployeeId` | Sí | Empleado que se desapunta. |

**Devuelve** solo el resultado: `Data` va vacío.

!!! note "Quién puede usarlo"
    Las mismas reglas que en [Apuntar a un empleado a un curso](#apuntar-a-un-empleado-a-un-curso).

!!! example "Ejemplo"
    ```json
    {
      "CourseId": 1,
      "EmployeeId": 2
    }
    ```

### Descargar un documento de un curso

```text
POST {url}/webapi/exec/API_CourseDocumentDownload/emp_Courses/0
```

Devuelve en base64 la última revisión de un documento adjunto a un curso. Los documentos del curso y sus `DocGuid` salen de [Listar documentos de un curso](#listar-documentos-de-un-curso).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `CourseId` | Sí | Curso. |
| `DocGuid` | Sí | GUID del documento. Tiene que estar adjunto a ese curso; si es de otro, responde `Document not found for this course`. |

Solo se pueden descargar los documentos guardados como fichero en el servidor (`StorageType = DiskFile` en la lista).

**Devuelve** en `Data`: `DocGuid`, `Name`, `FileName`, `ContentType` (según la extensión; `application/octet-stream` si no se reconoce), `Revision` y `FileBase64` (el contenido del fichero).

!!! example "Ejemplo"
    ```json
    {
      "CourseId": 1,
      "DocGuid": "3E82282C-825B-4141-B303-E5B09CB11F78"
    }
    ```

### Listar cursos

```text
GET {url}/webapi/list/emp_Course/API_CourseList
```

Lista los cursos y eventos de formación con su categoría, carpeta, estado, tipo y profesor, y el resumen de inscritos y valoraciones. No tiene un orden por defecto: indícalo con `orderBy` si lo necesitas.

| Caso | Filtro |
| --- | --- |
| Todos los cursos | Sin filtro. |
| Un curso | `Courses.CourseId=5` |
| Cursos futuros | `Courses.StartDate>='20261215'` |
| Cursos activos | `Courses.Status=0` |
| Cursos en los que está inscrito un empleado | `EXISTS (SELECT 1 FROM Courses_Assistants WHERE Courses_Assistants.CourseId = Courses.CourseId AND Courses_Assistants.EmployeeId = 7)` |
| Cursos que imparte un empleado | `Courses.MainTeacher=7` |

**Devuelve**: `CourseId`, `Title`, `Descrip`, `StartDate`, `EndDateDate` (fecha de fin), `EndInscripcionDate` (fecha límite de inscripción), `MaxAtendants`, `AssistantsCount` (inscritos), `ConfirmedCount` (inscripciones confirmadas), `CategoryId`/`CategoryDescrip`, `FolderId`/`FolderDescrip`, `Status`/`StatusDescrip`, `Type`/`TypeDescrip`, `MainTeacher`/`MainTeacherFullName` (profesor), `Address`, `Link`, `CostType`, `Price`, `Image`, `AvgSatisfaction` (valoración media; `0` si no hay valoraciones), `EvaluationsCount`, `Inserted`, `LastUpdate`.

!!! note "Nota"
    `Image` es la ruta de la imagen dentro de la instalación (`~/custom/img/courses/prl.png`): cambia `~/` por la dirección base `{url}/` para descargarla.

### Detalle de un curso

```text
GET {url}/webapi/list/emp_Course/API_CourseDetail
```

Devuelve en una sola llamada los datos del curso, su programa, su calendario de sesiones y sus inscritos. Filtra siempre por curso: `filter=Courses.CourseId=3`.

**Devuelve**: `CourseId`, `Title`, `Descrip`, `CourseContent`, `StartDate`, `EndDateDate`, `EndInscripcionDate`, `MaxAtendants`, `CategoryId`/`CategoryDescrip`, `FolderId`/`FolderDescrip`, `Status`/`StatusDescrip`, `Type`/`TypeDescrip`, `MainTeacher`/`MainTeacherFullName`, `Address`, `Link`, `CostType`, `Price`, `Image`, `CertificateId`, `Inserted`, `LastUpdate` y tres columnas con JSON anidado, en texto que hay que interpretar (`null` si no hay ninguna fila):

| Columna | Contenido | Campos |
| --- | --- | --- |
| `ProgramJson` | Programa del curso, por fecha. | `RegId`, `Title`, `Descrip`, `Date`, `Teacher`/`TeacherFullName` |
| `TimeTableJson` | Calendario de sesiones, por hora de inicio. | `RegId`, `Start`, `End`, `Descrip` |
| `AssistantsJson` | Inscritos, por nombre. | `RegId`, `EmployeeId`/`EmployeeFullName`, `Confirmed`, `ConfirmedDate`, `Approved`, `Evaluated`, `Calification`, `Comments` |

!!! note "Qué inscritos se ven"
    `AssistantsJson` lista a todos los inscritos del curso, pero `Approved`, `Evaluated`, `Calification` y `Comments` solo se devuelven de los empleados que puede ver el usuario: un empleado, los suyos; un responsable o RRHH, los de su ámbito de visibilidad. En el resto de inscritos esos campos no aparecen.

### Valoraciones de un curso

```text
GET {url}/webapi/list/emp_Courses_Evaluation/API_CourseReactionList
```

Lista las valoraciones de satisfacción que dejan los asistentes a un curso, con su comentario. Filtra siempre por curso: `filter=Courses_Evaluations.CourseId=3`.

Solo salen las valoraciones de los empleados que puede ver el usuario: un empleado, la suya; un responsable o RRHH, las de los empleados de su ámbito de visibilidad. La media de [Listar cursos](#listar-cursos) (`AvgSatisfaction`) sí cuenta todas.

**Devuelve**: `EvaluationId`, `CourseId`, `EmployeeId`/`EmployeeFullName`, `Satisfaction` (puntuación), `Comment`, `Inserted`.

### Listar documentos de un curso

```text
GET {url}/webapi/list/Document_Object/API_CourseDocumentList?defaults={"CourseId":3}
```

Lista los documentos adjuntos a un curso con los datos de su última revisión, sin el contenido. Cada documento se descarga con [Descargar un documento de un curso](#descargar-un-documento-de-un-curso). Ordenado del más reciente al más antiguo (`CreationDate`).

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `CourseId` | Curso. Obligatorio (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)). |

Filtro de ejemplo, solo los PDF: `filter=DV.Origin='PDF'` (`DV` es la revisión del documento y `D`, el documento).

**Devuelve**: `DocGuid`, `CourseId`, `Name`, `Description`, `CategoryId`/`CategoryDescrip` (categoría del documento), `CreationDate`, `Revision`, `FileType` (`PDF`, `DOCX`...), `Extension`, `StorageType` (`DiskFile` si es un fichero guardado en el servidor), `InProgress`.

### Catálogos de cursos

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Courses_Category/API_Aux_CourseCategories` | `CategoryId` en `API_CourseInsert` y `API_CourseFolderInsert` | `CategoryId`, `Descrip` |
| `emp_Courses_Folder/API_Aux_CourseFolders` | `FolderId` en `API_CourseInsert` (cada carpeta es de una categoría) | `FolderId`, `Descrip`, `CategoryId`/`CategoryDescrip` |
| `emp_Courses_State/API_Aux_CourseStatuses` | `StatusId` en `API_CourseInsert` y `Status` en las listas (-1 = Cancelado, 0 = Activo, 1 = Cerrado) | `StatusId`, `Descrip`, `CssClass` |
| `emp_Courses_Type/API_Aux_CourseTypes` | `TypeId` en `API_CourseInsert` y `Type` en las listas (0 = Sin definir, 1 = Evento, 2 = Curso) | `TypeId`, `Descrip` |
| `emp_Certificate/API_Aux_Certificates` | `CertificateId` en `API_CourseInsert`. Ordenado por nombre | `CertificateId`, `Descrip`, `ValidityDays` (días de validez del certificado obtenido) |

## Documentación

La documentación interna de la empresa (políticas, procedimientos, manuales...) se organiza en categorías y carpetas. Cada documento tiene un texto y puede tener ficheros adjuntos. Algunos son de entrega obligatoria: el empleado tiene que confirmar que los ha recibido.

Los procesos de lectura, reacción y favoritos actúan solo en nombre del usuario que llama: `EmployeeId` tiene que ser su empleado.

### Marcar un documento de la documentación como leído

```text
POST {url}/webapi/exec/API_DocumentRead/emp_Documents_Articles/0
```

Registra que el empleado ha abierto un documento, como al abrirlo en la aplicación web. Si el documento es de entrega obligatoria (`ConfirmDelivery = 1`), confirma además su recepción con la fecha de hoy; si ya estaba confirmada, conserva la fecha original. Cada llamada suma una lectura.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `ArticleId` | Sí | Documento (`ArticleId` de [Listar documentos de la documentación](#listar-documentos-de-la-documentacion)). |
| `EmployeeId` | Sí | Empleado del usuario que llama: nadie actúa en nombre de otro. |

**Devuelve** en `Data`: `ReadDate`. En los documentos de entrega obligatoria es la fecha de confirmación de la entrega; en el resto, la de la primera lectura. Es el mismo valor que `ReadDate` en [Listar documentos de la documentación](#listar-documentos-de-la-documentacion).

!!! example "Ejemplo"
    ```json
    {
      "ArticleId": 4,
      "EmployeeId": 7
    }
    ```

### Reaccionar a un documento de la documentación

```text
POST {url}/webapi/exec/API_DocumentReact/emp_Documents_Articles/0
```

Pone o quita el "me gusta" o el "no me gusta" del empleado en un documento. Una reacción nueva sustituye a la anterior. Si el empleado aún no había abierto el documento, reaccionar registra también la lectura.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `ArticleId` | Sí | Documento. |
| `EmployeeId` | Sí | Empleado del usuario que llama: nadie actúa en nombre de otro. |
| `ReactionId` | No | `1` = Me gusta, `2` = No me gusta, `0` o sin enviar = Quitar la reacción. |

!!! warning "Importante"
    A diferencia de las noticias y las sugerencias, el parámetro se llama `ReactionId` y la reacción se quita con `0`. Si no se envía `ReactionId`, el proceso quita la reacción.

**Devuelve** en `Data`: `Likes` y `Dislikes`, el número de empleados con "me gusta" y con "no me gusta" en el documento, ya con la reacción aplicada.

!!! example "Ejemplo"
    ```json
    {
      "ArticleId": 4,
      "EmployeeId": 7,
      "ReactionId": 1
    }
    ```

### Marcar un documento de la documentación como favorito

```text
POST {url}/webapi/exec/API_DocumentFavoriteSet/emp_Documents_Articles/0
```

Añade o quita un documento de los favoritos del empleado. Repetir la misma acción no da error ni duplica el favorito.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `ArticleId` | Sí | Documento. |
| `EmployeeId` | Sí | Empleado del usuario que llama: nadie actúa en nombre de otro. |
| `Favorite` | Sí | `true` = añadir a favoritos, `false` = quitar de favoritos. |

**Devuelve** solo el resultado: `Data` va vacío. El estado se ve en la columna `IsFavorite` de [Listar documentos de la documentación](#listar-documentos-de-la-documentacion).

!!! example "Ejemplo"
    ```json
    {
      "ArticleId": 4,
      "EmployeeId": 7,
      "Favorite": true
    }
    ```

### Descargar un adjunto de la documentación

```text
POST {url}/webapi/exec/API_DocumentAttachmentDownload/emp_Documents_Articles/0
```

Devuelve en base64 la última revisión de un fichero adjunto a un documento. Los adjuntos de cada documento, con su `DocGuid`, salen de [Listar adjuntos de un documento de la documentación](#listar-adjuntos-de-un-documento-de-la-documentacion).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `ArticleId` | Sí | Documento. |
| `DocGuid` | Sí | GUID del fichero adjunto. Tiene que estar adjunto a ese documento. |

Falla si el fichero no está adjunto a ese documento o si no está guardado en el propio servidor.

**Devuelve** en `Data`: `DocGuid`, `Name`, `FileName`, `ContentType` (según la extensión del fichero; `application/octet-stream` si no la reconoce), `Revision` y `FileBase64` (contenido del fichero).

!!! example "Ejemplo"
    ```json
    {
      "ArticleId": 4,
      "DocGuid": "3E82282C-825B-4141-B303-E5B09CB11F78"
    }
    ```

### Listar categorías de documentación

```text
GET {url}/webapi/list/emp_Documents_Category/API_DocumentCategoryList
```

Lista las categorías de documentación a las que el usuario tiene acceso, con el número de documentos de cada una. `ArticlesCount` cuenta todos los documentos de la categoría, también aquellos a los que el usuario no tiene acceso.

Filtro de ejemplo: `filter=Documents_Categories.CategoryId=1`.

**Devuelve**, sin un orden fijo: `CategoryId`, `Descrip`, `ArticlesCount`, `Inserted`, `LastUpdate`.

### Listar carpetas de documentación

```text
GET {url}/webapi/list/emp_Document_Folder/API_DocumentFolderList
```

Lista las carpetas de documentación con su categoría y el número de documentos de cada una.

Filtro de ejemplo por categoría: `filter=Documents_Folders.CategoryId=1`.

**Devuelve**, sin un orden fijo: `FolderId`, `Descrip`, `CategoryId`/`CategoryDescrip`, `ArticlesCount`, `Inserted`, `LastUpdate`.

### Listar documentos de la documentación

```text
GET {url}/webapi/list/emp_Documents_Article/API_DocumentList
```

Lista los documentos a los que el usuario tiene acceso, con su categoría y su carpeta, el resumen de reacciones y lecturas y, del usuario que llama, si es favorito, su reacción y si lo ha leído. Sirve también para el detalle de un documento: `filter=Documents_Articles.ArticleId=4`.

| Caso | Filtro |
| --- | --- |
| Documentos de una categoría | `Documents_Articles.CategoryId=1` |
| Documentos de una carpeta | `Documents_Articles.FolderId=3` |
| Mis favoritos | `MyFavorite.DocId IS NOT NULL` |
| Entregas obligatorias que no he confirmado | `Documents_Articles.ConfirmDelivery=1 AND MyRead.DeliveryConfirmationDate IS NULL` |

**Devuelve**, sin un orden fijo: `ArticleId`, `Descrip` (título), `FullText` (texto del documento), `LanguageId`, `ConfirmDelivery` (entrega obligatoria), `CategoryId`/`CategoryDescrip`, `FolderId`/`FolderDescrip`, `LikesCount`, `NoLikesCount`, `ReadersCount` (empleados que lo han abierto), `IsFavorite`, `MyReaction` (1 = Me gusta, 2 = No me gusta, `null` = sin reacción), `IsRead`, `ReadDate`, `Inserted`, `LastUpdate`.

- `IsFavorite`, `MyReaction`, `IsRead` y `ReadDate` son del usuario que llama. En los documentos de entrega obligatoria, `IsRead` y `ReadDate` dicen si ha confirmado la entrega y cuándo; en el resto, si lo ha abierto alguna vez y la fecha de la primera lectura.
- El número de adjuntos de cada documento no está en esta consulta: sale de [Recuento de adjuntos de la documentación](#recuento-de-adjuntos-de-la-documentacion).

### Reacciones a un documento de la documentación

```text
GET {url}/webapi/list/emp_Documents_Read/API_DocumentReactionList
```

Lista los "me gusta" y "no me gusta" de los empleados en los documentos. Filtra por documento: `filter=Documents_Reads.ArticleId=4`. Quien ha leído el documento sin reaccionar no aparece, así que esta consulta no sirve para saber quién ha confirmado una entrega obligatoria.

**Devuelve**, sin un orden fijo: `ArticleId`, `EmployeeId`/`EmployeeFullName`, `ReactionId` (1 = Me gusta, 2 = No me gusta), `ReactionDescrip` (`Like` o `NoLike`), `Likes`, `NoLikes`, `ReadTimes`, `FirstReadDate`, `LastReadDate`, `DeliveryConfirmationDate` (solo en documentos de entrega obligatoria ya confirmados).

### Listar adjuntos de un documento de la documentación

```text
GET {url}/webapi/list/Document_Object/API_DocumentAttachmentList
```

Lista los ficheros adjuntos a un documento con los datos de su última revisión, sin el contenido: cada fichero se descarga con [Descargar un adjunto de la documentación](#descargar-un-adjunto-de-la-documentacion).

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `ArticleId` | Documento cuyos adjuntos se listan. Obligatorio. |

```http
GET {url}/webapi/list/Document_Object/API_DocumentAttachmentList?defaults={"ArticleId":4}
```

Filtro de ejemplo, solo los PDF: `filter=DV.Origin='PDF'`.

**Devuelve**, del más reciente al más antiguo: `DocGuid`, `ArticleId`, `Name`, `Description`, `CategoryId`/`CategoryDescrip` (categoría del fichero), `CreationDate`, `Revision`, `FileType` (`PDF`, `DOCX`...), `Extension`, `StorageType`, `InProgress`.

### Recuento de adjuntos de la documentación

```text
GET {url}/webapi/list/Document_Object/API_DocumentAttachmentCountList
```

Devuelve cuántos ficheros adjuntos tiene cada documento, para mostrarlo junto a [Listar documentos de la documentación](#listar-documentos-de-la-documentacion) sin pedir los adjuntos de cada uno. Solo salen los documentos con algún adjunto: un documento que no aparece no tiene ninguno.

Filtro de ejemplo para un documento (el id va entre comillas): `filter=Documents_Objects.ObjectId='4'`.

**Devuelve**, sin un orden fijo: `ArticleId`, `AttachmentsCount`.

## Sugerencias

El buzón de sugerencias recoge quejas o denuncias, peticiones de material, propuestas de mejora y otras sugerencias de los empleados. Se pueden enviar de forma anónima, y pueden ser públicas (las ven todos los empleados) o privadas (las ven su autor y quienes gestionan las sugerencias). RRHH las acepta o las deniega.

### Crear una sugerencia

```text
POST {url}/webapi/exec/API_SuggestionInsert/emp_Suggestions_Mailbox/0
```

Envía una sugerencia al buzón, donde queda pendiente, y avisa a RRHH por correo y con un aviso en Sebastian HR. La imagen se puede enviar en la misma llamada.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Title` | Sí | Título (hasta 100 caracteres). |
| `Descrip` | Sí | Texto de la sugerencia. |
| `TypeId` | Sí | `complain` (queja o denuncia), `equipment` (material), `improvement` (mejora) u `other` (otra). Catálogo `API_Aux_SuggestionTypes`. |
| `ComplaintTypeId` | No | Motivo de la denuncia, solo si `TypeId = complain` (catálogo `API_Aux_SuggestionComplaintTypes`). |
| `EmployeeId` | No | Autor: el empleado del usuario que llama, nadie envía una sugerencia en nombre de otro. Sin él, la sugerencia es anónima. |
| `Public` | No | `true` = la ven todos los empleados; `false` = solo su autor y quienes gestionan las sugerencias. Por defecto, `false`. |
| `Comments` | No | Comentarios adicionales. |
| `ImageFileName`, `ImageBase64` | No | Imagen adjunta. Van juntos y funcionan igual que en [Crear una noticia](#crear-una-noticia). |
| `Image` | No | Ruta de una imagen que ya está en el servidor. No se puede enviar junto con `ImageBase64`. |

**Devuelve** solo el resultado: no devuelve el id de la sugerencia creada. Si no es anónima, se encuentra con [Listar sugerencias](#listar-sugerencias): `filter=Suggestions_Mailbox.EmployeeId=7` y `orderBy=Suggestions_Mailbox.CreatedDate DESC`.

!!! example "Ejemplo"
    ```json
    {
      "Title": "Máquina de café en la segunda planta",
      "Descrip": "Sería útil tener una máquina de café cerca de las salas de reuniones.",
      "TypeId": "improvement",
      "Public": true,
      "EmployeeId": 7,
      "ImageFileName": "cafe.png",
      "ImageBase64": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6kgAAAABJRU5ErkJggg=="
    }
    ```

### Gestionar una sugerencia

```text
POST {url}/webapi/exec/API_SuggestionManage/emp_Suggestions_Mailbox/0
```

Acepta o deniega una sugerencia, o la devuelve a pendiente, con un comentario. Si la sugerencia no es anónima, avisa a su autor por correo y con un aviso en Sebastian HR.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `SuggestionId` | Sí | Sugerencia (`SuggestionId` de [Listar sugerencias](#listar-sugerencias)). |
| `NewStatus` | Sí | `accepted` (aceptada), `denied` (denegada) o `pending` (pendiente). Catálogo `API_Aux_SuggestionStatuses`. |
| `Comments` | No | Comentario de la resolución (motivo de la denegación, observaciones...). |

!!! warning "Importante"
    `Comments` sustituye a los comentarios que tuviera la sugerencia, también a los que escribió su autor al enviarla. Si no se envía, la sugerencia se queda sin comentarios.

!!! note "Quién puede usarlo"
    Quien puede resolver sugerencias en la aplicación web: con la configuración estándar, RRHH y los responsables, sobre las sugerencias que pueden ver. El autor de una sugerencia no puede cambiar su estado.

**Devuelve** solo el resultado: `Data` va vacío.

!!! example "Ejemplo"
    ```json
    {
      "SuggestionId": 3,
      "NewStatus": "denied",
      "Comments": "Fuera de presupuesto para este año."
    }
    ```

### Reaccionar a una sugerencia

```text
POST {url}/webapi/exec/API_SuggestionReact/emp_Suggestions_Mailbox/0
```

Pone o quita el "me gusta" o el "no me gusta" del empleado en una sugerencia. Una reacción nueva sustituye a la anterior.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `EmployeeId` | Sí | Empleado del usuario que llama: nadie reacciona en nombre de otro. |
| `SuggestionId` | Sí | Sugerencia. |
| `Reaction` | Sí | `1` = Me gusta, `2` = No me gusta, `3` = Quitar la reacción. |

**Devuelve** solo el resultado: `Data` va vacío.

!!! example "Ejemplo"
    ```json
    {
      "EmployeeId": 7,
      "SuggestionId": 3,
      "Reaction": 1
    }
    ```

### Listar sugerencias

```text
GET {url}/webapi/list/emp_Suggestion_Mailbox/API_SuggestionList
```

Lista las sugerencias con su autor, tipo, estado, motivo de denuncia, el resumen de reacciones y la reacción del usuario que llama.

Un empleado ve las sugerencias públicas y las privadas que ha enviado él. RRHH y los responsables ven además las privadas de los empleados que gestionan y las anónimas (ver [Seguridad](#seguridad)).

| Caso | Filtro |
| --- | --- |
| Sugerencias públicas | `Suggestions_Mailbox.Public=1` |
| Sugerencias de un empleado (no incluye las que envió como anónimas) | `Suggestions_Mailbox.EmployeeId=7` |
| Sugerencias pendientes de resolver | `Suggestions_Mailbox.StatusId='pending'` |
| Quejas y denuncias | `Suggestions_Mailbox.TypeId='complain'` |

**Devuelve**, sin un orden fijo (por ejemplo, `orderBy=Suggestions_Mailbox.CreatedDate DESC`): `SuggestionId`, `EmployeeId`/`EmployeeFullName` (vacíos si es anónima), `Title`, `Descrip`, `TypeId`/`TypeDescrip`, `StatusId`/`StatusDescrip` (`pending`, `accepted` o `denied`), `Public`, `Comments`, `ComplaintTypeId`/`ComplaintTypeDescrip`, `Image` (ruta de la imagen en el servidor, relativa a la raíz de la instalación: empieza por `~`), `LikesCount`, `NoLikesCount`, `MyReaction` (reacción del usuario que llama: 1 = Me gusta, 2 = No me gusta, `null` = sin reacción), `CreatedDate`.

### Reacciones a una sugerencia

```text
GET {url}/webapi/list/emp_Suggestion_Mailbox_Like/API_SuggestionReactionList
```

Lista los "me gusta" y "no me gusta" de los empleados en las sugerencias. Filtra por sugerencia: `filter=Suggestions_Mailbox_Likes.SuggestionId=3`. Solo salen las reacciones a las sugerencias públicas y a las de los empleados que el usuario puede ver.

**Devuelve**, sin un orden fijo: `SuggestionId`, `EmployeeId`/`EmployeeFullName`, `Like` (1 = Me gusta, 0 = No me gusta; no son los valores de `Reaction`), `ReactionDescrip` (`Like` o `NoLike`), `CreatedDate` (fecha de la reacción).

### Catálogos de sugerencias

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Suggestion_Mailbox_Type/API_Aux_SuggestionTypes` | `TypeId` (`complain`, `equipment`, `improvement`, `other`) | `TypeId`, `Descrip` |
| `emp_Suggestion_Mailbox_Status/API_Aux_SuggestionStatuses` | `NewStatus` (`pending`, `accepted`, `denied`) | `StatusId`, `Descrip` |
| `emp_Suggestions_Mailbox_Complaint_Type/API_Aux_SuggestionComplaintTypes` | `ComplaintTypeId` (solo si `TypeId = complain`) | `ComplaintTypeId`, `Descrip` |

## Equipos

La Web API solo consulta los equipos.

### Listar equipos

```text
GET {url}/webapi/list/emp_Team/API_TeamList
```

Lista los equipos con su responsable y su número de miembros.

Un empleado ve los equipos en los que está y los que ha creado. RRHH y los responsables, los equipos que tienen algún miembro entre los empleados que pueden ver. Un administrador, todos.

| Caso | Filtro |
| --- | --- |
| Todos los que puede ver el usuario | Sin filtro. |
| Solo los activos | `Teams.Disabled=0` |
| Equipos de un empleado | `EXISTS (SELECT 1 FROM Employees_Teams WHERE Employees_Teams.TeamId = Teams.TeamId AND Employees_Teams.EmployeeId = 7)` |

**Devuelve**: `TeamId`, `Descrip`, `Photo`, `IconClass`, `ExternalId`, `ResponsableId`/`ResponsableFullName`, `Private`, `Disabled`, `MembersCount`, `Inserted`, `LastUpdate`.

- `ExternalId`: identificador del equipo en otro sistema.
- `Private`: 1 si es un equipo privado.
- `MembersCount`: número de miembros.

### Miembros de un equipo

```text
GET {url}/webapi/list/emp_Employee_Team/API_TeamMemberList
```

Lista los miembros de los equipos con sus datos de contacto de empresa. Filtra siempre por equipo: `filter=Employees_Teams.TeamId=3`.

Un empleado ve los miembros de los equipos en los que está y de los que ha creado. RRHH, los responsables y los administradores ven, además, en qué equipos están los empleados que pueden ver.

**Devuelve**: `TeamId`, `EmployeeId`, `EmployeeFullName`, `EmployeeMail`, `EmployeePhone`, `EmployeeOffice`, `PositionDescrip`, `DepartmentDescrip`, `Inserted`.

- `EmployeePhone`: teléfono de empresa, sin la extensión; `null` si no tiene. No se devuelve el teléfono personal.
- `EmployeeOffice`: código de la oficina de su ficha.
- `PositionDescrip` y `DepartmentDescrip`: puesto y departamento actuales.
- `Inserted`: cuándo entró en el equipo.

### Catálogo de equipos

| Vista | Valores para | Devuelve |
| --- | --- | --- |
| `emp_Team/API_Aux_Teams` | `TeamId` (solo equipos activos, de los que ve el usuario en [Listar equipos](#listar-equipos)) | `TeamId`, `Descrip`, `ResponsableId`, `Private` |

## Revisiones médicas

Las revisiones médicas (vigilancia de la salud) son convocatorias con fechas, plazas y, opcionalmente, una fecha límite de inscripción, a las que se apuntan los empleados. Una revisión puede ser de grupo abierto o de grupo privado: en un grupo privado solo apunta empleados quien lo creó. El resultado de cada empleado (apto, no apto...) es un dato de salud: la API solo lo enseña a quien puede ver a ese empleado.

### Apuntar a un empleado a una revisión médica

```text
POST {url}/webapi/exec/API_HealthSurveillanceSubscribe/emp_Health_Surveillances/0
```

Inscribe a un empleado en una revisión médica. Falla, con el motivo, si:

- La revisión no existe o no está activa.
- Es un grupo privado creado por otro usuario.
- Ya está completa o ha llegado su fecha límite de inscripción (las inscripciones se cierran al empezar ese día).
- El empleado ya estaba apuntado.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `SurveillanceId` | Sí | Revisión médica (`SurveillanceId` de [Listar revisiones médicas](#listar-revisiones-medicas)). |
| `EmployeeId` | Sí | Empleado que se apunta. |
| `Confirmed` | No | `true` = la inscripción queda ya confirmada. Por defecto, `false`. |

**Devuelve** solo el resultado: `Data` va vacío.

!!! note "Quién puede usarlo"
    Un empleado solo puede apuntarse a sí mismo. Un responsable, RRHH o un administrador puede apuntar también a los empleados de su ámbito de visibilidad. Ver [Seguridad](#seguridad).

!!! example "Ejemplo"
    ```json
    {
      "SurveillanceId": 1,
      "EmployeeId": 2,
      "Confirmed": false
    }
    ```

### Desapuntar a un empleado de una revisión médica

```text
POST {url}/webapi/exec/API_HealthSurveillanceUnsubscribe/emp_Health_Surveillances/0
```

Quita la inscripción de un empleado en una revisión médica. Falla si el empleado no estaba apuntado (`The employee is not subscribed to this health surveillance`).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `SurveillanceId` | Sí | Revisión médica. |
| `EmployeeId` | Sí | Empleado que se desapunta. |

!!! warning "Importante"
    Al desapuntar a un empleado se borran también los documentos adjuntos a su inscripción, igual que desde la web.

**Devuelve** solo el resultado: `Data` va vacío.

!!! note "Quién puede usarlo"
    Las mismas reglas que en [Apuntar a un empleado a una revisión médica](#apuntar-a-un-empleado-a-una-revision-medica).

!!! example "Ejemplo"
    ```json
    {
      "SurveillanceId": 1,
      "EmployeeId": 2
    }
    ```

### Descargar un documento de una revisión médica

```text
POST {url}/webapi/exec/API_HealthSurveillanceDocumentDownload/emp_Health_Surveillances/0
```

Devuelve en base64 la última revisión de un documento adjunto a una revisión médica (la convocatoria, no la inscripción de un empleado). Los documentos y sus `DocGuid` salen de [Listar documentos de una revisión médica](#listar-documentos-de-una-revision-medica).

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `SurveillanceId` | Sí | Revisión médica. |
| `DocGuid` | Sí | GUID del documento. Tiene que estar adjunto a esa revisión; si es de otra o de la inscripción de un empleado, responde `Document not found for this health surveillance`. |

Solo se pueden descargar los documentos guardados como fichero en el servidor (`StorageType = DiskFile` en la lista).

**Devuelve** en `Data`: `DocGuid`, `Name`, `FileName`, `ContentType` (según la extensión; `application/octet-stream` si no se reconoce), `Revision` y `FileBase64` (el contenido del fichero).

!!! example "Ejemplo"
    ```json
    {
      "SurveillanceId": 1,
      "DocGuid": "3E82282C-825B-4141-B303-E5B09CB11F78"
    }
    ```

### Listar revisiones médicas

```text
GET {url}/webapi/list/emp_Health_Surveillance/API_HealthSurveillanceList?defaults={"EmployeeId":7}
```

Lista las revisiones médicas con su estado, tipo, fechas y plazas, y dice si el empleado de `defaults` está inscrito en cada una, con su confirmación y su resultado. Sirve también para el detalle de una revisión, filtrando por ella. No tiene un orden por defecto.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado para el que se calcula si está inscrito y su resultado. Obligatorio (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)). No filtra: siempre salen todas las revisiones. |

| Caso | Filtro |
| --- | --- |
| Todas las revisiones | Sin filtro. |
| Una revisión | `Health_Surveillances.SurveillanceId=3` |
| Revisiones activas | `Health_Surveillances.StatusId=0` |
| Revisiones futuras | `Health_Surveillances.StartDate>='20261215'` |
| Revisiones en las que está inscrito el empleado de `defaults` | `Me.RegId IS NOT NULL` (`Me` es su inscripción) |

**Devuelve**: `SurveillanceId`, `Descrip`, `TypeId`/`TypeDescrip` (0 = Grupo abierto, 1 = Grupo privado), `StatusId`/`StatusDescrip` (-1 = Cancelada, 0 = Activa, 1 = Cerrada), `StartDate`, `EndDate`, `EndInscripcionDate` (fecha límite de inscripción), `MaxAtendants`, `AssistantsCount` (inscritos), `ConfirmedCount` (inscripciones confirmadas), `FreePlaces` (vacío si no hay límite de plazas), `IsSubscribed`, `MyRegId`, `MyConfirmed`, `MyConfirmedDate`, `MyResultId`/`MyResultDescrip` (-1 = Rechazada, 0 = Pendiente, 1 = Apto, 2 = No apto), `MyResultDate`, `Image`, `Inserted`, `LastUpdate` y `AssistantsJson`, con los inscritos en JSON anidado, en texto que hay que interpretar (`RegId`, `EmployeeId`/`EmployeeFullName`, `Confirmed`, `ConfirmedDate`).

!!! note "Datos de salud"
    - `IsSubscribed` y las columnas `My...` solo se rellenan si el usuario puede ver al empleado de `defaults`: un empleado, a sí mismo; un responsable o RRHH, a los empleados de su ámbito de visibilidad. Si no, salen vacías.
    - `AssistantsJson` solo lista a los inscritos que puede ver el usuario y nunca lleva su resultado.

### Listar documentos de una revisión médica

```text
GET {url}/webapi/list/Document_Object/API_HealthSurveillanceDocumentList?defaults={"SurveillanceId":3}
```

Lista los documentos adjuntos a una revisión médica con los datos de su última revisión, sin el contenido. Cada documento se descarga con [Descargar un documento de una revisión médica](#descargar-un-documento-de-una-revision-medica). Ordenado del más reciente al más antiguo (`CreationDate`). No incluye los documentos adjuntos a la inscripción de cada empleado, que son datos de salud personales.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `SurveillanceId` | Revisión médica. Obligatorio (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)). |

Filtro de ejemplo, solo los PDF: `filter=DV.Origin='PDF'` (`DV` es la revisión del documento y `D`, el documento).

**Devuelve**: `DocGuid`, `SurveillanceId`, `Name`, `Description`, `CategoryId`/`CategoryDescrip` (categoría del documento), `CreationDate`, `Revision`, `FileType` (`PDF`, `DOCX`...), `Extension`, `StorageType` (`DiskFile` si es un fichero guardado en el servidor), `InProgress`.

## Notificaciones

Las notificaciones son los avisos que un empleado ve en la campana de la web de Sebastian HR: solicitudes que tiene que validar, respuestas a sus solicitudes, mensajes en una solicitud, noticias de lectura obligatoria y avisos de RRHH (contratos que vencen, certificados, incidencias de jornada...). Con la API puedes listarlas y marcarlas como leídas, por ejemplo para mostrarlas en una intranet o en un portal propio.

Los procesos de notificaciones actúan siempre sobre el empleado del usuario del token: no reciben `EmployeeId`, así que nadie marca avisos en nombre de otro. Si un empleado tiene varios usuarios, una notificación cuenta como leída para todos ellos.

Las notificaciones también llegan como notificaciones push a la aplicación móvil de Sebastian HR. Los procesos de dispositivos push ([Registrar un dispositivo para notificaciones push](#registrar-un-dispositivo-para-notificaciones-push) y los dos siguientes) son los que usa esa aplicación.

### Marcar una notificación como leída

```text
POST {url}/webapi/exec/API_NotificationMarkRead/emp_Employees/0
```

Marca como leída una notificación del empleado del usuario del token. Repetirlo sobre una notificación ya leída no es un error, y no hace falta que siga vigente.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `NoticeId` | Sí | Notificación (`NoticeId` de [Listar notificaciones](#listar-notificaciones)). |

Falla si la notificación no existe o no es de ese empleado (`Notification not found`), o si el usuario no está vinculado a un empleado.

**Devuelve** en `Data`: `NoticeId`.

!!! note "Nota"
    Marcar como leída la notificación de una noticia de lectura obligatoria no registra la lectura de la noticia. Para eso está `API_NewsMarkRead`, que además marca su notificación.

!!! example "Ejemplo"
    ```json
    {
      "NoticeId": "a7150000-0000-0000-0000-000000000001"
    }
    ```

### Marcar todas las notificaciones como leídas

```text
POST {url}/webapi/exec/API_NotificationMarkAllRead/emp_Employees/0
```

Marca como leídas todas las notificaciones vigentes y sin leer del empleado del usuario del token: las mismas que devuelve [Listar notificaciones](#listar-notificaciones) con `ReadStatus` = `unread`. Las programadas que todavía no se han publicado no se tocan. Sin notificaciones pendientes no es un error. No lleva parámetros: el cuerpo va vacío (`{}`).

Falla si el usuario no está vinculado a un empleado.

**Devuelve** en `Data`: `MarkedCount` (notificaciones marcadas), que va también en el `SuccessMessage` (`Avisos marcados como leídos: 3.`).

### Listar notificaciones

```text
GET {url}/webapi/list/emp_Employee/API_NotificationList?defaults={"EmployeeId":7,"ReadStatus":"unread"}
```

Lista las notificaciones vigentes de un empleado, de la más reciente a la más antigua: las ya publicadas y sin caducar, como la campana de la web. Las de varios usuarios del mismo empleado salen una sola vez. Un empleado sin usuario no tiene notificaciones.

| Parámetro de `defaults` | Descripción |
| --- | --- |
| `EmployeeId` | Empleado. Obligatorio. |
| `ReadStatus` | `unread` = solo las no leídas, `read` = solo las leídas, `all` = todas. Obligatorio; cualquier otro valor no devuelve nada. |

Los dos son obligatorios (ver [Parámetros de vista obligatorios](#parametros-de-vista-obligatorios)). Un empleado solo ve las suyas; un responsable o RRHH, también las de los empleados de su ámbito de visibilidad. Sin acceso al empleado, la respuesta va vacía.

Para acotar con `filter` usa las columnas de la notificación con la tabla delante (`Notices.InsertDate>='20261201'`). `Category`, `TargetType`, `TargetId` e `IsRead` son calculadas y no se pueden filtrar: la lectura se elige con `ReadStatus`.

**Devuelve**: `EmployeeId`, `NoticeId`, `Title`, `Message` (los dos pueden llevar HTML), `Category`, `TargetType`, `TargetId`, `PageName`, `ObjectName`, `ObjectWhere` (destino de la notificación en la web), `IsRead`, `AllUsers` (`true` si va dirigida a todos los usuarios), `CreatedAt` y `ExpiresAt` (ISO 8601 con zona horaria, por ejemplo `2026-12-15T09:30:00+01:00`).

`Category`, `TargetType` y `TargetId` dicen qué abrir al pulsar la notificación:

| Notificación | `Category` | `TargetType` | `TargetId` |
| --- | --- | --- | --- |
| Solicitud nueva que tiene que validar el usuario, o mensaje en ella | `requests` | `approval` | `InsId` de la solicitud |
| Solicitud propia aprobada o denegada, o mensaje en ella | `requests` | `my_request` | `InsId` de la solicitud |
| Noticia de lectura obligatoria | `news` | `news` | `NewsId` de la noticia |
| El resto (avisos de RRHH y de la plataforma) | `other` | `null` | `null` |

`IsRead` pasa a `true` con [Marcar una notificación como leída](#marcar-una-notificacion-como-leida), con [Marcar todas las notificaciones como leídas](#marcar-todas-las-notificaciones-como-leidas) y, en las de una solicitud, al leer su conversación con `API_InstanceMessageMarkRead`.

### Registrar un dispositivo para notificaciones push

```text
POST {url}/webapi/exec/API_PushTokenRegister/emp_Employees/0
```

Da de alta (o actualiza) un dispositivo del usuario del token para que reciba sus notificaciones como notificaciones push en la aplicación móvil de Sebastian HR. Es el proceso con el que esa aplicación se da de alta en el servidor.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Token` | Sí | Token push del dispositivo, tal como lo genera la aplicación móvil de Sebastian HR. Un token con otro formato se rechaza. |
| `Platform` | Sí | `ios` o `android`. |
| `Enabled` | No | Interruptor general: `false` = no enviar ningún push a este dispositivo. Sin enviar o `null`, no se modifica (en el alta, activado). |
| `DisabledCategories` | No | Categorías desactivadas, separadas por comas (ver la tabla). Las desconocidas se ignoran. Sin enviar o `null`, no se modifica (en el alta, todas activas). |

| Categoría | Notificaciones |
| --- | --- |
| `requests` | Solicitudes: nuevas para validar, aprobadas o denegadas, y mensajes en ellas. |
| `attendance` | Fichajes y jornada: incidencias de jornada, ausencias no planificadas, fichajes. |
| `vacation` | Vacaciones, ausencias y bajas. |
| `news` | Noticias. |
| `training` | Formación. |
| `expenses` | Gastos y viajes. |
| `reminders` | El resto: vencimientos, documentos, cumpleaños, sugerencias... |

- Se guarda un registro por dispositivo y usuario: un móvil con varias cuentas de la misma instalación tiene uno por cuenta.
- Repetir el alta actualiza la plataforma y, si se envían, las preferencias, pero no la fecha de alta: un dispositivo no recibe notificaciones anteriores a ella.
- Funciona también en [modo mantenimiento](#modo-mantenimiento).
- Falla si el usuario no está vinculado a un empleado.

**Devuelve** en `Data`: `Token` y `PushEnabled` (`true` si la instalación tiene configurado el envío de notificaciones push; si no, el dispositivo queda registrado pero no recibe nada).

!!! tip "Recomendación"
    Si tu integración no es la aplicación móvil, normalmente no necesitas estos procesos: para mostrar las notificaciones en otro sistema, léelas con [Listar notificaciones](#listar-notificaciones) y márcalas con los procesos de arriba.

!!! example "Ejemplo"
    ```json
    {
      "Token": "<token push del dispositivo>",
      "Platform": "android",
      "Enabled": true,
      "DisabledCategories": "news,training"
    }
    ```

### Guardar las preferencias de notificaciones push

```text
POST {url}/webapi/exec/API_NotificationPreferencesSave/emp_Employees/0
```

Guarda las preferencias de notificaciones push de un dispositivo del usuario del token: el interruptor general y las categorías desactivadas. Son ajustes de la aplicación en ese móvil, así que se guardan por dispositivo y usuario, no por empleado.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Token` | Sí | Token push del dispositivo. |
| `Enabled` | Sí | Interruptor general: `false` = no enviar ningún push a este dispositivo. |
| `DisabledCategories` | No | Categorías desactivadas, separadas por comas (las de [Registrar un dispositivo para notificaciones push](#registrar-un-dispositivo-para-notificaciones-push)). Vacío o sin enviar = todas activas. |

!!! warning "Importante"
    Aquí `DisabledCategories` sin enviar activa todas las categorías; en el alta, en cambio, deja las que hubiera.

Si el dispositivo todavía no está dado de alta, no es un error (`Updated` = `0`): el alta también recibe las preferencias.

**Devuelve** en `Data`: `Updated` (`1` si ha guardado las preferencias, `0` si el dispositivo no estaba dado de alta).

!!! example "Ejemplo"
    ```json
    {
      "Token": "<token push del dispositivo>",
      "Enabled": true,
      "DisabledCategories": "expenses,news"
    }
    ```

### Dar de baja un dispositivo de notificaciones push

```text
POST {url}/webapi/exec/API_PushTokenUnregister/emp_Employees/0
```

Da de baja un dispositivo del usuario del token, que deja de recibir notificaciones push en esa cuenta. La aplicación móvil lo llama al cerrar sesión o al desactivar las notificaciones. Solo borra el registro de ese dispositivo y ese usuario: las demás cuentas del mismo móvil siguen dadas de alta.

| Parámetro | Obligatorio | Descripción |
| --- | --- | --- |
| `Token` | Sí | Token push del dispositivo. |

Un dispositivo que no estaba dado de alta no es un error. Funciona aunque el usuario no esté vinculado a un empleado y también en [modo mantenimiento](#modo-mantenimiento), para que la aplicación pueda darse de baja siempre.

**Devuelve** en `Data`: `Removed` (`1` si lo ha dado de baja, `0` si no estaba dado de alta).

!!! example "Ejemplo"
    ```json
    {
      "Token": "<token push del dispositivo>"
    }
    ```

## Empresas

### Configuración de la empresa del usuario

```text
POST {url}/webapi/exec/API_CompanyConfigGet
```

Devuelve la empresa del empleado del usuario del token y la moneda de la aplicación. Sirve, por ejemplo, para mostrar a qué empresa pertenece la cuenta con la que se ha iniciado sesión. No tiene parámetros: se envía un cuerpo vacío (`{}`). Este proceso se llama sin colección.

- La empresa es la del contrato vigente del empleado en modo PRO y la de su oficina en modo LITE.
- Si el usuario no es un empleado, o el empleado no tiene empresa (por ejemplo, en modo PRO sin contrato vigente), devuelve la empresa principal de la instalación (`CompanyId = 0`).
- La moneda es la misma para todas las empresas: es la moneda predeterminada de la aplicación.

**Devuelve** en `Data`: `CompanyId`, `CompanyName` y `Currency` (`null` si no hay moneda configurada). Solo responde con error si la empresa no existe.

!!! example "Ejemplo"
    `Data` de la respuesta:

    ```json
    {
      "CompanyId": 1,
      "CompanyName": "Protección Total S.L.",
      "Currency": "€"
    }
    ```

## Aplicación móvil

### Comprobar la compatibilidad con la aplicación móvil

```text
POST {url}/webapi/exec/API_AppCompatibilityGet
```

Dice qué nivel de la Web API tiene esta instalación y si está en modo mantenimiento. Es uno de los pocos procesos que se llaman sin colección. No lleva parámetros: el cuerpo va vacío (`{}`). Responde siempre con éxito.

Cada instalación de Sebastian HR tiene su propio servidor y puede ir por una versión anterior a la de la aplicación móvil. La aplicación lo llama al iniciar sesión y periódicamente: con un nivel menor que el mínimo que necesita (o con un servidor que no tiene este proceso) no deja entrar, y oculta las funciones que el servidor todavía no ofrece en lugar de fallar.

**Devuelve** en `Data`:

| Campo | Descripción |
| --- | --- |
| `ApiLevel` | Nivel de la Web API de la instalación (número entero). Sube de uno en uno cuando cambia algo de la API que usa la aplicación móvil; nunca baja. El primero es `1`. |
| `Maintenance` | `true` si el [modo mantenimiento](#modo-mantenimiento) está activo y el usuario del token no es administrador. Mientras dure, los procesos que guardan datos fallan; la aplicación móvil avisa y no envía nada. |

!!! example "Ejemplo de `Data`"
    ```json
    {
      "ApiLevel": 1,
      "Maintenance": false
    }
    ```

!!! note "Quién puede usarlo"
    Cualquier usuario con token, también un usuario de punto de acceso.

A un cliente propio (un fichador, un portal) le sirve para lo mismo: preguntar por `Maintenance` antes de enviar datos y esperar a que acabe el mantenimiento en lugar de acumular errores, y comprobar `ApiLevel` si depende de algo que solo ofrecen las instalaciones más recientes.
