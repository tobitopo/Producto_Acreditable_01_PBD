# Asfaleia · 16 Requisitos Funcionales
## Producto Acreditable 01 · Programación de Base de Datos (Fase 1)

> **Proyecto:** Asfaleia — Seguridad de Activos Digitales para Personas y Empresas  
> **Trazabilidad:** Alineado 1 a 1 con el Modelo Conceptual (`02-modelo-conceptual.md`), el MER Lógico (16 tablas en 3FN) y las 16 Historias de Usuario (`04-historias-usuario.md`).

---

## Dominio A · Clientes, Acceso y Cobertura

### RF01 — Administración de Datos del Cliente
El sistema debe permitir registrar, consultar, actualizar y suspender datos de clientes, diferenciando entre personas naturales y empresas mediante tipo y número de documento único, datos de contacto y fecha de registro.
- **Entidades involucradas:** `Cliente`
- **Regla de negocio:** El `numero_documento` debe ser único en todo el sistema.

### RF02 — Gestión de Usuarios del Portal y Representantes
El sistema debe permitir crear y administrar cuentas de acceso al portal vinculadas a un cliente, separando al titular de la empresa de su representante o administradores, almacenando credenciales protegidas (hash) y configuración de autenticación multifactor (MFA).
- **Entidades involucradas:** `UsuarioPortal`, `Cliente`
- **Regla de negocio:** El `correo_acceso` es único y nunca se almacenan contraseñas en texto plano.

### RF03 — Gestión de Contactos de Emergencia
El sistema debe permitir registrar, actualizar y ordenar por prioridad uno o más contactos de emergencia por cada cliente para notificaciones ante incidentes críticos.
- **Entidades involucradas:** `ContactoEmergencia`, `Cliente`
- **Regla de negocio:** Cada contacto tiene un nivel de `prioridad` (entero positivo) que define el orden de aviso.

### RF04 — Administración del Catálogo de Planes de Protección
El sistema debe permitir gestionar el catálogo de planes de protección (nombre único, descripción, precio mensual, límite de activos protegibles, SLA en horas y estado vigente/descontinuado).
- **Entidades involucradas:** `PlanProteccion`
- **Regla de negocio:** Los cambios en el catálogo no alteran el historial de suscripciones pasadas (3FN).

### RF05 — Gestión de Suscripciones y Cobertura
El sistema debe permitir contratar, renovar, suspender o cancelar suscripciones de un cliente bajo un plan de protección, registrando fecha de inicio, fecha de fin y renovación automática.
- **Entidades involucradas:** `Suscripcion`, `Cliente`, `PlanProteccion`
- **Regla de negocio:** `fecha_fin` debe ser posterior a `fecha_inicio` y solo una suscripción activa define el cupo vigente.

---

## Dominio B · Activos Digitales y Vigilancia con IA

### RF06 — Administración del Catálogo de Tipos de Activo
El sistema debe permitir gestionar los tipos de activos digitales soportados (Sitio Web, Red Social, Correo, Dominio, App/API) indicando si exigen un formato de URL válido.
- **Entidades involucradas:** `TipoActivo`
- **Regla de negocio:** El `nombre_tipo` es único para evitar duplicidades en la clasificación.

### RF07 — Registro y Control de Activos Digitales
El sistema debe permitir registrar, modificar, pausar o retirar activos digitales pertenecientes a un cliente, clasificándolos por tipo y nivel de criticidad.
- **Entidades involucradas:** `ActivoDigital`, `Cliente`, `TipoActivo`, `Suscripcion`, `PlanProteccion`
- **Regla de negocio:** Solo los activos en estado `Protegido` consumen el cupo (`limite_activos`) del plan vigente en la suscripción activa del cliente.

### RF08 — Inventario y Gestión de Agentes de IA
El sistema debe permitir registrar y administrar los agentes propios de inteligencia artificial de Asfaleia, especificando su código único, especialidad (`Monitoreo`, `Auditoría` o `Triaje`), versión del modelo, estado y fecha de despliegue.
- **Entidades involucradas:** `AgenteIA`
- **Regla de negocio:** Los agentes retirados conservan su registro histórico para mantener la trazabilidad de alertas y auditorías pasadas.

### RF09 — Asignación de Monitoreo Continuo (Activos ↔ Agentes IA)
El sistema debe permitir asignar uno o más agentes de IA a cada activo digital (y viceversa), configurando la frecuencia de inspección en minutos, fecha de asignación y estado de vigilancia.
- **Entidades involucradas:** `AsignacionMonitoreo`, `ActivoDigital`, `AgenteIA`
- **Regla de negocio:** Relación N:M sin duplicados por par `(id_activo, id_agente)` y con `frecuencia_minutos > 0`.

---

## Dominio C · Incidentes, Auditorías y Soporte

### RF10 — Administración del Catálogo de Tipos de Amenaza
El sistema debe permitir mantener un catálogo estandarizado de amenazas cibernéticas (Phishing, Fuerza Bruta, DDoS, Malware, Fuga de datos) con su severidad base sugerida y descripción técnica.
- **Entidades involucradas:** `TipoAmenaza`
- **Regla de negocio:** La severidad base sirve de referencia, pero cada incidente registra su propia severidad observada.

