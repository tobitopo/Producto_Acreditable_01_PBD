# Asfaleia · Modelo Conceptual de Alto Nivel
## Producto Acreditable 01 · Programación de Base de Datos (Fase 1)

> **Proyecto:** Asfaleia — Seguridad de Activos Digitales para Personas y Empresas  
> **Responsable:** Integrante 2 — Arquitecto de Datos  
> **Nivel de modelado:** **Conceptual de Alto Nivel** (independiente del motor físico; sin tipos SQL, sin `PK`/`FK` técnicas ni scripts DDL)  
> **Transición al modelo lógico:** Mapea directamente a las **16 tablas en 3FN** del diccionario de datos ([MER Lógico Completo](docs/mer/mer-completo.png)).

---

## 1. ¿Qué es este Modelo Conceptual de Alto Nivel?

Este modelo representa **los conceptos esenciales del negocio de Asfaleia, sus propiedades naturales y las relaciones entre ellos**, vistos desde el problema real del usuario y antes de bajar a detalles técnicos de implementación en SQL Server (como llaves primarias autoincrementales, llaves foráneas o tipos `NVARCHAR`).

Su objetivo es responder con total claridad:
1. **¿Qué entidades existen en el negocio?** (15 entidades conceptuales organizadas en 3 dominios).
2. **¿Cómo se relacionan entre sí y con qué cardinalidades?** (relaciones `1:N`, `0..1:N` y una relación directa `N:M`).
3. **¿Qué reglas de negocio gobiernan esas relaciones?**

---

## 2. Diagrama Conceptual de Alto Nivel (Entidad–Relación)

> **Convención conceptual:** No se muestran llaves primarias (`PK`), llaves foráneas (`FK`) ni tipos físicos de SQL Server; se utilizan únicamente tipos conceptuales genéricos (`texto`, `fecha`, `entero`, `decimal`, `booleano`) para garantizar el renderizado válido en Mermaid. La relación **muchos a muchos (`N:M`)** entre `Activo Digital` y `Agente IA` aparece de forma directa como relación conceptual con atributos propios (*frecuencia, fecha de asignación, estado*).

```mermaid
erDiagram
    %% DOMINIO A: CLIENTES, ACCESO Y COBERTURA
    Cliente ||--o{ UsuarioPortal : "habilita acceso (1:N)"
    Cliente ||--o{ ContactoEmergencia : "registra respaldo (1:N)"
    Cliente ||--o{ Suscripcion : "contrata (1:N)"
    PlanProteccion ||--o{ Suscripcion : "define cobertura de (1:N)"

    %% DOMINIO B: ACTIVOS DIGITALES Y VIGILANCIA IA
    Cliente ||--o{ ActivoDigital : "es titular de (1:N)"
    TipoActivo ||--o{ ActivoDigital : "clasifica (1:N)"
    ActivoDigital }o--o{ AgenteIA : "es monitoreado por (N:M)"

    %% DOMINIO C: INCIDENTES, AUDITORIAS Y SOPORTE
    ActivoDigital ||--o{ IncidenteAlerta : "sufre (1:N)"
    TipoAmenaza ||--o{ IncidenteAlerta : "categoriza (1:N)"
    AgenteIA ||--o{ IncidenteAlerta : "detecta (1:N)"
    Especialista |o--o{ IncidenteAlerta : "atiende por escalamiento (0..1:N)"

    ActivoDigital ||--o{ Auditoria : "recibe (1:N)"
    AgenteIA ||--o{ Auditoria : "ejecuta (1:N)"
    Auditoria ||--o{ HallazgoVulnerabilidad : "produce (1:N)"

    UsuarioPortal ||--o{ TicketSoporte : "abre (1:N)"
    ActivoDigital |o--o{ TicketSoporte : "motiva opcionalmente (0..1:N)"
    IncidenteAlerta |o--o{ TicketSoporte : "origina opcionalmente (0..1:N)"
    AgenteIA |o--o{ TicketSoporte : "realiza triaje (0..1:N)"
    Especialista |o--o{ TicketSoporte : "atiende (0..1:N)"

    TicketSoporte ||--o{ SeguimientoTicket : "contiene mensajes (1:N)"
    UsuarioPortal |o--o{ SeguimientoTicket : "escribe si es cliente (0..1:N)"
    Especialista |o--o{ SeguimientoTicket : "escribe si es analista (0..1:N)"
    AgenteIA |o--o{ SeguimientoTicket : "escribe si es IA (0..1:N)"

    Cliente {
        texto tipo_cliente
        texto tipo_documento
        texto numero_documento
        texto nombre_o_razon_social
        texto correo_principal
        texto telefono
        fecha fecha_registro
        texto estado
    }
    UsuarioPortal {
        texto nombres
        texto apellidos
        texto cargo
        texto correo_acceso
        texto credencial_acceso
        booleano es_representante
        booleano mfa_activo
        texto estado
        fecha fecha_creacion
    }
    ContactoEmergencia {
        texto nombres
        texto apellidos
        texto vinculo_o_cargo
        texto telefono
        texto correo_opcional
        entero prioridad_aviso
    }
    PlanProteccion {
        texto nombre_plan
        texto descripcion
        decimal precio_mensual
        entero cupo_activos
        entero sla_horas
        texto estado
    }
    Suscripcion {
        fecha fecha_inicio
        fecha fecha_fin
        booleano renovacion_automatica
        texto estado
    }
    TipoActivo {
        texto nombre_tipo
        booleano requiere_url
        texto descripcion
    }
    ActivoDigital {
        texto nombre_activo
        texto identificador_o_url
        texto criticidad
        texto estado_proteccion
        fecha fecha_alta
    }
    AgenteIA {
        texto codigo_agente
        texto nombre
        texto especialidad
        texto version_modelo
        texto estado
        fecha fecha_despliegue
    }
    Especialista {
        texto nombres
        texto apellidos
        texto correo_corporativo
        texto especialidad
        texto nivel_soporte
        texto estado
    }
    TipoAmenaza {
        texto nombre_amenaza
        texto severidad_base
        texto descripcion
    }
    IncidenteAlerta {
        texto titulo
        texto descripcion
        texto severidad_observada
        texto estado
        fecha fecha_deteccion
        fecha fecha_cierre
    }
    Auditoria {
        texto modalidad
        fecha fecha_inicio
        fecha fecha_fin
        entero puntaje_seguridad
        texto estado
    }
    HallazgoVulnerabilidad {
        texto codigo_estandar
        texto titulo
        texto descripcion
        texto severidad
        texto recomendacion
        texto estado_remediacion
    }
    TicketSoporte {
        texto asunto
        texto descripcion
        texto prioridad
        texto estado
        fecha fecha_apertura
        fecha fecha_cierre
    }
    SeguimientoTicket {
        texto mensaje
        fecha fecha_registro
    }
```

