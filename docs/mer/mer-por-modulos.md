# Asfaleia · MER por módulos

Los diagramas muestran las claves para facilitar la lectura en PDF y diapositivas. El [MER completo](mer-completo.md) incluye todos los atributos.

## Módulo A · Clientes, acceso al portal y suscripciones

```mermaid
erDiagram
    Cliente {
        INT id_cliente PK
        NVARCHAR(25) numero_documento UK
    }
    UsuarioPortal {
        INT id_usuario PK
        INT id_cliente FK
        NVARCHAR(120) correo_acceso UK
    }
    ContactoEmergencia {
        INT id_contacto PK
        INT id_cliente FK
    }
    PlanProteccion {
        INT id_plan PK
        NVARCHAR(60) nombre_plan UK
    }
    Suscripcion {
        INT id_suscripcion PK
        INT id_cliente FK
        INT id_plan FK
    }

    Cliente ||..o{ UsuarioPortal : habilita
    Cliente ||..o{ ContactoEmergencia : registra
    Cliente ||..o{ Suscripcion : contrata
    PlanProteccion ||..o{ Suscripcion : respalda
```

## Módulo B · Activos digitales y monitoreo con agentes IA

```mermaid
erDiagram
    Cliente {
        INT id_cliente PK
        NVARCHAR(25) numero_documento UK
    }
    TipoActivo {
        INT id_tipo_activo PK
        NVARCHAR(50) nombre_tipo UK
    }
    ActivoDigital {
        INT id_activo PK
        INT id_cliente FK
        INT id_tipo_activo FK
    }
    AgenteIA {
        INT id_agente PK
        NVARCHAR(30) codigo_agente UK
    }
    AsignacionMonitoreo {
        INT id_activo PK, FK
        INT id_agente PK, FK
    }

    Cliente ||..o{ ActivoDigital : posee
    TipoActivo ||..o{ ActivoDigital : clasifica
    ActivoDigital ||--o{ AsignacionMonitoreo : recibe
    AgenteIA ||--o{ AsignacionMonitoreo : asume
```

## Módulo C · Incidentes, auditorías y soporte

```mermaid
erDiagram
    ActivoDigital {
        INT id_activo PK
        INT id_cliente FK
        INT id_tipo_activo FK
    }
    AgenteIA {
        INT id_agente PK
        NVARCHAR(30) codigo_agente UK
    }
    Especialista {
        INT id_especialista PK
        NVARCHAR(120) correo_corporativo UK
    }
    TipoAmenaza {
        INT id_tipo_amenaza PK
        NVARCHAR(60) nombre_amenaza UK
    }
    IncidenteAlerta {
        INT id_incidente PK
        INT id_activo FK
        INT id_tipo_amenaza FK
        INT id_agente_detector FK
        INT id_especialista_asignado FK "NULL"
    }
    Auditoria {
        INT id_auditoria PK
        INT id_activo FK
        INT id_agente_ejecutor FK
    }
    HallazgoVulnerabilidad {
        INT id_hallazgo PK
        INT id_auditoria FK
    }
    TicketSoporte {
        INT id_ticket PK
        INT id_usuario_creador FK
        INT id_activo FK "NULL"
        INT id_incidente FK "NULL"
        INT id_agente_triaje FK "NULL"
        INT id_especialista FK "NULL"
    }
    SeguimientoTicket {
        INT id_seguimiento PK
        INT id_ticket FK
        INT id_usuario_portal FK "NULL"
        INT id_especialista FK "NULL"
        INT id_agente_ia FK "NULL"
    }

    ActivoDigital ||..o{ IncidenteAlerta : registra
    TipoAmenaza ||..o{ IncidenteAlerta : clasifica
    AgenteIA ||..o{ IncidenteAlerta : detecta
    Especialista |o..o{ IncidenteAlerta : atiende
    ActivoDigital ||..o{ Auditoria : recibe
    AgenteIA ||..o{ Auditoria : ejecuta
    Auditoria ||..o{ HallazgoVulnerabilidad : genera
    ActivoDigital |o..o{ TicketSoporte : motiva
    IncidenteAlerta |o..o{ TicketSoporte : origina
    AgenteIA |o..o{ TicketSoporte : clasifica
    Especialista |o..o{ TicketSoporte : atiende
    TicketSoporte ||..o{ SeguimientoTicket : agrupa
    Especialista |o..o{ SeguimientoTicket : escribe
    AgenteIA |o..o{ SeguimientoTicket : escribe
```

`UsuarioPortal` pertenece al módulo A. Sus vínculos como creador de `TicketSoporte` y autor de `SeguimientoTicket` se detallan en la matriz y aparecen en el [MER completo](mer-completo.md).

## Resumen de relaciones

La cardinalidad se lee como **orígenes por fila de destino : destinos por fila de origen**. La nulabilidad de la FK determina si el destino requiere un origen (`1`) o admite que sea opcional (`0..1`). Para cada origen, el diseño admite `0..N` filas de destino. Las expresiones «uno o más» y «uno o varios» del diccionario para usuarios y contactos describen el registro de esas filas. La definición de las FK permite crear primero al titular y registrar después sus usuarios o contactos.

