
# Actores y Usuarios

**STAQ — Sistema de Triaje Inteligente de A&G**
HealthFirst Assurance Group / Cognizant · Dirección de Operaciones A&G

</div>

---

| Campo | Valor |
|-------|-------|
| **Proyecto** | STAQ — Sistema de Triaje Inteligente de A&G |
| **Versión** | 1.0 |
| **Fecha** | 01/06/2026 |
| **Responsable (BA)** | Josué Pardo y Anthony Romero |
| **Organización** | HealthFirst Assurance Group (Cliente) / Cognizant (Proveedor) |
| **Estado** | Borrador |
| **Clasificación** | Confidencial |

---


---

## 1. Interesados del proyecto

Los interesados son las personas, grupos o áreas que tienen relación directa o indirecta con el desarrollo, implementación y funcionamiento del sistema STAQ. Se clasifican según su nivel de influencia sobre el proyecto y su interés en los resultados.

| Código | Interesado | Rol en el proyecto | Poder | Interes | Estrategia de gestión |
|--------|------------|-------------------|:-----:|:-------:|----------------------|
| **STK-01** | Dirección de Operaciones A&G | Patrocinador del proyecto. Responsable principal del área A&G y de la aprobación de decisiones estratégicas. | Alto | Alto | Gestionar de cerca: informes ejecutivos quincenales e involucramiento en hitos clave del proyecto. |
| **STK-02** | Equipo Legal y Compliance | Validadores de trazabilidad y cumplimiento regulatorio. Revisan que el sistema cumpla con las normativas aplicables de salud. | Alto | Alto | Gestionar de cerca: participación en validación de reglas de negocio y revisión de evidencia de auditoría. |
| **STK-03** | Analistas de triaje | Usuarios primarios del sistema. Operan el STAQ diariamente para registrar, clasificar y derivar casos A&G. | Bajo | Alto | Mantener informados y comprometidos: talleres de elicitación, pruebas piloto y capacitación progresiva. |
| **STK-04** | Supervisores operativos | Monitorean el proceso, controlan tiempos de atención y gestionan la carga operativa de los analistas. | Medio | Alto | Colaborar activamente: definición de paneles de visibilidad y KPIs de supervisión operativa. |
| **STK-05** | Equipo de Desarrollo / Cognizant | Construye, integra y mantiene el sistema conforme a las especificaciones funcionales y técnicas aprobadas. | Medio | Alto | Colaborar activamente: participación en sesiones de requisitos, revisión de prototipos y validación técnica. |
| **STK-06** | Equipo de Calidad (QA) | Valida que las funcionalidades implementadas cumplan los criterios de aceptación definidos antes del lanzamiento. | Medio | Alto | Colaborar activamente: diseño de casos de prueba y revisión de cobertura de requisitos. |
| **STK-07** | Equipo de TI Interno | Administra la infraestructura, seguridad e integraciones con sistemas legados de la aseguradora. | Medio | Medio | Colaborar en integración con sistemas existentes y en la aplicación de políticas de seguridad corporativa. |
| **STK-08** | Ente Regulador de Salud | Control normativo externo. Define los SLAs obligatorios de respuesta y los requisitos de trazabilidad regulatoria. | Alto | Bajo | Mantener satisfecho: garantizar cumplimiento de normativas vigentes antes del lanzamiento. |
| **STK-09** | Afiliados y Proveedores de Salud | Beneficiarios indirectos del sistema. Son la fuente de los casos A&G y los destinatarios de las respuestas. | Bajo | Alto | Mantener informados: comunicación sobre mejoras en tiempos de respuesta y calidad de atención. |
| **STK-10** | Director médico | Valida clasificaciones de apelaciones clínicas complejas que el sistema escala por ambigüedad o criticidad. | Medio | Alto | Consultar puntualmente: involucrar en la validación de categorías clínicas y reglas de derivación. |

---

## 2. Actores del sistema

Los actores representan los roles que interactúan directamente con el sistema STAQ, ya sea como usuarios humanos o como sistemas externos. Se distinguen entre actores primarios (inician casos de uso) y actores secundarios (participan como soporte o destinatarios).

### Actores humanos

