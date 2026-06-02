
# STAQ — Sistema de Triaje Inteligente de A&G

**Documentación principal del proyecto**
HealthFirst Assurance Group / Cognizant · Dirección de Operaciones A&G

---

## 1. Descripción general

**STAQ** (Sistema de Triaje Inteligente de Apelaciones, Quejas y Reclamaciones) es una plataforma web interna desarrollada por Cognizant para HealthFirst Assurance Group, orientada a optimizar el proceso inicial de gestión de casos A&G dentro de la aseguradora de salud.

El sistema integra automáticamente información desde múltiples fuentes internas (Core de Pólizas, Sistema EHR, correo institucional), apoya la clasificación preliminar mediante reglas de negocio y procesamiento de lenguaje natural (NLP), detecta duplicidades y facilita la derivación inicial al área o especialista correspondiente, todo con trazabilidad completa y auditable.

Actualmente, el proceso de triaje depende de actividades manuales, información dispersa en sistemas heterogéneos y criterios individuales de clasificación, lo que genera retrasos sistemáticos, reprocesos, riesgo regulatorio y dificultad para realizar auditorías internas. STAQ resuelve estos problemas centralizando el proceso en una sola plataforma con automatización asistida y visibilidad operativa en tiempo real.

> El nombre **STAQ** hace referencia al proceso de triaje inteligente: clasificación ordenada, trazable y asistida por tecnología para la gestión de Apelaciones, Quejas y Reclamaciones.

---

## 2. Problema identificado

La gestión actual de casos A&G en HealthFirst Assurance Group depende de procesos manuales donde los analistas revisan información en múltiples sistemas antes de poder clasificar cada caso. Esta forma de trabajo genera los siguientes problemas operativos:

| Problema | Impacto |
|----------|---------|
| Mayor tiempo en la clasificación inicial por recolección manual de datos | Incumplimiento de SLAs regulatorios y mayor costo operativo |
| Información dispersa en Core Pólizas, EHR y correo sin vista consolidada | Decisiones de triaje con datos incompletos o desactualizados |
| Clasificación subjetiva y variable entre analistas sin criterios estandarizados | Reprocesos, rebotes y reasignaciones constantes |
| Detección manual de duplicados dependiente de la memoria del analista | Registros redundantes que consumen recursos sin aportar valor |
| Sin visibilidad en tiempo real del estado de los casos para supervisores | Imposibilidad de actuar preventivamente antes de vencer un SLA |
| Reconstrucción manual del historial para auditorías | Alto esfuerzo operativo y riesgo de evidencia incompleta ante entes reguladores |
| Sin monitoreo proactivo de SLAs | Los incumplimientos se detectan cuando ya ocurrieron, generando sanciones |

---

## 3. Visión del producto

> *Para los analistas de triaje, supervisores y directivos de operaciones de HealthFirst Assurance Group, que requieren gestionar de forma eficiente y trazable un volumen elevado de A&G, el **STAQ** es una plataforma web interna de gestión de casos que integra automáticamente información multicanal, apoya la clasificación preliminar con reglas y NLP, detecta duplicidades y facilita la derivación inicial con trazabilidad completa.*
>
> *A diferencia del proceso actual basado en revisión manual de sistemas dispersos, el STAQ estandariza y acelera el triaje, libera al personal especializado para tareas de mayor valor agregado y proporciona la visibilidad operativa necesaria para cumplir compromisos regulatorios y de servicio.*

---

## 4. Objetivos del sistema

El sistema STAQ busca alcanzar los siguientes objetivos de negocio medibles:

| Código | Objetivo | Métrica | Plazo |
|--------|----------|---------|-------|
| **OB-01** | Reducir el tiempo de triaje inicial en al menos un 50% respecto al proceso actual. | Tiempo promedio de triaje inferior a la línea base pre-lanzamiento. | 3 meses post-lanzamiento |
| **OB-02** | Alcanzar una tasa de clasificación correcta igual o superior al 90%. | Porcentaje de casos sin reclasificación posterior, validado por muestra mensual. | 6 meses post-lanzamiento |
| **OB-03** | Detectar automáticamente el 85% o más de casos duplicados al registro. | Tasa de detección validada por revisión de muestra mensual. | 3 meses post-lanzamiento |
| **OB-04** | Reducir en 40% los reprocesos por errores de triaje. | Número de reasignaciones por error de clasificación en el sistema. | 6 meses post-lanzamiento |
| **OB-05** | Proveer visibilidad en tiempo real para el 100% de supervisores. | Uso del panel de seguimiento por al menos el 90% de supervisores en el primer mes. | 1 mes post-lanzamiento |
| **OB-06** | Garantizar trazabilidad completa para auditorías sin esfuerzo manual adicional. | Cero observaciones por falta de evidencia en la primera auditoría interna. | 12 meses post-lanzamiento |

Para lograrlo, el sistema permite:

- Registrar casos desde múltiples canales con información parcial o completa.
- Consolidar automáticamente datos de afiliados, pólizas e historial clínico.
- Clasificar preliminarmente los casos con apoyo de reglas y NLP.
- Detectar y vincular casos duplicados o relacionados al momento del registro.
- Derivar casos al área o especialista correcto con criterios objetivos.
- Monitorear el estado de los casos y gestionar alertas preventivas de SLA.
- Mantener un Audit Trail inmutable de todas las acciones y decisiones.

