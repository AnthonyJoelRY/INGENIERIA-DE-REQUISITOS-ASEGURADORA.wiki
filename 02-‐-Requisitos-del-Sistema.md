
# Requisitos del Sistema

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

## 1. Requisitos Funcionales

Los requisitos funcionales representan las acciones principales que el sistema debe permitir realizar a los usuarios. Cada uno está redactado en la forma **"El sistema deberá…"** para garantizar verificabilidad.

| Código | Requisito | Descripción | Usuario | Prioridad |
|--------|-----------|-------------|---------|-----------|
| **RF-001** | Registro de casos A&G | El sistema deberá permitir registrar apelaciones, quejas y reclamaciones recibidas por múltiples canales (portal, correo, teléfono, formulario físico), con información parcial o completa. | Analista de triaje | Alta |
| **RF-002** | Clasificación automática de casos | El sistema deberá sugerir categoría, subcategoría y prioridad de cada caso mediante reglas de negocio y procesamiento de lenguaje natural (NLP), calculando un nivel de confiabilidad. | Analista de triaje | Alta |
| **RF-003** | Detección de duplicados y relacionados | El sistema deberá identificar automáticamente casos duplicados o relacionados al momento del registro mediante similitud semántica, generando alerta al analista. | Analista de triaje | Alta |
| **RF-004** | Seguimiento de estado en tiempo real | El sistema deberá permitir consultar el avance y estado actual de cada caso registrado, con visibilidad en tiempo real para supervisores y analistas. | Supervisor operativo | Alta |
| **RF-005** | Historial y trazabilidad completa | El sistema deberá registrar y mantener el historial cronológico e inmutable de todas las acciones realizadas sobre cada caso, incluyendo el fundamento de cada decisión. | Equipo de calidad | Alta |
| **RF-006** | Validar y corregir clasificación | El sistema deberá permitir al analista o director médico aceptar o corregir la clasificación automática, con registro obligatorio de justificación. | Analista de triaje / Director médico | Alta |
| **RF-007** | Derivar caso al área correspondiente | El sistema deberá permitir transferir un caso clasificado al área o especialista responsable, considerando tipo, prioridad, carga operativa y SLAs, con notificación al destino. | Analista de triaje / Supervisor | Alta |
| **RF-008** | Registrar justificación de triaje | El sistema deberá exigir y registrar el fundamento de las decisiones de triaje (clasificación, derivación, corrección) con posibilidad de adjuntar evidencia documental. | Analista de triaje | Alta |
| **RF-009** | Gestionar alertas de SLA y criticidad | El sistema deberá detectar proactivamente casos en riesgo de incumplir SLAs y permitir al supervisor reasignar, escalar o marcar como falsa alarma con justificación obligatoria. | Supervisor operativo | Alta |
| **RF-010** | Reasignar caso | El sistema deberá permitir al supervisor transferir la responsabilidad de un caso activo a otro analista, registrando el motivo y notificando a los involucrados. | Supervisor operativo | Alta |
| **RF-011** | Gestionar caso en espera | El sistema deberá permitir colocar un caso en estado de espera por dependencia externa, documentando el motivo y vigilando el SLA durante la pausa. | Analista de triaje | Alta |
| **RF-012** | Editar y actualizar caso | El sistema deberá permitir actualizar información de un caso en estado editable, con verificación de estado, registro en Audit Trail y reclasificación automática si aplica. | Analista de triaje | Alta |
| **RF-013** | Exportar trazas de auditoría | El sistema deberá generar y descargar el Audit Trail de uno o varios casos en formato PDF o CSV, registrando la exportación como acción auditable. | Equipo de calidad | Alta |
| **RF-014** | Consolidar datos desde sistemas externos | El sistema deberá integrar automáticamente información de afiliados, pólizas e historial clínico desde Core Pólizas y Sistema EHR al registrar o actualizar un caso. | Worker de integración (sistema) | Alta |
| **RF-015** | Visualizar adjuntos clínicos | El sistema deberá permitir revisar documentos clínicos adjuntos al caso en un visor integrado con herramientas de diagnóstico, con control de acceso a datos sensibles. | Analista de triaje / Director médico | Alta |
| **RF-016** | Gestionar usuarios y roles | El sistema deberá permitir crear, editar y desactivar usuarios, y asignar roles, con sincronización al directorio LDAP/AD y registro auditado de cada cambio. | Administrador | Media |
| **RF-017** | Autenticar usuario (Login / SSO) | El sistema deberá verificar la identidad de los usuarios mediante SSO con LDAP/AD, gestionando acceso remoto por VPN, bloqueo automático por 5 intentos fallidos y cierre de sesión inactiva. | Todos los usuarios | Alta |
| **RF-018** | Configurar reglas de negocio y SLAs | El sistema deberá permitir actualizar reglas de clasificación, categorías y tiempos SLA sin intervenir el código fuente, con validación de consistencia y posibilidad de reversión. | Administrador / Supervisor | Media |
| **RF-019** | Tablero operativo en tiempo real | El sistema deberá proveer al supervisor una vista consolidada del estado de todos los casos activos, indicadores operativos, cargas de trabajo y alertas de SLA, con filtrado por criterios. | Supervisor operativo / Director médico | Alta |

