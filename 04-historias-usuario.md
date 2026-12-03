# Asfaleia · 16 Historias de Usuario
## Producto Acreditable 01 · Programación de Base de Datos (Fase 1)

> **Proyecto:** Asfaleia — Seguridad de Activos Digitales para Personas y Empresas  
> **Trazabilidad:** Cada Historia de Usuario (`HU01`–`HU16`) corresponde directamente a un Requisito Funcional (`RF01`–`RF16`) de `03-requisitos-funcionales.md`.

---

## Dominio A · Clientes, Acceso y Cobertura

### HU01 — Registro de Ficha de Cliente (RF01)
**Como** administrador comercial de Asfaleia,  
**quiero** registrar y actualizar la ficha de clientes (personas naturales o empresas) con su documento único, datos de contacto y estado,  
**para** mantener un padrón confiable de todos los titulares protegidos en la plataforma.
- **Criterios de aceptación:**
  1. **Dado** un documento de identidad nuevo, **cuando** se registra un cliente, **entonces** se guarda su ficha con fecha de registro automática y estado `Activo`.
  2. **Dado** un número de documento ya existente, **cuando** se intenta duplicar el registro, **entonces** el sistema rechaza la operación.
  3. **Dado** un cliente registrado, **cuando** se cambia su estado a `Suspendido`, **entonces** queda reflejado sin eliminar su historial.

### HU02 — Gestión de Usuarios del Portal y Representantes (RF02)
**Como** representante de una empresa o titular de cuenta,  
**quiero** crear y administrar usuarios de acceso al portal diferenciando al representante principal y habilitando MFA,  
**para** controlar quién administra la seguridad de nuestra organización sin mezclar el nombre de la empresa con sus operadores.
- **Criterios de aceptación:**
  1. **Dado** un cliente activo, **cuando** se crea un usuario del portal, **entonces** se almacena su contraseña como hash seguro y se valida que `correo_acceso` sea único.
  2. **Dado** un cliente empresarial, **cuando** se marca un usuario con `es_representante = true`, **entonces** queda identificado como administrador principal.
  3. **Dado** un usuario del portal, **cuando** se activa `mfa_habilitado`, **entonces** la cuenta refleja la protección multifactor activa.

### HU03 — Registro de Contactos de Emergencia (RF03)
**Como** cliente de Asfaleia,  
**quiero** registrar uno o más contactos de emergencia ordenados por prioridad,  
**para** asegurar que mi equipo o familia sea notificado de inmediato ante un incidente crítico si yo no respondo.
- **Criterios de aceptación:**
  1. **Dado** un cliente registrado, **cuando** agrega un contacto de emergencia con nombre, vínculo, teléfono y prioridad, **entonces** queda asociado a su ficha.
  2. **Dado** un cliente con múltiples contactos, **cuando** se consulta su lista, **entonces** se muestran ordenados de mayor a menor prioridad (1 primero).
  3. **Dado** un contacto existente, **cuando** se actualiza su teléfono o prioridad, **entonces** el cambio se guarda sin afectar otros contactos.

### HU04 — Administración de Planes de Protección (RF04)
**Como** gerente de producto de Asfaleia,  
**quiero** crear y actualizar el catálogo de planes de protección con precio mensual, cupo de activos y SLA en horas,  
**para** ofrecer distintos niveles de cobertura sin duplicar condiciones en cada contrato.
- **Criterios de aceptación:**
  1. **Dado** un nombre de plan único, **cuando** se registra con precio ≥ 0, cupo > 0 y SLA > 0, **entonces** queda disponible en estado `Vigente`.
  2. **Dado** un plan existente, **cuando** se marca como `Descontinuado`, **entonces** deja de ofrecerse a nuevas suscripciones sin borrar contratos antiguos.

### HU05 — Contratación y Control de Suscripciones (RF05)
**Como** cliente de Asfaleia,  
**quiero** contratar, renovar o cancelar una suscripción asociada a un plan de protección,  
**para** conocer las fechas de vigencia de mi cobertura y el límite de activos que puedo proteger.
- **Criterios de aceptación:**
  1. **Dado** un cliente y un plan vigente, **cuando** se crea una suscripción, **entonces** se valida que `fecha_fin` sea mayor a `fecha_inicio`.
  2. **Dado** un cliente con historial de planes, **cuando** consulta sus suscripciones, **entonces** puede ver tanto la `Activa` como las `Vencidas` o `Canceladas`.

