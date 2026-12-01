---
titulo: "CU-002: Aprobar y matricular un estudiante nuevo"
modulo: 04-procesos-academicos
tipo: caso-de-uso
estado: implementado-local
tags: [caso-de-uso, matricula, ingreso]
---

# CU-002 — Revisar la inscripción y confirmar el grupo

**Actor principal.** El personal autorizado del colegio. El expediente llega desde el [portal de inscripción](CU-003-pre-matricula-desde-portal.md) con el estado `enviada`. El personal necesita acceso al expediente y el permiso de cada operación.

## Recorrido del colegio

1. Abrir **Matrículas → Solicitudes → Ver expediente**. Comprobar el grado solicitado y revisar la última versión de los archivos correspondientes a ese grado.
2. Pulsar **Aprobar documento** para cada archivo conforme. Para pedir una corrección, señalar el dato o documento, escribir el motivo y fijar el plazo. La familia corrige y reenvía con el mismo PIN. Si el colegio cambia el grado antes de confirmar, necesita `ingreso.cambiar_grado`, debe registrar el motivo y revisar la edad y los requisitos del nuevo grado.
3. Pulsar **Validar documentación**. El sistema comprueba los documentos obligatorios, las aprobaciones y las correcciones pendientes. Al pasar a `validada`, registra el aviso **Tu documentación fue validada** para su envío por correo. La aprobación individual del último archivo deja esta validación pendiente.
4. Pulsar **Admitir estudiante** y confirmar la decisión. La admisión requiere el expediente validado y cupo del grado si la convocatoria lo limita. La solicitud pasa a `aprobada`, se comunica la admisión y queda pendiente la asignación de grupo. El colegio también puede comunicar espera o rechazo con un motivo.
5. Seleccionar un grupo activo del grado aprobado y pulsar **Confirmar matrícula**. En una distribución por propuesta, el operador revisa los grupos antes de confirmar. El servidor vuelve a comprobar los cupos y el año. Una propuesta por sí sola no reserva plazas.
6. Comprobar el estado `matriculada` y el grupo asignado. Para un estudiante nuevo, la confirmación crea la cuenta y la matrícula y genera los correos de acceso y de grupo confirmado. La contraseña temporal vence a las 72 horas y el estudiante debe cambiarla al ingresar. Una renovación válida conserva la cuenta y añade la matrícula del nuevo año.

## Criterios de aceptación

- Si falta un documento exigible o queda una corrección pendiente, la acción de validar se bloquea.
- Si el cupo del grupo se ocupa después de la propuesta, la confirmación se rechaza. Repetir una confirmación ya aceptada para el mismo grupo conserva una sola matrícula.
- `ingreso.ver` se exige junto con `ingreso.revisar` para revisar y validar, `ingreso.decidir` para admitir y `ingreso.asignar` para confirmar.
- Tras confirmar la matrícula, una corrección de ubicación con efectos en notas e historial pertenece al plan de trayectoria pendiente de revisión.

[Guía de matrículas por enlace](../04-procesos-academicos/matriculas.md) · [Plan de trayectoria académica](../04-procesos-academicos/plan-novedades-academicas-y-reconocimiento-de-resultados-2026-11-11.md)
