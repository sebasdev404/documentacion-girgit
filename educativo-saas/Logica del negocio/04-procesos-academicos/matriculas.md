---
titulo: Matrículas por enlace
modulo: procesos-academicos
tipo: proceso
estado: implementado-local
tags: [matriculas, ingreso-estudiantil, documentos, pin]
---

# Matrículas por enlace

En el flujo vigente, la familia solicita el PIN por el enlace de una convocatoria y hace seguimiento desde **Inscripciones y matrículas**. El colegio valida el expediente, decide la admisión y confirma el grupo. La cuenta de un estudiante nuevo se crea en esa última operación. El recorrido se verificó en el entorno local el 17 de noviembre de 2026.

## Flujo implementado

| Paso | Quién actúa y qué hace | Resultado en el expediente |
| --- | --- | --- |
| 1. Solicitar el PIN | El colegio comparte el enlace de una convocatoria abierta. La familia lo abre e indica primer nombre, primer apellido, tipo y número de documento y correo individual del estudiante. El grado es opcional en este paso. | La solicitud queda en `pin_pendiente`. El radicado `MAT-…` sirve como referencia del trámite ante el colegio. Para ingresar se necesita el PIN que se entrega en el paso siguiente. |
| 2. Activar y entregar el PIN | El personal autorizado abre el expediente y pulsa **Activar y entregar PIN**. El sistema genera un PIN de ocho dígitos e intenta enviarlo inmediatamente al correo registrado. | Queda en `borrador`. La vigencia procede de la convocatoria. Si se configuró un vencimiento, el correo muestra la fecha y la hora. Si se dejó vacío, el PIN no caduca por tiempo. |
| 3. Completar el formulario | En `/ingreso`, la familia ingresa con el tipo y número de documento y el PIN. Puede retomar el borrador desde otro dispositivo. Completa los datos personales, de contacto, residencia y familia, y los adicionales que pida la convocatoria. | **Guardar avance** conserva los datos en el servidor. Las cargas completadas quedan asociadas al borrador. La familia puede volver y continuar con lo ya guardado. |
| 4. Enviar la inscripción | La familia completa el grado si quedó pendiente, adjunta los documentos obligatorios, revisa la política de tratamiento de datos, acepta el aviso vigente y pulsa **Enviar inscripción**. | Si supera las validaciones, pasa a `enviada`. Se registra la constancia de edad y consentimiento, y se genera el correo **Solicitud de matrícula recibida**. La familia consulta el estado en el mismo portal. |
| 5. Revisar los documentos | El colegio abre **Ver expediente → Documentos** y revisa la última versión de cada archivo. Puede pulsar **Aprobar documento** o solicitar una corrección de un dato o archivo con motivo y plazo. | La revisión queda registrada. Si hay `correcciones`, la familia ve qué debe corregir, actualiza los elementos señalados y vuelve a enviar con el PIN existente. |
| 6. Validar la documentación | El revisor pulsa **Validar documentación** cuando los requisitos del grado están completos, los documentos aplicables están aprobados y las correcciones están resueltas. | Pasa a `validada` y se genera **Tu documentación fue validada**, con el botón **Ver mi solicitud**. Aprobar el último archivo por sí solo deja el expediente pendiente de esta acción. |
| 7. Decidir la admisión | El colegio comprueba el grado y el cupo y pulsa **Admitir estudiante**. También puede dejar la solicitud en espera o comunicar que no fue admitida, con el motivo correspondiente. | Al admitir, pasa a `aprobada` y se genera **Tu inscripción fue admitida**. El estudiante queda pendiente de grupo. |
| 8. Confirmar el grupo | El colegio elige un grupo activo del grado aprobado y pulsa **Confirmar matrícula**. Puede revisar antes una propuesta de distribución. El servidor comprueba de nuevo el cupo del grupo y la matrícula del estudiante en ese año. | Pasa a `matriculada`. Se registra el grupo, se crea la matrícula activa del año y, para un estudiante nuevo, su cuenta. Se generan dos correos, uno con las credenciales y otro con el grupo confirmado. Repetir la misma confirmación conserva una sola matrícula. |

**Admisión simultánea.** Si dos operadores aprueban la misma solicitud para el mismo grado al mismo tiempo, ambos ven la admisión confirmada y el grupo pendiente. El expediente registra una sola decisión y quién la tomó. La admisión ocupa un cupo del grado y genera un aviso para la familia. Reintentar la aprobación conserva ese resultado.

**Último cupo del grupo.** Si dos operadores confirman la última plaza para aspirantes distintos, una solicitud pasa a `matriculada` y la otra conserva el estado `aprobada` y su grado aprobado. El segundo operador ve el aviso de grupo lleno y puede elegir otro grupo con cupo. Repetir la confirmación conserva una sola matrícula, un solo registro de asignación y un solo aviso de grupo. Si una propuesta conjunta supera las plazas disponibles, se descarta el lote completo y el colegio puede preparar otra distribución.

**Cambio de grado antes de confirmar.** La familia puede completar el grado pendiente. Una vez registrado, el cambio corresponde al colegio, con permiso y motivo. El expediente y el seguimiento conservan el grado solicitado y el definido por el colegio. El cambio obliga a revisar la edad y los requisitos del destino y deja pendiente una nueva validación documental. Si el nuevo grado exige otro certificado, el revisor lo solicita antes de continuar.

## Actores y permisos

El recorrido requiere la capacidad de plan `academico`. El rector y el personal con delegación actúan dentro del colegio según la [matriz de permisos](../02-usuarios-roles-y-permisos/matriz-de-permisos.md).

- La configuración institucional de matrículas y la convocatoria requieren `ingreso.configurar`. El enlace compartido abre directamente esa convocatoria. El acceso general de las familias en `/ingreso` sirve para ingresar al expediente con sus credenciales.
- Para activar el PIN se requiere `ingreso.ver` junto con `ingreso.revisar` o `ingreso.configurar`. Para solicitar correcciones, aprobar archivos y validar el conjunto se requieren `ingreso.ver` e `ingreso.revisar`.
- Admitir, cambiar el grado y asignar el grupo requieren `ingreso.ver` y, respectivamente, `ingreso.decidir`, `ingreso.cambiar_grado` o `ingreso.asignar`.
- La familia usa el portal sin cuenta institucional ni pago. Al confirmar la matrícula de un estudiante nuevo, la contraseña temporal vence a las 72 horas y debe cambiarse al primer ingreso.

## Estados y límites

La secuencia habitual es `pin_pendiente → borrador → enviada → revision → validada → aprobada → matriculada`. Una devolución abre `correcciones` y el reenvío devuelve el expediente a `enviada`. También existen `espera`, `rechazada` y `anulada`. La lista de espera requiere una decisión posterior del colegio.

- La convocatoria define el año, los grados ofrecidos, el cupo opcional por grado, la apertura, el cierre opcional y el vencimiento opcional del PIN. Con solicitudes registradas, se conserva el año. Al editar los campos o documentos, las solicitudes existentes conservan sus requisitos y las nuevas toman la configuración actualizada.
- Se admiten hasta 30 requisitos comunes o por grado, 20 versiones por requisito y 20 campos adicionales de texto, número, fecha, celular, correo o selección. El colegio configura los formatos permitidos. El límite interno por archivo es de 1 GB decimal y se aplican también los límites efectivos del servidor, del envío completo y de la cuota del colegio.
- El documento de identidad es obligatorio. La convocatoria permite revisión humana o cotejo automático por OCR de nombres, número y fecha de nacimiento. Si está activado, una discrepancia o una lectura insuficiente bloquea el envío. El colegio conserva la responsabilidad de aprobar el documento en ambos modos.
- Cerrar la convocatoria impide iniciar solicitudes y editar borradores. Una familia con acceso vigente puede consultar su estado. Para una corrección solicitada se aplican el plazo comunicado y el estado del año lectivo.
- El PIN admite cinco intentos fallidos y la sesión del portal dura dos horas. Se puede volver a activar un PIN mientras la solicitud esté pendiente o en borrador y nunca se haya enviado. Esa acción reemplaza el PIN anterior. Después del envío, el seguimiento y las correcciones utilizan el PIN vigente.
- El cupo de convocatoria por grado es opcional y contempla las matrículas activas y los admitidos pendientes de grupo. La propuesta automática admite hasta 300 solicitudes pendientes. Proponer un grupo no reserva una plaza en él. En el alta de un estudiante nuevo también se comprueba el límite de estudiantes del plan.
- El colegio revisa su aviso de privacidad y el procedimiento de autorización del representante antes de abrir la convocatoria a familias.