---

## Dominio B · Activos Digitales y Vigilancia con IA

### HU06 — Administración de Tipos de Activo Digital (RF06)
**Como** administrador técnico de Asfaleia,  
**quiero** gestionar el catálogo de tipos de activos digitales indicando si requieren URL,  
**para** clasificar de forma estandarizada cada recurso que protegen nuestros clientes.
- **Criterios de aceptación:**
  1. **Dado** un nuevo tipo de activo con nombre único, **cuando** se registra, **entonces** queda disponible para clasificar activos digitales.
  2. **Dado** un tipo de activo con `requiere_url = true`, **cuando** se registra un activo de ese tipo, **entonces** el sistema exige un identificador con formato URL.

### HU07 — Registro y Gestión de Activos Digitales (RF07)
**Como** usuario del portal,  
**quiero** registrar mis sitios web, cuentas, correos o aplicaciones indicando su criticidad y estado de protección,  
**para** incorporarlos al monitoreo de Asfaleia respetando el cupo de mi plan contratado.
- **Criterios de aceptación:**
  1. **Dado** un cliente con cupo disponible en su suscripción activa, **cuando** registra un activo en estado `Protegido`, **entonces** el activo queda dado de alta.
  2. **Dado** un cliente que alcanzó su `limite_activos`, **cuando** intenta activar un nuevo activo como `Protegido`, **entonces** el sistema bloquea la activación e informa el límite.
  3. **Dado** un activo registrado, **cuando** cambia a `Pausado` o `Retirado`, **entonces** libera cupo sin perder su historial de alertas y auditorías.

### HU08 — Gestión de Agentes de IA Propios (RF08)
**Como** líder de operaciones de IA,  
**quiero** registrar y actualizar el inventario de agentes de IA con su código, especialidad y versión de modelo,  
**para** controlar qué agentes están activos para monitoreo, auditoría y triaje.
- **Criterios de aceptación:**
  1. **Dado** un código de agente único, **cuando** se registra con especialidad (`Monitoreo`, `Auditoría` o `Triaje`), **entonces** queda disponible según su estado.
  2. **Dado** un agente que pasa a `Mantenimiento` o `Retirado`, **cuando** se actualiza su estado, **entonces** no se asigna a nuevas tareas pero conserva su historial.

### HU09 — Asignación de Monitoreo Activo–Agente IA (RF09)
**Como** operador de seguridad de Asfaleia,  
**quiero** asignar uno o varios agentes de IA a cada activo digital definiendo la frecuencia de inspección en minutos,  
**para** garantizar vigilancia continua y especializada según la criticidad de cada activo.
- **Criterios de aceptación:**
  1. **Dado** un activo digital y un agente de monitoreo activos, **cuando** se crea la asignación con frecuencia > 0, **entonces** queda registrada en `AsignacionMonitoreo`.
  2. **Dado** un par `(activo, agente)` ya asignado, **cuando** se intenta duplicar, **entonces** el sistema impide el duplicado y permite únicamente actualizar frecuencia o estado.

---

## Dominio C · Incidentes, Auditorías y Soporte

### HU10 — Administración de Tipos de Amenaza (RF10)
**Como** analista de inteligencia de amenazas,  
**quiero** gestionar un catálogo de tipos de amenaza con su severidad base y descripción,  
**para** clasificar de manera uniforme todos los incidentes detectados en la plataforma.
- **Criterios de aceptación:**
  1. **Dado** un tipo de amenaza con nombre único y severidad base válida, **cuando** se registra, **entonces** puede ser referenciado por los agentes de IA al crear alertas.
  2. **Dado** un cambio en la severidad base del catálogo, **cuando** se actualiza, **entonces** los incidentes históricos conservan su severidad observada original.

