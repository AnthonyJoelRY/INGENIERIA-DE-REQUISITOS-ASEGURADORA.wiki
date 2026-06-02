# Seguridad, Privacidad y Operación

**STAQ — Sistema de Triaje Inteligente de A&G**
HealthFirst Assurance Group / Cognizant · Dirección de Operaciones A&G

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

## 1. Seguridad del sistema

El sistema STAQ maneja información sensible de salud de afiliados y datos operativos críticos de la aseguradora. Por ello debe contar con mecanismos robustos que protejan la información, prevengan accesos no autorizados y garanticen la integridad de los datos en todo momento, cumpliendo con la normativa HIPAA y LOPDP aplicable.

### 1.1 Requisitos de seguridad

| Código | Requisito | Descripción | Criterio de aceptación |
|--------|-----------|-------------|------------------------|
| **SEG-001** | Autenticación de usuarios | El sistema deberá permitir el inicio de sesión únicamente mediante SSO institucional integrado con LDAP/AD. No se admiten cuentas locales fuera del directorio corporativo. | 100% de accesos a módulos internos requieren autenticación válida en pruebas de seguridad. |
| **SEG-002** | Control de permisos (RBAC) | El sistema deberá asignar permisos basados en el rol de cada usuario. Ningún usuario accederá a funciones o datos fuera de los definidos para su perfil. | 100% de usuarios acceden únicamente a las funciones y datos autorizados para su perfil. |
| **SEG-003** | Protección de información sensible | Los datos personales y clínicos de los afiliados deberán cifrarse en tránsito (TLS v1.3) y en reposo, conforme a las políticas de seguridad institucional. | 100% de comunicaciones con información sensible realizadas mediante protocolos seguros aprobados. |
| **SEG-004** | Gestión de sesiones | El sistema deberá cerrar automáticamente sesiones inactivas y bloquear cuentas tras 5 intentos fallidos consecutivos de autenticación. | Cierre automático tras 15 minutos de inactividad; bloqueo tras 5 intentos fallidos en pruebas de seguridad. |
| **SEG-005** | Recuperación de credenciales | El sistema deberá permitir recuperar contraseñas mediante validación de correo electrónico institucional, sin exponer datos sensibles en el proceso. | El flujo de recuperación no expone información de cuenta y queda registrado en el Audit Trail. |
| **SEG-006** | Acceso remoto seguro | El sistema deberá requerir VPN activa con autenticación multifactor (MFA) para accesos desde entornos fuera de la red institucional. | 100% de accesos remotos verificados con VPN y MFA en pruebas de acceso externo. |
| **SEG-007** | Restricción de datos clínicos | El acceso a información clínica sensible del afiliado estará restringido exclusivamente a los perfiles autorizados (Analista de triaje con permiso clínico, Director médico). | 100% de accesos a información clínica sensible validados conforme a las reglas de permisos definidas. |
| **SEG-008** | Perímetro controlado de datos | No se permitirá el almacenamiento de datos sensibles de salud en servidores fuera del perímetro controlado por la aseguradora o su proveedor de nube certificado. | Validado durante revisión de arquitectura y auditoría de infraestructura antes del lanzamiento. |

---

## 2. Gestión de datos personales y sensibles

El sistema STAQ recolecta, procesa y almacena información personal y clínica de afiliados y proveedores de salud. Toda operación sobre estos datos debe estar justificada, ser proporcional a su finalidad y cumplir con la normativa de protección de datos aplicable.

| Tipo de dato | Se recopila | Finalidad | Base legal / Justificación | Responsable |
|-------------|:-----------:|-----------|---------------------------|-------------|
| Nombre del afiliado | Sí | Identificar a la persona relacionada con el caso A&G. | Necesario para la gestión y seguimiento del proceso. | Área de Operaciones A&G |
| Número de identificación | Sí | Verificar la identidad del afiliado o proveedor y vincular el caso a su expediente. | Cumplimiento de control y trazabilidad del proceso. | Área de Compliance |
| Correo electrónico | Sí | Envío de notificaciones y seguimiento del estado del caso al afiliado o proveedor. | Comunicación oficial dentro del proceso A&G. | Área de Atención al Cliente |
| Número de póliza | Sí | Consultar cobertura, vigencia, plan y exclusiones del afiliado en Core Pólizas. | Necesario para la clasificación correcta del caso. | Área de Operaciones A&G |
| Descripción del caso | Sí | Analizar y clasificar la apelación, queja o reclamación presentada. | Base del proceso de triaje y gestión del caso. | Analista de triaje |
| Información médica relacionada | Sí | Apoyar la clasificación clínica cuando el caso involucra criterios de salud. | Necesario para decisiones de triaje con fundamento clínico. | Director médico / Área de Compliance |
| Historial de acciones sobre el caso | Sí | Mantener trazabilidad completa del proceso para auditorías regulatorias. | Obligatorio por normativa regulatoria y política interna. | Sistema / Equipo de calidad |
| Datos de acceso del usuario | Sí | Registrar inicio de sesión, acciones y cambios para auditoría de seguridad. | Control de acceso y cumplimiento de normativa de seguridad. | TI Interno / Compliance |