### Mapa Visual Simplificado (Flujo Operativo de Alto Nivel)

```text
[ DOMINIO A: CLIENTES Y COBERTURA ]
   Plan de Protección ──(1:N)──> Suscripción <──(1:N)── Cliente
                                                          │
                       ┌──────────────────┬───────────────┴───────────────┐
                       ▼ (1:N)            ▼ (1:N)                         ▼ (1:N)
               Usuario de Portal   Contacto de Emergencia           Activo Digital <──(1:N)── Tipo de Activo
                       │                                                  │
                       │ (abre 1:N)                                       │ (N:M: frecuencia, estado)
                       ▼                                                  ▼
               Ticket de Soporte ◄──(0..1:N)── Incidente / Alerta ◄── Agente IA ──(1:N)──► Auditoría
                       │                            ▲                     │                    │
                       │ (1:N)                      │ (0..1:N)            │ (0..1:N)           ▼ (1:N)
                       ▼                            └────── Especialista ─┘             Hallazgo de
              Seguimiento (1 autor)                                                    Vulnerabilidad
```

> *Nota de lectura:* Este mapa ilustra el flujo operativo resumido entre dominios. En el modelo formal superior, `ActivoDigital` mantiene además relaciones directas `1:N` con `IncidenteAlerta` y `Auditoria`, y `0..1:N` con `TicketSoporte`.

---

## 3. Descripción Conceptual de Entidades (Sin Detalle Físico)

### Dominio A · Clientes, Acceso y Cobertura
1. **Cliente:** Persona natural o empresa titular del servicio. Centraliza la identidad legal (tipo y número de documento único), datos de contacto, fecha de registro y estado general.
2. **Usuario del Portal:** Persona autorizada por el cliente para acceder a la plataforma (con su credencial de acceso y MFA opcional), administrar activos y abrir tickets de soporte. Permite distinguir al titular (empresa) de su representante o administradores.
3. **Contacto de Emergencia:** Persona de respaldo a quien notificar según un orden de prioridad cuando ocurre un incidente grave.
4. **Plan de Protección:** Oferta comercial del catálogo de Asfaleia (ej. *Básico, Pro, Empresarial*) que fija el precio mensual, el cupo máximo de activos protegibles y el tiempo máximo de respuesta (SLA).
5. **Suscripción:** Periodo de vigencia contratado por un cliente bajo un plan específico. Permite consultar historial de coberturas pasadas y validar la cobertura activa.

### Dominio B · Activos Digitales y Monitoreo con IA
6. **Tipo de Activo:** Catálogo que clasifica los activos (*Sitio Web, Red Social, Correo, App/API*) y determina si el identificador debe ser una URL válida.
7. **Activo Digital:** Recurso protegido propiedad del cliente (sitio web, dominio, cuenta o aplicación), con nivel de criticidad y estado de protección (*Protegido, En Revisión, Pausado, Retirado*).
8. **Agente IA:** Agente autónomo de Asfaleia especializado en una función (*Monitoreo, Auditoría o Triaje*). Conserva su identidad histórica incluso si cambia de versión o se retira.