| Entidad Origen | Entidad Destino | Cardinalidad | Columna FK | Regla de Negocio |
| --- | --- | --- | --- | --- |
| `Cliente` | `UsuarioPortal` | `1 : 0..N` | `id_cliente` | Cada cuenta pertenece a un titular. La persona que opera el portal se registra en `UsuarioPortal` y su condición de representante se identifica con `es_representante`. |
| `Cliente` | `ContactoEmergencia` | `1 : 0..N` | `id_cliente` | Cada contacto de emergencia pertenece a un titular. |
| `Cliente` | `Suscripcion` | `1 : 0..N` | `id_cliente` | Cada suscripción pertenece a un titular y forma parte de su historial. |
| `PlanProteccion` | `Suscripcion` | `1 : 0..N` | `id_plan` | Cada suscripción referencia un plan del catálogo. El plan debe estar vigente al contratarse. |
| `Cliente` | `ActivoDigital` | `1 : 0..N` | `id_cliente` | Cada activo protegido pertenece a un titular. |
| `TipoActivo` | `ActivoDigital` | `1 : 0..N` | `id_tipo_activo` | Cada activo se clasifica con un tipo del catálogo. |
| `ActivoDigital` | `AsignacionMonitoreo` | `1 : 0..N` | `id_activo` | Cada asignación identifica un activo. La FK forma parte de la PK compuesta. |
| `AgenteIA` | `AsignacionMonitoreo` | `1 : 0..N` | `id_agente` | Cada asignación identifica un agente. La FK forma parte de la PK compuesta. |
| `ActivoDigital` | `IncidenteAlerta` | `1 : 0..N` | `id_activo` | Cada incidente afecta a un activo. |
| `TipoAmenaza` | `IncidenteAlerta` | `1 : 0..N` | `id_tipo_amenaza` | Cada incidente tiene un tipo de amenaza. |
| `AgenteIA` | `IncidenteAlerta` | `1 : 0..N` | `id_agente_detector` | Cada incidente tiene un agente detector. |
| `Especialista` | `IncidenteAlerta` | `0..1 : 0..N` | `id_especialista_asignado` | Un incidente puede asignarse a un especialista cuando escala. |
| `ActivoDigital` | `Auditoria` | `1 : 0..N` | `id_activo` | Cada auditoría evalúa un activo. |
| `AgenteIA` | `Auditoria` | `1 : 0..N` | `id_agente_ejecutor` | Cada auditoría tiene un agente ejecutor. |
| `Auditoria` | `HallazgoVulnerabilidad` | `1 : 0..N` | `id_auditoria` | Cada hallazgo procede de una auditoría, que puede concluir sin hallazgos. |
| `UsuarioPortal` | `TicketSoporte` | `1 : 0..N` | `id_usuario_creador` | Cada ticket lo abre un usuario del portal. La relación cruza los módulos A y C. |
| `ActivoDigital` | `TicketSoporte` | `0..1 : 0..N` | `id_activo` | Un ticket puede vincularse con un activo. |
| `IncidenteAlerta` | `TicketSoporte` | `0..1 : 0..N` | `id_incidente` | Un ticket puede vincularse con un incidente previo. |
| `AgenteIA` | `TicketSoporte` | `0..1 : 0..N` | `id_agente_triaje` | Un ticket puede registrar al agente que realizó el triaje. |
| `Especialista` | `TicketSoporte` | `0..1 : 0..N` | `id_especialista` | Un ticket puede asignarse a un especialista para su atención. |
| `TicketSoporte` | `SeguimientoTicket` | `1 : 0..N` | `id_ticket` | Cada seguimiento pertenece a un ticket y registra una intervención en su historial. |
| `UsuarioPortal` | `SeguimientoTicket` | `0..1 : 0..N` | `id_usuario_portal` | Identifica al autor cuando escribe un usuario del portal. Aplica el `CHECK` de autor único. La relación cruza los módulos A y C. |
| `Especialista` | `SeguimientoTicket` | `0..1 : 0..N` | `id_especialista` | Identifica al autor cuando escribe un especialista. Aplica el `CHECK` de autor único. |
| `AgenteIA` | `SeguimientoTicket` | `0..1 : 0..N` | `id_agente_ia` | Identifica al autor cuando escribe un agente de IA. Aplica el `CHECK` de autor único. |

**Autor de un seguimiento.** El `CHECK` exige exactamente un valor entre `id_usuario_portal`, `id_especialista` e `id_agente_ia`. Las otras dos columnas deben quedar nulas. Las tres FK validan la existencia del autor en su tabla correspondiente.

**Vínculos de un ticket.** El diccionario define `id_activo` e `id_incidente` como referencias opcionales. Queda por confirmar si, cuando se informan ambas, el activo del ticket debe coincidir con el del incidente.