---

## 5. Árbol de características

El árbol de características organiza todas las capacidades del sistema STAQ en una jerarquía de tres niveles: área funcional, característica principal y sub-características que la componen.


<img width="1945" height="1040" alt="image" src="https://github.com/user-attachments/assets/acaf40d4-4dc8-4b92-8218-d5fbd2d42752" />


### Resumen por área funcional

| Area | Caracteristicas | Sub-caracteristicas | Prioridad |
|------|:---------------:|:-------------------:|:---------:|
| Gestión de Casos | 4 | 19 | Alta |
| Clasificación y Triaje | 3 | 14 | Alta |
| Derivación y Asignación | 2 | 8 | Alta |
| Seguimiento Operativo | 2 | 9 | Alta |
| Trazabilidad y Auditoría | 2 | 9 | Alta |
| Seguridad y Acceso | 2 | 9 | Alta |
| Configuración y Administración | 2 | 8 | Media |
| Interfaz y Visualización | 2 | 8 | Media |
| **Total** | **19** | **84** | |

---

## 6. Diagrama de contexto

El diagrama de contexto muestra el sistema STAQ como una unidad y sus interacciones con los actores externos e internos que lo rodean.

### Imagen del diagrama

<img width="1153" height="876" alt="image" src="https://github.com/user-attachments/assets/9dfe4b7a-8be2-41c6-95b4-e2c65afd7c32" />


### Descripción de las interacciones

| Actor externo / sistema | Tipo de interacción | Dirección |
|------------------------|---------------------|:---------:|
| **Analista de Triaje** | Registra, clasifica y deriva casos A&G. Consulta expedientes y valida clasificaciones. | Bidireccional |
| **Supervisor Operativo** | Monitorea el tablero operativo, gestiona alertas de SLA y reasigna casos. | Bidireccional |
| **Director Médico** | Valida clasificaciones clínicas complejas y revisa adjuntos médicos. | Bidireccional |
| **Equipo de Calidad** | Consulta historial de cambios y exporta trazas de auditoría. | Entrada al sistema |
| **Administrador** | Gestiona usuarios, roles, reglas de clasificación y SLAs. | Bidireccional |
| **Core Pólizas** | Provee datos de afiliados, pólizas, coberturas y exclusiones. | Entrada al sistema |
| **Sistema EHR** | Provee historial médico, diagnósticos y notas clínicas del afiliado. | Entrada al sistema |
| **LDAP / Active Directory** | Gestiona autenticación centralizada y asignación de roles. | Bidireccional |
| **Correo institucional (Exchange)** | Fuente de ingesta automática de casos recibidos por correo. | Entrada al sistema |
| **Ente Regulador de Salud** | Define los SLAs obligatorios y recibe evidencia de cumplimiento. | Salida del sistema |
| **Afiliados y Proveedores** | Origen de los casos A&G recibidos por múltiples canales. | Entrada al sistema |

---

## 7. Usuarios principales

| Usuario | Rol en el sistema | Frecuencia de uso |
|---------|-------------------|:-----------------:|
| **Analista de Triaje** | Usuario operativo principal. Registra, clasifica, valida y deriva los casos A&G diariamente. | Alta — uso diario intensivo |
| **Supervisor Operativo** | Monitorea el proceso, controla tiempos de atención y gestiona alertas de SLA. | Alta — uso diario |
| **Director Médico** | Valida clasificaciones de apelaciones clínicas complejas escaladas por el sistema. | Media — según volumen clínico |
| **Equipo de Calidad** | Consulta historial de cambios y exporta trazas para auditorías regulatorias. | Media — uso por muestreo |
| **Administrador** | Gestiona usuarios, roles, reglas de clasificación y SLAs del sistema. | Media — según necesidad operativa |

---

## 8. Alcance general

### Dentro del alcance

| Capacidad | Descripcion |
|-----------|-------------|
| Recepción multicanal | Registro de casos desde portal, correo, teléfono y formulario físico. |
| Consolidación de información | Integración automática desde Core Pólizas, EHR y gestión documental. |
| Clasificación preliminar | Clasificación asistida por reglas y NLP con nivel de confiabilidad. |
| Detección de duplicidades | Identificación automática de casos duplicados o relacionados al registro. |
| Derivación contextual | Asignación al área o especialista según tipo, prioridad y carga operativa. |
| Seguimiento y alertas de SLA | Monitoreo proactivo de tiempos regulatorios con alertas preventivas. |
| Trazabilidad y auditoría | Audit Trail inmutable de todas las acciones y decisiones sobre los casos. |
| Gestión de acceso y seguridad | Control de acceso por perfil (RBAC), SSO con LDAP/AD y cifrado de datos. |
| Configuración sin código | Actualización de reglas y SLAs por administrador funcional. |

### Fuera del alcance