---

## 2. Requisitos No Funcionales

Los requisitos no funcionales describen características de calidad, restricciones y condiciones de operación que debe cumplir el sistema STAQ. Cada uno incluye una métrica verificable.

### Desempeño

| Código | Requisito | Descripción | Métrica |
|--------|-----------|-------------|---------|
| **RNF-DES-001** | Tiempo de respuesta | El sistema deberá responder consultas simples de búsqueda y visualización en máximo 3 segundos bajo condiciones normales de operación. | ≤ 3 segundos en el 95% de las consultas en pruebas de rendimiento. |
| **RNF-DES-002** | Usuarios concurrentes | El sistema deberá soportar al menos 500 usuarios concurrentes realizando operaciones de consulta, registro y clasificación simultáneamente. | 500 usuarios concurrentes sin degradación crítica del servicio en pruebas de carga. |
| **RNF-DES-003** | Capacidad de transacciones | El sistema deberá procesar al menos 1,000 transacciones por minuto relacionadas con operaciones de triaje y actualización de casos. | 1,000 transacciones/minuto manteniendo tiempos dentro de los límites aprobados. |
| **RNF-DES-004** | Actualización de estado | El sistema deberá actualizar el estado de un caso en máximo 2 segundos después de registrar una acción operativa. | 95% de actualizaciones reflejadas en < 2 segundos en pruebas operativas. |

### Disponibilidad

| Código | Requisito | Descripción | Métrica |
|--------|-----------|-------------|---------|
| **RNF-FIA-001** | Disponibilidad operativa | El sistema deberá estar disponible al menos el 99.5% del tiempo durante los horarios operativos definidos para la gestión A&G. | Disponibilidad mensual ≥ 99.5% medida sobre el horario operativo acordado. |
| **RNF-FIA-002** | Recuperación ante fallos | El sistema deberá recuperarse ante fallos críticos en un tiempo máximo de 30 minutos. | Tiempo promedio de recuperación ≤ 30 minutos en pruebas de contingencia. |
| **RNF-FIA-003** | Integridad ante interrupciones | El sistema deberá conservar la integridad de la información de los casos ante interrupciones inesperadas del servicio. | 0% pérdida de datos confirmada en pruebas de recuperación ante fallos controlados. |
| **RNF-FIA-004** | Consistencia en concurrencia | El sistema deberá mantener consistencia en el estado de los casos durante operaciones simultáneas de múltiples usuarios. | Menos del 1% de inconsistencias detectadas en pruebas de concurrencia operativa. |

### Seguridad