> **Relación Conceptual N:M (*Monitorea*):** Un **Activo Digital** puede ser vigilado simultáneamente por varios **Agentes IA** y un **Agente IA** vigila múltiples **Activos Digitales**. Esta relación posee atributos propios de negocio: *frecuencia de inspección (en minutos)*, *fecha de asignación* y *estado de vigilancia*.

### Dominio C · Incidentes, Auditorías y Atención de Soporte
9. **Especialista:** Analista humano de ciberseguridad (nivel N1, N2 o N3) encargado de atender escalamientos y tickets complejos.
10. **Tipo de Amenaza:** Catálogo estandarizado de amenazas (*Phishing, Fuerza Bruta, DDoS, Malware, Fuga*) con una severidad base sugerida.
11. **Incidente / Alerta:** Evento de seguridad detectado por un Agente IA sobre un activo específico, con severidad observada propia (independiente de la severidad base del catálogo) y asignación opcional a un Especialista.
12. **Auditoría:** Evaluación técnica (automática, programada o bajo demanda) ejecutada por un Agente IA sobre un activo, con puntaje global de 0 a 100 al completarse.
13. **Hallazgo de Vulnerabilidad:** Debilidad concreta descubierta dentro de una auditoría (con código estándar opcional como CVE/OWASP, descripción técnica, recomendación y estado propio de remediación). Una auditoría puede concluir con **cero o muchos hallazgos**.
14. **Ticket de Soporte:** Solicitud de ayuda abierta por un Usuario del Portal. Puede ser **general** (sin vínculo), **de activo** o **de incidente**; opcionalmente pasa por triaje de un Agente IA y atención de un Especialista.
15. **Seguimiento de Ticket:** Cada intervención o mensaje cronológico dentro de un ticket, emitido por **exactamente un autor** (Usuario del Portal, Especialista o Agente IA).

---

## 4. Reglas Conceptuales del Negocio

1. **Separación de catálogos (base de 3FN):** Los atributos de catálogo (*Plan de Protección, Tipo de Activo, Tipo de Amenaza*) no se copian dentro de las transacciones (*Suscripción, Activo Digital, Incidente*). Así, cambiar la descripción de una amenaza no altera la severidad observada de incidentes pasados.
2. **Control de cupo contratado:** Solo los activos en estado *Protegido* consumen el cupo (`cupo_activos`) del plan vigente en la suscripción activa del cliente.
3. **Aislamiento por titular:** Todo ticket, activo vinculado o seguimiento emitido por un usuario del portal debe pertenecer al **mismo Cliente** titular.
4. **Autoría única en seguimientos:** Un mensaje de seguimiento nunca puede quedar anónimo ni tener dos autores simultáneos; proviene exactamente de un Usuario del Portal, un Especialista o un Agente IA.
5. **Contexto exclusivo en tickets (XOR opcional):** Un ticket puede vincularse **o** a un `IncidenteAlerta` (del cual se deriva automáticamente el activo afectado), **o** directamente a un `ActivoDigital` (si no existe incidente previo), **o** a ninguno (consulta general), pero **nunca a ambos de forma simultánea**, evitando inconsistencias entre el activo del ticket y el activo del incidente.

---

## 5. Puente del Modelo Conceptual al Modelo Lógico (16 Tablas en 3FN)

Para asegurar trazabilidad total con el diccionario de datos del equipo:

| Concepto en este Modelo de Alto Nivel | Materialización en el Modelo Lógico (3FN · SQL Server) |
|---|---|
| 15 entidades conceptuales del dominio | 15 tablas base (`Cliente`, `UsuarioPortal`, `ContactoEmergencia`, `PlanProteccion`, `Suscripcion`, `TipoActivo`, `ActivoDigital`, `AgenteIA`, `Especialista`, `TipoAmenaza`, `IncidenteAlerta`, `Auditoria`, `HallazgoVulnerabilidad`, `TicketSoporte`, `SeguimientoTicket`) |
| Relación conceptual **N:M** *Activo Digital ↔ Agente IA* | **Tabla #16 (`AsignacionMonitoreo`)** con clave primaria compuesta `(id_activo, id_agente)` que aloja `frecuencia_minutos`, `fecha_asignacion` y `estado` |
| Identificadores naturales y unicidad | Se materializan con llaves `INT IDENTITY(1,1)` (`PK`) y restricciones `UQ` / `FK` |
| Regla de autoría única en `SeguimientoTicket` | Tres columnas `FK` opcionales controladas por `CHECK` de exclusividad mutua (sin FK polimórficas) |
| Regla XOR en `TicketSoporte` | Restricción `CHECK` que impide llenar simultáneamente `id_activo` e `id_incidente` |
| Validación física completa | Ver [MER Completo](docs/mer/mer-completo.png) y `Diccionario de Datos y MER — Asfaleia (3FN).pdf` |
