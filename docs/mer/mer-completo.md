# Asfaleia · Modelo Entidad-Relación completo

Modelo lógico de la Fase 1 para Microsoft SQL Server. Contiene las 16 tablas aprobadas en [AGENTS.md](../../AGENTS.md) y los atributos del [Diccionario de Datos y MER de Asfaleia](../../Diccionario%20de%20Datos%20y%20MER%20%E2%80%94%20Asfaleia%20%283FN%29.pdf).

## Convenciones

- `PK` identifica la clave primaria, `FK` una clave foránea y `UK` una columna con restricción de unicidad (`UQ` en el diccionario).
- El comentario `NULL` señala un atributo opcional. Todos los demás atributos son obligatorios. `IDENTITY(1,1)` indica la generación del identificador en las PK simples. En `PlanProteccion.precio_mensual`, el comentario conserva el tipo exacto `DECIMAL(10,2)` con su precisión y escala.
- La línea continua indica que la FK forma parte de la PK de la tabla dependiente. La línea punteada indica que la tabla dependiente tiene una PK propia. Los símbolos de los extremos muestran la cardinalidad. [Sintaxis oficial de diagramas ER de Mermaid](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)

```mermaid
erDiagram
    Cliente {
        INT id_cliente PK "IDENTITY(1,1)"
        NVARCHAR(15) tipo_cliente
        NVARCHAR(20) tipo_documento
        NVARCHAR(25) numero_documento UK
        NVARCHAR(150) nombre_razon_social
        NVARCHAR(120) correo_principal
        NVARCHAR(25) telefono
        DATETIME2(0) fecha_registro
        NVARCHAR(15) estado
    }
    UsuarioPortal {
        INT id_usuario PK "IDENTITY(1,1)"
        INT id_cliente FK
        NVARCHAR(80) nombres
        NVARCHAR(80) apellidos
        NVARCHAR(60) cargo_rol "NULL"
        NVARCHAR(120) correo_acceso UK
        NVARCHAR(255) password_hash
        BIT mfa_habilitado
        BIT es_representante
        NVARCHAR(15) estado
        DATETIME2(0) fecha_creacion
    }
    ContactoEmergencia {
        INT id_contacto PK "IDENTITY(1,1)"
        INT id_cliente FK
        NVARCHAR(120) nombre_completo
        NVARCHAR(60) relacion_cargo
        NVARCHAR(25) telefono
        NVARCHAR(120) correo "NULL"
        TINYINT prioridad
    }
    PlanProteccion {
        INT id_plan PK "IDENTITY(1,1)"
        NVARCHAR(60) nombre_plan UK
        NVARCHAR(300) descripcion "NULL"
        DECIMAL precio_mensual "DECIMAL(10,2)"
        INT limite_activos
        INT sla_horas
        NVARCHAR(15) estado
    }
    Suscripcion {
        INT id_suscripcion PK "IDENTITY(1,1)"
        INT id_cliente FK
        INT id_plan FK
        DATE fecha_inicio
        DATE fecha_fin
        NVARCHAR(15) estado
        BIT renovacion_automatica
    }
    TipoActivo {
        INT id_tipo_activo PK "IDENTITY(1,1)"
        NVARCHAR(50) nombre_tipo UK
        NVARCHAR(250) descripcion "NULL"
        BIT requiere_url
    }
    ActivoDigital {
        INT id_activo PK "IDENTITY(1,1)"
        INT id_cliente FK
        INT id_tipo_activo FK
        NVARCHAR(120) nombre_activo
        NVARCHAR(255) identificador_o_url
        NVARCHAR(15) nivel_criticidad
        NVARCHAR(20) estado_proteccion
        DATETIME2(0) fecha_alta
    }
    AgenteIA {
        INT id_agente PK "IDENTITY(1,1)"
        NVARCHAR(30) codigo_agente UK
        NVARCHAR(80) nombre
        NVARCHAR(25) especialidad
        NVARCHAR(30) version_modelo
        NVARCHAR(20) estado
        DATE fecha_despliegue
    }
    AsignacionMonitoreo {
        INT id_activo PK, FK
        INT id_agente PK, FK
        INT frecuencia_minutos
        DATETIME2(0) fecha_asignacion
        NVARCHAR(15) estado
    }
    Especialista {
        INT id_especialista PK "IDENTITY(1,1)"
        NVARCHAR(80) nombres
        NVARCHAR(80) apellidos
        NVARCHAR(120) correo_corporativo UK
        NVARCHAR(60) especialidad
        NVARCHAR(10) nivel_soporte
        NVARCHAR(15) estado
    }
    TipoAmenaza {
        INT id_tipo_amenaza PK "IDENTITY(1,1)"
        NVARCHAR(60) nombre_amenaza UK
        NVARCHAR(15) severidad_base
        NVARCHAR(300) descripcion "NULL"
    }
    IncidenteAlerta {
        INT id_incidente PK "IDENTITY(1,1)"
        INT id_activo FK
        INT id_tipo_amenaza FK
        INT id_agente_detector FK
        INT id_especialista_asignado FK "NULL"
        NVARCHAR(150) titulo
        NVARCHAR(MAX) descripcion
        NVARCHAR(15) severidad
        NVARCHAR(20) estado
        DATETIME2(0) fecha_deteccion
        DATETIME2(0) fecha_cierre "NULL"
    }
    Auditoria {
        INT id_auditoria PK "IDENTITY(1,1)"
        INT id_activo FK
        INT id_agente_ejecutor FK
        NVARCHAR(20) tipo_auditoria
        DATETIME2(0) fecha_inicio
        DATETIME2(0) fecha_fin "NULL"
        TINYINT puntaje_seguridad "NULL"
        NVARCHAR(20) estado
    }
    HallazgoVulnerabilidad {
        INT id_hallazgo PK "IDENTITY(1,1)"
        INT id_auditoria FK
        NVARCHAR(30) codigo_estandar "NULL"
        NVARCHAR(150) titulo
        NVARCHAR(MAX) descripcion
        NVARCHAR(15) severidad
        NVARCHAR(MAX) recomendacion
        NVARCHAR(20) estado_remediacion
    }
    TicketSoporte {
        INT id_ticket PK "IDENTITY(1,1)"
        INT id_usuario_creador FK
        INT id_activo FK "NULL"
        INT id_incidente FK "NULL"
        INT id_agente_triaje FK "NULL"
        INT id_especialista FK "NULL"
        NVARCHAR(150) asunto
        NVARCHAR(MAX) descripcion
        NVARCHAR(15) prioridad
        NVARCHAR(20) estado
        DATETIME2(0) fecha_apertura
        DATETIME2(0) fecha_cierre "NULL"
    }
    SeguimientoTicket {
        INT id_seguimiento PK "IDENTITY(1,1)"
        INT id_ticket FK
        INT id_usuario_portal FK "NULL"
        INT id_especialista FK "NULL"
        INT id_agente_ia FK "NULL"
        NVARCHAR(MAX) mensaje
        DATETIME2(0) fecha_registro
    }

    Cliente ||..o{ UsuarioPortal : habilita
    Cliente ||..o{ ContactoEmergencia : registra
    Cliente ||..o{ Suscripcion : contrata
    PlanProteccion ||..o{ Suscripcion : respalda
    Cliente ||..o{ ActivoDigital : posee
    TipoActivo ||..o{ ActivoDigital : clasifica
    ActivoDigital ||--o{ AsignacionMonitoreo : recibe
    AgenteIA ||--o{ AsignacionMonitoreo : asume
    ActivoDigital ||..o{ IncidenteAlerta : registra
    TipoAmenaza ||..o{ IncidenteAlerta : clasifica
    AgenteIA ||..o{ IncidenteAlerta : detecta
    Especialista |o..o{ IncidenteAlerta : atiende
    ActivoDigital ||..o{ Auditoria : recibe
    AgenteIA ||..o{ Auditoria : ejecuta
    Auditoria ||..o{ HallazgoVulnerabilidad : genera
    UsuarioPortal ||..o{ TicketSoporte : abre
    ActivoDigital |o..o{ TicketSoporte : motiva
    IncidenteAlerta |o..o{ TicketSoporte : origina
    AgenteIA |o..o{ TicketSoporte : clasifica
    Especialista |o..o{ TicketSoporte : atiende
    TicketSoporte ||..o{ SeguimientoTicket : agrupa
    UsuarioPortal |o..o{ SeguimientoTicket : escribe
    Especialista |o..o{ SeguimientoTicket : escribe
    AgenteIA |o..o{ SeguimientoTicket : escribe
```

## Integridad referencial

Cada fila de `SeguimientoTicket` pertenece a un ticket y tiene exactamente un autor. Un `CHECK` exige que exactamente una de las columnas `id_usuario_portal`, `id_especialista` e `id_agente_ia` tenga valor. Cada columna referencia la PK de la tabla que corresponde al tipo de autor.

La [matriz de relaciones](mer-por-modulos.md#resumen-de-relaciones) documenta los roles de las FK y el criterio de cardinalidad. La [validación de 3FN](validacion-3fn.md) explica las dependencias funcionales del modelo.
