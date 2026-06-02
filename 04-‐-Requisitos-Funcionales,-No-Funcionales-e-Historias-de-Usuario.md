
# Requisitos Funcionales, No Funcionales e Historias de Usuario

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



## 1. Requisitos Funcionales

Los requisitos funcionales describen las funciones, servicios y comportamientos que el sistema STAQ debe proveer. Cada requisito está redactado en la forma **"El sistema deberá…"** para garantizar verificabilidad.

---

### 1.1 Resumen de requisitos funcionales

| Código | Nombre | Descripción resumida | Usuario relacionado | Prioridad |
|--------|--------|----------------------|---------------------|-----------|
| **RF-001** | Registro de casos A&G | El sistema deberá permitir registrar apelaciones, quejas y reclamaciones recibidas por múltiples canales, con información parcial o completa. | Analista de triaje | 🔴 Alta |
| **RF-002** | Clasificación automática de casos | El sistema deberá sugerir categoría, subcategoría y prioridad mediante reglas de negocio y NLP, calculando un nivel de confiabilidad. | Analista de triaje | 🔴 Alta |
| **RF-003** | Detección de duplicados y relacionados | El sistema deberá identificar automáticamente casos duplicados o relacionados al momento del registro mediante similitud semántica. | Analista de triaje | 🔴 Alta |
| **RF-004** | Seguimiento de estado en tiempo real | El sistema deberá permitir consultar el avance y estado actual de cada caso con visibilidad en tiempo real. | Supervisor operativo | 🔴 Alta |
| **RF-005** | Historial y trazabilidad completa | El sistema deberá registrar y mantener el historial cronológico e inmutable de todas las acciones sobre cada caso. | Equipo de calidad | 🔴 Alta |
| **RF-006** | Validar y corregir clasificación | El sistema deberá permitir aceptar o corregir la clasificación automática con registro obligatorio de justificación. | Analista de triaje / Director médico | 🔴 Alta |
| **RF-007** | Derivar caso al área correspondiente | El sistema deberá transferir un caso clasificado al área o especialista, considerando tipo, prioridad, carga y SLAs. | Analista de triaje / Supervisor | 🔴 Alta |
| **RF-008** | Registrar justificación de triaje | El sistema deberá exigir y registrar el fundamento de las decisiones de triaje con posibilidad de adjuntar evidencia. | Analista de triaje | 🔴 Alta |
| **RF-009** | Gestionar alertas de SLA y criticidad | El sistema deberá detectar proactivamente casos en riesgo de incumplir SLAs y permitir reasignar, escalar o marcar como falsa alarma. | Supervisor operativo | 🔴 Alta |
| **RF-010** | Reasignar caso | El sistema deberá transferir la responsabilidad de un caso activo a otro analista, registrando el motivo y notificando a los involucrados. | Supervisor operativo | 🔴 Alta |
| **RF-011** | Gestionar caso en espera | El sistema deberá colocar un caso en espera por dependencia externa, documentando el motivo y vigilando el SLA. | Analista de triaje | 🔴 Alta |
| **RF-012** | Editar y actualizar caso | El sistema deberá permitir actualizar información de un caso en estado editable con registro en Audit Trail y reclasificación si aplica. | Analista de triaje | 🔴 Alta |
| **RF-013** | Exportar trazas de auditoría | El sistema deberá generar y descargar el Audit Trail en PDF o CSV registrando la exportación como acción auditable. | Equipo de calidad | 🔴 Alta |
| **RF-014** | Consolidar datos desde sistemas externos | El sistema deberá integrar automáticamente información de pólizas e historial clínico desde Core Pólizas y EHR. | Worker de integración (sistema) | 🔴 Alta |
| **RF-015** | Visualizar adjuntos clínicos | El sistema deberá permitir revisar documentos clínicos adjuntos en un visor integrado con control de acceso a datos sensibles. | Analista de triaje / Director médico | 🔴 Alta |
| **RF-016** | Gestionar usuarios y roles | El sistema deberá permitir crear, editar y desactivar usuarios y asignar roles con sincronización a LDAP/AD. | Administrador | 🟡 Media |
| **RF-017** | Autenticar usuario (Login / SSO) | El sistema deberá verificar identidad mediante SSO con LDAP/AD, gestionando VPN, bloqueo por intentos fallidos y cierre de sesión inactiva. | Todos los usuarios | 🔴 Alta |
| **RF-018** | Configurar reglas de negocio y SLAs | El sistema deberá permitir actualizar reglas y SLAs sin intervenir el código fuente, con validación de consistencia y reversión. | Administrador / Supervisor | 🟡 Media |
| **RF-019** | Tablero operativo en tiempo real | El sistema deberá proveer vista consolidada del estado de casos activos, indicadores, cargas y alertas de SLA con filtrado por criterios. | Supervisor operativo / Director médico | 🔴 Alta |

---

### 1.2 Detalle de requisitos funcionales

---

#### RF-001 — Registro de casos A&G

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje |
| **Descripción** | El sistema deberá permitir registrar apelaciones, quejas y reclamaciones recibidas por múltiples canales (portal, correo, teléfono, formulario físico), con información parcial o completa. |
| **Entrada** | Datos del afiliado/proveedor; canal de origen; descripción del caso; documentos adjuntos. |
| **Proceso** | El sistema valida campos, consolida datos externos (Core Pólizas y EHR) y genera clasificación preliminar. |
| **Salida** | Caso registrado con código único; expediente consolidado; clasificación preliminar sugerida; registro en Audit Trail. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-001 |

---

#### RF-002 — Clasificación automática de casos

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje |
| **Descripción** | El sistema deberá sugerir categoría, subcategoría y prioridad de cada caso mediante reglas de negocio y NLP, calculando un nivel de confiabilidad. |
| **Entrada** | Datos del caso registrado; reglas de negocio configuradas; histórico de clasificaciones. |
| **Proceso** | El motor evalúa reglas de negocio y NLP, calcula nivel de confiabilidad y asigna categoría, subcategoría y prioridad. |
| **Salida** | Categoría, subcategoría y prioridad asignadas; nivel de confiabilidad calculado; alerta si confiabilidad es baja. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-005 |

---

#### RF-003 — Detección de duplicados y relacionados

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje |
| **Descripción** | El sistema deberá identificar automáticamente casos duplicados o relacionados al momento del registro mediante similitud semántica, generando alerta al analista. |
| **Entrada** | Datos del caso nuevo; base de datos de casos históricos; reglas de similitud. |
| **Proceso** | El motor calcula similitud semántica contra la base de casos históricos y determina tipo de vínculo (duplicado o relacionado). |
| **Salida** | Vínculos de duplicidad o relación registrados; alerta al analista; registro en expediente. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-007 |

---

#### RF-004 — Seguimiento de estado en tiempo real

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Supervisor operativo |
| **Descripción** | El sistema deberá permitir consultar el avance y estado actual de cada caso registrado, con visibilidad en tiempo real para supervisores y analistas. |
| **Entrada** | Criterios de búsqueda (código, estado, fecha, analista); perfil del usuario. |
| **Proceso** | El sistema verifica permisos RBAC, consulta estado de casos y registra el acceso auditado. |
| **Salida** | Lista de casos filtrada según permisos; detalle del caso seleccionado; acceso registrado en Audit Trail. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-002, CU-009 |

---