| Código | Requisito | Descripción | Métrica |
|--------|-----------|-------------|---------|
| **RNF-SEG-001** | Autenticación obligatoria | El sistema deberá autenticar a todos los usuarios antes de permitir acceso a funciones o información protegida. | 100% de accesos a módulos internos requieren autenticación válida en pruebas de seguridad. |
| **RNF-SEG-002** | Control de acceso por roles (RBAC) | El sistema deberá aplicar controles de autorización basados en roles y perfiles operativos definidos por la organización. | 100% de usuarios acceden únicamente a funciones y datos autorizados para su perfil. |
| **RNF-SEG-003** | Cifrado de comunicaciones | El sistema deberá proteger la información sensible transmitida entre usuarios y sistemas mediante protocolos seguros (TLS v1.3). | 100% de comunicaciones con información sensible realizadas mediante protocolos aprobados. |
| **RNF-SEG-004** | Registro de eventos de seguridad | El sistema deberá registrar eventos relevantes de seguridad: accesos, modificaciones y fallos operativos. | 100% de eventos críticos registrados con usuario, fecha, hora y detalle en pruebas. |
| **RNF-SEG-005** | Bloqueo por intentos fallidos | El sistema deberá bloquear automáticamente cuentas tras 5 intentos consecutivos de autenticación fallidos. | Bloqueo activado tras exactamente 5 intentos fallidos en pruebas de seguridad. |
| **RNF-SEG-006** | Cierre de sesión inactiva | El sistema deberá cerrar sesiones inactivas automáticamente para reducir riesgos de acceso no autorizado. | Cierre automático tras 15 minutos de inactividad en pruebas operativas. |
| **RNF-SEG-007** | Restricción de datos clínicos | El sistema deberá restringir el acceso a información clínica o sensible según el perfil autorizado del usuario. | 100% de accesos a información sensible validados conforme a reglas de permisos de negocio. |

### Usabilidad

| Código | Requisito | Descripción | Métrica |
|--------|-----------|-------------|---------|
| **RNF-USA-001** | Mensajes de error comprensibles | El sistema deberá presentar mensajes de error claros, indicando la causa del problema y la acción requerida por el usuario. | ≥ 90% de usuarios comprenden el mensaje y corrigen sin asistencia adicional en pruebas. |
| **RNF-USA-002** | Pasos para registro inicial | El sistema deberá permitir completar el registro inicial de un caso A&G en un máximo de 8 pasos operativos principales. | ≥ 95% de usuarios completan la tarea dentro del flujo definido en pruebas de usabilidad. |
| **RNF-USA-003** | Identificación rápida de estado | El sistema deberá permitir identificar el estado actual de un caso sin necesidad de navegar por múltiples pantallas. | 95% de usuarios identifican correctamente el estado en < 10 segundos en pruebas. |
| **RNF-USA-004** | Resolución mínima de pantalla | La interfaz deberá operar correctamente en pantallas con resolución mínima de 1366×768 píxeles para el despliegue correcto de la interfaz del analista. | 100% de funciones críticas operativas en resolución 1366×768 validadas. |
| **RNF-USA-005** | Consistencia visual | El sistema deberá mantener consistencia visual y operativa en las funciones principales utilizadas durante el triaje. | ≥ 90% de usuarios evaluadores consideran consistente la navegación en pruebas de usabilidad. |

### Mantenibilidad

| Código | Requisito | Descripción | Métrica |
|--------|-----------|-------------|---------|
| **RNF-MAN-001** | Actualización de configuraciones | El sistema deberá permitir actualizar categorías, reglas operativas y SLAs configurables sin afectar la continuidad del servicio. | Cambios de configuración realizados y validados sin interrupción completa en pruebas controladas. |
| **RNF-MAN-002** | Documentación técnica | El sistema deberá contar con documentación actualizada para instalación, configuración, operación y mantenimiento. | 100% de documentación mínima requerida entregada y validada antes de la puesta en operación. |
| **RNF-MAN-003** | Trazabilidad de cambios de configuración | El sistema deberá mantener trazabilidad de cambios relevantes realizados sobre configuraciones operativas. | 100% de cambios configurables registrados con usuario, fecha y detalle del cambio en auditorías. |
| **RNF-MAN-004** | Adaptabilidad regulatoria | El sistema deberá facilitar la incorporación futura de ajustes regulatorios y operativos relacionados con el proceso A&G. | Cambios de reglas operativas implementados dentro de los tiempos definidos en escenarios de prueba. |

### Escalabilidad