### RF11 — Detección y Registro de Incidentes y Alertas
El sistema debe permitir que los agentes de IA registren incidentes o alertas detectadas sobre un activo digital, asociando el tipo de amenaza, severidad observada, descripción de evidencia, estado y fecha de detección.
- **Entidades involucradas:** `IncidenteAlerta`, `ActivoDigital`, `TipoAmenaza`, `AgenteIA`
- **Regla de negocio:** Todo incidente nace vinculado obligatoriamente a un activo, un tipo de amenaza y un agente detector.

### RF12 — Escalamiento y Atención de Incidentes por Especialistas
El sistema debe permitir registrar especialistas humanos (con nivel de soporte N1, N2 o N3) y asignarles incidentes escalados para su investigación, mitigación y cierre con fecha de resolución.
- **Entidades involucradas:** `IncidenteAlerta`, `Especialista`
- **Regla de negocio:** Un incidente puede permanecer sin especialista asignado mientras sea contenido por IA, y registrar `fecha_cierre` al pasar a estado `Cerrado`.

### RF13 — Programación y Ejecución de Auditorías Técnicas
El sistema debe permitir programar y registrar auditorías técnicas (Automática, Programada o Bajo Demanda) ejecutadas por un agente de IA sobre un activo digital, almacenando fechas de ejecución, estado y puntaje global de seguridad (0 a 100).
- **Entidades involucradas:** `Auditoria`, `ActivoDigital`, `AgenteIA`
- **Regla de negocio:** El `puntaje_seguridad` debe estar entre 0 y 100 al completarse la auditoría.

### RF14 — Gestión de Hallazgos de Vulnerabilidad y Remediación
El sistema debe permitir registrar cero, uno o múltiples hallazgos de vulnerabilidad derivados de una auditoría, incluyendo código estándar opcional (CVE/OWASP), severidad, recomendación técnica y estado de remediación.
- **Entidades involucradas:** `HallazgoVulnerabilidad`, `Auditoria`
- **Regla de negocio:** Cada hallazgo tiene seguimiento independiente (`Pendiente`, `En Proceso`, `Corregido`, `Aceptado`).

### RF15 — Gestión y Triaje de Tickets de Soporte
El sistema debe permitir a los usuarios del portal abrir tickets de soporte (consultas generales, sobre un activo o sobre un incidente), pasando opcionalmente por triaje de un agente de IA y asignación a un especialista humano.
- **Entidades involucradas:** `TicketSoporte`, `UsuarioPortal`, `ActivoDigital`, `IncidenteAlerta`, `AgenteIA`, `Especialista`
- **Regla de negocio (XOR opcional):** Un ticket puede vincularse a un `IncidenteAlerta`, a un `ActivoDigital` o a ninguno, pero nunca a ambos simultáneamente; además, el activo o incidente debe pertenecer al mismo `Cliente` del usuario creador.

### RF16 — Seguimiento Cronológico de Tickets con Autoría Única
El sistema debe permitir registrar el historial cronológico de mensajes y respuestas dentro de cada ticket de soporte, identificando con exactitud si el autor fue el usuario del portal, un especialista humano o un agente de IA.
- **Entidades involucradas:** `SeguimientoTicket`, `TicketSoporte`, `UsuarioPortal`, `Especialista`, `AgenteIA`
- **Regla de negocio:** Cada fila de seguimiento debe tener exactamente un autor no nulo (exclusividad mutua entre `id_usuario_portal`, `id_especialista` e `id_agente_ia`).

---

## Matriz Resumen de Trazabilidad

| ID | Requisito Funcional | Dominio | Entidad Principal |
|---|---|---|---|
| **RF01** | Gestión de Ficha de Cliente | A | `Cliente` |
| **RF02** | Usuarios del Portal y Representantes | A | `UsuarioPortal` |
| **RF03** | Contactos de Emergencia | A | `ContactoEmergencia` |
| **RF04** | Catálogo de Planes de Protección | A | `PlanProteccion` |
| **RF05** | Suscripciones y Cobertura | A | `Suscripcion` |
| **RF06** | Catálogo de Tipos de Activo | B | `TipoActivo` |
| **RF07** | Registro y Control de Activos Digitales | B | `ActivoDigital` |
| **RF08** | Inventario de Agentes de IA | B | `AgenteIA` |
| **RF09** | Asignación de Monitoreo (N:M) | B | `AsignacionMonitoreo` |
| **RF10** | Catálogo de Tipos de Amenaza | C | `TipoAmenaza` |
| **RF11** | Detección de Incidentes y Alertas | C | `IncidenteAlerta` |
| **RF12** | Escalamiento a Especialistas | C | `Especialista` / `IncidenteAlerta` |
| **RF13** | Ejecución de Auditorías Técnicas | C | `Auditoria` |
| **RF14** | Hallazgos de Vulnerabilidad | C | `HallazgoVulnerabilidad` |
| **RF15** | Tickets de Soporte y Triaje | C | `TicketSoporte` |
| **RF16** | Seguimiento Cronológico de Tickets | C | `SeguimientoTicket` |