#### RF-005 — Historial y trazabilidad completa

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Equipo de calidad |
| **Descripción** | El sistema deberá registrar y mantener el historial cronológico e inmutable de todas las acciones realizadas sobre cada caso, incluyendo el fundamento de cada decisión. |
| **Entrada** | ID del caso; credenciales del usuario; filtros opcionales (tipo de evento, fecha). |
| **Proceso** | El sistema verifica permisos de auditoría, consulta la DB Auditoría Inmutable y presenta el historial cronológico. |
| **Salida** | Historial completo o filtrado del caso; acceso registrado en DB Auditoría; opción de exportación. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-013, CU-014 |

---

#### RF-006 — Validar y corregir clasificación

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje / Director médico |
| **Descripción** | El sistema deberá permitir al analista o director médico aceptar o corregir la clasificación automática, con registro obligatorio de justificación. |
| **Entrada** | Clasificación automática generada; decisión del usuario; nueva categoría si aplica; justificación. |
| **Proceso** | El sistema presenta la clasificación automática; el usuario acepta o corrige; se registra justificación y se actualiza el motor. |
| **Salida** | Clasificación validada (aceptada o corregida); justificación registrada; Audit Trail actualizado; motor retroalimentado. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-006 |

---

#### RF-007 — Derivar caso al área correspondiente

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje / Supervisor |
| **Descripción** | El sistema deberá permitir transferir un caso clasificado al área o especialista responsable, considerando tipo, prioridad, carga operativa y SLAs, con notificación al destino. |
| **Entrada** | ID de caso clasificado; área/especialista destino; justificación; usuario que deriva. |
| **Proceso** | El sistema verifica clasificación, sugiere área/especialista según reglas y carga, registra asignación y envía notificación. |
| **Salida** | Asignación registrada; notificación al área destino; posible escalamiento clínico; registro en Audit Trail. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-004 |

---

#### RF-008 — Registrar justificación de triaje

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje |
| **Descripción** | El sistema deberá exigir y registrar el fundamento de las decisiones de triaje (clasificación, derivación, corrección) con posibilidad de adjuntar evidencia documental. |
| **Entrada** | ID de caso; acción que se justifica; texto de justificación; documentos de evidencia (opcional). |
| **Proceso** | El sistema valida campos obligatorios, registra justificación y envía al sistema de auditoría. |
| **Salida** | Justificación registrada; evidencia asociada si aplica; confirmación de la acción; Audit Trail actualizado. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-008 |

---

#### RF-009 — Gestionar alertas de SLA y criticidad

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Supervisor operativo |
| **Descripción** | El sistema deberá detectar proactivamente casos en riesgo de incumplir SLAs y permitir al supervisor reasignar, escalar o marcar como falsa alarma con justificación. |
| **Entrada** | Casos activos con SLAs; umbrales configurados; decisión del supervisor; justificación. |
| **Proceso** | El motor evalúa vencimientos de SLA; el supervisor decide acción (reasignar/escalar/falsa alarma); todo queda en Audit Trail. |
| **Salida** | Alerta gestionada; caso reasignado/escalado/cerrado; notificaciones enviadas; registro en Audit Trail. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-010 |

---

#### RF-010 — Reasignar caso

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Supervisor operativo |
| **Descripción** | El sistema deberá permitir al supervisor transferir la responsabilidad de un caso activo a otro analista, registrando el motivo y notificando a los involucrados. |
| **Entrada** | ID de caso; analista destino; motivo de reasignación; usuario supervisor. |
| **Proceso** | El sistema verifica estado activo del caso, registra motivo, actualiza asignación y notifica a los analistas involucrados. |
| **Salida** | Asignación actualizada; notificaciones a analistas; registro en Audit Trail con motivo. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-011 |

---

#### RF-011 — Gestionar caso en espera

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje |
| **Descripción** | El sistema deberá permitir colocar un caso en estado de espera por dependencia externa, documentando el motivo y vigilando el SLA durante la pausa. |
| **Entrada** | ID de caso; motivo de bloqueo; condición que resuelve el bloqueo. |
| **Proceso** | El sistema registra motivo de bloqueo, cambia estado a 'En espera' y activa monitoreo de SLA durante la pausa. |
| **Salida** | Caso en estado 'En espera'; motivo registrado; monitoreo SLA activo; alerta si se supera umbral; retorno al flujo activo. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-012 |

---

#### RF-012 — Editar y actualizar caso

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje |
| **Descripción** | El sistema deberá permitir actualizar información de un caso en estado editable, con verificación de estado, registro en Audit Trail y reclasificación automática si aplica. |
| **Entrada** | ID de caso; campos a modificar; justificación del cambio; usuario autenticado. |
| **Proceso** | El sistema verifica estado editable, aplica los cambios, registra en Audit Trail y reclasifica automáticamente si aplica. |
| **Salida** | Caso actualizado; cambio registrado en Audit Trail con valor anterior y nuevo; posible reclasificación automática. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-003 |

---

#### RF-013 — Exportar trazas de auditoría

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Equipo de calidad |
| **Descripción** | El sistema deberá generar y descargar el Audit Trail de uno o varios casos en formato PDF o CSV, registrando la exportación como acción auditable. |
| **Entrada** | ID(s) de caso o rango de fechas; formato de exportación; credenciales del usuario. |
| **Proceso** | El sistema consulta el Audit Trail, genera el archivo en el formato seleccionado y registra la exportación. |
| **Salida** | Archivo PDF o CSV con trazas; exportación registrada en Audit Trail; archivo disponible para descarga. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-014 |

---

#### RF-014 — Consolidar datos desde sistemas externos

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Worker de integración (sistema) |
| **Descripción** | El sistema deberá integrar automáticamente información de afiliados, pólizas e historial clínico desde Core Pólizas y Sistema EHR al registrar o actualizar un caso. |
| **Entrada** | ID de caso; solicitud de consolidación; respuestas de Core Pólizas y EHR. |
| **Proceso** | El Worker de Integración consulta Core Pólizas y EHR, consolida los datos con nivel de confiabilidad y registra errores sin bloquear el flujo. |
| **Salida** | Expediente enriquecido con datos externos; registro de consolidación; errores de integración documentados. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-018 |

---

#### RF-015 — Visualizar adjuntos clínicos

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Analista de triaje / Director médico |
| **Descripción** | El sistema deberá permitir revisar documentos clínicos adjuntos al caso en un visor integrado con herramientas de diagnóstico, con control de acceso a datos sensibles. |
| **Entrada** | ID del adjunto clínico; credenciales del usuario; tipo de archivo. |
| **Proceso** | El sistema verifica permisos, abre el adjunto en el visor integrado y registra el acceso en Audit Trail. |
| **Salida** | Adjunto visualizado en visor integrado; acceso registrado en Audit Trail; opción de descarga si autorizado. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-019 |

---

#### RF-016 — Gestionar usuarios y roles

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Administrador |
| **Descripción** | El sistema deberá permitir crear, editar y desactivar usuarios, y asignar roles, con sincronización al directorio LDAP/AD y registro auditado de cada cambio. |
| **Entrada** | Datos del usuario; rol asignado; acción (crear/editar/desactivar); credenciales del administrador. |
| **Proceso** | El sistema crea/edita/desactiva el usuario, sincroniza con LDAP/AD y registra el cambio en Audit Trail. |
| **Salida** | Usuario creado/actualizado/desactivado; rol asignado; sincronización LDAP/AD confirmada; registro en Audit Trail. |
| **Prioridad** | 🟡 Media |
| **CU relacionado** | CU-015 |

---