| Código | Requisito | Descripción | Métrica |
|--------|-----------|-------------|---------|
| **RNF-ESC-001** | Crecimiento de usuarios | El sistema deberá soportar un crecimiento de hasta 1,500 usuarios concurrentes sin requerir rediseños operativos mayores. | Capacidad validada para 1,500 usuarios concurrentes manteniendo los niveles de desempeño aprobados. |
| **RNF-ESC-002** | Incremento de volumen de casos | El sistema deberá soportar incrementos progresivos de hasta 50% sobre el volumen promedio diario definido. | Soporte comprobado para +50% de volumen base en pruebas de estrés sin degradación crítica. |

### Compatibilidad

| Código | Requisito | Descripción | Métrica |
|--------|-----------|-------------|---------|
| **RNF-COM-001** | Compatibilidad de navegadores | El sistema deberá operar correctamente en Chrome, Firefox y Edge en sus versiones actuales, sin instalación adicional en las estaciones de trabajo. | 100% de escenarios críticos validados en la matriz de compatibilidad aprobada. |
| **RNF-COM-002** | Integración con sistemas externos | El sistema deberá intercambiar información con Core Pólizas, Sistema EHR y LDAP/AD mediante mecanismos autorizados por la organización. | 100% de pruebas de integración críticas aprobadas sin errores bloqueantes. |
| **RNF-COM-003** | Registro de errores de integración | El sistema deberá registrar eventos de integración fallidos para permitir seguimiento y auditoría operativa. | 100% de errores de integración registrados con fecha, hora y detalle del evento en pruebas. |

---

## 3. Requisitos de Datos

El sistema manejará y gestionará la siguiente información para la operación del proceso A&G.

### Entidades principales

| Código | Entidad | Descripción | Responsable |
|--------|---------|-------------|-------------|
| **DR-ENT-01** | Caso A&G | Registro formal de una apelación, queja o reclamación. Incluye información del solicitante, motivo, estado, clasificación y trazabilidad del proceso. | Analista de triaje |
| **DR-ENT-02** | Usuario | Representa los usuarios del sistema con roles diferenciados: analista, supervisor, director médico, equipo de calidad y administrador. | Administrador |
| **DR-ENT-03** | Datos integrados del caso | Información importada desde Core Pólizas y EHR: póliza, afiliado, historial médico y eventos asistenciales. Se almacena como vista consolidada por caso. | Worker de integración / TI |
| **DR-ENT-04** | Relación de casos | Vínculo entre casos A&G identificados como duplicados o relacionados. Incluye tipo de relación, criterio de similitud y estado de confirmación. | Motor de detección / Analista |
| **DR-ENT-05** | Evento de caso | Cualquier acción o cambio sobre un caso: creación, actualización, cambio de estado, reasignación, justificación o escalamiento. Construye el historial completo. | Sistema / Analista |
| **DR-ENT-06** | Asignación de caso | Registro de la asignación de un caso a un usuario, equipo o cola de trabajo, incluyendo historial de reasignaciones y carga operativa. | Supervisor / Sistema |

### Campos obligatorios del caso A&G

| Campo | Tipo | Obligatorio | Validación | Ejemplo |
|-------|------|:-----------:|------------|---------|
| `idCaso` | Texto | Sí | Identificador único generado por el sistema | AYG-2026-0001 |
| `fechaRegistro` | Fecha | Sí | No puede ser futura | 2026-06-01 |
| `canalOrigen` | Texto | Sí | Valores: portal, correo, teléfono, físico | portal |
| `descripcionCaso` | Texto | Sí | Mínimo 10 caracteres | "Rechazo de cobertura por…" |
| `idAfiliado` | Texto | Sí | Debe existir en Core Pólizas | AF-99821 |
| `categoria` | Texto | Sí | Valores definidos por catálogo de reglas | Apelación clínica |
| `prioridad` | Texto | Sí | Valores: Urgente, Alta, Media, Baja | Alta |
| `estado` | Texto | Sí | Valores: Pendiente, En proceso, En espera, Derivado, Cerrado | En proceso |
| `nivelConfiabilidad` | Decimal | Sí | Rango 0.0 – 1.0 | 0.87 |
| `analistaAsignado` | Texto | Sí | Debe existir en el directorio de usuarios | U-1023 |
| `idPoliza` | Texto | No | Debe existir en Core Pólizas si se provee | P-99821 |
| `adjuntos` | Archivo | No | Formatos: PDF, JPG, PNG, TIFF | informe_medico.pdf |