### Principios de tratamiento de datos

- **Minimización:** Solo se recopilan los datos estrictamente necesarios para la gestión del caso A&G.
- **Finalidad:** Los datos se usan exclusivamente para las finalidades declaradas y no se comparten con terceros no autorizados.
- **Exactitud:** Los datos deben mantenerse actualizados y ser corregibles por los responsables autorizados.
- **Limitación del plazo:** Los datos se conservan durante el periodo definido por la normativa regulatoria y la política interna de retención.
- **Seguridad:** Todos los datos sensibles se cifran en tránsito y en reposo, con control de acceso estricto por perfil.
- **Trazabilidad:** Toda operación sobre datos sensibles queda registrada en el Audit Trail con usuario, fecha y detalle de la acción.

---

## 3. Roles y permisos

Cada usuario accede únicamente a las funciones y datos necesarios para realizar sus actividades, siguiendo el principio de mínimo privilegio. Los permisos se gestionan mediante el módulo de administración (CU-015) con sincronización al directorio LDAP/AD.

| Rol | Permisos de acceso | Restricciones |
|-----|--------------------|---------------|
| **Administrador** | Gestión completa de usuarios, roles, reglas de clasificación, categorías y SLAs. Consulta de Audit Trail de configuración. | No puede operar casos A&G directamente. Sus cambios afectan el motor de clasificación; requieren validación antes de aplicarse. |
| **Analista de Triaje** | Registro, revisión, clasificación, corrección, derivación y gestión de casos en espera. Adjuntar documentos. Consulta de expediente propio. | Acceso a datos clínicos sensibles solo si el perfil lo autoriza. No puede modificar configuraciones del sistema ni consultar casos de otros analistas fuera de su cola. |
| **Supervisor Operativo** | Tablero en tiempo real, gestión de alertas de SLA, reasignación de casos, consulta de todos los casos activos, configuración básica de reglas. | No puede modificar datos clínicos de los casos directamente. Sus reasignaciones quedan registradas con motivo obligatorio. |
| **Director Médico** | Validación y corrección de clasificaciones clínicas, visualización de adjuntos clínicos con herramientas de diagnóstico, acceso al historial médico del afiliado. | Acceso limitado a los casos escalados por el sistema por complejidad clínica. No puede modificar datos administrativos del caso. |
| **Equipo de Calidad** | Consulta de historial completo de cambios, exportación de trazas de auditoría en PDF y CSV, revisión de métricas de clasificación. | Acceso de solo lectura. No puede modificar casos, clasificaciones ni configuraciones del sistema. |

---

## 4. Auditoría y trazabilidad

El sistema STAQ debe garantizar que todas las acciones significativas sobre los casos y la configuración queden registradas de forma automática, inmutable y verificable. El Audit Trail es el mecanismo central de trazabilidad regulatoria.

### Eventos auditados

| Código | Evento | Datos registrados | Retención |
|--------|--------|-------------------|:---------:|
| **AUD-001** | Inicio de sesión | Usuario, fecha, hora, IP de origen, resultado (éxito o fallo). | 12 meses |
| **AUD-002** | Registro de caso A&G | Usuario, fecha, hora, canal de origen, código del caso generado. | 24 meses |
| **AUD-003** | Modificación de datos del caso | Usuario, fecha, hora, campo modificado, valor anterior, valor nuevo, justificación. | 24 meses |
| **AUD-004** | Clasificación o corrección de clasificación | Usuario, fecha, hora, categoría anterior, categoría nueva, nivel de confiabilidad, justificación. | 24 meses |
| **AUD-005** | Derivación de caso | Usuario, fecha, hora, área de origen, área destino, motivo de derivación. | 24 meses |
| **AUD-006** | Reasignación de analista | Supervisor, fecha, hora, analista origen, analista destino, motivo registrado. | 24 meses |
| **AUD-007** | Acceso a datos clínicos sensibles | Usuario, fecha, hora, ID del caso, adjunto o dato accedido. | 24 meses |
| **AUD-008** | Exportación de Audit Trail | Usuario, fecha, hora, rango exportado, formato de salida (PDF/CSV). | 24 meses |
| **AUD-009** | Cambio de configuración de reglas o SLAs | Administrador, fecha, hora, parámetro modificado, valor anterior, valor nuevo. | 24 meses |
| **AUD-010** | Alta, edición o desactivación de usuario | Administrador, fecha, hora, usuario afectado, rol anterior, rol nuevo. | 24 meses |