#### RF-017 — Autenticar usuario (Login / SSO)

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Todos los usuarios |
| **Descripción** | El sistema deberá verificar la identidad de los usuarios mediante SSO con LDAP/AD, gestionando acceso remoto por VPN, bloqueo automático por 5 intentos fallidos y cierre de sesión inactiva. |
| **Entrada** | Credenciales institucionales del usuario; estado de VPN si aplica. |
| **Proceso** | El sistema valida credenciales en LDAP/AD, verifica VPN si aplica, bloquea tras 5 intentos y registra el inicio de sesión. |
| **Salida** | Sesión activa con permisos asignados (o acceso denegado); registro en Audit Trail con IP, usuario y resultado. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-017 |

---

#### RF-018 — Configurar reglas de negocio y SLAs

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Administrador / Supervisor |
| **Descripción** | El sistema deberá permitir actualizar reglas de clasificación, categorías y tiempos SLA sin intervenir el código fuente, con validación de consistencia y posibilidad de reversión. |
| **Entrada** | Nuevas reglas de clasificación; tiempos SLA por tipo de caso; justificación del cambio. |
| **Proceso** | El sistema valida consistencia lógica de las reglas, aplica los cambios al motor de clasificación y registra en Audit Trail. |
| **Salida** | Configuración actualizada; reglas validadas; motor de clasificación actualizado; registro en Audit Trail. |
| **Prioridad** | 🟡 Media |
| **CU relacionado** | CU-016 |

---

#### RF-019 — Tablero operativo en tiempo real

| Campo | Descripción |
|-------|-------------|
| **Actor principal** | Supervisor operativo / Director médico |
| **Descripción** | El sistema deberá proveer al supervisor una vista consolidada del estado de todos los casos activos, indicadores operativos, cargas de trabajo y alertas de SLA, con filtrado por criterios. |
| **Entrada** | Rol del usuario; filtros opcionales; datos en tiempo real de casos activos. |
| **Proceso** | El sistema presenta tablero en tiempo real con indicadores de estado, SLA y carga; permite filtrado y registro auditado del acceso al detalle. |
| **Salida** | Tablero con indicadores operativos; alertas de SLA; lista de casos activa filtrada; acceso auditado al detalle. |
| **Prioridad** | 🔴 Alta |
| **CU relacionado** | CU-009 |

---

## 2. Requisitos No Funcionales

Los requisitos no funcionales definen atributos de calidad, restricciones y condiciones de operación del sistema STAQ. Cada requisito incluye métrica verificable.

---

### 2.1 Resumen de requisitos no funcionales

| Código | Categoría | Nombre | Métrica / Criterio |
|--------|-----------|--------|--------------------|
| **RNF-DES-001** | Desempeño | Tiempo de respuesta | ≤ 3 segundos en el 95% de las consultas |
| **RNF-DES-002** | Desempeño | Usuarios concurrentes | 500 usuarios concurrentes sin degradación crítica |
| **RNF-DES-003** | Desempeño | Capacidad de transacciones | 1,000 transacciones/minuto manteniendo tiempos aprobados |
| **RNF-DES-004** | Desempeño | Actualización de estado | 95% de actualizaciones reflejadas en < 2 segundos |
| **RNF-FIA-001** | Disponibilidad | Disponibilidad operativa | ≥ 99.5% mensual en horario operativo |
| **RNF-FIA-002** | Disponibilidad | Recuperación ante fallos | Tiempo de recuperación ≤ 30 minutos |
| **RNF-FIA-003** | Disponibilidad | Integridad ante interrupciones | 0% pérdida de datos en pruebas de recuperación |
| **RNF-SEG-001** | Seguridad | Autenticación obligatoria | 100% de accesos requieren autenticación válida |
| **RNF-SEG-002** | Seguridad | Control de acceso RBAC | 100% de usuarios acceden solo a funciones de su perfil |
| **RNF-SEG-003** | Seguridad | Cifrado de comunicaciones | 100% de comunicaciones sensibles mediante TLS v1.3 |
| **RNF-SEG-004** | Seguridad | Registro de eventos de seguridad | 100% de eventos críticos registrados con detalle |
| **RNF-SEG-005** | Seguridad | Bloqueo por intentos fallidos | Bloqueo automático tras 5 intentos consecutivos |
| **RNF-SEG-006** | Seguridad | Cierre de sesión inactiva | Cierre automático tras 15 minutos de inactividad |
| **RNF-SEG-007** | Seguridad | Restricción de datos clínicos | 100% de accesos a datos clínicos validados por perfil |
| **RNF-USA-001** | Usabilidad | Mensajes de error comprensibles | ≥ 90% de usuarios comprenden y corrigen sin asistencia |
| **RNF-USA-002** | Usabilidad | Pasos para registro inicial | ≤ 8 pasos operativos para completar registro de caso |
| **RNF-USA-003** | Usabilidad | Identificación rápida de estado | 95% identifican estado del caso en < 10 segundos |
| **RNF-USA-004** | Usabilidad | Resolución mínima de pantalla | 100% de funciones operativas en resolución 1366×768 |
| **RNF-MAN-001** | Mantenibilidad | Actualización de configuraciones | Cambios sin interrupción del servicio |
| **RNF-MAN-002** | Mantenibilidad | Documentación técnica | 100% de documentación entregada antes de operación |
| **RNF-MAN-003** | Mantenibilidad | Trazabilidad de cambios | 100% de cambios configurables registrados con detalle |
| **RNF-ESC-001** | Escalabilidad | Crecimiento de usuarios | Soporte para 1,500 usuarios concurrentes |
| **RNF-ESC-002** | Escalabilidad | Incremento de volumen | Soporte para +50% sobre volumen promedio diario |
| **RNF-COM-001** | Compatibilidad | Compatibilidad de navegadores | 100% de escenarios críticos en Chrome, Firefox y Edge |
| **RNF-COM-002** | Compatibilidad | Integración con sistemas externos | 100% de pruebas de integración críticas aprobadas |

---

### 2.2 Detalle por categoría

---

#### Desempeño

| Código | Requisito | Métrica / Criterio de aceptación |
|--------|-----------|----------------------------------|
| **RNF-DES-001** | El sistema deberá responder consultas simples de búsqueda y visualización en máximo 3 segundos bajo condiciones normales. | ≤ 3 segundos en el 95% de las consultas evaluadas en pruebas de rendimiento. |
| **RNF-DES-002** | El sistema deberá soportar al menos 500 usuarios concurrentes realizando operaciones de consulta, registro y clasificación. | 500 usuarios concurrentes sin degradación crítica en pruebas de carga. |
| **RNF-DES-003** | El sistema deberá procesar al menos 1,000 transacciones por minuto relacionadas con operaciones de triaje. | 1,000 transacciones/minuto manteniendo tiempos dentro de límites aprobados. |
| **RNF-DES-004** | El sistema deberá actualizar el estado de un caso en máximo 2 segundos tras registrar una acción operativa. | 95% de actualizaciones reflejadas en < 2 segundos en pruebas operativas. |

---

#### Disponibilidad

| Código | Requisito | Métrica / Criterio de aceptación |
|--------|-----------|----------------------------------|
| **RNF-FIA-001** | El sistema deberá estar disponible al menos el 99.5% del tiempo durante los horarios operativos definidos. | Disponibilidad mensual ≥ 99.5% medida sobre horario operativo acordado. |
| **RNF-FIA-002** | El sistema deberá recuperarse ante fallos críticos en un tiempo máximo de 30 minutos. | Tiempo promedio de recuperación ≤ 30 minutos en pruebas de contingencia. |
| **RNF-FIA-003** | El sistema deberá conservar la integridad de la información de los casos ante interrupciones inesperadas. | 0% pérdida de datos confirmada en pruebas de recuperación ante fallos controlados. |