### Requisitos de almacenamiento

| Código | Requisito | Criterio de aceptación |
|--------|-----------|------------------------|
| **DR-ST-01** | Persistencia de datos | Los datos permanecen disponibles tras cierre de sesión y reinicio del sistema. |
| **DR-ST-02** | Respaldo de información | Existe evidencia de backups restaurables según la política definida por la organización. |
| **DR-ST-03** | Retención de datos | Los datos se mantienen accesibles durante el periodo definido por normativa regulatoria aplicable. |
| **DR-ST-04** | Inmutabilidad del Audit Trail | Los registros de auditoría no pueden ser modificados ni eliminados por ningún usuario. |

### Dimensiones de calidad de datos

| Código | Dimensión | Requisito |
|--------|-----------|-----------|
| **RDQ-001** | Exactitud | Los datos registrados deberán corresponder con la fuente original. |
| **RDQ-002** | Completitud | Los campos obligatorios no podrán quedar vacíos antes de confirmar el caso. |
| **RDQ-003** | Consistencia | Los datos relacionados deberán mantener integridad referencial entre entidades. |
| **RDQ-004** | Actualidad | Los datos deberán reflejar la última actualización disponible en los sistemas externos. |
| **RDQ-005** | Unicidad | El sistema deberá evitar duplicados en entidades críticas según reglas de negocio definidas. |
| **RDQ-006** | Confiabilidad | El sistema deberá registrar el nivel de confiabilidad del dato según su origen (sistema, analista, afiliado) y su estado de validación. |

---

## 4. Requisitos de Interfaz

### Interfaces de usuario

| Código | Interfaz | Descripción | Usuario |
|--------|----------|-------------|---------|
| **IU-001** | Pantalla de inicio de sesión | Permite la autenticación segura mediante credenciales institucionales y asigna permisos según el perfil configurado. | Todos los usuarios |
| **IU-002** | Panel principal operativo (Dashboard) | Presenta resumen del estado de casos activos, bandejas unificadas, indicadores operativos y alertas preventivas basadas en criticidad y SLA. | Analista de triaje, Supervisor, Director médico |
| **IU-003** | Formulario de triaje y gestión de casos | Permite consolidar datos de pólizas e historiales, evaluar duplicidades, modificar clasificaciones, justificar decisiones y retener casos en espera. | Analista de triaje, Director médico |
| **IU-004** | Visor e historial de auditoría (Audit Trail) | Interfaz de consulta y exportación de trazas históricas con detalle de quién vio o modificó la información y la justificación registrada. | Supervisor, Equipo de calidad |
| **IU-005** | Módulo de configuración de reglas y perfiles | Permite parametrizar tiempos SLA por tipo de caso y administrar permisos y perfiles de visualización de datos sensibles. | Administrador, Supervisor |
| **IU-006** | Bandeja de reasignaciones y discrepancias | Pantalla para resolución rápida de casos rebotados por especialistas, con corrección de clasificaciones erróneas en flujo prioritario. | Analista de triaje, Supervisor |
| **IU-007** | Visor de adjuntos clínicos | Interfaz con herramientas de zoom, paginación y contraste para agilizar la revisión de documentación médica adjunta al caso. | Analista de triaje, Director médico |

### Interfaces con sistemas externos

| Código | Sistema externo | Tipo | Datos intercambiados | Frecuencia |
|--------|----------------|------|----------------------|------------|
| **RI-001** | Core de Pólizas y Coberturas | API REST | Identificación del afiliado, vigencia de póliza, tipo de plan, límites y exclusiones contractuales. | Tiempo real (bajo demanda). |
| **RI-002** | Sistema EHR (Registro Clínico Electrónico) | SOAP / REST | Historial médico, diagnósticos, órdenes, preexistencias y notas de evolución clínica. | Tiempo real (al abrir la vista de triaje). |
| **RI-003** | Servidor de Correo (Exchange / SMTP) | API / IMAP | Extracción automática de correos entrantes, metadatos y archivos adjuntos de la bandeja A&G. | Continua / Tiempo real. |
| **RI-004** | Directorio Activo (LDAP / Active Directory) | LDAP | Credenciales de usuario, validación de perfiles, asignación automática de roles y permisos. | Tiempo real (inicio de sesión y validación de tokens). |