| Elemento excluido | Justificación |
|-------------------|---------------|
| Resolución definitiva de apelaciones y reclamaciones | El proyecto cubre únicamente la fase de triaje e inicio de gestión. |
| Procesos financieros y pagos | Corresponde a sistemas financieros existentes de la aseguradora. |
| Facturación médica | Fuera del dominio de la gestión A&G. |
| Decisiones clínicas finales | Responsabilidad del equipo médico externo al sistema. |
| Portales de autoatención para afiliados | No contemplado en el alcance acordado con el patrocinador. |
| Migración de expedientes históricos | Requiere proyecto independiente de gestión de datos. |
| Reportería estratégica avanzada (BI) | Alcance futuro pendiente de aprobación. |

---

## 9. Arquitectura de alto nivel

STAQ es una aplicación web interna que opera sobre la infraestructura corporativa de HealthFirst Assurance Group. Se integra con los sistemas existentes mediante APIs y conectores definidos por el equipo de TI interno.

| Componente | Descripcion |
|------------|-------------|
| **Interfaz web** | Aplicación web accesible desde Chrome, Firefox y Edge sin instalación adicional. Resolución mínima 1366×768 px. |
| **Motor de clasificación** | Componente que evalúa reglas de negocio y NLP para asignar categoría, subcategoría, prioridad y nivel de confiabilidad. |
| **Motor de detección de duplicados** | Componente que calcula similitud semántica para identificar casos duplicados o relacionados al momento del registro. |
| **Motor de alertas de SLA** | Componente que monitorea vencimientos de SLA y genera alertas preventivas para el supervisor operativo. |
| **Worker de integración** | Proceso automatizado que consolida datos desde Core Pólizas y Sistema EHR al registrar o actualizar un caso. |
| **DB Auditoría Inmutable** | Repositorio de registro cronológico e inmutable de todas las acciones auditables del sistema. |
| **Capa de integraciones** | Conectores con Core Pólizas (API REST), Sistema EHR (SOAP/REST), LDAP/AD (LDAP) y Correo Exchange (IMAP). |
| **Seguridad** | Autenticación SSO con LDAP/AD, control de acceso RBAC, cifrado TLS v1.3 en tránsito y cifrado en reposo. |

### Restricciones técnicas principales

| ID | Restricción |
|----|-------------|
| **R-01** | Accesible desde Chrome, Firefox y Edge sin instalación adicional. |
| **R-02** | Cumplimiento HIPAA / LOPDP: cifrado en tránsito y reposo, control de acceso y auditoría. |
| **R-03** | Integración con sistemas internos vía APIs definidas por TI de la aseguradora. |
| **R-04** | Sin almacenamiento de datos sensibles fuera del perímetro controlado. |
| **R-07** | Reglas y SLAs actualizables por administrador funcional sin modificar código fuente. |

---

## 10. Documentación de la wiki

| N. | Página | Descripción |
|----|--------|-------------|
| 1 | [[Visión del Producto](https://claude.ai/chat/Vision_Producto_STAQ.md)](./Vision_Producto_STAQ.md) | Situación actual, declaración del problema, objetivos de negocio, stakeholders, características principales, restricciones, riesgos y criterios de éxito. |
| 2 | [[Requisitos del Sistema](https://claude.ai/chat/Requisitos_Sistema_STAQ.md)](./Requisitos_Sistema_STAQ.md) | Requisitos funcionales, no funcionales, de datos, de interfaz, reglas de negocio, requisitos de seguridad y operación. |
| 3 | [[Actores y Usuarios](https://claude.ai/chat/Actores_Usuarios_STAQ.md)](./Actores_Usuarios_STAQ.md) | Registro de interesados, actores del sistema, clases de usuarios, perfiles, necesidades y matriz RACI. |
| 4 | [[Requisitos Funcionales e Historias de Usuario](https://claude.ai/chat/RF_RNF_HU_STAQ.md)](./RF_RNF_HU_STAQ.md) | Detalle completo de los 19 RF, 25 RNF, 18 historias de usuario y matriz de trazabilidad. |
| 5 | [[Especificación de Casos de Uso](https://claude.ai/chat/Especificacion_Casos_Uso_STAQ.md)](./Especificacion_Casos_Uso_STAQ.md) | Especificación detallada de los 19 casos de uso (CU-001 al CU-019) con flujos, excepciones y criterios de aceptación. |
| 6 | [[CU-001 Caso de Uso Específico](https://claude.ai/chat/CU001_Registro_Clasificacion_STAQ.md)](./CU001_Registro_Clasificacion_STAQ.md) | Especificación completa del caso de uso principal: registro y clasificación de casos A&G. |
| 7 | [[Seguridad, Privacidad y Operación](https://claude.ai/chat/Seguridad_Privacidad_Operacion_STAQ.md)](./Seguridad_Privacidad_Operacion_STAQ.md) | Requisitos de seguridad, gestión de datos personales, roles y permisos, auditoría, cumplimiento normativo, ambientes y soporte. |

---

> **Estándares de referencia:** IEEE Std 830-1998 · ISO/IEC/IEEE 29148:2018 · ISO/IEC 25010:2023 · BABOK v3 (IIBA, 2015) · Wiegers & Beatty (2013) · Gottesdiener (2005)