---

#### Seguridad

| Código | Requisito | Métrica / Criterio de aceptación |
|--------|-----------|----------------------------------|
| **RNF-SEG-001** | El sistema deberá autenticar a todos los usuarios antes de permitir acceso a funciones o información protegida. | 100% de accesos a módulos internos requieren autenticación válida en pruebas de seguridad. |
| **RNF-SEG-002** | El sistema deberá aplicar controles de autorización basados en roles y perfiles operativos definidos por la organización. | 100% de usuarios acceden únicamente a funciones y datos autorizados para su perfil. |
| **RNF-SEG-003** | El sistema deberá proteger la información sensible transmitida entre usuarios y sistemas mediante protocolos seguros. | 100% de comunicaciones con información sensible realizadas mediante TLS v1.3. |
| **RNF-SEG-004** | El sistema deberá registrar eventos relevantes de seguridad: accesos, modificaciones y fallos operativos. | 100% de eventos críticos registrados con usuario, fecha, hora y detalle en pruebas. |
| **RNF-SEG-005** | El sistema deberá bloquear automáticamente cuentas tras 5 intentos consecutivos de autenticación fallidos. | Bloqueo activado tras exactamente 5 intentos fallidos en pruebas de seguridad. |
| **RNF-SEG-006** | El sistema deberá cerrar sesiones inactivas para reducir riesgos de acceso no autorizado. | Cierre automático tras 15 minutos de inactividad en pruebas operativas. |
| **RNF-SEG-007** | El sistema deberá restringir el acceso a información clínica o sensible según el perfil autorizado del usuario. | 100% de accesos a información sensible validados conforme a reglas de permisos. |

---

#### Usabilidad

| Código | Requisito | Métrica / Criterio de aceptación |
|--------|-----------|----------------------------------|
| **RNF-USA-001** | El sistema deberá presentar mensajes de error claros, indicando la causa y la acción requerida por el usuario. | ≥ 90% de usuarios comprenden el mensaje y corrigen sin asistencia en pruebas de usabilidad. |
| **RNF-USA-002** | El sistema deberá permitir completar el registro inicial de un caso A&G en un máximo de 8 pasos operativos principales. | ≥ 95% de usuarios completan la tarea dentro del flujo definido en pruebas de usabilidad. |
| **RNF-USA-003** | El sistema deberá permitir identificar el estado actual de un caso sin navegar por múltiples pantallas. | 95% de usuarios identifican correctamente el estado en < 10 segundos en pruebas. |
| **RNF-USA-004** | La interfaz deberá operar correctamente en pantallas con resolución mínima de 1366×768 píxeles. | 100% de funciones críticas operativas en resolución 1366×768 validadas. |

---

#### Mantenibilidad

| Código | Requisito | Métrica / Criterio de aceptación |
|--------|-----------|----------------------------------|
| **RNF-MAN-001** | El sistema deberá permitir actualizar categorías, reglas operativas y SLAs sin interrumpir el servicio. | Cambios de configuración realizados sin interrupción completa en pruebas controladas. |
| **RNF-MAN-002** | El sistema deberá contar con documentación actualizada para instalación, configuración, operación y mantenimiento. | 100% de documentación mínima entregada y validada antes de la puesta en operación. |
| **RNF-MAN-003** | El sistema deberá mantener registro de cambios realizados sobre configuraciones operativas. | 100% de cambios configurables registrados con usuario, fecha y detalle en auditorías. |

---

#### Escalabilidad

| Código | Requisito | Métrica / Criterio de aceptación |
|--------|-----------|----------------------------------|
| **RNF-ESC-001** | El sistema deberá soportar hasta 1,500 usuarios concurrentes sin rediseños operativos mayores. | Capacidad validada para 1,500 usuarios concurrentes manteniendo niveles de desempeño. |
| **RNF-ESC-002** | El sistema deberá soportar incrementos de hasta 50% sobre el volumen promedio diario definido. | Soporte comprobado para +50% de volumen base en pruebas de estrés. |

---

#### Compatibilidad

| Código | Requisito | Métrica / Criterio de aceptación |
|--------|-----------|----------------------------------|
| **RNF-COM-001** | El sistema deberá operar correctamente en Chrome, Firefox y Edge en sus versiones actuales, sin instalación adicional. | 100% de escenarios críticos validados en la matriz de compatibilidad aprobada. |
| **RNF-COM-002** | El sistema deberá intercambiar información con Core Pólizas, Sistema EHR y LDAP/AD mediante mecanismos autorizados. | 100% de pruebas de integración críticas aprobadas sin errores bloqueantes. |

---

## 3. Historias de Usuario

Las historias de usuario describen las necesidades desde el punto de vista de las personas que utilizarán el sistema, siguiendo el formato **Como / Quiero / Para**.

---

### 3.1 Resumen de historias de usuario

| ID | Historia | Rol | RF asociado | Prioridad |
|----|----------|-----|-------------|-----------|
| **HU-001** | Registro de casos A&G | Analista de triaje | RF-001 | 🔴 Alta |
| **HU-002** | Clasificación automática | Analista de triaje | RF-002 | 🔴 Alta |
| **HU-003** | Validar o corregir clasificación | Analista de triaje | RF-006 | 🔴 Alta |
| **HU-004** | Detección de duplicados | Analista de triaje | RF-003 | 🔴 Alta |
| **HU-005** | Derivar caso al área correspondiente | Analista de triaje | RF-007 | 🔴 Alta |
| **HU-006** | Registrar justificación de triaje | Analista de triaje | RF-008 | 🔴 Alta |
| **HU-007** | Seguimiento de casos en tiempo real | Supervisor operativo | RF-004, RF-019 | 🔴 Alta |
| **HU-008** | Gestionar alertas de SLA | Supervisor operativo | RF-009 | 🔴 Alta |
| **HU-009** | Reasignar caso | Supervisor operativo | RF-010 | 🔴 Alta |
| **HU-010** | Gestionar caso en espera | Analista de triaje | RF-011 | 🔴 Alta |
| **HU-011** | Consultar historial de cambios | Equipo de calidad | RF-005 | 🔴 Alta |
| **HU-012** | Exportar trazas de auditoría | Equipo de calidad | RF-013 | 🔴 Alta |
| **HU-013** | Consolidar datos externos | Analista de triaje | RF-014 | 🔴 Alta |
| **HU-014** | Visualizar adjuntos clínicos | Director médico | RF-015 | 🔴 Alta |
| **HU-015** | Administrar usuarios y roles | Administrador | RF-016 | 🟡 Media |
| **HU-016** | Autenticación SSO | Todos los usuarios | RF-017 | 🔴 Alta |
| **HU-017** | Configurar reglas de negocio y SLAs | Administrador funcional | RF-018 | 🟡 Media |
| **HU-018** | Editar y actualizar caso | Analista de triaje | RF-012 | 🔴 Alta |

---

### 3.2 Detalle de historias de usuario

---

#### HU-001 — Registro de casos A&G

> **Como** analista de triaje,
> **quiero** registrar casos de apelaciones, quejas y reclamaciones recibidos por cualquier canal,
> **para** iniciar el proceso de triaje con información centralizada y disponible para clasificación.

