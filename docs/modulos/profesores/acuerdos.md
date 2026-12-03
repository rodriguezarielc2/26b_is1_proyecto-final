# Acuerdos pendientes de Profesores

Propuesta para revisión de **E1 (Inicio de sesión)**, **E3 (Profesores)** y los módulos que consultan el padrón. Las reglas documentadas se conservan. Las decisiones de esta ficha pasan a los casos de uso y diagramas cuando el equipo responsable las valide.

## Cuenta y perfil propio — E1 y E3

Los [modelos de Inicio de sesión](../m1_inicioseci%C3%B3n.md) y [Profesores](../m3_profesores.md) ya establecen que E1 identifica al usuario y E3 resuelve el perfil propio desde la sesión. UC5 y UC6 distinguen una cuenta sin vínculo de una referencia a un registro docente inexistente.

**Propuesta para validar.** E1 entrega a E3 el identificador interno y estable de la cuenta autenticada. E3 lo resuelve mediante una referencia explícita al registro de Profesor. Una cuenta con rol docente apunta como máximo a un perfil y un perfil tiene como máximo una cuenta vinculada. El correo institucional sigue siendo la credencial de acceso que administra E1. El vínculo usa el identificador de cuenta, de modo que un cambio de correo conserve el mismo perfil.

| Quién valida | Decisión puntual | Cómo comprobarla |
| --- | --- | --- |
| E1 y E3 | Confirmar qué identificador de cuenta expone la sesión y qué módulo registra y corrige el vínculo. | UC5 y UC6 resuelven el mismo perfil para la misma cuenta. Una cuenta sin vínculo y un vínculo inválido se reportan como situaciones distintas. |
| E1 y E3 | Probar UC6 con una lista explícita de campos. La propuesta inicial permite editar únicamente el teléfono de contacto. El correo institucional, el identificador, el nombre, los apellidos, la especialidad y el estado quedan fuera de la autoedición. | Un profesor guarda un teléfono válido en su propio perfil. Un cambio a un campo fuera de la lista, una sesión inválida o un intento de operar sobre otro perfil se rechazan sin guardar. |

## Datos del padrón — E3

| Dato | Propuesta para validar |
| --- | --- |
| Identificador docente | Identificador interno obligatorio, único y persistente. M3 lo usa para consultas administrativas y referencias de otros módulos. Quedan pendientes el tipo y la relación exacta con la clave de E1. |
| Nombre y apellidos | El alta exige ambos campos con texto distinto de vacío tras quitar espacios al inicio y al final. Se conservan acentos, espacios internos y signos propios del nombre. E3 confirma los máximos y contempla el caso de personas con un solo apellido. |
| Correo | E1 y E3 confirman si el campo `correo` de M3 representa el mismo correo institucional de E1 y quién lo actualiza. RF-02 de M3 prevé detectar duplicados por correo o identificador. Para UC3 y UC6, la consulta excluye el registro actual y distingue una coincidencia de un fallo de consulta. |
| Teléfono | Se propone como dato de contacto opcional. Si se proporciona, se valida antes de guardar. E3 confirma el formato aceptado. |
| Especialidad | E3 confirma obligatoriedad y si existe un catálogo institucional que deba usarse. |
| Estado | El alta confirmada inicia el registro como activo. UC4 aplica baja lógica y conserva historial. UC3 modifica datos sin cambiar el estado. E3 confirma si permite correcciones administrativas sobre registros dados de baja. |

Fuentes de los flujos: [Bloque A](bloque_a.md), [UC3](uc3_modificar.md), [UC4](uc4_baja.md), [UC5](uc5_perfil.md) y [UC6](uc6_actualizar.md).

## Efectos de una baja — E1, E3 y módulos dependientes

**Propuesta para validar.** Conservar las referencias a grupos, exámenes y calificaciones históricas. Excluir al profesor dado de baja de nuevas asignaciones. Los responsables de Grupos, Calendario de exámenes y Calificaciones deben decidir cómo tramitar las asignaciones vigentes. E1 debe definir qué ocurre con las sesiones activas y con el acceso a otros roles si la cuenta los tiene.

La revisión debe cubrir una baja repetida, una consulta histórica y un intento de nueva asignación. La baja lógica documentada en UC4 conserva el registro en los tres escenarios.