| Actor | Tipo | Descripción | Casos de uso principales |
|-------|------|-------------|--------------------------|
| **Analista de Triaje** | Primario | Personal operativo que recibe, revisa, clasifica y deriva casos A&G. Es el actor con mayor frecuencia de interacción con el sistema. | CU-001, CU-002, CU-003, CU-004, CU-006, CU-007, CU-008, CU-012, CU-019 |
| **Supervisor Operativo** | Primario | Monitorea el estado de los casos, gestiona alertas de SLA, reasigna casos y aprueba cambios de configuración operativa. | CU-009, CU-010, CU-011, CU-016 |
| **Director Médico** | Primario | Profesional médico que valida o corrige clasificaciones en casos clínicos complejos escalados por el sistema. | CU-002, CU-004, CU-006, CU-009, CU-019 |
| **Equipo de Calidad** | Primario | Consulta historial de cambios, verifica trazabilidad de procesos y exporta trazas de auditoría para revisiones regulatorias. | CU-013, CU-014 |
| **Administrador** | Primario | Configura usuarios, roles, reglas de clasificación y SLAs del sistema sin intervenir el código fuente. | CU-015, CU-016 |
| **Todos los usuarios** | Primario | Cualquier usuario que accede al sistema debe autenticarse mediante SSO institucional. | CU-017 |

### Actores del sistema (sistemas externos)

| Actor | Tipo | Descripción | Casos de uso donde participa |
|-------|------|-------------|------------------------------|
| **Core Pólizas «sistema»** | Secundario externo | Sistema de gestión de pólizas y coberturas. Provee información de afiliados, planes, vigencia y exclusiones contractuales. | CU-001, CU-018 |
| **Sistema EHR «sistema»** | Secundario externo | Registro Clínico Electrónico. Provee historial médico, diagnósticos, órdenes y notas clínicas del afiliado. | CU-001, CU-018, CU-019 |
| **LDAP / AD «sistema»** | Secundario externo | Directorio Activo institucional. Gestiona autenticación centralizada, perfiles y roles de acceso de los usuarios. | CU-015, CU-017 |
| **Motor de clasificación «sistema»** | Secundario interno | Componente que evalúa reglas de negocio y NLP para asignar categoría, subcategoría, prioridad y nivel de confiabilidad. | CU-003, CU-005, CU-006, CU-016 |
| **Motor de detección «sistema»** | Secundario interno | Componente que calcula similitud semántica para identificar casos duplicados o relacionados al momento del registro. | CU-007 |
| **Motor de alertas «sistema»** | Secundario interno | Componente que monitorea vencimientos de SLA y genera alertas preventivas para el supervisor operativo. | CU-010 |
| **DB Auditoría Inmutable «sistema»** | Secundario interno | Repositorio de registro cronológico e inmutable de todas las acciones auditables realizadas sobre los casos. | CU-013, CU-014 |
| **Sistema de auditoría** | Secundario interno | Receptor de justificaciones de triaje y evidencia documental asociada a las decisiones operativas. | CU-008 |
| **Worker de Integración «sistema»** | Secundario interno | Proceso automatizado que orquesta la consolidación de datos desde sistemas externos al registrar o actualizar un caso. | CU-018 |
| **Notificaciones «sistema»** | Secundario interno | Servicio de envío de notificaciones internas a analistas, supervisores y áreas destino. | CU-004, CU-011 |

---

## 3. Clases de usuarios

Los usuarios del sistema se agrupan según las actividades que realizan y el nivel de acceso que requieren para operar el STAQ.

| Código | Clase de usuario | Descripción | Frecuencia de uso | Nivel técnico |
|--------|-----------------|-------------|:-----------------:|:-------------:|
| **USR-01** | Administrador | Gestiona el ciclo de vida de usuarios, roles, permisos, reglas de clasificación y configuraciones generales del sistema. No opera casos directamente. | Media | Avanzado |
| **USR-02** | Usuario operativo | Recibe, registra, revisa, clasifica, valida, corrige y deriva los casos de apelaciones, quejas y reclamaciones. Incluye Analistas de triaje y Directores médicos. | Alta — uso diario intensivo | Medio |
| **USR-03** | Supervisor operativo | Monitorea el estado de los casos, gestiona alertas de SLA, reasigna casos, aprueba configuraciones y supervisa cargas de trabajo. | Alta — uso diario | Medio |
| **USR-04** | Usuario consultor | Consulta información, reportes, trazabilidad y estado de los casos sin capacidad de modificar datos del proceso principal. Incluye Equipo de Calidad y áreas de auditoría. | Media — uso por muestreo | Medio |

---

## 4. Perfil de usuarios clave

### Analista de Triaje