##### Criterios de aceptación

- Dado un caso con información válida ingresada en el formulario multicanal,
- Cuando el analista confirme el registro,
- Entonces el sistema deberá asignar un código único, consolidar datos externos y dejar el caso disponible para clasificación.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-001 | CU-001 | 🔴 Alta |

---

#### HU-002 — Clasificación automática

> **Como** analista de triaje,
> **quiero** que el sistema clasifique automáticamente los casos con categoría, subcategoría y prioridad,
> **para** reducir el tiempo de triaje y asegurar consistencia en las decisiones de clasificación.

##### Criterios de aceptación

- Dado un caso registrado con información suficiente,
- Cuando el motor de clasificación procese el caso,
- Entonces el sistema deberá mostrar la categoría, subcategoría, prioridad y nivel de confiabilidad sugeridos.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-002 | CU-005 | 🔴 Alta |

---

#### HU-003 — Validar o corregir clasificación

> **Como** analista de triaje,
> **quiero** revisar la clasificación automática y corregirla cuando no sea correcta,
> **para** garantizar que cada caso llegue al área correcta con la categoría adecuada.

##### Criterios de aceptación

- Dado un caso con clasificación automática generada,
- Cuando el analista corrija la categoría o prioridad,
- Entonces el sistema deberá exigir justificación, registrar el cambio en el Audit Trail y actualizar el Motor de clasificación.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-006 | CU-006 | 🔴 Alta |

---

#### HU-004 — Detección de duplicados

> **Como** analista de triaje,
> **quiero** que el sistema me alerte cuando un caso nuevo sea duplicado o esté relacionado con uno existente,
> **para** evitar reprocesos y mantener coherencia en la gestión de casos.

##### Criterios de aceptación

- Dado un caso nuevo que comparte datos con un caso existente,
- Cuando el sistema calcule la similitud semántica,
- Entonces deberá mostrar alerta de duplicidad con los casos relacionados identificados para que el analista confirme o rechace el vínculo.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-003 | CU-007 | 🔴 Alta |

---

#### HU-005 — Derivar caso al área correspondiente

> **Como** analista de triaje,
> **quiero** derivar un caso clasificado al área o especialista correcto con un solo paso,
> **para** reducir rebotes y reasignaciones innecesarias que retrasan la resolución.

##### Criterios de aceptación

- Dado un caso con clasificación validada,
- Cuando el analista confirme la derivación,
- Entonces el sistema deberá asignar al área/especialista sugerido, notificar al destino y registrar la asignación en el Audit Trail.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-007 | CU-004 | 🔴 Alta |

---

#### HU-006 — Registrar justificación de triaje

> **Como** analista de triaje,
> **quiero** documentar el fundamento de mis decisiones de triaje antes de confirmarlas,
> **para** dejar evidencia auditable que respalde las decisiones ante revisiones regulatorias.

##### Criterios de aceptación

- Dado que el analista va a confirmar una decisión de triaje (clasificación, derivación o corrección),
- Cuando intente confirmar sin completar la justificación,
- Entonces el sistema deberá bloquear la acción hasta que el campo de justificación esté completo.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-008 | CU-008 | 🔴 Alta |

---

#### HU-007 — Seguimiento de casos en tiempo real

> **Como** supervisor operativo,
> **quiero** consultar el estado actual de todos los casos activos en tiempo real,
> **para** controlar avances, detectar retrasos y tomar acciones antes de incumplir SLAs.

##### Criterios de aceptación

- Dado que el supervisor accede al tablero operativo,
- Cuando consulte el estado de los casos,
- Entonces el sistema deberá mostrar información actualizada con latencia máxima definida, indicadores de SLA y carga por analista.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-004, RF-019 | CU-009 | 🔴 Alta |

---

#### HU-008 — Gestionar alertas de SLA

> **Como** supervisor operativo,
> **quiero** recibir alertas preventivas cuando un caso esté en riesgo de incumplir su SLA,
> **para** actuar a tiempo y evitar sanciones regulatorias por vencimiento de plazos.

##### Criterios de aceptación

- Dado un caso que ha superado el 70% de su tiempo SLA disponible,
- Cuando el motor de alertas detecte el riesgo,
- Entonces el sistema deberá notificar al supervisor y permitirle reasignar, escalar o marcar como falsa alarma con justificación obligatoria.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-009 | CU-010 | 🔴 Alta |

---

#### HU-009 — Reasignar caso

> **Como** supervisor operativo,
> **quiero** transferir un caso a otro analista cuando sea necesario,
> **para** balancear la carga operativa y evitar que los casos queden sin atención oportuna.

##### Criterios de aceptación

- Dado un caso activo asignado a un analista,
- Cuando el supervisor seleccione un nuevo analista y confirme la reasignación,
- Entonces el sistema deberá exigir motivo, notificar a analista origen y destino, y registrar el cambio en el Audit Trail.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-010 | CU-011 | 🔴 Alta |

---

#### HU-010 — Gestionar caso en espera

> **Como** analista de triaje,
> **quiero** colocar un caso en espera cuando falta información crítica o hay una dependencia externa pendiente,
> **para** mantener el control del caso sin perder el seguimiento del SLA durante la pausa.

##### Criterios de aceptación

- Dado un caso activo con una dependencia externa no resuelta,
- Cuando el analista coloque el caso en espera,
- Entonces el sistema deberá exigir motivo, continuar contabilizando el SLA y alertar al supervisor si se supera el umbral de espera.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-011 | CU-012 | 🔴 Alta |

---

#### HU-011 — Consultar historial de cambios

> **Como** equipo de calidad y cumplimiento,
> **quiero** revisar el historial cronológico completo de un caso,
> **para** verificar que todas las acciones ejecutadas durante el triaje sean correctas y estén justificadas.

##### Criterios de aceptación

- Dado un caso registrado en el sistema,
- Cuando el equipo de calidad consulte su historial,
- Entonces el sistema deberá mostrar todas las acciones con usuario, fecha, hora, descripción y justificación, con opción de filtrar por tipo de evento.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-005 | CU-013 | 🔴 Alta |

---

#### HU-012 — Exportar trazas de auditoría

> **Como** equipo de calidad y cumplimiento,
> **quiero** exportar el Audit Trail de los casos en PDF o CSV,
> **para** presentar evidencia completa ante auditorías regulatorias sin esfuerzo manual adicional.

##### Criterios de aceptación

- Dado un rango de casos o fechas seleccionado,
- Cuando el equipo de calidad solicite la exportación,
- Entonces el sistema deberá generar el archivo en el formato seleccionado, registrar la exportación en el Audit Trail y habilitarlo para descarga.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-013 | CU-014 | 🔴 Alta |

---

#### HU-013 — Consolidar datos externos

> **Como** analista de triaje,
> **quiero** ver automáticamente los datos de póliza e historial clínico del afiliado al registrar un caso,
> **para** evitar buscar manualmente en múltiples sistemas y reducir el tiempo de preparación del expediente.

##### Criterios de aceptación

- Dado un caso nuevo con el ID del afiliado ingresado,
- Cuando el sistema consolide los datos externos,
- Entonces deberá mostrar automáticamente la información de Core Pólizas y EHR con el nivel de confiabilidad de cada dato, sin bloquear el flujo si algún sistema externo falla.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-014 | CU-018 | 🔴 Alta |

---

#### HU-014 — Visualizar adjuntos clínicos

