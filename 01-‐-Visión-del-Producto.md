# Visión del Producto

**STAQ — Sistema de Triaje Inteligente de A&G**
HealthFirst Assurance Group / Cognizant · Dirección de Operaciones A&G

</div>

---

| Campo | Valor |
|-------|-------|
| **Proyecto** | STAQ — Sistema de Triaje Inteligente de A&G |
| **Versión** | 1.1 |
| **Fecha** | 29/04/2026 |
| **Responsable (BA)** | Josué Pardo y Anthony Romero |
| **Patrocinador** | Dirección de Operaciones A&G |
| **Organización** | HealthFirst Assurance Group (Cliente) / Cognizant (Proveedor) |
| **Estado** | Borrador |
| **Clasificación** | Confidencial |

---


---

## 1. Situación actual

Actualmente, la aseguradora HealthFirst Assurance Group gestiona un volumen elevado y creciente de casos de Apelaciones, Quejas y Reclamaciones (A&G) recibidos por múltiples canales: portal web, correo electrónico, atención telefónica y formularios físicos. El proceso de triaje es **mayoritariamente manual**, con información dispersa en sistemas heterogéneos y clasificación basada en el criterio individual de cada analista.

Los analistas deben consultar información en diferentes sistemas (Core de Pólizas, Sistema EHR, correo institucional), revisar documentos físicos y digitales, y decidir la categoría del caso utilizando principalmente su experiencia personal. Esta forma de trabajo genera los siguientes problemas operativos:

- **Mayor tiempo de procesamiento:** Los analistas invierten tiempo excesivo en la recolección manual de datos antes de poder clasificar un caso.
- **Información distribuida en fuentes heterogéneas:** No existe una vista consolidada del caso; cada analista debe navegar entre múltiples sistemas.
- **Dificultad para identificar casos duplicados:** La detección de duplicados depende de la memoria y criterio individual del analista, generando registros redundantes.
- **Variabilidad en la clasificación:** Dos analistas pueden asignar categorías distintas al mismo tipo de caso por falta de criterios estandarizados.
- **Falta de visibilidad para supervisores:** Los supervisores no tienen acceso en tiempo real al estado de los casos ni a indicadores operativos confiables.
- **Auditorías complejas y costosas:** La reconstrucción del historial de un caso requiere esfuerzo manual significativo al no existir trazabilidad automática de las acciones realizadas.
- **Riesgo regulatorio:** La falta de control sobre los tiempos de respuesta expone a la organización a incumplimientos de los SLAs establecidos por la normativa de salud aplicable.

---

## 2. Declaración del problema

| Elemento | Descripción |
|----------|-------------|
| **El problema de** | La gestión manual e intensiva del proceso de triaje de A&G, que implica recepción de casos por múltiples canales sin estructura uniforme, consolidación manual de información en sistemas heterogéneos, clasificación subjetiva y variable entre analistas, y detección incompleta de casos duplicados. |
| **Afecta a** | Analistas de triaje, que invierten tiempo excesivo en tareas repetitivas. Afiliados y pacientes, que experimentan demoras en la resolución de sus casos. Proveedores de salud, que no reciben respuestas oportunas. Directivos y equipos de Compliance, que carecen de visibilidad operativa en tiempo real. |
| **El impacto es** | Atrasos sistemáticos en los tiempos de respuesta, incremento sostenido de costos administrativos, riesgo regulatorio por incumplimiento de plazos, variabilidad en la calidad del triaje que genera reprocesos y falta de trazabilidad para auditorías internas. |
| **Una solución exitosa permitiría** | Reducir el tiempo de triaje inicial en al menos un 50%, lograr una tasa de clasificación correcta superior al 90%, detectar automáticamente el 85% de casos duplicados y garantizar trazabilidad completa de todas las acciones sobre los casos. |

---

## 3. Necesidad del proyecto

La aseguradora necesita una solución que permita gestionar los casos A&G de forma más rápida, organizada, consistente y trazable, sin depender exclusivamente del criterio individual de cada analista.

> **STAQ** permitirá apoyar el proceso mediante una gestión centralizada, asistida por reglas y procesamiento de lenguaje natural, con trazabilidad completa desde el registro inicial hasta la derivación al especialista.

Los principales aportes del proyecto son:

