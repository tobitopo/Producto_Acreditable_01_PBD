# Asfaleia · Validación de la tercera forma normal

La validación parte de las claves y las reglas de negocio del [MER completo](mer-completo.md) y de su [matriz de relaciones](mer-por-modulos.md#resumen-de-relaciones).

## Primera forma normal (1FN)

Cada columna guarda un valor por fila y cada tabla identifica sus filas mediante una clave primaria. El correo principal de un cliente, por ejemplo, contiene una sola dirección. Si el titular registra varios contactos o usuarios del portal, cada uno ocupa una fila propia en `ContactoEmergencia` o `UsuarioPortal`. El mismo criterio se aplica a los hallazgos de una auditoría y a los mensajes de seguimiento de un ticket. Esto permite registrar cualquier número de ocurrencias sin agregar columnas repetidas.

## Segunda forma normal (2FN)

Además de cumplir 1FN, cada atributo no clave depende de una clave candidata completa. Las claves candidatas documentadas son simples, incluida cada clave alternativa `UK`, salvo la PK de `AsignacionMonitoreo`. En esa tabla se cumple la dependencia:

`(id_activo, id_agente) → (frecuencia_minutos, fecha_asignacion, estado)`

Un agente puede usar distintas frecuencias para distintos activos. Un mismo activo también puede tener frecuencias distintas según el agente que lo monitoree. La fecha de inicio y el estado describen igualmente la asignación de ese par. Los datos propios del activo y del agente se guardan en sus respectivas tablas.

## Tercera forma normal (3FN)

El modelo cumple 2FN y, según las dependencias funcionales documentadas, cada dependencia no trivial tiene una superclave como determinante o un atributo de una clave candidata como dependiente. Los catálogos evitan que atributos ajenos a la transacción dependan de su FK dentro de la misma tabla.

| Tabla | Dependencia funcional y ubicación |
| --- | --- |
| `Suscripcion` | Las fechas y el estado del contrato dependen de `id_suscripcion`. La tarifa de catálogo, el límite de activos y el SLA dependen de `id_plan` y se guardan en `PlanProteccion`. |
| `ActivoDigital` | La criticidad y el estado de protección dependen de `id_activo`. El nombre de la categoría y el requisito de URL dependen de `id_tipo_activo` y se guardan en `TipoActivo`. |
| `IncidenteAlerta` | La severidad observada corresponde al incidente y depende de `id_incidente`. La severidad base es un valor de referencia que depende de `id_tipo_amenaza` y se guarda en `TipoAmenaza`. |
| `TicketSoporte` | El creador se referencia mediante `id_usuario_creador`, y su titular se obtiene desde `UsuarioPortal.id_cliente`. El modelado de `id_activo` e `id_incidente` sigue las referencias opcionales del diccionario. Si el negocio define que el incidente determina siempre el activo del ticket, habrá que revisar esa dependencia en el modelo. |

## Relación N:M entre activo y agente

`AsignacionMonitoreo` convierte la relación N:M en dos relaciones 1 a 0..N. Cada fila de la tabla puente requiere un activo existente y un agente existente. Un activo puede aparecer en varias asignaciones con distintos agentes, y un agente puede aparecer en varias asignaciones con distintos activos. La PK compuesta permite una sola fila por par y conserva los parámetros propios de esa asignación.