> **Como** director médico,
> **quiero** revisar los documentos clínicos adjuntos al caso desde el propio sistema,
> **para** tomar decisiones de clasificación clínica sin necesidad de acceder a otros sistemas externos.

##### Criterios de aceptación

- Dado un caso con adjuntos clínicos asociados,
- Cuando el director médico abra un adjunto,
- Entonces el sistema deberá verificar sus permisos, abrir el archivo en el visor integrado con herramientas de diagnóstico y registrar el acceso en el Audit Trail.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-015 | CU-019 | 🔴 Alta |

---

#### HU-015 — Administrar usuarios y roles

> **Como** administrador del sistema,
> **quiero** crear, editar y desactivar usuarios y asignar roles de forma centralizada,
> **para** asegurar que cada usuario acceda únicamente a las funciones correspondientes a su responsabilidad.

##### Criterios de aceptación

- Dado que el administrador crea un nuevo usuario,
- Cuando asigne el rol y confirme la operación,
- Entonces el sistema deberá sincronizar con LDAP/AD, asignar los permisos del rol y registrar el cambio en el Audit Trail.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-016 | CU-015 | 🟡 Media |

---

#### HU-016 — Autenticación SSO

> **Como** usuario del sistema,
> **quiero** acceder al STAQ con mis credenciales institucionales sin registro adicional,
> **para** simplificar el acceso y mantener la seguridad corporativa centralizada.

##### Criterios de aceptación

- Dado un usuario con credenciales institucionales válidas,
- Cuando ingrese al sistema,
- Entonces deberá autenticarse vía SSO con LDAP/AD, recibir los permisos de su rol y registrar el inicio de sesión. Tras 5 intentos fallidos la cuenta se bloqueará automáticamente.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-017 | CU-017 | 🔴 Alta |

---

#### HU-017 — Configurar reglas de negocio y SLAs

> **Como** administrador funcional,
> **quiero** actualizar las reglas de clasificación y los tiempos SLA sin intervenir el código del sistema,
> **para** adaptar el sistema a cambios regulatorios o de política sin depender del equipo de desarrollo.

##### Criterios de aceptación

- Dado que el administrador actualiza una regla de clasificación,
- Cuando confirme el cambio tras la validación de consistencia,
- Entonces el sistema deberá aplicar la nueva regla en el motor sin interrumpir la operación y registrar el cambio en el Audit Trail con opción de reversión.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-018 | CU-016 | 🟡 Media |

---

#### HU-018 — Editar y actualizar caso

> **Como** analista de triaje,
> **quiero** corregir o complementar información de un caso existente cuando detecte un error o reciba nuevos datos,
> **para** mantener el expediente actualizado y preciso sin perder el historial de cambios.

##### Criterios de aceptación

- Dado un caso en estado editable,
- Cuando el analista modifique un campo y confirme el cambio,
- Entonces el sistema deberá registrar el valor anterior y el nuevo en el Audit Trail, y ejecutar reclasificación automática si el cambio lo amerita.

| Requisito funcional | Caso de uso | Prioridad |
|---------------------|-------------|-----------|
| RF-012 | CU-003 | 🔴 Alta |

---


## 4. Trazabilidad de Requisitos

La trazabilidad permite verificar que cada requisito tiene una fuente justificada (trazabilidad ascendente) y que está completamente cubierto por casos de uso, historias de usuario, RNF y pruebas (trazabilidad descendente).

---

### 4.1 Modelo de trazabilidad

```
Necesidad de negocio (NEC)
        │
        ▼
Objetivo de negocio (OB)
        │
        ▼
Característica del producto (C-XX)
        │
        ├──► Requisito Funcional (RF)
        │           │
        │           ├──► Historia de Usuario (HU)  ──► Criterio de aceptación
        │           ├──► Caso de Uso (CU)           ──► Caso de prueba (CP)
        │           └──► Regla de negocio (RN)
        │
        └──► Requisito No Funcional (RNF)
                    │
                    └──► Restricción (R) / Métrica de aceptación
```

> **Lectura:** Un RF sin OB asociado es un requisito sin justificación de negocio.
> Un OB sin RF asociado es un objetivo sin cobertura técnica. Ambos casos son gaps de trazabilidad.

---

### 4.2 Trazabilidad ascendente — Necesidad → OB → RF

La trazabilidad ascendente muestra el origen de cada requisito funcional: qué necesidad operativa lo justifica y qué objetivo de negocio lo respalda.

| Necesidad operativa | Objetivo de negocio | Característica | RF derivado | Prioridad |
|---------------------|---------------------|----------------|-------------|-----------|
| Proceso de triaje manual, lento e inconsistente que genera retrasos en la atención | **OB-01** Reducir tiempo de triaje ≥ 50% en 3 meses | C-01 Recepción multicanal | **RF-001** Registro de casos A&G | 🔴 Alta |
| Clasificación subjetiva y variable entre analistas sin estándares definidos | **OB-02** Tasa de clasificación correcta ≥ 90% en 6 meses | C-03 Clasificación asistida | **RF-002** Clasificación automática | 🔴 Alta |
| Registro de casos duplicados que genera reprocesos y trabajo redundante | **OB-03** Detectar ≥ 85% de duplicados automáticamente | C-04 Detección de duplicidades | **RF-003** Detección de duplicados | 🔴 Alta |
| Falta de visibilidad en tiempo real del estado de los casos para supervisores | **OB-05** Visibilidad en tiempo real para 100% de supervisores | C-06 Seguimiento y alertas SLA | **RF-004** Seguimiento de estado | 🔴 Alta |
| Auditorías manuales lentas por falta de trazabilidad de acciones sobre los casos | **OB-06** Trazabilidad completa sin requerimientos manuales | C-07 Trazabilidad y auditoría | **RF-005** Historial y trazabilidad | 🔴 Alta |
| Clasificaciones automáticas incorrectas sin mecanismo formal de corrección | **OB-02** Tasa de clasificación correcta ≥ 90% | C-03 Clasificación asistida | **RF-006** Validar y corregir clasificación | 🔴 Alta |
| Derivaciones incorrectas que generan rebotes y reasignaciones constantes | **OB-04** Reducir reprocesos y reasignaciones en 40% | C-05 Derivación y asignación | **RF-007** Derivar caso al área | 🔴 Alta |
| Decisiones de triaje sin fundamento documentado, no defendibles en auditorías | **OB-06** Trazabilidad completa para auditorías | C-07 Trazabilidad y auditoría | **RF-008** Registrar justificación | 🔴 Alta |
| Incumplimiento de SLAs regulatorios por falta de monitoreo preventivo | **OB-05** Visibilidad en tiempo real / cumplimiento SLA | C-06 Seguimiento y alertas SLA | **RF-009** Gestionar alertas de SLA | 🔴 Alta |
| Carga desbalanceada entre analistas sin mecanismo de reasignación controlado | **OB-04** Reducir reprocesos y reasignaciones en 40% | C-05 Derivación y asignación | **RF-010** Reasignar caso | 🔴 Alta |
| Casos bloqueados por dependencias externas sin control de SLA durante la espera | **OB-01** Reducir tiempo de triaje ≥ 50% | C-06 Seguimiento y alertas SLA | **RF-011** Gestionar caso en espera | 🔴 Alta |
| Errores de captura o datos desactualizados en expedientes sin mecanismo de corrección | **OB-01** Reducir tiempo de triaje ≥ 50% | C-09 Adaptabilidad | **RF-012** Editar y actualizar caso | 🔴 Alta |
| Preparación manual de evidencia para auditorías regulatorias, costosa y propensa a errores | **OB-06** Trazabilidad completa para auditorías | C-07 Trazabilidad y auditoría | **RF-013** Exportar trazas de auditoría | 🔴 Alta |
| Búsqueda manual de información de afiliados en múltiples sistemas heterogéneos | **OB-01** Reducir tiempo de triaje ≥ 50% | C-02 Consolidación inteligente | **RF-014** Consolidar datos externos | 🔴 Alta |
| Revisión de adjuntos clínicos fuera del sistema, sin control de acceso ni trazabilidad | **OB-02** Tasa de clasificación correcta ≥ 90% | C-02 Consolidación inteligente | **RF-015** Visualizar adjuntos clínicos | 🔴 Alta |
| Gestión manual de accesos sin control centralizado ni trazabilidad de cambios | C-08 Gestión de acceso y seguridad (RBAC) | C-08 RBAC | **RF-016** Gestionar usuarios y roles | 🟡 Media |
| Accesos no controlados al sistema con credenciales individuales no institucionales | C-08 Gestión de acceso y seguridad (RBAC) | C-08 RBAC | **RF-017** Autenticar usuario (SSO) | 🔴 Alta |
| Reglas de clasificación y SLAs desactualizados por dependencia del equipo de desarrollo | **OB-02** Tasa de clasificación correcta ≥ 90% | C-09 Adaptabilidad | **RF-018** Configurar reglas y SLAs | 🟡 Media |
| Supervisores sin panel centralizado para monitorear la operación en tiempo real | **OB-05** Visibilidad en tiempo real para supervisores | C-06 Seguimiento y alertas SLA | **RF-019** Tablero operativo | 🔴 Alta |