- **Centralización de información:** Vista consolidada del caso integrando datos de Core Pólizas, Sistema EHR y canales de atención en una sola plataforma.
- **Clasificación asistida y consistente:** Apoyo al analista mediante reglas de negocio y NLP para reducir la variabilidad entre clasificaciones.
- **Detección automática de duplicados:** Identificación de casos repetidos o relacionados al momento del registro, sin intervención manual adicional.
- **Seguimiento y control operativo:** Estado de los casos disponible en tiempo real para analistas y supervisores, con alertas preventivas de SLA.
- **Trazabilidad completa y auditable:** Registro inmutable de todas las acciones y decisiones sobre cada caso, con fundamento documentado.
- **Gestión preventiva de SLAs:** Monitoreo proactivo de tiempos regulatorios con capacidad de escalamiento oportuno antes del vencimiento.
- **Reducción de reprocesos:** Derivación contextual que considera tipo de caso, especialización requerida y carga operativa para evitar rebotes.

---

## 4. Enunciado de visión

> *Para los analistas de triaje, supervisores y directivos de operaciones de HealthFirst Assurance Group, que requieren gestionar de forma eficiente y trazable un volumen elevado y creciente de Apelaciones, Quejas y Reclamaciones, el **STAQ** es una plataforma web interna de gestión de casos que integra automáticamente información multicanal, apoya la clasificación preliminar con reglas y procesamiento de lenguaje natural, detecta duplicidades y facilita la derivación inicial con trazabilidad completa.*
>
> *A diferencia del proceso actual basado en revisión manual de sistemas dispersos y criterios individuales del analista, el STAQ estandariza y acelera el triaje, libera al personal especializado para tareas de mayor valor agregado y proporciona a la organización la visibilidad operativa necesaria para cumplir sus compromisos regulatorios y de servicio.*

| Elemento | Descripción |
|----------|-------------|
| **Clientes objetivo** | Analistas de triaje, supervisores operativos, directores médicos, equipo de Compliance y directivos de operaciones. |
| **Necesidad** | Proceso de triaje manual, lento, inconsistente y con baja trazabilidad, que incumple SLAs regulatorios y genera costos operativos crecientes. |
| **Nombre del producto** | STAQ — Sistema de Triaje Inteligente de A&G |
| **Categoria** | Plataforma web interna de gestión de casos con componentes de automatización, integración de datos y soporte a la decisión. |
| **Beneficio clave** | Reduce a la mitad el tiempo de triaje inicial, garantiza clasificación consistente y proporciona trazabilidad completa para cumplimiento regulatorio. |
| **Alternativa actual** | Proceso mayoritariamente manual con información dispersa en sistemas heterogéneos y clasificación basada en criterio individual del analista. |
| **Diferenciación** | Integra automáticamente información de múltiples canales y sistemas, aplica clasificación asistida por reglas y NLP, detecta duplicidades y provee visibilidad en tiempo real del estado de los casos. |

---

## 5. Objetivos del negocio

Los objetivos de negocio son **SMART**: específicos, medibles, alcanzables, relevantes y con plazo definido.

| Código | Objetivo | Métrica de éxito | Plazo |
|--------|----------|-----------------|-------|
| **OB-01** | Reducir el tiempo de triaje inicial en al menos un 50% respecto al proceso actual. | Tiempo promedio de triaje inferior a la línea base medida antes del lanzamiento, con reducción mínima del 50%. | 3 meses post-lanzamiento |
| **OB-02** | Alcanzar una tasa de clasificación correcta igual o superior al 90% en la categorización inicial de casos A&G. | Porcentaje de casos sin reclasificación posterior, validado por muestra mensual. | 6 meses post-lanzamiento |
| **OB-03** | Detectar automáticamente el 85% o más de casos duplicados o relacionados al momento del registro. | Tasa de detección validada mediante revisión de muestra mensual. | 3 meses post-lanzamiento |
| **OB-04** | Reducir en un 40% el volumen de reprocesos y reasignaciones derivados de errores de triaje. | Número de reasignaciones por error de clasificación reportado en el sistema. | 6 meses post-lanzamiento |
| **OB-05** | Proveer visibilidad en tiempo real del estado de todos los casos activos para el 100% de los supervisores. | Uso confirmado del panel de seguimiento por al menos el 90% de supervisores en el primer mes. | 1 mes post-lanzamiento |
| **OB-06** | Garantizar trazabilidad completa de todas las acciones sobre los casos para auditorías regulatorias sin requerimientos manuales adicionales. | Cero observaciones por falta de evidencia en la primera auditoría interna post-implementación. | 12 meses post-lanzamiento |