### Solicitudes de convocatorias anteriores

Las solicitudes creadas con la modalidad anterior conservan su acceso por enlace privado o desafío de navegador y PIN de cuatro dígitos. En ese recorrido los archivos se presentan en el envío final y la aprobación puede crear la cuenta antes de asignar grupo. Para identificar el procedimiento que corresponde a un expediente existente se consulta su modalidad de PIN.

## Renovación de estudiantes existentes

La familia accede con las credenciales de su solicitud y puede precargar el expediente anterior tras comprobar correo y documento. La renovación requiere cuenta estudiantil activa con perfil de identidad, matrícula previa activa, decisión de promoción aprobada, año anterior cerrado o archivado y un grado de destino identificable en la nueva convocatoria. Una identidad histórica sin perfil requiere conciliación autorizada.

El resultado anterior determina el grado de renovación. El promovido continúa en el grado de destino y quien repite conserva el grado que corresponde.

Para preparar el próximo año, el colegio elige en **Años lectivos** las secciones que desea duplicar. Por ejemplo, copiar niveles y grados deja los grupos, las materias y los periodos pendientes de configuración.

En **Matrículas → Convocatorias → Reutilizar convocatoria**, elige el año posterior y marca qué reutilizar entre grados y cupos, requisitos de documentos y campos adicionales. Las opciones comienzan desmarcadas. Los grados utilizados requieren una equivalencia única en el año de destino, incluso cuando el grado limita un requisito documental. Al continuar se pueden revisar los ajustes antes de guardar. La nueva convocatoria empieza cerrada, con enlace propio, sin solicitudes y sin archivos de estudiantes.

La familia entrega los requisitos del año nuevo y el colegio vuelve a revisar, validar y admitir. En la modalidad de PIN manual, al confirmar grupo se crea la matrícula del nuevo año y se conservan la cuenta, la contraseña y la matrícula histórica.

### Renovar desde la cuenta del estudiante

En **Inicio → Mi matrícula → Ver mi trámite**, el estudiante abre el expediente desde su cuenta habitual. Si la familia usa esa cuenta, ve el mismo expediente. Un borrador de PIN manual aparece cuando el colegio activa el PIN y coinciden el correo y la identificación del perfil estudiantil. El envío desde la cuenta registra quién aceptó el aviso de privacidad.

| Momento | Qué puede hacer el estudiante |
| --- | --- |
| Borrador o solicitud con correcciones | Completar el formulario, adjuntar los requisitos de la convocatoria y enviar. En una corrección, puede modificar los elementos que el colegio le devolvió. |
| Solicitud aprobada, grupo pendiente | Consultar el estado y adjuntar soportes adicionales en PDF, JPG o PNG. El colegio los encuentra en **Expediente → Documentos → Anexos de renovación**. Los requisitos aprobados conservan sus versiones. |
| Grupo confirmado, año pendiente de habilitación | Ver el grado y grupo asignados, consultar los documentos enviados y seguir consultando el año anterior. |
| Grupo confirmado y clases habilitadas | Abrir **Ver mis clases** para entrar al Aula del nuevo año si el plan del colegio incluye Aula. Las notas, asistencias y resultados anteriores siguen asociados a su matrícula de origen. |

El colegio habilita el acceso desde **Académico → Años lectivos → Habilitar clases**. Se requiere el permiso de gestión de años lectivos y un motivo, que queda en auditoría. Los años nuevos planificados comienzan con acceso pendiente. El colegio puede preparar las aulas o confirmar los grupos antes de habilitarlos. Los años que ya estaban en curso conservan su acceso al aplicar la actualización y los cerrados o archivados siguen disponibles para consulta histórica.

### Egreso

- Salir del colegio (`egresado`) es un estado de usuario distinto del resultado académico (`promovido`/`reprobado`). Se marca **manualmente** para quien no continúa, sin depender del grado cursado. Bloquea acceso a la plataforma y conserva la cuenta, las matrículas y el expediente. No cambia el rol histórico de estudiante por un rol ficticio «Egresado».
- El permiso `estudiantes.egreso.gestionar` existe en la matriz: ningún rol del colegio lo recibe por defecto, por lo que inicialmente actúa el superadministrador de plataforma. El rector puede habilitarlo para su rol o delegarlo en los roles configurables. La acción se audita.

### Reincorporación de un estudiante egresado

1. En **Roles y permisos**, el colegio habilita `estudiantes.reincorporacion.autorizar` para el rol que autoriza el regreso. Este permiso comienza desactivado y es independiente del permiso de egreso.
2. En **Gestión de usuarios**, la persona autorizada identifica al estudiante por nombre, correo y sede. En su fila elige **Autorizar reincorporación**, escribe el motivo y confirma con **Autorizar regreso**.
3. El sistema comprueba el estado de egreso y el cupo de la sede y del colegio. Al autorizar, registra el estado anterior, el nuevo, el responsable, la fecha y el motivo en la auditoría de la sede que conserva el expediente.
4. El estudiante vuelve a iniciar sesión con su cuenta y contraseña habituales. Las sesiones anteriores siguen revocadas. Puede consultar sus matrículas, calificaciones y asistencias históricas. Para el nuevo año se sigue el flujo de renovación, confirmación de grupo y habilitación de clases.

## Reglas de negocio vigentes

- **RN-MA-001 — Cupos.** El colegio comprueba el cupo del grado al admitir y el del grupo al confirmar. La asignación se realiza bajo bloqueo del año lectivo.
- **RN-MA-002 — Solicitud del PIN.** El enlace fija la convocatoria. El colegio activa manualmente el PIN y lo envía al correo individual registrado.
- **RN-MA-003 — Acceso.** En las nuevas convocatorias se exige tipo de documento, número y PIN de ocho dígitos. La vigencia del PIN y la duración de la sesión se aplican por separado.
- **RN-MA-004 — Pagos.** La solicitud y la activación operan sin cobro. La pasarela y la activación por confirmación de pago quedan fuera del flujo vigente.
- **RN-MA-005 — Requisitos.** Cada solicitud conserva los campos y documentos de su convocatoria y aplica los que corresponden al grado de destino.
- **RN-MA-006 — Validación.** Revisar un documento registra la decisión sobre ese archivo. Validar el expediente comprueba los requisitos completos y genera el correo de validación. La admisión requiere esa validación.
- **RN-MA-007 — Cuenta y matrícula.** En la modalidad de PIN manual, admitir deja pendiente el grupo. Confirmarlo crea o reutiliza la cuenta estudiantil y registra la matrícula del año.
- **RN-MA-008 — Archivos.** El almacenamiento es privado por colegio. Se verifican formato, tamaño, cuota y escaneo de las cargas.
- **RN-MA-009 — Trazabilidad.** Se conservan las versiones documentales y el historial de revisión, motivos y decisiones. La auditoría excluye claves y cuerpos de formulario.
- **RN-MA-010 — Identidad.** El correo y el documento se cotejan antes de vincular una cuenta o un expediente previo.
- **RN-MA-011 — Reintentos.** Repetir una confirmación para el mismo expediente y grupo conserva una sola matrícula y un solo aviso de credenciales.
- **RN-MA-012 — Autorización.** La consulta o modificación de un expediente y sus archivos exige pertenencia al colegio y autorización para la operación.