| Campo | Descripción |
|-------|-------------|
| **Descripción** | Personal administrativo encargado de recibir, clasificar y derivar los casos A&G. Con el STAQ supervisará y corregirá la clasificación automática generada por el motor de reglas y NLP. |
| **Necesidades clave** | Visualizar casos entrantes de forma unificada; validar o corregir la clasificación propuesta; detectar duplicados; derivar casos al área correcta; consultar historial sin navegar múltiples sistemas. |
| **Nivel técnico** | Medio — familiaridad con sistemas de gestión, sin experiencia previa con herramientas de clasificación automática. |
| **Frecuencia de uso** | Diario — es el actor con mayor volumen de interacción con el sistema. |
| **Restricciones** | Debe operar bajo presión de alto volumen; la interfaz debe ser clara y minimizar errores de captura. Acceso restringido a datos clínicos sensibles según perfil asignado. |
| **Casos de uso principales** | CU-001, CU-003, CU-006, CU-007, CU-008, CU-012 |

---

### Supervisor Operativo

| Campo | Descripción |
|-------|-------------|
| **Descripción** | Responsable de monitorear la operación del área A&G, controlar tiempos de atención, gestionar alertas de vencimiento de SLA y balancear la carga de trabajo entre analistas. |
| **Necesidades clave** | Panel en tiempo real del estado de todos los casos activos; alertas preventivas de SLA; capacidad de reasignar casos y escalar situaciones críticas; visibilidad de carga por analista. |
| **Nivel técnico** | Medio — experiencia en herramientas de supervisión operativa y reportes. |
| **Frecuencia de uso** | Diario — consulta el tablero varias veces durante el turno. |
| **Restricciones** | Requiere información sintetizada y accionable. Tiempo limitado para revisar cada caso individualmente. |
| **Casos de uso principales** | CU-009, CU-010, CU-011, CU-016 |

---

### Director Médico

| Campo | Descripción |
|-------|-------------|
| **Descripción** | Profesional médico con autoridad clínica para revisar y validar casos de apelaciones que requieren criterio especializado. Interviene cuando el motor escala un caso por complejidad o ambigüedad clínica. |
| **Necesidades clave** | Recibir casos pre-clasificados con información consolidada; acceder al historial médico del paciente y políticas normativas desde una sola vista; emitir correcciones de categorización con trazabilidad. |
| **Nivel técnico** | Medio — alta competencia clínica con uso moderado de sistemas digitales. |
| **Frecuencia de uso** | Diario, con menor volumen de casos que el analista de triaje. |
| **Restricciones** | Tiempo muy limitado; requiere información sintetizada y accionable. Acceso a datos clínicos confidenciales con trazabilidad completa de cada acción. |
| **Casos de uso principales** | CU-004, CU-006, CU-009, CU-019 |

---

### Equipo de Calidad

| Campo | Descripción |
|-------|-------------|
| **Descripción** | Equipo encargado de verificar que los procesos de triaje y las decisiones tomadas cumplan los estándares internos y la normativa regulatoria vigente. |
| **Necesidades clave** | Acceder al historial completo de cambios de cada caso; exportar trazas de auditoría en PDF o CSV; identificar patrones de error en la clasificación; verificar tiempos de respuesta vs. SLAs. |
| **Nivel técnico** | Medio — experiencia en auditoría de procesos y uso habitual de herramientas de reporte. |
| **Frecuencia de uso** | Semanal / por muestreo según ciclo de auditoría. |
| **Restricciones** | Acceso de solo lectura al repositorio de auditoría. No puede modificar casos ni registros históricos. |
| **Casos de uso principales** | CU-013, CU-014 |

---

### Administrador

| Campo | Descripción |
|-------|-------------|
| **Descripción** | Responsable de la configuración y administración del sistema: gestión de usuarios, roles, permisos, reglas de clasificación, SLAs y parámetros generales. |
| **Necesidades clave** | Crear, editar y desactivar usuarios con sincronización a LDAP/AD; actualizar reglas de clasificación y tiempos SLA sin intervenir el código fuente; consultar el registro de cambios de configuración. |
| **Nivel técnico** | Avanzado — experiencia en administración de sistemas y directorios de usuarios. |
| **Frecuencia de uso** | Media — interviene en alta y baja de usuarios, cambios de configuración y actualizaciones de reglas. |
| **Restricciones** | Sus cambios de configuración tienen efecto inmediato sobre el motor de clasificación; deben validarse antes de aplicarse en producción. |
| **Casos de uso principales** | CU-015, CU-016 |