### Propiedades del Audit Trail

- **Inmutabilidad:** Ningún usuario, incluido el administrador, puede modificar o eliminar registros del Audit Trail.
- **Completitud:** Toda acción sobre un caso queda registrada; no existen acciones que el sistema ejecute sin traza.
- **Explicabilidad:** Cada registro incluye el "qué" (acción realizada) y el "por qué" (justificación cuando aplica), no solo el evento técnico.
- **Exportabilidad:** Las trazas pueden exportarse en PDF o CSV para presentar evidencia ante auditorías regulatorias (CU-014).
- **Acceso controlado:** Solo el Equipo de Calidad y los Supervisores autorizados pueden consultar el Audit Trail completo (CU-013).

---

## 5. Cumplimiento normativo

El sistema STAQ debe cumplir con las siguientes normativas, políticas y estándares aplicables al dominio de salud y protección de datos.

| Código | Norma / Política | Requisito derivado | Evidencia requerida |
|--------|-----------------|-------------------|---------------------|
| **CUM-001** | HIPAA — Protección de información de salud | El sistema debe proteger los datos médicos y personales de los afiliados con cifrado, control de acceso estricto y registro de uso. | Bitácoras de acceso, reportes de cifrado y auditorías del sistema. |
| **CUM-002** | LOPDP — Ley Orgánica de Protección de Datos Personales | El sistema debe gestionar datos personales solo para las finalidades declaradas, con consentimiento informado y mecanismos de corrección y eliminación. | Política de tratamiento de datos, registro de consentimientos y controles de acceso. |
| **CUM-003** | Normativa regulatoria de SLAs A&G | El sistema debe soportar el cumplimiento de los tiempos máximos de atención definidos por el ente regulador de salud para cada tipo de caso. | Registros de tiempos de respuesta y trazas de Audit Trail exportables para el ente regulador. |
| **CUM-004** | Políticas internas de seguridad corporativa de HealthFirst | El sistema debe aplicar controles de acceso, cifrado y auditoría conforme a los estándares internos de la aseguradora. | Reportes de usuarios, roles, controles de acceso y resultados de pruebas de penetración. |
| **CUM-005** | ISO/IEC 27001 — Gestión de seguridad de la información | El sistema debe incorporar controles de seguridad alineados con los requisitos del marco de gestión de seguridad institucional. | Evidencia de controles implementados y revisiones periódicas de seguridad. |

---

## 6. Operación del sistema

Para asegurar el funcionamiento correcto, controlado y trazable del STAQ, se definen los ambientes de operación, los procesos de despliegue y los requisitos de monitoreo.

### 6.1 Ambientes

| Ambiente | Descripción | Responsable | Acceso |
|----------|-------------|-------------|--------|
| **Desarrollo** | Ambiente utilizado por el equipo de Cognizant para construir, integrar y modificar funcionalidades del sistema. | Equipo de Desarrollo — Cognizant | Solo equipo técnico |
| **Pruebas (QA)** | Ambiente para validar funcionalidades, ejecutar pruebas de integración, carga y aceptación antes de pasar a producción. | Equipo de QA — Cognizant / HealthFirst | Equipo técnico y usuarios clave |
| **Producción** | Ambiente final donde el sistema opera con datos reales y usuarios de la aseguradora. Requiere aprobación formal antes de cada despliegue. | TI Interno — HealthFirst Assurance Group | Usuarios autorizados de la aseguradora |

### 6.2 Instalación y despliegue

| Código | Requisito |
|--------|-----------|
| **OP-001** | El sistema deberá contar con instrucciones documentadas de instalación y configuración para cada ambiente. |
| **OP-002** | El despliegue a producción deberá realizarse por fases sin interrumpir la operación actual de triaje. |
| **OP-003** | Cada despliegue deberá contar con un plan de rollback validado antes de ejecutarse en producción. |
| **OP-004** | Los cambios de configuración (reglas, SLAs, usuarios) deben registrarse y poder revertirse sin afectar la continuidad del servicio. |
| **OP-005** | Las ventanas de mantenimiento deberán acordarse con la Dirección de Operaciones con al menos 48 horas de anticipación. |

