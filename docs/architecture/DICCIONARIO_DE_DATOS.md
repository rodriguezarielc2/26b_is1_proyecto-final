# Diccionario de datos y trazabilidad académica

Este documento reúne los campos y reglas compartidos por Registro de Calificaciones (M6) y Asignaturas (M4). Los nombres de campo siguen los diagramas enlazados. Los tipos de M6 expresan el significado del dato. Cuando el modelo no fija un tipo físico, una lista de valores o la obligatoriedad, queda indicado como pendiente.

## Calificación, revisión y rectificación

Responsable de estos registros: **M6 · Registro de Calificaciones**. Fuentes: [módulo M6](../../modulos/m8_calificaciones.md#dato-metadatos-y-reglas) y [modelo de datos M6–M9](diagrams/nivel-2-especiales/n2-m6-m9-datos.wsd).

| Registro | Campo | Tipo lógico | Regla y obligatoriedad |
| --- | --- | --- | --- |
| `calificacion` | `id_calificacion` | Entero | Clave primaria obligatoria. M6 la describe como autonumérica. |
| `calificacion` | `id_acta` | Referencia a `acta` | Obligatoria. El acta ubica el grupo y la versión de requisitos del examen. |
| `calificacion` | `id_alumno` | Referencia a `alumno` | Obligatoria. El alumno debe estar inscrito en el grupo del acta. |
| `calificacion` | `valor_original` | Decimal | Obligatorio si `es_np` es falso. De 0 a 10, con hasta dos decimales. La ficha de M6 lo llama `valor`. |
| `calificacion` | `es_np` | Booleano | Obligatorio. NP significa «No presentó». En ese caso, el valor numérico queda vacío y el resultado cuenta como no aprobado. |
| `calificacion` | `fecha_captura` | Fecha | Obligatoria. La ficha usa AAAA-MM-DD. La captura se valida contra la ventana del grupo. |
| `calificacion` | `observaciones` | Texto | Opcional. Hasta 250 caracteres según M6. |
| `acta` | `estado` | Estado | El flujo usa En captura, Cerrada y Oficializada. La oficialización requiere un acta cerrada. El formato físico del estado está pendiente. |
| `solicitud_revision` | `id_revision`, `id_calificacion` | Identificador y referencia | Clave primaria y referencia a la calificación oficial del alumno. La relación es obligatoria en el modelo. |
| `solicitud_revision` | `motivo`, `dictamen` | Texto y dictamen | El alumno expone el motivo y el profesor registra el dictamen al atender la solicitud. Catálogo de dictámenes y obligatoriedad de los campos pendientes. |
| `solicitud_revision` | `estado`, `fecha` | Estado y fecha | La solicitud nace Pendiente. El catálogo completo de estados, el formato y la obligatoriedad están pendientes. |
| `solicitud_rectificacion` | `id_rectificacion`, `id_revision`, `id_profesor` | Identificador y referencias | Clave primaria y referencias obligatorias a la revisión y al profesor. El modelo marca `id_revision` como único. |
| `solicitud_rectificacion` | `motivo`, `anterior`, `propuesto` | Texto y resultados académicos | UC10 registra el motivo y el valor propuesto. Anterior y propuesto representan un valor numérico o NP. UC11 conserva el valor anterior al autorizar. La representación física de NP queda pendiente. |
| `solicitud_rectificacion` | `decision`, `resuelto_por`, `fecha_resolucion` | Decisión, referencia a usuario y fecha | Control Escolar autoriza o rechaza. Al resolver se registra quién decidió y la decisión. El modelo admite una solicitud sin usuario resolutor mientras está pendiente. El formato de fecha está pendiente. |

M6 debe conciliar el folio que anuncia UC06 con el modelo de datos, que lista `id_revision` y no incluye un campo de folio para la solicitud. También debe confirmar cómo se obtiene el resultado vigente después de una rectificación autorizada y cómo se representa NP en ese resultado.

## Catálogos curriculares

Responsable: **M4 · Asignaturas/Materias**. Estos campos describen una asignatura dentro de un plan. El diagrama los ubica en `AsignaturaPlan`. Las claves de catálogo, listas completas y obligatoriedad quedan por confirmar con M4. Fuentes: [módulo M4](../../modulos/m4_asignaturas.md) y [diagrama de clases de M4](diagrams/e4_m4_asignaturas_clases.wsd).

| Campo | Tipo en el modelo | Valores y validación |
| --- | --- | --- |
| `periodoCurricular` | Catálogo | Posición dentro del plan, por ejemplo, séptimo u octavo. Debe corresponder a la estructura del plan. |
| `caracter` | Catálogo | Por ejemplo, obligatoria u optativa. Se valida contra los valores definidos para el plan. |
| `tipo` | Catálogo | Por ejemplo, curso, taller o curso-taller. Se valida contra el catálogo de tipos de asignatura. |
| `areaCurricular` | Catálogo | Área disciplinaria. Debe estar definida dentro del programa educativo. |
| `nucleoFormacion` | Catálogo | Por ejemplo, básico, sustantivo o integral. Se valida contra los núcleos del plan. |

## Trazabilidad de Calificaciones

Los RF y UC de la tabla pertenecen a M6. Los pasos UC09–UC11 amplían el flujo modelado de revisión. Sus diagramas describen las operaciones, mientras que la [tabla de RF del módulo](../../modulos/m8_calificaciones.md#relación-entre-requerimientos-y-casos-de-uso) registra los casos hasta UC08.

| Requisito o flujo | Caso y evidencia | Criterio de verificación |
| --- | --- | --- |
| RF-01 y RF-02 · Captura | [UC01](diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu01.wsd) y [UC07](diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu07.wsd) | El profesor asignado registra una nota válida o NP para un alumno inscrito con acta en captura y ventana vigente. Fuera de la ventana, la calificación se conserva sin cambios. |
| RF-04 · Cierre | [UC03](diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu03.wsd) y [UC08](diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu08.wsd) | Si todos los alumnos inscritos tienen resultado o NP, el acta pasa a Cerrada. Si falta un resultado, se informa el pendiente y el acta permanece en captura. |
| RF-05 · Oficialización | [UC04](../../modulos/resources/imgs/m8_calificaciones/uc04_oficializar_acta_secuencia.png) | Control Escolar oficializa un acta cerrada. Asignaturas recibe qué materias se acreditaron. |
| RF-07 · Solicitud de revisión | [UC06](../../modulos/resources/imgs/m8_calificaciones/uc06_solicitar_revision_secuencia.png) | El alumno solicita revisar su calificación oficial. Se registra una solicitud Pendiente vinculada con esa calificación. |
| Flujo de revisión y rectificación | [UC09](diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu09.wsd), [UC10](diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu10.wsd) y [UC11](diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu11.wsd) | El profesor registra el dictamen y, si es favorable, presenta una rectificación justificada. Control Escolar registra su decisión. Una autorización conserva la evidencia del cambio y publica el resultado vigente. Un rechazo conserva el resultado vigente. |
