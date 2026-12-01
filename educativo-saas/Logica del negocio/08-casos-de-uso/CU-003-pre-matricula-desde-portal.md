---
titulo: "CU-003: Solicitud de matrícula desde portal público"
modulo: 04-procesos-academicos
tipo: caso-de-uso
estado: implementado-local
tags: [caso-de-uso, pre-matricula, portal, pin]
---

# CU-003 — Solicitud y seguimiento de la inscripción

**Actor principal.** La familia del aspirante. Necesita el enlace que comparte el colegio, los datos de identificación del estudiante y acceso a su correo individual. El colegio debe haber habilitado la convocatoria para un año planificado o en curso.

## Recorrido de la familia

1. Abrir el enlace de la convocatoria y pulsar **Solicitar PIN**. Indicar primer nombre, primer apellido, tipo y número de identificación y correo. El grado se puede completar más adelante. El radicado `MAT-…` permite identificar el trámite ante el colegio.
2. Esperar a que el colegio pulse **Activar y entregar PIN**. El correo contiene el PIN de ocho dígitos. Si la convocatoria tiene vencimiento, indica la fecha y hora.
3. Entrar a **Inscripciones y matrículas** con tipo de documento, número y PIN. El portal abre el expediente correspondiente.
4. Completar los datos personales, residencia, contacto y representante. Diligenciar los adicionales que haya solicitado el colegio. **Guardar avance** permite continuar después con los datos guardados. Los archivos cargados también permanecen en el expediente.
5. Completar el grado si quedó pendiente, adjuntar los documentos aplicables, revisar la política de tratamiento de datos y aceptar el aviso vigente. Al pulsar **Enviar inscripción**, un envío válido queda en `enviada` y genera el aviso de recepción.
6. Consultar el estado en el mismo portal con el PIN vigente. Si el colegio solicita una corrección, revisar el motivo y el plazo, modificar los elementos señalados y reenviar. La revisión conserva el historial de versiones.
7. La familia recibe avisos separados cuando el colegio valida la documentación, admite al estudiante y confirma el grupo. En un alta nueva, la confirmación de matrícula genera también el correo de acceso a la cuenta estudiantil.

## Casos que cambian el recorrido

- Si el colegio activó el cotejo automático del documento de identidad, una discrepancia puede impedir el envío. Con revisión manual, el personal del colegio comprueba los datos del documento recibido.
- Si cambia el aviso de privacidad antes de enviar, la familia debe leer y aceptar la versión vigente. El avance guardado sigue disponible.
- Una vez enviada la inscripción, el colegio debe autorizar y motivar los cambios de grado. La familia puede consultar el grado solicitado y el definido por el colegio.

[Revisión y confirmación por el colegio](CU-002-matricular-estudiante.md) · [Guía de matrículas por enlace](../04-procesos-academicos/matriculas.md)