### 6.3 Monitoreo

| Código | Requisito | Métrica |
|--------|-----------|---------|
| **MON-001** | El sistema deberá registrar métricas de disponibilidad y tiempos de respuesta en tiempo real. | Disponibilidad mensual reportable con granularidad de minutos. |
| **MON-002** | El sistema deberá registrar errores críticos con nivel de severidad, descripción y componente afectado. | 100% de errores críticos registrados con detalle técnico. |
| **MON-003** | El sistema deberá emitir alertas automáticas ante fallos de servicios críticos o degradación del rendimiento. | Alerta generada en menos de 2 minutos tras detección del fallo. |
| **MON-004** | El sistema deberá registrar el estado de las integraciones externas (Core Pólizas, EHR, LDAP/AD) para detectar fallos de conectividad. | Estado de integración visible en panel de monitoreo técnico en tiempo real. |
| **MON-005** | El sistema deberá generar reportes periódicos de uso por perfil de usuario para verificar adopción del sistema. | Reporte mensual de sesiones activas por perfil disponible para la Dirección de Operaciones. |

---

## 7. Soporte y mantenimiento

El sistema debe contar con los recursos necesarios para garantizar una operación continua, capacitar a los usuarios y responder oportunamente ante incidencias.

### 7.1 Documentación requerida

| Código | Entregable | Descripción | Responsable |
|--------|-----------|-------------|-------------|
| **SOP-001** | Manual de usuario | Instrucciones de uso del sistema para cada perfil operativo: Analista, Supervisor, Director médico, Equipo de calidad y Administrador. | Cognizant — Equipo funcional / BA |
| **SOP-002** | Manual técnico | Documentación de arquitectura del sistema, integraciones, configuración de reglas, despliegue y procedimientos de mantenimiento. | Cognizant — Equipo técnico |
| **SOP-003** | Registro de problemas conocidos | Listado de incidencias identificadas, su impacto, estado de resolución y soluciones temporales disponibles. | Cognizant — Soporte técnico |
| **SOP-004** | Plan de capacitación | Programa de inducción y entrenamiento para usuarios finales antes del lanzamiento en producción. | Cognizant / HealthFirst — Equipo funcional |
| **SOP-005** | Informe de cobertura de requisitos | Documento que evidencia la trazabilidad entre requisitos aprobados y funcionalidades implementadas antes de la aceptación. | Equipo de BA — HealthFirst / Cognizant |

### 7.2 Proceso de soporte

| Nivel | Descripción | Tiempo de respuesta |
|-------|-------------|:-------------------:|
| **Nivel 1 — Soporte funcional** | Dudas de uso, navegación y funcionalidades por parte de los analistas y supervisores. Atendido por el equipo funcional de HealthFirst. | Mismo día hábil |
| **Nivel 2 — Soporte técnico** | Incidencias técnicas, errores del sistema, problemas de integración o rendimiento. Atendido por el equipo técnico de Cognizant. | 4 horas hábiles |
| **Nivel 3 — Soporte crítico** | Fallos que impiden la operación completa del sistema o afectan la disponibilidad del servicio. Atendido por el equipo técnico senior de Cognizant. | 1 hora (24/7 durante los primeros 3 meses post-lanzamiento) |

### 7.3 Mantenimiento y mejoras

- **Corrección de errores:** Las incidencias críticas y de alta severidad se atenderán dentro de los plazos definidos en el SLA de soporte con Cognizant.
- **Actualizaciones de reglas:** El administrador funcional puede actualizar reglas de clasificación y SLAs sin intervenir el código fuente, conforme a R-07.
- **Mejoras futuras:** Las solicitudes de cambio o nuevas funcionalidades fuera del alcance actual requerirán aprobación formal del patrocinador y gestión a través del proceso de control de cambios definido.
- **Actualizaciones regulatorias:** Si la normativa de SLAs o trazabilidad cambia, el sistema está diseñado para adaptarse mediante configuración, minimizando el impacto en el código.
- **Revisiones periódicas:** Se realizarán revisiones trimestrales de seguridad, rendimiento y cobertura de requisitos durante el primer año de operación.

---

> **Estándares de referencia:** HIPAA (Health Insurance Portability and Accountability Act) · LOPDP (Ecuador) · ISO/IEC 27001 · IEEE Std 830-1998 · ISO/IEC/IEEE 29148:2018 · BABOK v3 (IIBA, 2015)
