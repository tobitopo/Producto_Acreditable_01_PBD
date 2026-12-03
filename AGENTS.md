# CONTEXTO MAESTRO DEL PROYECTO — ASFALEIA

## 1. Propósito del Proyecto
**Asfaleia** es una empresa de ciberseguridad que protege los activos digitales (sitios web, cuentas, correos, dominios y aplicaciones) de **personas naturales y empresas** bajo un modelo de planes por suscripción. Su operación combina **agentes propios de IA** (monitoreo continuo, detección de alertas/incidentes, auditorías técnicas y triaje inicial) con **especialistas humanos** (atención de escalamientos y tickets de soporte).

Este repositorio corresponde al **Producto Acreditable 01** del curso de **Programación de Base de Datos** (motor objetivo: **Microsoft SQL Server**), desarrollado por un equipo de **4 integrantes**.

## 2. Alcance Actual (Fase 1 — Solo Diseño y Documentación)
En esta etapa construimos exclusivamente:
1. Modelo Entidad-Relación (MER) normalizado hasta la **Tercera Forma Normal (3FN)**.
2. Diccionario de datos con tipos nativos de SQL Server, claves y restricciones.
3. **16 Requerimientos Funcionales** y sus **16 Historias de Usuario** trazadas al modelo.

**Restricción estricta:** NO escribir scripts DDL (`CREATE TABLE`), DML (`INSERT`), procedimientos almacenados ni código de aplicación todavía. La creación y el llenado de la base de datos corresponden a la siguiente fase.

## 3. Reglas de Modelado y Normalización (SQL Server — 3FN)
- **Nivel de complejidad:** Difícil equilibrado (16 tablas exactas, sin sobre-ingeniería ni tablas redundantes).
- **1FN:** Todos los atributos son atómicos; contactos de emergencia, usuarios del portal, hallazgos y seguimientos viven en tablas separadas.
- **2FN:** En tablas con clave primaria compuesta (`AsignacionMonitoreo`), todos los atributos no clave dependen de la clave completa.
- **3FN:** Sin dependencias transitivas; los catálogos (`PlanProteccion`, `TipoActivo`, `TipoAmenaza`) se separan de las tablas transaccionales.
- **Integridad referencial estricta:** Prohibidas las llaves foráneas polimórficas. Cuando una fila puede tener un autor de 3 entidades distintas (`SeguimientoTicket`), se usan 3 columnas FK opcionales controladas por una restricción `CHECK` de exclusividad mutua.
- **Convenciones de nombres:** Tablas en `PascalCase` singular (`ActivoDigital`, `TicketSoporte`); columnas en `snake_case` (`id_cliente`, `fecha_registro`); documentación y descripciones en español.
- **Tipos de datos de referencia (SQL Server):** `INT`/`BIGINT IDENTITY`, `NVARCHAR(n)`, `DECIMAL(10,2)`, `BIT`, `DATE`, `DATETIME2(0)`.

## 4. Núcleo de Entidades Aprobadas (16 Tablas)
- **Módulo A — Clientes, Acceso y Suscripciones:** `Cliente`, `UsuarioPortal`, `ContactoEmergencia`, `PlanProteccion`, `Suscripcion`.
- **Módulo B — Activos Digitales y Monitoreo con IA:** `TipoActivo`, `ActivoDigital`, `AgenteIA`, `AsignacionMonitoreo` (tabla puente N:M).
- **Módulo C — Incidentes, Auditorías y Soporte:** `Especialista`, `TipoAmenaza`, `IncidenteAlerta`, `Auditoria`, `HallazgoVulnerabilidad`, `TicketSoporte`, `SeguimientoTicket`.

## 5. Reglas Operativas del Agente
- Respeta siempre la arquitectura de las 16 tablas; si detectas una inconsistencia de 3FN o una ambigüedad de negocio, detente y repórtala antes de inventar tablas nuevas.
- Entrega siempre un reporte breve al terminar cada tarea indicando: archivos creados/modificados, validaciones realizadas y posibles observaciones.