## Almacenamiento y correo

Los documentos se organizan bajo `storage/app/tenants/<colegio>/`. Mientras la familia diligencia el formulario se guardan en `matriculas/Borradores/<convocatoria>/<expediente>/`. Al enviar pasan a `matriculas/Solicitudes/<convocatoria>/`, identificados por fecha, estudiante y radicado. Al confirmar el grupo pasan a `anos-lectivos/<año>/matriculas/Matriculados/`. La reorganización conserva la referencia privada y las versiones del documento.

El PIN se envía al activarlo. Si el transporte lo rechaza, la pantalla informa del fallo de envío aunque el PIN haya quedado activado. Para los avisos de recepción, corrección, validación, admisión y matrícula, el sistema registra el mensaje y lo procesa por cola después de guardar el cambio. En **Matrículas → Notificaciones** se puede consultar si está pendiente o si consta el envío. La fecha de envío indica que el transporte aceptó el mensaje. La llegada al buzón se comprueba con el destinatario.

**Recuperación del aviso de admisión.** Si el servidor de correo rechaza el envío, la solicitud permanece aprobada y conserva su cupo en el grado. En **Matrículas → Notificaciones** el aviso figura pendiente. La cola vuelve a intentar el envío. El operador técnico también puede reencolar los mensajes pendientes del colegio con `php artisan ingreso:reenviar-notificaciones --tenant=<slug>`. En la prueba local con Ana, el servidor SMTP respondió 421 al primer intento. El reintento y el reenvío manual procesaron el mismo aviso y el buzón de prueba recibió un único correo. El historial conservó la decisión original y el grupo siguió pendiente.

El PIN se guarda como hash. Los contenidos pendientes de correo se cifran y se descartan después de que el transporte acepta el mensaje. El registro de entrega permanece. Los reintentos de correo son independientes de las operaciones académicas. Una interrupción entre la aceptación SMTP y el registro de entrega podría repetir un correo.

El rector conecta Gmail desde **Ajustes institucionales → Conexión de correo electrónico**, accesible también en el menú del usuario, con dirección, nombre y contraseña de aplicación. Hay guía visual y enlaces oficiales. No se usa la contraseña habitual. «Probar y guardar» envía al remitente y solo guarda al ser aceptado por el transporte. Una prueba fallida no sustituye la configuración anterior.

**RN-CO-001 — Conexión guardada bloqueada:** después de la primera conexión, cualquier edición o desconexión requiere una solicitud con motivo. Solo el superadministrador central puede aprobar/rechazar; recibe aviso persistente en su bandeja. No se desbloquea asignando permisos. La autorización es de un uso, dura 24 horas y corresponde únicamente al rector solicitante, colegio, acción y versión de configuración. Guardar vuelve a bloquear; una prueba fallida permite reintentar mientras siga vigente. Rechazo requiere observación. Desconectar conserva un registro bloqueado, sin clave; reconectar requiere nueva autorización. `config.correo` y rol rector son requisitos para la pantalla, no un permiso permanente de edición.