---

## 6. Alcance del producto

### Dentro del alcance

| Elemento | Descripción |
|----------|-------------|
| Registro y recepción multicanal | Captura de casos desde portal, correo, teléfono y formularios físicos o digitales. |
| Consolidación de información | Integración automática desde Core Pólizas, Sistema EHR y gestión documental. |
| Clasificación preliminar | Clasificación asistida por reglas y NLP: tipo, subtipo, categoría y prioridad. |
| Detección de duplicidades | Identificación automática de casos duplicados o relacionados mediante similitud semántica. |
| Derivación contextual | Asignación al área o especialista considerando tipo, prioridad, carga y SLAs. |
| Seguimiento y alertas de SLA | Monitoreo proactivo de tiempos regulatorios con alertas preventivas y escalamiento. |
| Trazabilidad y auditoría | Registro inmutable de todas las acciones y decisiones sobre cada expediente. |
| Gestión de acceso y seguridad | Control de acceso por perfil (RBAC) y cifrado de datos sensibles de salud. |
| Configuración sin código | Actualización de reglas, categorías y SLAs por administrador funcional. |

### Fuera del alcance

| Elemento | Justificación |
|----------|---------------|
| Resolución completa de apelaciones y reclamaciones | El proyecto cubre solo la fase de triaje e inicio de gestión. |
| Módulos de pago y liquidación de reclamaciones | Corresponde a sistemas financieros existentes de la aseguradora. |
| Sistemas de contratación, emisión y renovación de pólizas | Fuera del dominio de la gestión de A&G. |
| Portales de autoatención para afiliados o proveedores | No contemplado en el alcance funcional acordado con el patrocinador. |
| Migración de expedientes históricos previos | Requiere proyecto independiente de gestión de datos. |
| Reportería estratégica avanzada (Business Intelligence) | Alcance futuro pendiente de aprobación. |

---

## 7. Usuarios involucrados

### Registro de interesados

| ID | Grupo | Rol en el proyecto | Poder | Interes | Estrategia de gestión |
|----|-------|--------------------|-------|---------|----------------------|
| ST-01 | Director de Operaciones A&G | Patrocinador del proyecto | Alto | Alto | Gestionar de cerca: informes ejecutivos quincenales e involucramiento en hitos clave. |
| ST-02 | Analistas de triaje | Usuarios primarios del STAQ | Bajo | Alto | Mantener informados y comprometidos: talleres de elicitación, pruebas piloto y capacitación. |
| ST-03 | Supervisores operativos | Supervisión y control de KPIs operativos | Medio | Alto | Colaborar activamente: definición de paneles de visibilidad y KPIs de supervisión. |
| ST-04 | Equipo de Compliance / Legal | Validadores de trazabilidad y cumplimiento regulatorio | Alto | Alto | Gestionar de cerca: participación en validación de reglas y revisión de evidencia de auditoría. |
| ST-05 | Equipo de Desarrollo / Cognizant | Construye e integra el sistema | Medio | Alto | Colaborar activamente: participación en sesiones de requisitos y validación de prototipos. |
| ST-06 | Ente Regulador de Salud | Control normativo externo — define SLAs obligatorios | Alto | Bajo | Mantener satisfecho: asegurar cumplimiento de normativas antes del lanzamiento. |
| ST-07 | Afiliados y Proveedores de Salud | Beneficiarios indirectos del sistema | Bajo | Alto | Mantener informados: comunicación sobre mejoras en tiempos de respuesta. |
| ST-08 | Equipo de TI Interno | Administra infraestructura, seguridad e integraciones | Medio | Medio | Colaborar en integración con sistemas legados y políticas de seguridad corporativa. |

### Perfil de usuarios clave