### HU11 — Detección Automática de Incidentes y Alertas (RF11)
**Como** agente de IA de monitoreo,  
**quiero** registrar automáticamente cada incidente o alerta detectada sobre un activo digital con su amenaza, evidencia y severidad observada,  
**para** dejar trazabilidad inmediata y activar la respuesta temprana del cliente y del equipo.
- **Criterios de aceptación:**
  1. **Dado** un evento sospechoso sobre un activo vigilado, **cuando** el agente registra la alerta, **entonces** se guarda con estado `Abierto` y `fecha_deteccion` automática.
  2. **Dado** un incidente registrado, **cuando** se consulta desde el portal del cliente, **entonces** muestra el activo afectado, el tipo de amenaza y la severidad observada.

### HU12 — Escalamiento de Incidentes a Especialistas Humanos (RF12)
**Como** especialista en ciberseguridad (N1/N2/N3),  
**quiero** tomar incidentes escalados, actualizar su estado de investigación y registrar su cierre,  
**para** contener ataques complejos que superan la mitigación automática de la IA.
- **Criterios de aceptación:**
  1. **Dado** un incidente en estado `Abierto`, **cuando** se asigna a un especialista disponible, **entonces** pasa a `En Investigación` con el especialista vinculado.
  2. **Dado** un incidente mitigado, **cuando** el especialista lo cierra, **entonces** cambia a `Cerrado` y registra automáticamente `fecha_cierre`.

### HU13 — Ejecución de Auditorías Técnicas con IA (RF13)
**Como** usuario del portal u operador de seguridad,  
**quiero** programar o ejecutar auditorías técnicas sobre un activo digital mediante un agente de IA y obtener un puntaje de seguridad,  
**para** evaluar periódicamente el nivel de exposición de mis activos.
- **Criterios de aceptación:**
  1. **Dado** un activo digital y un agente de auditoría, **cuando** se inicia una auditoría (`Automática`, `Programada` o `Bajo Demanda`), **entonces** se registra con fecha de inicio y estado `En Curso` o `Programada`.
  2. **Dado** una auditoría finalizada, **cuando** pasa a `Completada`, **entonces** guarda `fecha_fin` y un `puntaje_seguridad` válido entre 0 y 100.

### HU14 — Gestión de Hallazgos de Vulnerabilidad (RF14)
**Como** usuario del portal,  
**quiero** consultar los hallazgos de vulnerabilidad detectados en cada auditoría junto con su código estándar, recomendación y estado de remediación,  
**para** priorizar y dar seguimiento a la corrección de fallos en mis activos.
- **Criterios de aceptación:**
  1. **Dado** una auditoría completada, **cuando** el agente detecta vulnerabilidades, **entonces** se registran como hallazgos vinculados a esa auditoría con estado inicial `Pendiente`.
  2. **Dado** un hallazgo existente, **cuando** el cliente corrige la falla, **entonces** puede actualizar su estado de remediación a `En Proceso`, `Corregido` o `Aceptado`.

### HU15 — Creación y Triaje de Tickets de Soporte (RF15)
**Como** usuario del portal,  
**quiero** abrir tickets de soporte (generales, sobre un activo o sobre un incidente) que reciban triaje inicial de IA y atención de un especialista,  
**para** resolver dudas o emergencias técnicas con trazabilidad completa.
- **Criterios de aceptación:**
  1. **Dado** un usuario del portal, **cuando** abre un ticket vinculado a un incidente o a un activo de su propio cliente, **entonces** el ticket se crea en estado `Abierto`.
  2. **Dado** un intento de vincular un ticket simultáneamente a un activo y a un incidente, **cuando** se valida la regla XOR, **entonces** el sistema rechaza la combinación redundante.
  3. **Dado** un ticket abierto, **cuando** un agente de triaje lo clasifica y se asigna a un especialista, **entonces** quedan registrados ambos responsables en el ticket.

### HU16 — Seguimiento Cronológico de Tickets (RF16)
**Como** participante de un ticket (cliente, especialista o agente de IA),  
**quiero** registrar mensajes y actualizaciones en orden cronológico dentro del ticket,  
**para** mantener una bitácora clara y auditable de todo el proceso hasta su cierre.
- **Criterios de aceptación:**
  1. **Dado** un ticket abierto o en atención, **cuando** el cliente, un especialista o un agente de IA envía un mensaje, **entonces** se registra en `SeguimientoTicket` con fecha y hora exactas.
  2. **Dado** cualquier registro de seguimiento, **cuando** se guarda, **entonces** el sistema garantiza que exactamente uno de los tres campos de autor tenga valor (nunca cero ni más de uno).