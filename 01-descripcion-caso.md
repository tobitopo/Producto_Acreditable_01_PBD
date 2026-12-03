# Asfaleia · Descripción del Caso
## Producto Acreditable 01 · Programación de Base de Datos (Fase 1)

> **Proyecto:** Asfaleia — Plataforma de Ciberseguridad para Personas y Empresas  
> **Motor de Base de Datos:** Microsoft SQL Server (Diseño normalizado hasta 3FN)  
> **Equipo:**
> - Rodriguez Dominguez Alejandro Fabian
> - Saldaña Zamora Sarai Esther
> - Vélez Cornejo Julio César
> - Ynoquio Pintado Juan Christopher Alessandro
>   
> **Documentos relacionados:** `02-modelo-conceptual.md`, `03-requisitos-funcionales.md`, `04-historias-usuario.md`

---

## 1. Problema que se resuelve

Tanto las personas naturales como las pequeñas y medianas empresas dependen hoy de múltiples activos digitales —sitios web, dominios, cuentas de redes sociales, correos corporativos y aplicaciones— expuestos constantemente a ataques de *phishing*, fuerza bruta, *malware*, caídas o fugas de información.

En la práctica, la mayoría de estos usuarios carece de visibilidad centralizada sobre qué activos están protegidos, qué vulnerabilidades presentan, quién tiene acceso para administrarlos o a quién avisar ante una emergencia. Gestionar esta información de forma dispersa impide detectar incidentes a tiempo, hacer seguimiento a las correcciones y mantener trazabilidad de los casos de soporte.

---

## 2. Descripción de la solución: Asfaleia

**Asfaleia** es una empresa y plataforma de ciberseguridad orientada a proteger los activos digitales de **personas naturales y empresas** mediante planes por suscripción.

Su operación combina dos niveles de defensa trabajando de forma coordinada:
- **Agentes propios de Inteligencia Artificial:** ejecutan monitoreo continuo sobre los activos registrados, detectan alertas e incidentes, realizan auditorías técnicas (generando hallazgos de vulnerabilidad y un puntaje de seguridad) y efectúan el triaje inicial de solicitudes de soporte.
- **Especialistas humanos en ciberseguridad (N1, N2 y N3):** intervienen cuando un incidente requiere escalamiento o cuando un cliente abre un ticket de soporte complejo, llevando cada caso hasta su mitigación y cierre.

---

## 3. Actores principales del sistema

- **Cliente (Titular):** Persona natural o empresa que contrata un plan de protección y registra sus activos digitales y contactos de emergencia.
- **Usuario del Portal / Representante:** Persona autorizada para iniciar sesión en el portal de Asfaleia (separando el nombre legal de la empresa de quien la administra), gestionar activos, revisar auditorías y abrir tickets.
- **Agentes de IA:** Motores autónomos especializados en *Monitoreo*, *Auditoría* o *Triaje*.
- **Especialistas de Ciberseguridad:** Analistas humanos encargados de atender incidentes escalados y resolver tickets.
- **Administradores de Asfaleia:** Personal interno que gestiona fichas de clientes, catálogos (planes, tipos de activo, tipos de amenaza) y asignaciones de monitoreo.

---

## 4. Estructura operativa (3 Dominios)

1. **Dominio A · Clientes, Acceso y Cobertura:** Gestiona la ficha del cliente, sus usuarios de portal con credenciales protegidas y MFA, sus contactos de emergencia priorizados, el catálogo de planes y el historial de suscripciones vigentes o pasadas.
2. **Dominio B · Activos Digitales y Vigilancia IA:** Centraliza los activos digitales clasificados por tipo y criticidad, el inventario de agentes de IA y la asignación de monitoreo continuo (relación `N:M` con frecuencia y estado).
3. **Dominio C · Incidentes, Auditorías y Soporte:** Registra las alertas detectadas por IA, su escalamiento a especialistas, las auditorías técnicas con sus hallazgos de vulnerabilidad y estado de remediación, así como los tickets de soporte y su bitácora cronológica de seguimiento.

---

## 5. ¿Por qué justifica una Base de Datos Relacional en SQL Server?

El caso de Asfaleia exige integridad referencial estricta y consultas estructuradas que solo un motor relacional normalizado hasta **3FN** garantiza con precisión:
- **Control de reglas de negocio:** evitar documentos o correos duplicados, controlar el cupo de activos protegidos según el plan activo, validar que un ticket no duplique vínculo de activo e incidente (regla XOR) y exigir autoría única en cada mensaje de seguimiento.
- **Eliminación de redundancias (3FN):** separar catálogos (`PlanProteccion`, `TipoActivo`, `TipoAmenaza`) de las tablas transaccionales para que un cambio comercial o técnico no corrompa registros históricos.
- **Trazabilidad completa:** reconstruir en cualquier momento qué agente de IA detectó una alerta, sobre qué activo de qué cliente ocurrió, qué especialista la atendió y qué hallazgos siguen pendientes de remediación.

---

## 6. Alcance de la Fase 1 (Producto Acreditable 01)

Esta primera fase se enfoca exclusivamente en el **diseño y validación del problema** antes de pasar a la programación física en SQL Server:
- Definición del caso y propósito de Asfaleia (`01-descripcion-caso.md`).
- Modelo Conceptual de Alto Nivel y su puente al Modelo Lógico de 16 tablas en 3FN (`02-modelo-conceptual.md`).
- 16 Requisitos Funcionales y 16 Historias de Usuario trazables (`03-requisitos-funcionales.md` y `04-historias-usuario.md`).
- Prototipos de baja fidelidad (wireframes) para validar el flujo con el usuario.

La creación física de tablas (DDL), el poblamiento de datos (DML) y la programación de vistas, procedimientos almacenados y triggers en SQL Server se abordarán en la siguiente etapa.