La clave queda cifrada en cada tenant, nunca visible en API/auditoría ni almacenamiento persistente del navegador. Los avisos de matrícula y recuperación de contraseña usan el remitente de ese colegio; transporte nuevo en cada envío para no mezclar credenciales en workers. Desconectar elimina la copia local y el rector debe revocarla en Google. La prueba no garantiza futura recepción: rigen límites, spam y posibles revocaciones. Referencia: [Google: contraseñas de aplicación](https://support.google.com/accounts/answer/185833?hl=es). No hay OAuth ni pasarela de pago en esta entrega.

## Verificación local del 17 de noviembre de 2026

Con expedientes ficticios se recorrió la inscripción hasta confirmar grupo. Se probó la interfaz de familia y colegio en navegador, incluidos el guardado y la recuperación del borrador, la corrección selectiva y el seguimiento en móvil. En PostgreSQL se probó también la matrícula directa por el colegio y la renovación de un estudiante que repetía grado, conservando su matrícula anterior.

En el recorrido de un estudiante nuevo, el buzón SMTP local recibió seis avisos correspondientes a la activación del PIN, la recepción de la solicitud, la validación documental, la admisión, las credenciales y la confirmación de matrícula. El correo de validación salió por la cola y llegó una vez en esa prueba, en HTML y texto, con el enlace al expediente y la aclaración de que la decisión de admisión se comunicaría por separado.

Para la edad se probó el borrador, su reapertura y el envío con expedientes ficticios. A las 23:00 de Bogotá, con el rango desactivado, la API aceptó la fecha local de ese día, registró una edad de 0 años y rechazó la fecha del día siguiente tanto en borrador como en envío. Al activar un rango de 6 a 8 años, el envío exigió la edad configurada.

**Correo institucional comprobado el 23 de noviembre de 2026.** Tras el rechazo SMTP `535`, Inmaculada activó la verificación en dos pasos y actualizó su contraseña de aplicación mediante la autorización del superadministrador. Los tres avisos del expediente de prueba de Ana se enviaron con la conexión guardada del colegio. En Recibidos de Gmail se verificó un mensaje por cada etapa: «Tu documentación fue validada», «Tu inscripción fue admitida» y «Matrícula confirmada» con el grupo 01B. La verificación del trabajador de cola, HTTPS, escaneo y respaldos en el entorno de producción sigue pendiente.

La prueba de trayectoria cubrió una corrección antes de clases y otra después de registrar una nota y una ausencia. Se comprobó la consulta de la nota en origen y la solicitud de justificación de la ausencia después de cambiar de grupo. Al aplicar la actualización a los cinco colegios locales se compararon las huellas de sus matrículas, calificaciones y marcas de asistencia con las obtenidas antes de migrar. Las tres coincidieron en cada colegio.

## Corrección de grado o grupo después de la matrícula

Al guardar un traslado, el estudiante recibe un aviso de **Cambio de grupo** en **Campanita → Novedades**. Al abrirlo desde su perfil ve el grupo anterior, el de destino y la fecha efectiva. Repetir el mismo guardado conserva un solo aviso. Por ejemplo, cuando Ana pasa de Primero A a Primero B, la nota y la asistencia de una clase anterior al traslado siguen en la planilla de Primero A.

En **Matrículas → Matriculados → Ver ficha → Trayectoria académica**, abre **Corregir grado o grupo**. También puedes abrir la trayectoria de un estudiante de la sede actual desde **Gestión de usuarios** y elegir su año lectivo. La ficha muestra el grupo actual y cuántas notas, asistencias y otros registros tiene el estudiante.

Selecciona un grupo activo de la misma sede y año, escribe el motivo e indica la fecha efectiva. El colegio debe tener cupo en el grupo, la matrícula debe estar activa y el año debe estar en preparación o en curso. La fecha puede ser hoy o anterior, dentro de la vigencia de la matrícula y a partir de la última corrección. Un segundo cambio el mismo día conserva ambas actuaciones en orden de registro.

Rectoría dispone del permiso de corrección. Para delegar la operación, el rol necesita acceso a matrículas y el permiso **Corregir grado o grupo de un estudiante matriculado**. Cada movimiento conserva origen, destino, motivo, responsable, fecha efectiva y momento de registro. La asistencia ya tomada conserva su lista y sus marcas. Para una clase pendiente, el sistema consulta la ubicación en la fecha de esa clase. El personal con acceso general a notas puede consultar las actividades originales en **Ver notas por grupo de origen**.

### Rectificar un movimiento y adjuntar soportes

En **Trayectoria académica**, selecciona **Rectificar** en el movimiento que originó el error. Revisa la ubicación que indica ese movimiento y el grupo vigente. Selecciona el destino, indica la fecha efectiva y explica el motivo. El sistema agrega una nueva actuación vinculada a la original y actualiza el grupo de la misma matrícula. En el historial se pueden identificar ambas actuaciones por su número, fecha, responsable y motivo. Una rectificación posterior se registra sobre la actuación que corresponda. La fecha efectiva debe ser igual o posterior a la del último movimiento.

Puedes adjuntar un acta o una solicitud al registrar cualquiera de los cambios. Si recibes un documento después, usa **Adjuntar soportes** en el movimiento correspondiente e indica por qué lo incorporas. Se admiten hasta cinco archivos PDF, JPG o PNG por envío dentro del límite de almacenamiento configurado. Cada soporte lleva el nombre del responsable y la fecha de incorporación. El personal con acceso a la ficha puede descargarlo. Rectoría tiene el permiso de rectificación de forma predeterminada. El colegio puede delegarlo a coordinación académica, coordinación combinada o secretaría en la matriz de permisos.

En la prueba local, una estudiante pasó de Primero A a Segundo A, recibió una nota y una ausencia en ese grupo, y quedó en Primero B al rectificarse el movimiento. La ficha conservó la nota bajo Segundo A y la planilla de asistencia de ese grupo conservó la ausencia de la fecha original. Se verificaron la descarga privada del acta, el anexo posterior y la recuperación ante un fallo en un envío de dos archivos.

## Definitivas de otro colegio

En **Matrículas → Matriculados → Ver ficha → Definitivas de otro colegio**, selecciona **Registrar certificado**. Indica el colegio y grado de procedencia, la escala que aparece en el documento y la fecha de ingreso al colegio actual. La ficha identifica el periodo de ingreso a partir del calendario del año de la matrícula.

Adjunta el certificado en PDF, JPG o PNG. Por cada definitiva, transcribe la materia o área, el nombre del periodo, sus fechas y el valor tal como aparece en el documento. Usa **Añadir otro resultado** cuando el mismo certificado cubra varias materias o periodos. El archivo queda disponible para el personal autorizado. Cada resultado queda pendiente de revisión.

Si el certificado trae una sola nota de **Ciencias Naturales** y el colegio enseña **Biología** y **Química** por separado, registra el área una sola vez. En **Definitivas de otro colegio**, el responsable con permiso para aprobar equivalencias elige **Distribuir área por materias**, selecciona el periodo local anterior al ingreso y vincula las dos materias del currículo. Cada docente puede proponer la equivalencia de su materia. El responsable revisa el criterio y aprueba cada definitiva por separado.

Cada aprobación genera un aviso de **Nota reconocida por certificado** en **Campanita → Novedades** de la estudiante. Al tocarlo, **Mis resultados** abre la materia y el periodo aprobados. Por ejemplo, el certificado de Ciencias Naturales de Ana cubría Biología y Física. El colegio aprobó **4,0 en Biología del primer periodo**. Repetir la aprobación conservó un único aviso y **Física** siguió **pendiente de aprobación**, sin nota.

Si el colegio rectifica esa definitiva con permiso, motivo y soporte, la estudiante recibe **Nota del certificado rectificada**. En el caso de Ana, Biología de primer periodo pasó de **4,0 a 4,3**. Repetir el guardado dejó un solo aviso nuevo. Al tocarlo, Ana vio el **4,3** en Mis resultados. El expediente conservó el **4,0** en el historial y Física siguió pendiente.

Al aprobar Biología, Química sigue pendiente. La planilla y el boletín cuentan una definitiva por materia y periodo. También se puede distribuir un resultado ya aprobado en una materia si se incluye esa materia y se conserva su periodo. La aprobación previa mantiene su nota, responsable y fecha.

Para tomar la decisión, abre **Revisar equivalencia**, elige la materia del currículo del grado y un periodo local terminado antes del ingreso. Indica la definitiva en la escala del colegio o la categoría cuando el nivel usa escala visual. Explica el criterio aplicado a las competencias, las fechas cubiertas y las escalas. **Aprobar equivalencia** guarda la decisión individual, su responsable, la fecha y la configuración del SIEE usada. El expediente conserva el valor original y permite descargar el certificado.

Al aprobar una equivalencia que es la única definitiva del periodo, la planilla muestra **Definitiva externa**. Las actividades locales previas se conservan. El cálculo anual utiliza una sola definitiva por materia y periodo.

### Revisar dos propuestas tras un cambio de docente

Si cambia el docente asignado mientras una equivalencia está pendiente, su reemplazo puede abrir la planilla, seleccionar al estudiante y pulsar **Proponer alternativa**. La materia y el periodo corresponden a la propuesta pendiente. El reemplazo indica la nota y explica su criterio de conversión. El expediente conserva las dos propuestas con sus autores.

En **Matrículas → Matriculados → Ver ficha → Definitivas de otro colegio**, un responsable con permiso de aprobación que no haya presentado una propuesta revisa el certificado y los dos criterios. Pulsa **Elegir esta propuesta**, escribe el motivo y confirma. La ficha identifica la propuesta aprobada y la que quedó sin seleccionar, con el responsable y la fecha. Por ejemplo, si se elige el 4,2 del reemplazo para Matemáticas de primer periodo, el 4,0 del titular queda en el historial. El boletín y el cálculo anual usan una sola definitiva para ese periodo.

### Elegir entre la nota del colegio y la del certificado

Cuando Matemáticas ya tiene una definitiva de planilla o una valoración institucional aprobada y se aprueba un certificado para el mismo periodo, la ficha muestra las dos notas en la escala del colegio. El periodo queda **Pendiente de elegir definitiva** y la anual queda pendiente hasta resolverlo.

En **Definitivas de otro colegio**, abre **Elegir definitiva**, marca **Colegio** o **Certificado**, escribe el motivo y guarda. Se requieren gestión de matrículas y el permiso **Elegir la definitiva entre el colegio y el certificado**, con matrícula activa y año abierto. La planilla y el boletín de consulta reflejan la fuente elegida.

**Cambiar elección** permite revisar la decisión. El **Historial de elecciones** muestra ambas notas, cuál se eligió, el motivo, el responsable y la fecha en cada ocasión. Cuando se rectifica una de las dos definitivas aprobadas, el colegio vuelve a elegir con los valores vigentes.

Cada elección guardada genera un aviso en **Novedades** del estudiante. Al abrirlo, **Mis resultados** muestra la materia, el periodo, la definitiva vigente y su procedencia. Por ejemplo, si el colegio elige el certificado para Biología de primer periodo, Ana ve **Cuenta la nota del certificado** junto al **4,3**. Si el colegio vuelve a elegir la planilla, recibe un aviso nuevo que abre **Cuenta la nota del colegio** con **3,2**. Cada cambio queda en el historial y repetir su envío conserva un solo aviso por decisión. Física sigue pendiente aunque forme parte del mismo certificado de Ciencias Naturales.

Cuando el colegio aprueba **4,0 en Física de primer periodo**, Ana recibe un aviso de **Nota reconocida por certificado** que abre la fila de Física. Si después rectifica la nota a **4,2** con motivo y soporte, Ana recibe **Nota del certificado rectificada**. Al abrir ese aviso ve el 4,2 en Física y el 3,2 de la planilla en Biología. Cada decisión genera un solo aviso aunque se repita el guardado. El 4,0 original queda en el historial de Física.

Si Física también tenía una definitiva de planilla, el colegio debe elegir la fuente. En la prueba, cambió del **3,6 de la planilla** al **4,2 del certificado**. Ana abrió el aviso **El colegio eligió la definitiva** y vio **Cuenta la nota del certificado** junto al 4,2 de Física de primer periodo. Cuando el colegio volvió a elegir la planilla, recibió un solo aviso nuevo aunque se repitió el guardado. Al abrirlo vio **Cuenta la nota del colegio** junto al **3,6**. Las tres elecciones quedaron en el historial de Física. En Biología siguió contando el **3,2 de la planilla**.

En la prueba de traslado, Ana ingresó en tercer periodo. El certificado de Matemáticas acreditaba 80 y 90 sobre 100, que rectoría reconoció como 4,0 y 4,5 sobre 5. Mientras faltaban tercero y cuarto, la anual figuró pendiente. Con las definitivas locales de 3,5 y 4,8, el promedio simple fue **4,2**. El boletín final conservó la referencia a los dos periodos reconocidos.

### Rectificar una equivalencia aprobada

En **Matrículas → Matriculados → Ver ficha → Definitivas de otro colegio**, ubica la materia y el periodo, pulsa **Rectificar definitiva**, indica el nuevo valor, escribe el motivo y adjunta el soporte (PDF, JPG o PNG). La acción exige el permiso de gestión de matrículas y el de rectificar equivalencias. Se usa la escala guardada al aprobar el resultado. La matrícula debe estar activa y el año debe admitir cambios.

La ficha muestra la definitiva vigente y un **Historial de rectificaciones** con cada cambio, el valor anterior, el nuevo, responsables, fechas, motivo y soporte privado. El certificado de origen conserva el valor que se transcribió. La planilla, el boletín de consulta y el cálculo anual usan una sola definitiva por materia y periodo. Los boletines ya emitidos conservan su copia histórica.

En el escenario de ingreso en tercer periodo, Matemáticas de segundo pasó de **4,5** a **4,2**. Los cuatro periodos quedaron en **4,0**, **4,2**, **3,5** y **4,8**. Con el promedio simple y un decimal de la prueba, el anual quedó en **4,1**. Química conservó **3,8** y **4,2** en primero y segundo.

### Emitir el boletín rectificado

Una vez aprobada la rectificación de la equivalencia, abre **Boletines → Gestión de boletines**, elige la misma estudiante y el mismo periodo y pulsa **Generar boletín**. Cuando cambia una definitiva reconocida, la nueva revisión queda vinculada al último PDF emitido para esa matrícula y ese periodo. **Historial** muestra la materia, la nota anterior, la vigente y el enlace al PDF anterior para el personal con acceso al archivo. Volver a generar con los mismos datos devuelve la misma emisión.

En la prueba de segundo periodo, el PDF original contiene **Matemáticas 4,5** y **Química 4,2**. La revisión 2 contiene **Matemáticas 4,2** y **Química 4,2**. Publicar la revisión 2 la hace visible a la estudiante. El colegio conserva las dos emisiones y sus archivos originales.

Cuando el colegio cambia la fuente de la definitiva de un periodo ya emitido, vuelve a **Gestión de boletines**, selecciona la misma estudiante y el mismo periodo y pulsa **Generar boletín**. En la prueba de Ana, la revisión 1 de primer periodo conserva **Matemáticas 1,0 (colegio)**. Al elegir el certificado y generar el rectificado, la revisión 2 muestra **4,0 (certificado)**. En **Historial**, el personal con acceso al archivo puede abrir el PDF de la revisión 1 desde la revisión 2 y consultar ambas fuentes. Publicar el rectificado lo deja como la versión vigente para la estudiante.

#### Rectificar el boletín final por cambio de fuente

Si el colegio ya emitió el boletín final, el superadministrador puede reabrir excepcionalmente el año cerrado cuando no hay otro año en curso. Los periodos pueden seguir cerrados. En **Definitivas de otro colegio**, el personal autorizado elige la fuente y registra el motivo. Rectoría revisa la definitiva anual recalculada, aprueba de nuevo la promoción que perdió vigencia y confirma el cierre del año.

En **Gestión de boletines**, selecciona el año, el grupo, **Informe final anual**, la plantilla y la estudiante. Pulsa **Generar boletín**. En **Historial**, la nueva revisión incluye el cambio de fuente y de nota del periodo, la definitiva anual anterior y la vigente, y un enlace al PDF final que rectifica. Al publicarla, la nueva revisión queda vigente. Si se vuelve a generar con los mismos datos, se recupera la misma emisión.

En la prueba local, Matemáticas de Ana tenía **1,0** del colegio en primero y **4,5**, **3,5** y **4,8** en los demás periodos. El PDF final original muestra **3,4** con el redondeo institucional del promedio simple. Al elegir el **4,0** del certificado en primero, el promedio de los cuatro periodos pasa a **4,2**. La revisión 2 muestra ese resultado y enlaza con la revisión 1, cuyo PDF conserva el 3,4.

### Certificado en trámite

Desde **Matrículas → Matriculados → Ver ficha → Definitivas de otro colegio → Registrar certificado en trámite**, indica la fecha de ingreso, la materia, los periodos cursados en el colegio anterior, el responsable y la fecha de seguimiento. Puedes seleccionar varios periodos para la misma materia. La planilla y el boletín muestran la definitiva pendiente. La estudiante puede cursar y recibir notas del periodo actual.

Cuando llegue el documento, usa **Registrar certificado**. Adjunta el archivo una vez y añade un resultado por cada periodo que cubre. En cada fila, elige el seguimiento que corresponde. La ficha muestra **Certificado recibido, pendiente de aprobación**. La persona autorizada revisa el resultado original, registra la equivalencia en la escala del colegio y la aprueba. Cada periodo conserva su propia fecha y responsable de aprobación.

En la prueba local, una estudiante ingresó en tercero con Matemáticas de primero y segundo en trámite. Recibió **3,5** en tercero mientras esperaba. Un solo certificado sustentó **4,0** en primero y **4,5** en segundo. Al aprobar primero, segundo continuó pendiente. Con **4,8** en cuarto, la definitiva anual fue **4,2**.

### Materia sin equivalencia en el certificado

En **Definitivas de otro colegio**, abre el certificado recibido y elige **Marcar materia sin equivalencia**. Selecciona la materia del currículo del colegio y los periodos anteriores al ingreso que requieren valoración. Registra el motivo, el responsable y la fecha de seguimiento. Esta decisión requiere permiso para aprobar equivalencias y queda auditada por periodo.

En **Valoraciones de ingreso**, selecciona esa materia. Para cada periodo, quien registra la valoración debe adjuntar el soporte e indicar el motivo y la nota propuesta. Quien tiene permiso para aprobar revisa la evidencia y registra el criterio y la definitiva. La planilla y el boletín mantienen pendiente cada periodo hasta su propia aprobación. Mientras tanto el estudiante puede recibir notas del periodo que está cursando.

En la prueba con la misma estudiante, Matemáticas conservó **4,0** y **4,5** en primero y segundo. Química quedó pendiente en ambos. Tras aprobar **3,8** en primero, segundo siguió pendiente. Al aprobar **4,2** en segundo, con **4,0** en tercero y cuarto, Química cerró en **4,0** anual y Matemáticas conservó su **4,2** anual.

## Ingreso con periodos anteriores pendientes

En **Matrículas → Matriculados → Ver ficha → Valoraciones de ingreso**, indica la fecha de ingreso y elige una materia. La ficha muestra los periodos terminados antes de esa fecha. Si el expediente ya tiene una fecha de ingreso registrada mediante un certificado o una valoración, se utiliza esa misma fecha.

1. Abre **Registrar valoración** en el periodo correspondiente. Indica la definitiva propuesta en la escala del colegio, explica el motivo y las competencias valoradas, y adjunta la evaluación o rúbrica en PDF, JPG o PNG.
2. **Guardar para revisión** deja la propuesta y su soporte en el expediente. La nota oficial del periodo sigue pendiente.
3. Con el permiso de aprobación, abre **Revisar valoración**, consulta el soporte, verifica la definitiva e indica el motivo de la decisión. **Aprobar valoración** incorpora el resultado individual a la planilla y al boletín. El expediente conserva ambas decisiones con sus responsables y fechas.

Cada materia y periodo se resuelve por separado. La planilla identifica el resultado como **Valoración institucional**. El cálculo anual conserva los periodos requeridos y sus pesos. En la prueba, Matemáticas de primero quedó en 3,8 mientras segundo seguía pendiente. Tras aprobar 4,2 en segundo y registrar 4,4 y 4,0 en tercero y cuarto, el promedio anual fue 4,1.

Rectoría tiene los permisos de registro y aprobación. El colegio puede delegarlos por separado en su matriz. Las solicitudes con notas previas en la materia y el periodo requieren revisar los antecedentes. Los soportes se consultan desde la ficha con permiso.

### Definitivas en periodos cerrados

En **Matrículas → Matriculados → Ver ficha → Definitivas en periodos cerrados**, abre **Nueva autorización individual**. Selecciona la materia, el periodo cerrado y el responsable que registrará la nota. Escribe el motivo y adjunta el soporte en PDF, JPG o PNG. La matrícula debe estar activa y el año debe estar en curso.

El responsable abre la misma ficha, pulsa **Registrar definitiva** y guarda el valor o la categoría de la escala del colegio. El expediente conserva quién autorizó, quién registró, las fechas, el motivo, el soporte y la definitiva anterior cuando existía. La nota se incorpora como resultado institucional del periodo. Las actividades y las notas de los demás estudiantes conservan su historial.

La autorización se usa una vez. Antes de su uso se puede revocar indicando el motivo. Si la materia ya tiene una equivalencia aprobada, una valoración o un trámite de traslado, se revisa ese antecedente en su apartado correspondiente. En la prueba local, Ana recibió **4,0** en Matemáticas de primero, el periodo siguió cerrado, su compañero quedó pendiente y el segundo periodo de Ana conservó su estado.

Para corregir esa nota, abre **Autorizar rectificación** en la autorización original. La ficha muestra la materia, el periodo y la nota vigente. Quien autoriza selecciona un responsable con permiso para rectificar valoraciones, escribe el motivo y adjunta el soporte de esta corrección. La nota anterior sigue vigente hasta que ese responsable abra **Registrar rectificación** y guarde la nueva definitiva.

En la prueba de Matemáticas de Ana, la primera autorización documentó el **4,0** y la segunda dejó **3,5** como única definitiva vigente del primer periodo. En la ficha se pueden consultar ambos valores y sus soportes. El periodo siguió cerrado para el grupo.

**Boletín del periodo después de la rectificación.** En **Observaciones y emisión de boletines**, selecciona el grupo, el primer periodo, la plantilla y únicamente a Ana. Pulsa **Generar boletín**. Mientras la rectificación esté pendiente de registro, generar de nuevo recupera la revisión 1 con **4,0**. Una vez registrado el **3,5**, se puede emitir la revisión 2 con la observación que ya tenía el original. El periodo sigue cerrado durante todo el trámite.

En **Historial**, el personal con acceso al archivo puede descargar ambas versiones. La revisión 2 muestra el cambio en Matemáticas y enlaza al PDF de la revisión 1. Si el primero ya estaba publicado, Ana sigue viendo ese boletín hasta que el colegio publique el rectificado. A partir de entonces ve la revisión 2. Volver a generar con los mismos datos recupera esa misma emisión.

**Si el colegio ya emitió el boletín final**, el superadministrador debe autorizar la reapertura excepcional del año. Los periodos del grupo siguen cerrados. En la ficha de Ana, el responsable registra el cambio con una nueva autorización individual, su motivo y su soporte. Rectoría revisa la anual, aprueba de nuevo la promoción y cierra el año. En **Observaciones y emisión de boletines**, selecciona **Final**, la plantilla y a Ana para generar el rectificado.

| Matemáticas de Ana | Primer periodo | Segundo | Tercero | Cuarto | Definitiva anual |
| --- | ---: | ---: | ---: | ---: | ---: |
| Final original · revisión 1 | 4,0 | 4,5 | 3,5 | 4,8 | 4,2 |
| Final rectificado · revisión 2 | 3,5 | 4,5 | 3,5 | 4,8 | 4,1 |

En esta prueba el colegio usó promedio simple y un decimal. Cada periodo aportó una vez. El promedio rectificado fue 4,075 y el boletín mostró **4,1**. El historial enlaza la revisión 2 con la revisión 1 y muestra tanto el cambio del primer periodo como el de la anual. El PDF original conserva el 4,2.

### Rectificar una valoración institucional aprobada

En la ficha de la estudiante, abre **Valoraciones de ingreso**, elige la materia y localiza el periodo. Con el permiso **Rectificar una valoración institucional aprobada con soporte**, pulsa **Rectificar valoración**, registra la definitiva en la escala de la aprobación original, escribe el motivo y adjunta el soporte. El historial guarda ambas decisiones, sus responsables, fechas y documentos. La planilla y el cálculo anual usan la decisión vigente.

En la prueba con Ana, Química de segundo pasó de **4,2** a **4,0** y Matemáticas conservó **4,2**. Al generar otra vez el boletín de segundo se emite la revisión 3, vinculada a la revisión 2. Las dos emisiones anteriores conservan sus PDF.

## Cambio de grado durante el año

En **Matrículas → Matriculados → Ver ficha → Trayectoria académica**, elige **Corregir grado o grupo**. Selecciona el grupo de destino, indica la fecha efectiva y explica el motivo. El expediente registra quién hizo el movimiento y permite adjuntar el acta.

Si se cambia de grado, el sistema revisa cada periodo cerrado que terminó antes de la fecha efectiva. Cuando ambos grados comparten la misma materia del catálogo, la planilla de destino muestra **Definitiva del grado anterior**. Las actividades y sus notas se consultan en el historial del grupo de origen. Cada periodo cuenta una sola vez en el cálculo anual.

Por ejemplo, al pasar de primero a segundo al comenzar el tercer periodo, Matemáticas conserva sus definitivas de primero y segundo periodo. Si Química aparece por primera vez en segundo grado, esos dos periodos quedan **pendientes de valoración**. Para resolver uno, abre **Valoraciones de ingreso y cambio de grado → Cambio de grado**, elige Química y el periodo. Registra el motivo y el soporte. La aprobación incorpora esa definitiva a la planilla y al boletín. El tercer periodo se califica con las actividades de segundo grado.

### Reconocer una equivalencia interna

En **Matrículas → Matriculados → Ver ficha → Equivalencias internas**, el responsable elige la materia y el periodo de destino. El selector de origen muestra las materias del grupo anterior que tienen una definitiva calculada para ese periodo y que no forman parte del grupo de destino. Al seleccionar una, se muestra su nota. El responsable escribe por qué corresponde reconocerla y pulsa **Reconocer definitiva**.

La acción requiere gestión de matrículas y el permiso **Reconocer equivalencias internas por cambio de grado**. Se aplica a una matrícula activa en un año abierto y a un periodo cerrado anterior al cambio. El reconocimiento conserva el valor de origen y requiere escalas compatibles. Una materia que ya tiene una valoración o un certificado en trámite se resuelve en ese trámite. La ficha guarda las materias, el periodo, la nota, el motivo, el responsable y la fecha.

Ana obtuvo **4,0 en Lengua Castellana** en el primer periodo de Primero. Al pasar a Segundo, el colegio reconoció esa definitiva en **Lenguaje**. Las actividades originales quedaron en Primero, Lenguaje contó una sola vez en el boletín y en la anual, y **Química siguió pendiente de valoración**.

Al aprobar la equivalencia, la estudiante recibe un aviso en **Campanita → Novedades**. Aunque el responsable repita la aprobación, aparece un solo aviso. Al tocarlo, **Mis resultados académicos** resalta Lenguaje del primer periodo y muestra **4,0** junto a **Reconocida desde Lengua Castellana**. El aviso está disponible en la cuenta de la estudiante mientras tenga acceso al resultado.

Si el colegio registra una valoración para Química, la materia sigue pendiente hasta que el responsable la aprueba. En la prueba con Ana se propuso **3,6** y se aprobó **3,8**. La campanita muestra un solo aviso de **Valoración del colegio aprobada**, incluso si se repite la aprobación. Al tocarlo, se resalta **Química del primer periodo** con la nota aprobada. La equivalencia de Lenguaje conserva su **4,0** y su propio aviso.

Si el colegio rectifica esa valoración con permiso, motivo y soporte, Ana recibe **Valoración del colegio rectificada** en Novedades. Cada rectificación genera un aviso y repetir el mismo guardado conserva ese único aviso. En la prueba, Química de primer periodo pasó de **3,8 a 4,1**. El enlace abrió el **4,1** en Mis resultados, el expediente conservó el **3,8** en el historial y Lenguaje siguió en **4,0**.

## Cambio de grupo durante un periodo

En **Matrículas → Matriculados → Ver ficha → Trayectoria académica**, registra el nuevo grupo y la fecha efectiva. Ese día empieza el tramo de destino. Para las materias compartidas, la ficha habilita **Consolidar periodo por cambio de grupo**. Allí aparecen las actividades cursadas en cada grupo, con su fecha, nota y peso. Cada calificación conserva su actividad original.

En una planilla ponderada, cada tramo conserva la proporción entre los pesos de las actividades aplicables. En la prueba de Matemáticas, el grupo A tenía un taller de 3,0 con peso 20 y problemas de 5,0 con peso 30. El resto correspondía a una actividad posterior al traslado. El subtotal fue (3 × 20 + 5 × 30) / 50 = **4,2**. En B aplicaron un laboratorio de 4,0 con peso 60 y una sustentación de 2,0 con peso 20. Su subtotal fue **3,5**.

Quien tenga el permiso de aprobar valoraciones indica cuánto aporta cada tramo según el criterio del colegio. **Calcular propuesta** permite revisar la definitiva antes de aprobarla. Un reparto de 40 % y 60 % dio **3,78**, presentado como **3,8**. La aprobación guarda las evidencias, los porcentajes, el motivo, el responsable y la fecha. El boletín y la anual usan esa única definitiva para el periodo. Si falta una nota aplicable o la aprobación, la definitiva sigue pendiente.

### Asignar un taller anterior al traslado

En la ficha de la matrícula, abre **Consolidar periodo por cambio de grupo** y busca el tramo de destino. Con el permiso de registrar valoraciones, **Asignar actividad de apoyo** permite elegir una actividad anterior a la llegada, indicar el motivo y fijar la fecha de entrega. La opción aparece para materias compartidas con actividades elegibles y periodo abierto. El registro identifica a la persona que asignó el apoyo y cuándo lo hizo.

En la planilla del docente, la celda de esa estudiante pasa de **No aplica** a **Pendiente de apoyo** y muestra la fecha de entrega. Al guardar la nota pasa a **Apoyo calificado**. Las demás matrículas siguen sus propios tramos y actividades. Mientras falte la nota del taller, el subtotal del tramo y la aprobación quedan pendientes.

En el ejemplo de Matemáticas, un **5,0** en el taller anterior de B, con peso del 20 %, lleva su subtotal de **3,5 a 3,8**. A conserva su **4,2**. Al calcular con los mismos aportes (40 % de A y 60 % de B), la ficha muestra **3,8 sin el apoyo** y **4,0 con el apoyo**. Aprobar fija una sola definitiva para el boletín y el cálculo anual.

## Plan pendiente después de la matrícula

El seguimiento por módulo reúne los pendientes operativos de matrículas y las cinco etapas propuestas para la trayectoria del estudiante. [Pendientes de matrículas y trayectoria académica](pendientes-matriculas-y-trayectoria.md)

El cambio de grado durante la inscripción conserva su propio procedimiento de revisión documental. La corrección administrativa de una matrícula confirmada ya está disponible en el entorno local. Las materias que requieren una equivalencia entre asignaturas distintas siguen sujetas a decisión académica.

Las definitivas externas aprobadas ya se reflejan en la planilla, el cálculo anual y los boletines. El ingreso sin notas previas ya admite valoración institucional por materia y periodo. El cambio interno de grado ya conserva las definitivas de materias comunes y admite la valoración de materias nuevas. Los cambios de grupo durante un periodo ya admiten consolidación individual con ponderación y aprobación. El colegio puede asignar actividades de apoyo individuales anteriores al traslado. El seguimiento del certificado en trámite está disponible por materia y periodo. Las materias sin equivalencia en el certificado ya admiten revisión y valoración individual con soporte. La promoción anticipada de primer periodo ya cuenta con un expediente, consentimiento, recomendación y acta. Quedan por revisar la matriz de permisos para movimientos posteriores y las rectificaciones documentales por otras causas. [Promoción anticipada](promocion-y-reprobacion.md#promoción-anticipada) [Plan de novedades académicas y reconocimiento de resultados](plan-novedades-academicas-y-reconocimiento-de-resultados-2026-11-11.md)

Consulta [[../08-casos-de-uso/CU-003-pre-matricula-desde-portal|Inscripción de la familia]], [[../08-casos-de-uso/CU-002-matricular-estudiante|Revisión y confirmación por el colegio]] y [[admisiones]]. El procedimiento técnico de operación del correo está en `colegio-saas-backend/docs/INGRESO_ESTUDIANTIL.md`.

## Validaciones de envío

El borrador y el envío toman como fecha máxima el día actual del colegio. Con el rango desactivado se puede enviar la inscripción de quien nació hoy o en una fecha anterior de este año. Su edad registrada es 0 años. Con el rango activado, el envío comprueba los límites del grado. Si el colegio autoriza otro grado, la revisión aplica la regla del destino.

- **RN-MA-013 — Guardado y envío.** La modalidad actual guarda borradores y cargas individuales en el servidor. El envío final exige datos y documentos válidos, aceptación vigente y un identificador de reintento que evita duplicar el envío. Si falla, el expediente conserva su avance guardado y las versiones previas.
- **RN-MA-014 — Datos requeridos.** El envío exige grado, primer nombre y apellido, nacimiento, identificación, celular, residencia, datos del representante y los campos adicionales obligatorios de la convocatoria. Los espacios en blanco no satisfacen campos requeridos. Segundo nombre y segundo apellido son opcionales.
- **RN-MA-015 — Política de edad.** Fecha de nacimiento válida y no futura. Edad en años cumplidos a la fecha actual en la zona horaria institucional. Un único rango institucional permanente por grado estable, con mínimo y máximo inclusivos; deshabilitado significa sin límite de edad para ese grado. No hay fecha de corte configurable, exclusión automática por nacer en el año actual ni copia anual de rangos. Para solicitudes ya enviadas rige la constancia de RN-MA-019; cambiar nacimiento o grado de destino exige revalidación.
- **RN-MA-016 — Correspondencia documental.** El documento de identidad debe ser común a todos los grados y admitir solo los formatos de identidad permitidos (PDF, JPG o PNG). Si el colegio activa el cotejo automático, el sistema compara nombres, número y fecha de nacimiento con el archivo legible. Una discrepancia impide el envío. Con el cotejo desactivado, el colegio contrasta los datos al revisar el archivo.
- **RN-MA-017 — Ubicación:** Colombia por defecto, catálogo DIVIPOLA local, departamento/municipio dependiente validados por código. País/región/ciudad libres para domicilio extranjero. Fuente: [DANE / Datos Abiertos](https://www.datos.gov.co/Mapas-Nacionales/DIVIPOLA-C-digos-municipios/gdxc-w37w), consulta 10-10-2026.

Operación: dependencias OCR/Poppler y límites PHP/proxy documentados en el runbook backend. Pruebas OCR con identidades sintéticas, nunca documentos personales en el repositorio. Sin cuentas de representante legal.

## Política institucional de matrículas — decisión aceptada el 14 de octubre de 2026

Esta sección es la fuente canónica de la política aceptada. Actualiza las referencias anteriores a edades por convocatoria/fecha de referencia y al aviso por convocatoria. Su incorporación documental no acredita despliegue en producción, pruebas de correo real ni selección de edades para un colegio.

### Ubicación, alcance y permisos

**RN-MA-018 — Configuración institucional:** la pantalla se encuentra en **Ajustes institucionales > Configuración de matrículas** y tiene un acceso directo desde **Matrículas por enlace**. Ambos accesos abren el mismo formulario y exigen `ingreso.configurar` más la capacidad `academico`, también en servidor. El rector puede delegar el permiso según la matriz vigente; no se crean usuarios de acudiente ni se concede al solicitante acceso a Ajustes.

El formulario reúne los rangos de edad por grado, el aviso de privacidad y la política de tratamiento de datos del colegio. Las convocatorias mantienen su año, fechas de apertura/cierre, grados ofrecidos, cupos, campos, requisitos y vencimiento fijo opcional del acceso privado. Esos parámetros de convocatoria no crean políticas institucionales independientes.

### Rangos permanentes y cálculo de edad

- Existe una sola configuración de edad por colegio y grado de identidad estable. No pertenece al grado de un año lectivo concreto ni se duplica por convocatoria. Crear o copiar un año reutiliza la misma política, sin copiar rangos ni pedir que se definan de nuevo.
- Cada grado permite habilitar o deshabilitar su rango. Habilitado requiere mínimo y máximo en años cumplidos, con mínimo menor o igual al máximo; ambos extremos son inclusivos. Fuera del rango se bloquea el envío o el cambio de grado que requiera una nueva validación.
- Deshabilitado significa **sin límite de edad** para ese grado; no activa un rango oculto o predeterminado. Se conserva la validación de una fecha de nacimiento válida y no futura.
- La edad se calcula a la fecha actual del colegio en su zona horaria institucional, considerando si ya ocurrió el cumpleaños. No se usa la fecha local del navegador, una fecha de corte arbitraria, el inicio/fin del año ni una fecha elegida en la convocatoria. El servidor es autoritativo.
- Los rangos concretos los decide el colegio. Esta documentación no asigna edades reales ni deduce límites a partir del nombre del grado.

### Solicitudes enviadas y correcciones

**RN-MA-019 — Constancia de edad validada:** cuando un envío supera las validaciones se conserva una instantánea de la fecha de nacimiento y del grado de destino validados, junto con la evidencia del cálculo y de la política aplicada: edad, fecha y zona horaria de evaluación, rango aplicado o estado sin límite. La constancia pertenece al expediente enviado, no a las selecciones locales ni al registro mínimo previo al envío.

Si una corrección mantiene esa misma fecha de nacimiento y ese mismo grado, se conserva la validación del envío aceptado. Cumplir años mientras se revisa la solicitud o editar después la política del colegio no invalida esa constancia ni impide corregir otros datos o documentos. Esto también protege una validación realizada cuando el grado no tenía límite de edad.

Cambiar la fecha de nacimiento o el grado de destino, incluido un grado propuesto por el colegio, obliga a validar nuevamente con la fecha actual institucional y la política vigente para ese grado. La nueva constancia se registra al aceptar el envío o el cambio de grado. Un intento fallido conserva la constancia anterior. Una solicitud aún no enviada no tiene esta protección. La constancia de edad no omite requisitos documentales, cupos ni la validación del consentimiento vigente.

### Aviso institucional y consentimiento versionado

**RN-MA-020 — Aviso vigente al enviar.** El aviso de privacidad y la política de tratamiento de datos se administran por colegio en Configuración de matrículas. La versión aceptada identifica los textos presentados. Tras el primer guardado institucional, todas sus convocatorias usan ese aviso; editar una convocatoria no crea otro texto independiente. El envío registra la aceptación vinculada a la versión y al texto efectivamente presentados, con la fecha de aceptación.

Al pulsar **Enviar inscripción**, también en un reenvío por correcciones, el servidor compara la versión aceptada con la vigente. Si el aviso cambió mientras el formulario estaba abierto, detiene el envío antes de darlo por recibido, muestra el aviso actualizado y exige una nueva aceptación explícita. La aceptación anterior no autoriza el texto nuevo ni se marca automáticamente. Los datos y documentos ya guardados siguen disponibles en el expediente para reintentar el envío, conforme a RN-MA-013. La evidencia de consentimientos anteriores se conserva; guardar un aviso nuevo no los reescribe.

### Transición desde valores de convocatoria

**RN-MA-021 — Adopción explícita sin suposiciones:** hasta el primer guardado institucional se conservan los valores heredados de rangos y avisos de las convocatorias existentes. Abrir la pantalla o consultar una convocatoria no cuenta como guardado ni reemplaza esos valores. El primer guardado explícito establece la política compartida para las convocatorias y años siguientes, respetando las constancias de solicitudes enviadas.

El formulario solo sugiere valores existentes cuya correspondencia con el grado estable y cuyo contenido sean inequívocos. Una sugerencia no es una adopción automática. Si los valores heredados discrepan —incluido un rango frente a una configuración sin límite o varios textos de aviso— se muestran los conflictos y se exige elegir o definir el valor institucional en **ese mismo formulario**, antes de guardar. No se elige por antigüedad, por año, por mayoría ni por coincidencia de nombres. Si faltan datos suficientes, no se inventan edades ni un aviso: el colegio debe definirlos. Las antiguas fechas de referencia no se trasladan como fechas de corte a la política nueva.

Durante la transición, el consentimiento identifica el aviso efectivo que se mostró al solicitante. Si el primer guardado institucional cambia ese aviso mientras el formulario está abierto, se aplica la detección de cambio y nueva aceptación de RN-MA-020.

### Criterios de aceptación de esta política

Estos escenarios describen resultados requeridos; no son un reporte de pruebas ejecutadas.

| Escenario | Resultado requerido |
| --- | --- |
| Acceso desde Ajustes o desde Matrículas por enlace | Mismo formulario, `ingreso.configurar` delegable y plan `academico`; sin usuarios de acudiente. |
| Nuevo año o convocatoria con el mismo grado estable | Usa la política institucional existente, sin copia anual ni nuevos rangos. |
| Edad exactamente en un extremo del rango; rango deshabilitado | Ambos extremos se aceptan; deshabilitado no limita la edad. |
| Navegador y colegio tienen fechas distintas | La fecha de la zona horaria institucional determina los años cumplidos. |
| Corrección tras cumpleaños o cambio de política, sin cambiar nacimiento/grado | Conserva la constancia validada del envío. |
| Corrección de nacimiento o cambio de grado de destino | Revalida con fecha actual y política vigente; un fallo conserva la constancia previa. |
| Aviso cambia antes de enviar, incluido el primer guardado institucional | Detiene el envío y pide aceptar expresamente la versión actualizada. |
| Valores heredados inequívocos o en conflicto | Los primeros solo se sugieren; los conflictos se resuelven en el mismo formulario antes del primer guardado. |