| Usuario | Descripción | Frecuencia de uso | Nivel técnico |
|---------|-------------|:-----------------:|:-------------:|
| **Analista de triaje** | Personal operativo encargado de recibir, clasificar y derivar los casos A&G. Con el STAQ supervisará y corregirá la clasificación automática generada por el sistema. | Diario — actor con mayor interacción | Medio |
| **Supervisor operativo** | Responsable de monitorear la operación, validar criterios, gestionar carga de trabajo y supervisar el cumplimiento de SLAs. | Diario | Medio |
| **Director médico** | Profesional médico que interviene cuando el sistema escala un caso por complejidad o ambigüedad clínica. Valida clasificaciones de apelaciones con criterio especializado. | Diario, volumen menor | Medio |
| **Equipo de calidad** | Verifica que los procesos de triaje cumplan estándares internos y la normativa regulatoria. Accede al historial y exporta trazas para auditorías. | Semanal / por muestreo | Medio |
| **Administrador** | Gestiona usuarios, roles, reglas de clasificación y SLAs del sistema sin necesidad de intervenir el código fuente. | Media | Avanzado |

---

## 8. Características principales

| ID | Característica | Descripción | Prioridad |
|----|---------------|-------------|-----------|
| **C-01** | Recepción multicanal | Captura y normalización de casos desde múltiples canales, permitiendo el ingreso con información incompleta sin bloquear la operación. | Alta |
| **C-02** | Consolidación inteligente de información | Integración automática de datos desde Core Pólizas, EHR y gestión documental, con nivel de confiabilidad por dato según su origen. | Alta |
| **C-03** | Clasificación asistida por reglas y NLP | Soporte a la clasificación preliminar basado en reglas alineadas a políticas internas y regulatorias. Permite intervención del analista y registra el fundamento de cada decisión. | Alta |
| **C-04** | Detección de duplicidades y relaciones | Identificación y diferenciación entre casos duplicados y relacionados mediante similitud semántica, evitando reprocesos y manteniendo coherencia en la gestión. | Alta |
| **C-05** | Derivación contextual | Asignación inicial considerando tipo de caso, prioridad, especialización, carga operativa y tiempos comprometidos, con trazabilidad del criterio utilizado. | Alta |
| **C-06** | Seguimiento en tiempo real y alertas de SLA | Monitoreo del estado del caso con foco en anticipación: alertas preventivas, cambios de prioridad y escalamiento oportuno antes del vencimiento del SLA. | Alta |
| **C-07** | Trazabilidad explicativa y auditoría | Registro completo, consistente e inmutable de todas las acciones y decisiones, incluyendo el "qué" y el "por qué", permitiendo reconstrucción total del caso. | Alta |
| **C-08** | Gestión de acceso y seguridad (RBAC) | Control de acceso basado en roles, autenticación SSO con LDAP/AD, cifrado de datos sensibles y registro de eventos de seguridad. | Alta |
| **C-09** | Adaptabilidad de reglas y categorías | Actualización de reglas de clasificación, categorías y SLAs por un administrador funcional sin modificar el código fuente del sistema. | Media |
| **C-10** | Interfaz clara y consistente | Interfaz de trabajo que prioriza la información crítica del caso, facilita la comprensión rápida durante el triaje y minimiza errores de navegación y captura. | Media |

---

## 9. Beneficios esperados

| Beneficio | Tipo | Métrica sugerida |
|-----------|------|-----------------|
| Reducción del tiempo de triaje inicial | Operativo | Porcentaje de reducción del tiempo promedio respecto a la línea base. |
| Disminución de reprocesos y derivaciones incorrectas | Operativo | Número de reasignaciones por error de clasificación. |
| Clasificación consistente entre analistas | Calidad | Porcentaje de casos sin reclasificación posterior. |
| Detección temprana de duplicidades | Control | Porcentaje de casos duplicados detectados automáticamente al registro. |
| Visibilidad operativa en tiempo real | Gestión | Disponibilidad de paneles en tiempo real y tasa de uso por perfil de supervisor. |
| Cumplimiento de SLAs regulatorios | Cumplimiento | Porcentaje de casos resueltos dentro de los tiempos establecidos. |
| Reducción de la dependencia del conocimiento individual | Organizacional | Tiempo promedio de incorporación y autonomía operativa de nuevos analistas. |
| Trazabilidad completa para auditorías | Control | Porcentaje de acciones auditables registradas automáticamente. |
| Mayor capacidad operativa ante alto volumen | Escalabilidad | Cantidad de casos gestionados sin incremento proporcional de recursos. |
| Mejora en la experiencia del usuario interno | Experiencia | Encuestas de satisfacción de analistas y supervisores. |

---

## 10. Restricciones y suposiciones

### Restricciones del proyecto