### Interfaces de hardware

| Código | Dispositivo | Requisito |
|--------|-------------|-----------|
| **IH-001** | Estaciones de trabajo y monitores | Resolución mínima 1366×768 px (recomendado Full HD 1920×1080) para soporte de diseño de doble panel durante el triaje. |
| **IH-002** | Escáneres y equipos multifuncionales | El sistema debe procesar documentos digitalizados en PDF/TIFF desde equipos de ventanilla sin degradar la interfaz. |
| **IH-003** | Servidores de almacenamiento (Storage/SAN) | El sistema interactúa con la infraestructura de hardware para guardar, respaldar y recuperar archivos adjuntos de los casos. |
| **IH-004** | Periféricos de entrada (teclado y mouse) | La interfaz debe soportar navegación rápida mediante atajos de teclado para operaciones frecuentes de triaje. |

### Interfaces de comunicación

| Código | Protocolo | Descripción | Seguridad requerida |
|--------|-----------|-------------|---------------------|
| **IC-001** | HTTPS | Canal principal entre navegadores de analistas y el servidor de la plataforma. | Cifrado forzoso TLS v1.3 con certificados SSL institucionales vigentes. |
| **IC-002** | API REST / Web Services | Canal de interconexión con Core Pólizas y Sistema EHR. | Autenticación OAuth2 / JWT, firma de peticiones y listas blancas de IPs autorizadas. |
| **IC-003** | SMTP / IMAP | Canal de ingesta de casos desde la bandeja institucional y envío de notificaciones. | Conexiones cifradas TLS (STARTTLS), validación de destinatarios y bitácora de envíos. |
| **IC-004** | VPN | Canal para acceso seguro desde entornos remotos o híbridos. | Autenticación multifactor (MFA) obligatoria para el túnel cifrado de extremo a extremo. |

---

## 5. Reglas de Negocio

Las reglas de negocio definen las condiciones, restricciones y políticas que el sistema debe cumplir según los procesos operativos y regulatorios de la organización.

| Código | Regla de negocio | Fuente | RF relacionado |
|--------|-----------------|--------|----------------|
| **RN-001** | El sistema debe reducir el tiempo promedio de triaje inicial en al menos un 50% respecto a la línea base definida antes del lanzamiento. | OB-01 | RF-001, RF-002, RF-014 |
| **RN-002** | El sistema debe alcanzar una tasa de clasificación correcta igual o superior al 90% en la categorización inicial de casos A&G. | OB-02 | RF-002, RF-006, RF-018 |
| **RN-003** | El sistema debe soportar la mejora progresiva de la precisión de clasificación hasta alcanzar la meta del 90% en un periodo máximo de 6 meses post-implementación. | OB-02 | RF-002, RF-018 |
| **RN-004** | El sistema debe detectar automáticamente al menos el 85% de los casos duplicados o relacionados al momento del registro del caso. | OB-03 | RF-003 |
| **RN-005** | El sistema debe reducir en al menos un 40% el volumen de reprocesos y reasignaciones derivados de errores de clasificación en triaje. | OB-04 | RF-006, RF-007, RF-010 |
| **RN-006** | El sistema debe garantizar la disponibilidad de la información de todos los casos activos en tiempo casi real, considerando la latencia de integración con sistemas externos. | OB-05 | RF-004, RF-019 |
| **RN-007** | El sistema debe permitir la visualización consolidada del 100% de los casos activos para los supervisores operativos. | OB-05 | RF-019 |
| **RN-008** | El sistema debe garantizar trazabilidad completa de todas las acciones realizadas sobre los casos, incluyendo creación, actualización, derivación y cambios de estado, para fines de auditoría. | OB-06 | RF-005, RF-008, RF-013 |
| **RN-009** | El sistema debe conservar evidencia auditable de todas las acciones del caso, permitiendo su reconstrucción completa durante auditorías internas o externas. | OB-06 | RF-005, RF-008, RF-013 |
| **RN-010** | El sistema debe soportar operación bajo alto volumen de casos sin afectar de forma perceptible los tiempos de respuesta del proceso de triaje y clasificación. | OB-01, OB-04 | RF-001, RF-002, RF-009 |
| **RN-011** | El sistema debe permitir la clasificación de casos con información incompleta o variable, utilizando niveles de confiabilidad del dato para soportar decisiones del triaje. | C-08 Soporte bajo incertidumbre | RF-002, RF-014 |