---

### 4.3 Trazabilidad descendente — RF → HU → CU → RNF → Prueba

La trazabilidad descendente muestra cómo cada requisito funcional se materializa en historias de usuario, casos de uso, requisitos no funcionales aplicables y casos de prueba asociados.

| RF | HU | CU | RNF aplicables | Caso de prueba |
|----|----|----|----------------|----------------|
| **RF-001** | HU-001 | CU-001 | RNF-DES-001, RNF-FIA-001, RNF-SEG-001 | CP-001: Registro exitoso con datos completos; CP-002: Registro con datos parciales; CP-003: Consolidación automática |
| **RF-002** | HU-002 | CU-005 | RNF-DES-001, RNF-DES-003 | CP-004: Clasificación con confiabilidad alta; CP-005: Clasificación con confiabilidad baja; CP-006: Alerta de revisión manual |
| **RF-003** | HU-004 | CU-007 | RNF-DES-001, RNF-COM-002 | CP-007: Detección de duplicado exacto; CP-008: Detección de caso relacionado; CP-009: Sin coincidencias |
| **RF-004** | HU-007 | CU-002, CU-009 | RNF-DES-001, RNF-FIA-001, RNF-SEG-002 | CP-010: Consulta con permisos válidos; CP-011: Consulta sin permisos; CP-012: Filtros de búsqueda |
| **RF-005** | HU-011 | CU-013, CU-014 | RNF-SEG-002, RNF-SEG-007, RNF-FIA-003 | CP-013: Historial completo visible; CP-014: Filtro por tipo de evento; CP-015: Acceso sin permisos bloqueado |
| **RF-006** | HU-003 | CU-006 | RNF-DES-001, RNF-SEG-004 | CP-016: Corrección con justificación; CP-017: Corrección sin justificación bloqueada; CP-018: Retroalimentación al motor |
| **RF-007** | HU-005 | CU-004 | RNF-DES-001, RNF-DES-004, RNF-FIA-001 | CP-019: Derivación exitosa con notificación; CP-020: Derivación sin clasificación bloqueada; CP-021: Escalamiento clínico |
| **RF-008** | HU-006 | CU-008 | RNF-SEG-004, RNF-FIA-003 | CP-022: Justificación completa registrada; CP-023: Acción bloqueada sin justificación; CP-024: Adjunto de evidencia |
| **RF-009** | HU-008 | CU-010 | RNF-DES-004, RNF-FIA-001, RNF-FIA-002 | CP-025: Alerta generada al 70% del SLA; CP-026: Reasignación desde alerta; CP-027: Falsa alarma sin justificación bloqueada |
| **RF-010** | HU-009 | CU-011 | RNF-DES-001, RNF-SEG-002 | CP-028: Reasignación con motivo; CP-029: Notificación a analistas; CP-030: Reasignación sin permisos bloqueada |
| **RF-011** | HU-010 | CU-012 | RNF-DES-004, RNF-FIA-001 | CP-031: Caso en espera con motivo; CP-032: SLA contabilizado durante espera; CP-033: Alerta al supervisor por umbral |
| **RF-012** | HU-018 | CU-003 | RNF-DES-001, RNF-SEG-004, RNF-FIA-003 | CP-034: Edición en estado editable; CP-035: Edición en estado no editable bloqueada; CP-036: Reclasificación automática |
| **RF-013** | HU-012 | CU-014 | RNF-SEG-002, RNF-SEG-004 | CP-037: Exportación en PDF; CP-038: Exportación en CSV; CP-039: Exportación registrada en Audit Trail |
| **RF-014** | HU-013 | CU-018 | RNF-DES-001, RNF-COM-002, RNF-FIA-003 | CP-040: Consolidación exitosa desde Core Pólizas y EHR; CP-041: Fallo de Core Pólizas sin bloqueo; CP-042: Fallo de EHR sin bloqueo |
| **RF-015** | HU-014 | CU-019 | RNF-SEG-002, RNF-SEG-007, RNF-USA-004 | CP-043: Visualización con permisos; CP-044: Bloqueo sin permisos; CP-045: Herramientas de diagnóstico activas |
| **RF-016** | HU-015 | CU-015 | RNF-SEG-001, RNF-SEG-002, RNF-MAN-002 | CP-046: Creación de usuario con sincronización LDAP/AD; CP-047: Desactivación de usuario; CP-048: Rol inválido bloqueado |
| **RF-017** | HU-016 | CU-017 | RNF-SEG-001, RNF-SEG-003, RNF-SEG-005, RNF-SEG-006 | CP-049: Login exitoso con SSO; CP-050: Bloqueo tras 5 intentos; CP-051: Cierre por inactividad; CP-052: Verificación VPN |
| **RF-018** | HU-017 | CU-016 | RNF-MAN-001, RNF-MAN-003 | CP-053: Actualización de regla sin interrupción; CP-054: Conflicto de consistencia detectado; CP-055: Reversión de configuración |
| **RF-019** | HU-007 | CU-009 | RNF-DES-001, RNF-DES-004, RNF-FIA-001, RNF-USA-003 | CP-056: Tablero en tiempo real; CP-057: Filtros del tablero; CP-058: Alertas SLA visibles; CP-059: Acceso al detalle auditado |

---

### 4.4 Trazabilidad RNF → Restricción → CU

Los requisitos no funcionales se derivan de las restricciones del proyecto y aplican transversalmente a múltiples casos de uso.