| ID | Tipo | Descripción |
|----|------|-------------|
| **R-01** | Tecnológica | El sistema debe ser accesible desde Chrome, Firefox y Edge sin instalación adicional en las estaciones de trabajo. |
| **R-02** | Legal / Normativa | Cumplimiento HIPAA / LOPDP: cifrado en tránsito y en reposo, control de acceso y registro de auditoría. |
| **R-03** | Integración | El sistema debe integrarse con los sistemas internos existentes (pólizas, historiales, eventos asistenciales) a través de APIs o conectores definidos por TI. |
| **R-04** | Seguridad | No se permite el almacenamiento de datos sensibles de salud en servidores fuera del perímetro controlado por la aseguradora o su proveedor de nube certificado. |
| **R-05** | Tiempo | El sistema debe estar operativo con un plan de implementación por fases que no interrumpa la operación actual de triaje. |
| **R-06** | Usabilidad | La interfaz debe operar correctamente en pantallas de al menos 1366×768 píxeles y soportar usuarios con diferentes niveles de experiencia tecnológica. |
| **R-07** | Adaptabilidad | Las reglas de clasificación, categorías y políticas deben poder actualizarse por un administrador funcional sin intervenir el código fuente del sistema. |

### Suposiciones clave

| ID | Suposición | Impacto si no se cumple |
|----|-----------|------------------------|
| **SA-01** | La aseguradora proporcionará acceso a las APIs de sistemas internos antes del inicio del desarrollo de integraciones. | No será posible la consolidación automática de datos; el analista deberá buscarlos manualmente. |
| **SA-02** | Los usuarios disponen de acceso a internet de banda ancha y equipos estándar en sus estaciones de trabajo. | Posibles problemas de desempeño en la interfaz y en la carga de adjuntos clínicos. |
| **SA-04** | Los interesados clave estarán disponibles para sesiones de elicitación de al menos 2 horas por semana durante la fase de requisitos. | Retrasos en la definición y validación de requisitos que afectan el cronograma del proyecto. |
| **SA-05** | La aseguradora designará un representante funcional por área para validar las reglas de clasificación y políticas internas antes de la configuración del motor de triaje. | El motor de triaje no podrá configurarse correctamente; la clasificación dependerá de criterios genéricos. |
| **SA-07** | La normativa regulatoria aplicable en materia de SLAs de respuesta a A&G permanecerá estable durante el desarrollo e implementación del sistema. | Cambios normativos durante el desarrollo podrían requerir rediseño de reglas ya configuradas. |

---

## 11. Diferencia con el proceso actual

| Aspecto | Proceso actual | Con STAQ |
|---------|---------------|----------|
| **Recepción de casos** | Ingreso manual por canal, sin estructura uniforme ni consolidación automática. | Recepción multicanal unificada con normalización automática de la información. |
| **Acceso a información** | El analista consulta manualmente Core Pólizas, EHR y correo en sistemas separados. | Vista consolidada del caso con datos integrados automáticamente desde todos los sistemas. |
| **Clasificación** | Basada exclusivamente en el criterio y experiencia individual del analista. | Clasificación asistida por reglas de negocio y NLP con nivel de confiabilidad calculado. |
| **Detección de duplicados** | Depende de la memoria del analista; alta probabilidad de registros redundantes. | Detección automática mediante similitud semántica con alerta al analista en tiempo real. |
| **Derivación de casos** | Manual, sin criterios objetivos de carga operativa ni especialización requerida. | Derivación contextual con sugerencia del área/especialista según tipo, prioridad y carga. |
| **Seguimiento de estado** | No existe una vista centralizada; cada analista gestiona su carga individualmente. | Panel operativo en tiempo real para supervisores con indicadores, estados y alertas de SLA. |
| **Gestión de SLAs** | Sin monitoreo proactivo; los incumplimientos se detectan cuando ya ocurrieron. | Alertas preventivas al alcanzar el umbral definido, con opciones de reasignación o escalamiento. |
| **Trazabilidad** | Reconstrucción manual del historial mediante correos, anotaciones y consultas a múltiples sistemas. | Registro automático e inmutable de todas las acciones y decisiones sobre cada caso. |
| **Auditorías** | Proceso manual costoso en tiempo; alta probabilidad de evidencia incompleta. | Exportación directa del Audit Trail en PDF o CSV con toda la trazabilidad del caso. |
| **Variabilidad operativa** | Diferencias significativas entre analistas en clasificación y tiempos de atención. | Criterios estandarizados con apoyo del motor de reglas, reduciendo la variabilidad entre analistas. |
| **Gestión de casos incompletos** | Los casos con información faltante quedan bloqueados hasta completar datos. | El sistema permite avanzar con información incompleta, señalando datos faltantes sin bloquear la operación. |