---

## 6. Requisitos de Seguridad

El sistema deberá implementar controles para proteger la información de afiliados, casos clínicos y accesos operativos, cumpliendo con la normativa HIPAA / LOPDP aplicable.

### Control de acceso

| Código | Requisito | Descripción |
|--------|-----------|-------------|
| **SEG-001** | Autenticación | El sistema deberá permitir el inicio de sesión mediante SSO institucional integrado con LDAP/AD. |
| **SEG-002** | Autorización RBAC | El sistema deberá asignar permisos según el rol de cada usuario: Analista, Supervisor, Director médico, Equipo de calidad, Administrador. |
| **SEG-003** | Gestión de sesiones | El sistema deberá cerrar sesiones inactivas automáticamente después de 15 minutos sin actividad. |
| **SEG-004** | Recuperación de credenciales | El sistema deberá permitir recuperar contraseñas mediante validación de correo electrónico institucional. |
| **SEG-005** | Bloqueo de cuenta | El sistema deberá bloquear automáticamente la cuenta tras 5 intentos consecutivos de autenticación fallidos. |
| **SEG-006** | Acceso remoto seguro | El sistema deberá requerir VPN activa con autenticación multifactor (MFA) para acceso desde entornos fuera de la red institucional. |

### Protección de datos

| Código | Requisito | Descripción |
|--------|-----------|-------------|
| **SEG-007** | Cifrado en tránsito | Toda comunicación con información sensible deberá cifrarse mediante TLS v1.3. |
| **SEG-008** | Cifrado en reposo | Los datos sensibles de salud almacenados deberán cifrarse conforme a la política de seguridad institucional. |
| **SEG-009** | Restricción de datos clínicos | Solo los usuarios con perfil autorizado podrán acceder a información clínica sensible del afiliado. |
| **SEG-010** | Perímetro controlado | No se permitirá el almacenamiento de datos sensibles de salud en servidores fuera del perímetro controlado por la aseguradora o su proveedor de nube certificado. |

### Auditoría y trazabilidad de seguridad

| Código | Evento auditado | Datos registrados | Retención |
|--------|----------------|-------------------|-----------|
| **AUD-001** | Inicio de sesión | Usuario, fecha, IP, resultado (éxito/fallo). | 12 meses |
| **AUD-002** | Modificación de datos críticos | Usuario, fecha, campo modificado, valor anterior, valor nuevo. | 24 meses |
| **AUD-003** | Cambio de configuración | Usuario, fecha, parámetro modificado, valor anterior, valor nuevo. | 24 meses |
| **AUD-004** | Acceso a datos clínicos | Usuario, fecha, ID del caso, adjunto o dato accedido. | 24 meses |
| **AUD-005** | Exportación de Audit Trail | Usuario, fecha, rango exportado, formato de salida. | 24 meses |
| **AUD-006** | Cambio de roles y permisos | Administrador, usuario afectado, rol anterior, rol nuevo. | 24 meses |

### Cumplimiento normativo

| Código | Norma / Política | Requisito derivado | Evidencia requerida |
|--------|-----------------|-------------------|---------------------|
| **CUM-001** | HIPAA / LOPDP — Protección de datos de salud | El sistema deberá proteger la información sensible de afiliados con cifrado, control de acceso y trazabilidad de uso. | Registros de acceso, bitácoras del sistema y reportes de auditoría. |
| **CUM-002** | Políticas internas de seguridad corporativa | El sistema deberá controlar permisos y accesos según el perfil del usuario definido por la organización. | Reportes de usuarios, roles y controles de acceso validados por Compliance. |
| **CUM-003** | Normativa regulatoria de SLAs A&G | El sistema deberá soportar el cumplimiento de los tiempos máximos de atención establecidos por el ente regulador de salud. | Registros de tiempos de respuesta y trazas de Audit Trail exportables. |