| RNF | Nombre | Restricción origen | CU donde aplica |
|-----|--------|--------------------|-----------------|
| **RNF-DES-001** | Tiempo de respuesta ≤ 3 seg | R-01 (Tecnológica) | CU-001, CU-002, CU-004, CU-005, CU-009 |
| **RNF-DES-002** | 500 usuarios concurrentes | R-01 (Tecnológica) | Todos los CU |
| **RNF-DES-003** | 1,000 transacciones/min | R-01 (Tecnológica) | CU-001, CU-005, CU-007, CU-018 |
| **RNF-DES-004** | Actualización de estado ≤ 2 seg | R-01 (Tecnológica) | CU-003, CU-004, CU-009, CU-010, CU-012 |
| **RNF-FIA-001** | Disponibilidad ≥ 99.5% | R-05 (Tiempo) | Todos los CU críticos |
| **RNF-FIA-002** | Recuperación ≤ 30 min | R-05 (Tiempo) | CU-001, CU-004, CU-009 |
| **RNF-FIA-003** | 0% pérdida de datos | R-04 (Seguridad) | CU-001, CU-003, CU-008, CU-018 |
| **RNF-SEG-001** | Autenticación obligatoria | R-02 (Legal/Normativa) | CU-017 → todos los CU |
| **RNF-SEG-002** | Control de acceso RBAC | R-02 (Legal/Normativa) | CU-002, CU-013, CU-015, CU-019 |
| **RNF-SEG-003** | Cifrado TLS v1.3 | R-02 (Legal/Normativa) | CU-017, CU-018, CU-019 |
| **RNF-SEG-004** | Registro de eventos de seguridad | R-02 (Legal/Normativa) | CU-006, CU-008, CU-013, CU-015, CU-016 |
| **RNF-SEG-005** | Bloqueo tras 5 intentos | R-02 (Legal/Normativa) | CU-017 |
| **RNF-SEG-006** | Cierre de sesión inactiva | R-02 (Legal/Normativa) | CU-017 |
| **RNF-SEG-007** | Restricción de datos clínicos | R-04 (Seguridad) | CU-002, CU-013, CU-019 |
| **RNF-USA-001** | Mensajes de error comprensibles | R-06 (Usabilidad) | CU-001, CU-006, CU-008, CU-017 |
| **RNF-USA-002** | ≤ 8 pasos para registro | R-06 (Usabilidad) | CU-001 |
| **RNF-USA-003** | Estado visible sin navegar | R-06 (Usabilidad) | CU-002, CU-009 |
| **RNF-USA-004** | Resolución mínima 1366×768 | R-06 (Usabilidad) | CU-009, CU-019 |
| **RNF-MAN-001** | Actualización sin interrupciones | R-07 (Adaptabilidad) | CU-016 |
| **RNF-MAN-002** | Documentación técnica completa | R-05 (Tiempo) | CU-015, CU-016, CU-017 |
| **RNF-MAN-003** | Trazabilidad de cambios de configuración | R-07 (Adaptabilidad) | CU-016 |
| **RNF-ESC-001** | 1,500 usuarios concurrentes | R-01 (Tecnológica) | Todos los CU |
| **RNF-ESC-002** | +50% volumen sin degradación | R-01 (Tecnológica) | CU-001, CU-005, CU-007 |
| **RNF-COM-001** | Chrome, Firefox, Edge | R-01 (Tecnológica) | Todos los CU con interfaz |
| **RNF-COM-002** | Integración con sistemas externos | R-03 (Integración) | CU-017, CU-018 |

---

### 4.5 Matriz de cobertura RF × OB

Indica qué objetivos de negocio cubre cada requisito funcional. ✅ = cobertura directa · 🔶 = cobertura parcial · — = no aplica.

| RF | Nombre | OB-01 Tiempo triaje | OB-02 Clasificación | OB-03 Duplicados | OB-04 Reprocesos | OB-05 Visibilidad | OB-06 Trazabilidad |
|----|--------|:-------------------:|:-------------------:|:----------------:|:----------------:|:-----------------:|:------------------:|
| **RF-001** | Registro de casos A&G | ✅ | 🔶 | — | — | — | — |
| **RF-002** | Clasificación automática | ✅ | ✅ | — | 🔶 | — | — |
| **RF-003** | Detección de duplicados | 🔶 | — | ✅ | ✅ | — | — |
| **RF-004** | Seguimiento de estado | 🔶 | — | — | — | ✅ | 🔶 |
| **RF-005** | Historial y trazabilidad | — | — | — | — | 🔶 | ✅ |
| **RF-006** | Validar y corregir clasificación | 🔶 | ✅ | — | ✅ | — | 🔶 |
| **RF-007** | Derivar caso al área | ✅ | — | — | ✅ | — | 🔶 |
| **RF-008** | Registrar justificación | — | — | — | — | — | ✅ |
| **RF-009** | Gestionar alertas de SLA | ✅ | — | — | 🔶 | ✅ | 🔶 |
| **RF-010** | Reasignar caso | 🔶 | — | — | ✅ | 🔶 | 🔶 |
| **RF-011** | Gestionar caso en espera | ✅ | — | — | — | 🔶 | 🔶 |
| **RF-012** | Editar y actualizar caso | ✅ | 🔶 | — | 🔶 | — | 🔶 |
| **RF-013** | Exportar trazas de auditoría | — | — | — | — | — | ✅ |
| **RF-014** | Consolidar datos externos | ✅ | 🔶 | — | — | — | — |
| **RF-015** | Visualizar adjuntos clínicos | 🔶 | ✅ | — | — | — | 🔶 |
| **RF-016** | Gestionar usuarios y roles | — | — | — | — | — | 🔶 |
| **RF-017** | Autenticar usuario (SSO) | — | — | — | — | — | 🔶 |
| **RF-018** | Configurar reglas y SLAs | 🔶 | ✅ | — | 🔶 | — | — |
| **RF-019** | Tablero operativo | 🔶 | — | — | — | ✅ | — |
| **Cobertura total** | | **12 RF** | **7 RF** | **2 RF** | **8 RF** | **6 RF** | **10 RF** |

> **Lectura de gaps:** OB-03 (Detección de duplicados) tiene la menor cobertura con 2 RF directos (RF-002 parcial + RF-003 directo). Si la tasa de detección no alcanza el 85% comprometido, RF-003 es el único punto de mejora disponible.

---

## 5. Validación de Requisitos

---

### 5.1 Criterios de calidad

Para considerar correctamente definidos los requisitos del STAQ, cada uno debe cumplir los siguientes criterios:

| Criterio | Pregunta de verificación |
|----------|--------------------------|
| **Correctitud** | ¿El requisito representa una necesidad real del usuario o del negocio? |
| **Completitud** | ¿Incluye toda la información necesaria para diseñar, construir y probar? |
| **Consistencia** | ¿No contradice otros requisitos del documento? |
| **No ambigüedad** | ¿Puede interpretarse de una sola manera sin lugar a dudas? |
| **Verificabilidad** | ¿Puede probarse objetivamente mediante pruebas funcionales o métricas? |
| **Trazabilidad** | ¿Se puede rastrear hasta una necesidad, caso de uso y criterio de aceptación? |
| **Priorización** | ¿Tiene prioridad asignada (Alta / Media / Baja)? |
| **Usuario relacionado** | ¿Tiene identificado el actor o usuario que origina la necesidad? |
| **Criterio de aceptación** | ¿Posee al menos un criterio en formato Dado / Cuando / Entonces? |
| **Alineación con negocio** | ¿Está vinculado a un objetivo de negocio (OB) o característica del producto (C-XX)? |

---

> **Estándares de referencia:** IEEE Std 830-1998 · ISO/IEC/IEEE 29148:2018 · BABOK v3 (IIBA, 2015) · Wiegers & Beatty (2013)