---

## 12. Riesgos de requisitos

| ID | Riesgo | Probabilidad | Impacto | Nivel | Estrategia de mitigación |
|----|--------|:------------:|:-------:|:-----:|--------------------------|
| **RR-01** | Falta de involucramiento de usuarios clave (analistas y supervisores) en sesiones de elicitación. | Alta | Alta | Critico | Establecer acuerdos formales de participación con la gerencia de operaciones; asignar representante de usuario por área. |
| **RR-02** | Reglas de clasificación de A&G no documentadas o inconsistentes entre áreas. | Alta | Alta | Critico | Talleres de elicitación con Compliance antes del diseño del motor de triaje. |
| **RR-03** | Requisitos ambiguos por la diversidad de canales de entrada y tipos de caso. | Alta | Alta | Critico | Plantillas de especificación de requisitos y prototipado rápido para validación temprana. |
| **RR-04** | Scope creep: expansión del alcance hacia la resolución completa de casos. | Media | Alta | Alto | Gestión formal de cambios con línea base de alcance aprobada; cualquier extensión requiere aprobación del patrocinador. |
| **RR-05** | Conflicto entre interesados sobre prioridades de clasificación o flujos de derivación. | Media | Media | Medio | Talleres de priorización facilitados por el BA; escalamiento al patrocinador en caso de impasse. |
| **RR-06** | Información de sistemas legados insuficientemente estructurada para integración automática. | Media | Alta | Alto | Inventario técnico de fuentes de datos antes del diseño de integraciones; plan de limpieza si aplica. |
| **RR-07** | Cambios regulatorios durante el desarrollo que alteren SLAs o requisitos de trazabilidad. | Baja | Alta | Medio | Monitoreo normativo periódico; diseño del sistema con configurabilidad de reglas para minimizar impacto. |
| **RR-08** | Resistencia al cambio por parte del personal operativo. | Media | Media | Medio | Plan de gestión del cambio: comunicación temprana, participación en pruebas piloto y capacitación progresiva. |

---

## 13. Criterios de éxito

Los criterios de éxito permiten verificar objetivamente si el proyecto alcanzó sus objetivos de negocio.

| ID | Criterio | Forma de medición | OB relacionado |
|----|----------|-------------------|----------------|
| **CE-01** | Reducción del 50% del tiempo promedio de triaje en los primeros 3 meses. | Timestamps del sistema: inicio (creación del registro) — fin (asignación definitiva al resolutor). | OB-01 |
| **CE-02** | El 90% de los casos mantienen su clasificación original durante todo su ciclo de vida. | Porcentaje de casos sin cambio en el campo "Categoría" tras la revisión experta inicial. | OB-02 |
| **CE-03** | El 85% de duplicados detectados se gestionan sin intervención humana redundante. | Registros vinculados automáticamente que terminan en cierre por duplicidad sin generar nueva cadena de trabajo. | OB-03 |
| **CE-04** | Reducción de reprocesos por mala clasificación al 5% o menos del volumen total. | Casos devueltos por el área resolutora con la etiqueta "Error de asignación", medido por log de transiciones. | OB-04 |
| **CE-05** | Identificación y resolución de desviaciones en el flujo en menos de 2 horas. | Tiempo desde que un caso excede su SLA preventivo hasta que el supervisor ejecuta una acción en el panel. | OB-05 |
| **CE-06** | Cero devoluciones por falta de evidencia o información incompleta en el triaje. | Métricas de validación de campos obligatorios y adjuntos; caso exitoso si llega al resolutor con 100% de la información necesaria. | OB-06 |
| **CE-07** | El 80% de analistas adoptan el STAQ como herramienta principal en el primer mes. | Sesiones activas por perfil de analista en el módulo de analítica del sistema. | OB-01, OB-02 |
| **CE-08** | Disponibilidad del sistema igual o superior al 99% en horario operativo. | Monitoreo de infraestructura del proveedor (Cognizant) durante los primeros 12 meses de operación. | Todos |

---

> **Estándares de referencia:** IEEE Std 830-1998 · BABOK v3 (IIBA, 2015) · Wiegers & Beatty (2013) · Gottesdiener (2005)