---

## 5. Necesidades principales de los usuarios

Las necesidades representan los problemas operativos que el sistema STAQ debe resolver para cada tipo de usuario.

| Código | Usuario | Necesidad | Prioridad | RF relacionado |
|--------|---------|-----------|:---------:|----------------|
| **NEC-01** | Analista de triaje | Ver en una sola pantalla los casos recibidos, la información relevante del afiliado y la clasificación sugerida, sin revisar múltiples sistemas manualmente. | Alta | RF-001, RF-002, RF-014 |
| **NEC-02** | Analista de triaje | Identificar automáticamente casos duplicados o relacionados al momento del registro para evitar trabajo redundante. | Alta | RF-003 |
| **NEC-03** | Analista de triaje | Corregir la clasificación automática cuando no sea correcta, dejando evidencia del fundamento de la decisión. | Alta | RF-006, RF-008 |
| **NEC-04** | Analista de triaje | Derivar casos al área correcta con criterios objetivos, sin depender exclusivamente del criterio personal. | Alta | RF-007 |
| **NEC-05** | Analista de triaje | Gestionar casos que no pueden avanzar por falta de información, sin perder el control del SLA durante la espera. | Alta | RF-011 |
| **NEC-06** | Supervisor operativo | Monitorear el estado de todos los casos activos en tiempo real para detectar retrasos y tomar acciones antes de incumplir SLAs. | Alta | RF-004, RF-019 |
| **NEC-07** | Supervisor operativo | Recibir alertas preventivas cuando un caso esté en riesgo de vencer su SLA regulatorio, con opciones de acción disponibles. | Alta | RF-009 |
| **NEC-08** | Supervisor operativo | Reasignar casos entre analistas para balancear la carga operativa cuando sea necesario. | Alta | RF-010 |
| **NEC-09** | Director médico | Revisar los adjuntos clínicos del caso desde el propio sistema sin necesidad de acceder a otros sistemas externos. | Alta | RF-015 |
| **NEC-10** | Director médico | Validar o corregir clasificaciones de apelaciones clínicas complejas con trazabilidad de la decisión tomada. | Alta | RF-006, RF-008 |
| **NEC-11** | Equipo de calidad | Acceder al historial completo de cambios y decisiones de un caso para verificar trazabilidad y cumplimiento regulatorio. | Alta | RF-005, RF-013 |
| **NEC-12** | Equipo de calidad | Exportar el Audit Trail en formatos estándar (PDF, CSV) para preparar evidencia ante auditorías regulatorias. | Alta | RF-013 |
| **NEC-13** | Administrador | Gestionar usuarios y roles de forma centralizada con sincronización al directorio institucional. | Media | RF-016 |
| **NEC-14** | Administrador | Actualizar reglas de clasificación y tiempos SLA sin depender del equipo de desarrollo para cambios operativos. | Media | RF-018 |
| **NEC-15** | Todos los usuarios | Acceder al sistema con las credenciales institucionales existentes, sin necesidad de registros adicionales. | Alta | RF-017 |

---

## 6. Matriz RACI

La matriz RACI define la participación y responsabilidad de cada rol dentro de las actividades principales del proyecto STAQ.

### Leyenda

| Letra | Significado | Descripción |
|-------|-------------|-------------|
| **R** | Responsable | Ejecuta la actividad directamente. |
| **A** | Aprueba | Tiene autoridad para validar y aprobar el resultado. Solo puede haber un A por actividad. |
| **C** | Consultado | Aporta información o criterio antes o durante la actividad. Comunicación bidireccional. |
| **I** | Informado | Recibe el resultado o avance. Comunicación unidireccional. |

### Actividades de análisis y requisitos

| Actividad | Cliente / HealthFirst | Usuario clave | Analista de Negocio | Arquitecto | QA | Patrocinador |
|-----------|:---------------------:|:-------------:|:-------------------:|:----------:|:--:|:------------:|
| Levantamiento de requisitos | C | R | A/R | C | C | I |
| Priorización de requisitos | C | C | R | C | C | A |
| Validación de requisitos | A | R | R | C | C | I |
| Aprobación de cambios de alcance | C | C | R | C | C | A |
| Aceptación del sistema | A/R | R | C | I | C | I |

### Actividades de diseño y construcción

