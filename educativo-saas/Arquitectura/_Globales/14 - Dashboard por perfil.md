# Dashboard por perfil

El dashboard de colegio obtiene sus tarjetas mediante `GET /api/dashboard/resumen`. El superadministrador usa `GET /api/platform/dashboard/resumen` en la plataforma y el resumen del colegio al entrar en una institución. El servidor determina las secciones según la sesión, los permisos y el plan. Los enlaces de navegación se construyen con esos mismos permisos.

| Perfil | Contenido del dashboard |
| --- | --- |
| Rectoría y administración del colegio | Estudiantes, docentes y grupos activos, distribución por nivel, asistencia semanal y diaria, estado de matrículas, pendientes, próximos eventos y avisos institucionales. |
| Estudiante | Clases de Aula, asistencia propia, eventos visibles y accesos a sus módulos. La familia usa esta misma cuenta. |
| Docente y director de grupo | Clases de Aula, asistencia de las asignaciones, grupos dirigidos, pendientes, eventos, avisos y registros del usuario. |
| Coordinación académica, de convivencia y combinada | Año lectivo en curso, asistencia, pendientes, avisos, actividad y funciones de convivencia según los permisos efectivos. |
| Secretaría y otros roles del colegio | Estado de matrículas y pendientes cuando corresponda, eventos visibles, avisos, actividad personal y accesos autorizados. |
| Superadministración de plataforma | Colegios por estado y plan, planes activos y los cuatro colegios más recientes. Las sedes se excluyen de los conteos de colegios. |

## Cómo se cuentan las cifras

Cada estudiante cuenta una vez cuando tiene una matrícula activa en el año en curso y una cuenta activa. La distribución usa el nivel del grado de su grupo y muestra también los niveles activos sin estudiantes. El total de estudiantes es la suma de los niveles. Los grupos se cuentan por su estado activo en ese mismo año. Si aún no hay año en curso, ambos conteos dan cero. El personal docente se cuenta por cuenta activa con rol docente en el colegio, incluso si todavía no tiene clases asignadas.

## Carga y actualización

El navegador comparte el resumen de todas las tarjetas y lo conserva en memoria. Durante 60 segundos puede volver al dashboard sin repetir la petición. Los cambios relevantes invalidan el resumen mediante el mecanismo de tiempo real. Con el dashboard visible hay una actualización de respaldo cada cinco minutos. En el servidor, el resumen calculado dura hasta 90 segundos. El colegio, el usuario, los roles, los permisos efectivos y el plan determinan qué resultado se puede reutilizar.

Las dos semanas de asistencia se incluyen en el resumen. Elegir un día fuera de esas semanas pide únicamente esa fecha. El detalle de un evento o un expediente se consulta al abrirlo. La sesión, las notificaciones de la cabecera y el selector de colegio o sede pertenecen a la navegación general y tienen su propia carga.

## Próximos pasos por módulo

### Borradores y caché

Al volver a una pestaña visible, el navegador registra otra vez su última ruta aunque siga en el mismo dashboard. La escritura de `work-drafts` pasa por la invalidación general de caché. Queda pendiente omitir el guardado cuando la última pantalla activa del usuario y del contexto sea la misma, y excluir las escrituras privadas de borradores de esa invalidación. La prueba de aceptación consiste en alternar entre plataforma y colegio, comprobar las peticiones en la red y verificar que un formulario con cambios siga recuperándose.

### Tarjetas por perfil

Las tarjetas visibles ya tienen fuente real. «Mis módulos» y las funciones de convivencia describen accesos concedidos. La antigua plantilla de comercio electrónico quedó fuera de la ruta del dashboard.

| Prioridad propuesta | Ampliación | Fuente y criterio de aceptación |
| --- | --- | --- |
| 1. Convivencia | Convertir los accesos actuales en una vista de trabajo con casos pendientes, cuando se defina qué estados requieren acción. | Usar el observador y las decisiones de convivencia. Un director de grupo debe recibir solo los casos de sus grupos y cada contador debe abrir su lista filtrada. |
| 2. Docencia | Incluir entregas pendientes de calificar si se prioriza ese indicador. | Calcular en Aula por asignación del docente. Calificar una entrega debe actualizar el contador. |
| 3. Estudiante | Incorporar próximas entregas si se prioriza esa tarjeta. | Incluir recursos publicados y visibles para el grupo, con fecha límite y estado personal de entrega. |

Cada ampliación se incorporaría al resumen del perfil y a sus reglas de actualización. La comprobación incluiría permisos, aislamiento entre colegios, estado vacío y una única petición al entrar.
