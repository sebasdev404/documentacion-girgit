---
titulo: Nivelaciones y habilitaciones
modulo: procesos-academicos
tipo: proceso
estado: borrador
tags: [nivelacion, habilitacion, recuperacion, plan-de-mejoramiento]
---

# Nivelaciones y habilitaciones

Procesos de recuperación cuando un estudiante pierde una materia. Difieren en el momento del año en que se ejecutan.

## Conceptos

| Concepto | Cuándo se dispara | Alcance |
| --- | --- | --- |
| **Nivelación** | Al cierre de un periodo académico, si el estudiante perdió una materia. | Recupera la nota del periodo. |
| **Habilitación** | Al cierre del año lectivo, si el estudiante perdió una materia en el cómputo anual. | Recupera la nota anual de la materia. |

## Flujo principal

### Nivelación

1. Al cierre del periodo, el sistema identifica los estudiantes que perdieron alguna materia.
2. Para cada caso, se genera automáticamente un proceso de nivelación asociado a la materia y al periodo.
3. El docente titular registra la nota de la nivelación.
4. El sistema determina si el estudiante aprueba o no según la configuración del colegio (nota mínima, regla específica de nivelación si aplica).
5. Si aprueba, la nota del periodo queda corregida o se marca como recuperada según política del colegio.
6. El proceso queda registrado en el historial académico del estudiante.

### Habilitación

1. Al cierre del año lectivo, el sistema identifica los estudiantes con materias perdidas en el cómputo anual.
2. Genera automáticamente el proceso de habilitación.
3. El docente titular registra la nota de la habilitación.
4. El sistema evalúa el resultado según la configuración del colegio.
5. El resultado de la habilitación se considera en el [[promocion-y-reprobacion|proceso de promoción]] del estudiante.

## Plan de mejoramiento

Asociado a cualquier proceso de nivelación o habilitación, el docente puede registrar el plan de mejoramiento del estudiante:

- Descripción de las actividades de refuerzo.
- Fechas de ejecución.
- Compromisos específicos del estudiante.

Queda registrado en el sistema como parte del historial académico del estudiante.

## Estados y transiciones

```
Pendiente (autogenerado) → En proceso → Aprobada
                                      → No aprobada
                                      → Anulada (con motivo)
```

## Datos involucrados

- Estudiante.
- Materia.
- Periodo (para nivelación) o año lectivo (para habilitación).
- Nota original (la que disparó el proceso).
- Nota de la nivelación / habilitación.
- Resultado (aprobada / no aprobada).
- Plan de mejoramiento asociado (descripción, fechas, compromisos).
- Docente que registra.
- Fecha y hora del registro.

## Reglas de negocio

- **RN-NH-001 — Generación automática:** el sistema genera automáticamente los procesos de nivelación al cierre del periodo y de habilitación al cierre del año, sin intervención manual.
- **RN-NH-002 — Solo el docente titular registra:** la nota de nivelación / habilitación la registra exclusivamente el docente con asignación activa en la materia × grupo.
- **RN-NH-003 — Resultado afecta promoción:** el resultado de la habilitación se considera al ejecutar el [[promocion-y-reprobacion|proceso de promoción]].
- **RN-NH-004 — Plan de mejoramiento opcional:** el plan de mejoramiento es opcional pero recomendado. Si se registra, queda asociado al proceso.
- **RN-NH-005 — Inmutabilidad post-cierre del año:** los procesos de nivelación y habilitación de años cerrados son inmutables.
- **RN-NH-006 — Auditoría obligatoria:** registro y edición de notas de nivelación / habilitación quedan en el log.

## Rectificación de una definitiva de periodo con recuperación

En la ficha de matrícula, el responsable autorizado registra la rectificación con motivo y soporte. Cuando la nota proviene de la planilla de un periodo cerrado, se utiliza una autorización individual. Al guardar la nueva definitiva, la recuperación correspondiente queda en el historial. Se conservan la nota que la originó, el resultado del refuerzo, la política aplicada y la definitiva que estuvo vigente. El historial identifica también a quien registró la corrección, la fecha y el motivo.

En la prueba con Ana, Matemáticas tuvo 2,0, llegó a 4,0 mediante recuperación y quedó en 3,5 tras la rectificación. El primer boletín conserva el 4,0. El boletín rectificado se vincula al anterior y muestra 3,5 una sola vez. Desde la lista de boletines se puede consultar el historial de nivelaciones incluso cuando el estudiante ya aprobó la materia. La misma regla se aplica a una equivalencia de certificado rectificada desde su expediente.

## Notas y pendientes

- **[Decisión tomada]** El tratamiento de la nota de nivelación aprobada es **configurable por colegio**: puede **sustituir** la nota original, **promediarse** con ella, o registrarse como **nota adicional sumable** según política del colegio. Regla: **RN-NH-070 — Tratamiento de la nota de nivelación configurable (sustitución, promedio o nota adicional)**.
- **[Configurable por colegio]** Fecha límite de ejecución de la habilitación antes del cierre definitivo del año lectivo. La plataforma propone una fecha sugerida derivada del calendario, modificable por el colegio.
- **[Decisión tomada]** La cantidad de nivelaciones simultáneas que puede tener un estudiante es **configurable por colegio**. Por defecto: una por cada materia perdida en paralelo. Regla: **RN-NH-071 — Nivelaciones simultáneas configurables**.