---

## 7. Requisitos de Operación

Para asegurar el correcto funcionamiento, despliegue, monitoreo y soporte del sistema STAQ.

### Ambientes

| Ambiente | Descripción | Responsable |
|----------|-------------|-------------|
| **Desarrollo** | Ambiente utilizado por el equipo técnico de Cognizant para programar, integrar y realizar cambios en el sistema. | Equipo de desarrollo — Cognizant |
| **Pruebas (QA)** | Ambiente para validar el funcionamiento del sistema antes de su paso a producción, incluyendo pruebas funcionales, de integración y de carga. | Equipo de QA — Cognizant / HealthFirst |
| **Producción** | Ambiente final donde el sistema será utilizado por los usuarios reales de la aseguradora en operación diaria. | TI Interno — HealthFirst Assurance Group |

### Instalación y despliegue

| Código | Requisito |
|--------|-----------|
| **OP-001** | El sistema deberá contar con instrucciones de instalación documentadas para cada ambiente (desarrollo, pruebas, producción). |
| **OP-002** | El despliegue deberá realizarse por fases sin interrumpir la operación actual de triaje. |
| **OP-003** | El sistema deberá contar con mecanismo de respaldo y restauración validado antes de cada despliegue a producción. |
| **OP-004** | El plan de implementación deberá contemplar ventanas de mantenimiento acordadas con la Dirección de Operaciones. |

### Monitoreo

| Código | Requisito |
|--------|-----------|
| **MON-001** | El sistema deberá registrar métricas básicas de disponibilidad y tiempos de respuesta en tiempo real. |
| **MON-002** | El sistema deberá registrar errores críticos con nivel de severidad, descripción y componente afectado. |
| **MON-003** | El sistema deberá emitir alertas automáticas ante fallos de servicios críticos o degradación del rendimiento. |
| **MON-004** | El sistema deberá registrar el estado de las integraciones externas (Core Pólizas, EHR, LDAP/AD) para detectar fallos de conectividad. |

### Soporte

| Código | Requisito |
|--------|-----------|
| **SOP-001** | El sistema deberá contar con manual de usuario en español para cada perfil operativo (Analista, Supervisor, Administrador, Equipo de calidad). |
| **SOP-002** | El sistema deberá contar con manual técnico que incluya arquitectura, integraciones, configuración de reglas y procedimientos de mantenimiento. |
| **SOP-003** | El sistema deberá documentar problemas conocidos, soluciones frecuentes y procedimientos de escalamiento de incidencias. |
| **SOP-004** | El equipo de soporte de Cognizant deberá estar disponible durante el horario operativo de la aseguradora durante los primeros 3 meses post-lanzamiento. |

### Entregables esperados

| Código | Entregable | Descripción | Responsable |
|--------|-----------|-------------|-------------|
| **ENT-01** | Prototipo funcional | Versión inicial del sistema con las funciones principales de triaje para validación con usuarios clave. | Cognizant — Equipo de desarrollo |
| **ENT-02** | Manual de usuario | Documento con instrucciones para el uso del sistema por perfil operativo. | Cognizant — Equipo funcional / BA |
| **ENT-03** | Manual técnico | Documento con arquitectura, integraciones y procedimientos de operación y mantenimiento. | Cognizant — Equipo técnico |
| **ENT-04** | Plan y resultados de pruebas | Documento con los casos de prueba ejecutados y resultados obtenidos antes de la entrega final. | Cognizant — Equipo de QA |
| **ENT-05** | Informe de cobertura de requisitos | Documento que evidencia la trazabilidad entre requisitos aprobados y funcionalidades implementadas. | Equipo de BA — HealthFirst / Cognizant |

---

> **Estándares de referencia:** IEEE Std 830-1998 · ISO/IEC/IEEE 29148:2018 · ISO/IEC 25010:2023 · BABOK v3 (IIBA, 2015) · Wiegers & Beatty (2013)