| Actividad | Cliente / HealthFirst | Usuario clave | Analista de Negocio | Arquitecto | Desarrollo | QA |
|-----------|:---------------------:|:-------------:|:-------------------:|:----------:|:----------:|:--:|
| Definición de arquitectura del sistema | I | I | C | A/R | C | C |
| Diseño de integraciones externas | C | I | C | A/R | R | C |
| Construcción de funcionalidades | I | I | C | C | A/R | C |
| Configuración del motor de clasificación | C | R | A/R | C | R | C |
| Configuración de reglas de negocio | A | R | A/R | I | C | I |

### Actividades de pruebas y despliegue

| Actividad | Cliente / HealthFirst | Usuario clave | Analista de Negocio | Arquitecto | Desarrollo | QA |
|-----------|:---------------------:|:-------------:|:-------------------:|:----------:|:----------:|:--:|
| Diseño de casos de prueba | C | C | R | C | C | A/R |
| Ejecución de pruebas funcionales | C | R | C | I | C | A/R |
| Pruebas de integración con sistemas externos | I | I | C | C | R | A/R |
| Pruebas de aceptación con usuarios | A | R | C | I | C | R |
| Aprobación del pase a producción | A | C | C | C | C | A |
| Capacitación a usuarios finales | C | R | A/R | I | I | I |

---

## 7. Relación actores — casos de uso

Mapa de qué actores participan en cada caso de uso del sistema STAQ, distinguiendo si son actor primario (P) o actor secundario (S).

| Caso de uso | Analista Triaje | Supervisor | Director Médico | Equipo Calidad | Administrador | Todos usuarios | Core Pólizas | Sistema EHR | LDAP/AD | Motor Clasificación | Motor Detección | Motor Alertas | DB Auditoría |
|-------------|:---------------:|:----------:|:---------------:|:--------------:|:-------------:|:--------------:|:------------:|:-----------:|:-------:|:-------------------:|:---------------:|:-------------:|:------------:|
| **CU-001** Registrar caso A&G | P | — | — | — | — | — | S | S | — | S | — | — | — |
| **CU-002** Consultar y buscar casos | P | P | P | P | — | — | — | — | — | — | — | — | S |
| **CU-003** Editar y actualizar caso | P | — | — | — | — | — | — | — | — | S | — | — | — |
| **CU-004** Derivar caso | P | P | S | — | — | — | — | — | — | — | — | — | — |
| **CU-005** Clasificar automáticamente | — | S | — | — | — | — | — | — | — | P | — | — | — |
| **CU-006** Validar / corregir clasificación | P | — | P | — | — | — | — | — | — | S | — | — | — |
| **CU-007** Detectar duplicados | S | — | — | — | — | — | — | S | — | — | P | — | — |
| **CU-008** Registrar justificación | P | — | — | — | — | — | — | — | — | — | — | — | S |
| **CU-009** Tablero operativo | S | P | S | — | — | — | — | — | — | — | — | — | — |
| **CU-010** Gestionar alertas SLA | — | P | — | — | — | — | — | — | — | — | — | S | — |
| **CU-011** Reasignar caso | — | P | — | — | — | — | — | — | — | — | — | — | — |
| **CU-012** Gestionar caso en espera | P | S | — | — | — | — | — | — | — | — | — | — | — |
| **CU-013** Consultar historial de cambios | — | S | — | P | — | — | — | — | — | — | — | — | S |
| **CU-014** Exportar trazas de auditoría | — | — | — | P | — | — | — | — | — | — | — | — | S |
| **CU-015** Administrar usuarios y roles | — | — | — | — | P | — | — | — | S | — | — | — | — |
| **CU-016** Configurar reglas y SLAs | — | S | — | — | P | — | — | — | — | S | — | — | — |
| **CU-017** Autenticar usuario (SSO) | — | — | — | — | — | P | — | — | S | — | — | — | — |
| **CU-018** Consolidar datos externos | — | — | — | — | — | — | S | S | — | — | — | — | — |
| **CU-019** Visualizar adjuntos clínicos | P | — | P | — | — | — | — | S | — | — | — | — | — |

> P = Actor primario (inicia o es el responsable principal del caso de uso)
> S = Actor secundario (participa como soporte, destinatario o sistema de apoyo)

---

> **Estándares de referencia:** BABOK v3 (IIBA, 2015) · IEEE Std 830-1998 · ISO/IEC/IEEE 29148:2018 · Wiegers & Beatty (2013)