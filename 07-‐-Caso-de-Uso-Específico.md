# CU-001 — Registro y Clasificación de Caso A&G

**STAQ — Sistema de Triaje Inteligente de A&G**
HealthFirst Assurance Group / Cognizant · Dirección de Operaciones A&G

---

## Información general

| Campo | Descripción |
|-------|-------------|
| **Código** | CU-001 |
| **Nombre** | Registrar caso A&G |
| **Actor principal** | Analista de Triaje |
| **Actores secundarios** | Core Pólizas «sistema»; Sistema EHR «sistema»; Motor de clasificación «sistema» |
| **Objetivo** | Crear el registro inicial de un caso de Apelación, Queja o Reclamación, consolidando automáticamente información de sistemas externos y generando una clasificación preliminar, dejando el expediente disponible para revisión y triaje. |
| **Prioridad** | Alta |
| **Caso de uso incluido** | CU-018 Consolidar datos externos; CU-005 Clasificar automáticamente |
| **Caso de uso extendido** | CU-007 Detectar duplicados; Adjuntar documentos; Datos manuales |
| **Requisitos funcionales** | RF-001, RF-002, RF-003, RF-014 |
| **Objetivos de negocio** | OB-01, OB-02, OB-03 |

---

## Actores involucrados

| Actor | Tipo | Participación |
|-------|------|---------------|
| **Analista de Triaje** | Primario | Ingresa la información del caso, revisa los datos consolidados, valida o corrige la clasificación sugerida y confirma el registro. |
| **Core Pólizas «sistema»** | Secundario externo | Provee automáticamente datos del afiliado, vigencia de póliza, tipo de plan, coberturas y exclusiones contractuales. |
| **Sistema EHR «sistema»** | Secundario externo | Provee automáticamente historial médico, diagnósticos previos, órdenes y notas clínicas del afiliado. |
| **Motor de clasificación «sistema»** | Secundario interno | Evalúa las reglas de negocio y aplica NLP sobre el caso registrado para generar la clasificación automática con nivel de confiabilidad. |
| **Supervisor Operativo** | Secundario | Puede consultar el avance y estado del caso una vez registrado desde el tablero operativo (CU-009). |

---

## Precondiciones

Para ejecutar este caso de uso deben cumplirse las siguientes condiciones:

- El analista está autenticado en el sistema con rol operativo activo (CU-017).
- Los sistemas de Core Pólizas y EHR están disponibles para consulta o el sistema opera en modo de datos parciales.
- Existe información mínima del caso: canal de origen y descripción inicial de la situación.
- El analista tiene permisos de registro de casos asignados según su perfil RBAC.

---

## Flujo principal

| Paso | Actor | Acción |
|------|-------|--------|
| 1 | Analista de Triaje | Selecciona la opción "Registrar nuevo caso A&G" desde el panel principal. |
| 2 | Sistema STAQ | Presenta el formulario multicanal unificado con los campos obligatorios y opcionales definidos. |
| 3 | Analista de Triaje | Ingresa los datos del afiliado o proveedor, canal de origen y descripción inicial del caso. |
| 4 | Sistema STAQ | Ejecuta CU-018: consolida automáticamente información desde Core Pólizas (póliza, cobertura, afiliado) y Sistema EHR (historial médico, diagnósticos). |
| 5 | Sistema STAQ | Muestra la vista consolidada del caso con el nivel de confiabilidad de cada dato según su origen. |
| 6 | Analista de Triaje | Revisa la información consolidada y completa o corrige los campos necesarios. |
| 7 | Sistema STAQ | Valida la completitud de los campos obligatorios y la coherencia de los datos ingresados. |
| 8 | Analista de Triaje | Confirma el registro del caso. |
| 9 | Sistema STAQ | Genera automáticamente el código único del caso (ej. AYG-2026-0001) y ejecuta CU-005 para clasificación automática. |
| 10 | Sistema STAQ | Presenta al analista la categoría, subcategoría, prioridad y nivel de confiabilidad sugeridos por el motor de clasificación. |
| 11 | Analista de Triaje | Revisa la clasificación propuesta y la acepta o la corrige (CU-006). |
| 12 | Sistema STAQ | Guarda el caso en estado "Pendiente de derivación", registra todas las acciones en el Audit Trail y deja el expediente disponible para seguimiento y derivación. |

---

## Flujos alternativos

### FA-01 — Información incompleta al registrar

| Paso | Actor | Acción |
|------|-------|--------|
| 3a | Analista de Triaje | Registra el caso con información parcial (sin datos del afiliado completos o sin adjuntos). |
| 4a | Sistema STAQ | Permite avanzar con la información disponible, señalando visualmente los campos faltantes y su impacto en la confiabilidad de la clasificación. |
| 5a | Sistema STAQ | Marca el caso con estado "Información incompleta" y genera alerta para que el analista complete los datos cuando estén disponibles. |
| 6a | Analista de Triaje | Continúa el proceso; el caso queda registrado y disponible para ser completado posteriormente sin bloquear la operación. |

---

### FA-02 — Caso posiblemente duplicado

| Paso | Actor | Acción |
|------|-------|--------|
| 9a | Sistema STAQ | Antes de confirmar el registro, ejecuta CU-007 y detecta que existe un caso anterior con similitud semántica alta. |
| 10a | Sistema STAQ | Muestra alerta de posible duplicidad con el código y resumen del caso similar identificado. |
| 11a | Analista de Triaje | Revisa el caso similar presentado por el sistema. |
| 12a | Analista de Triaje | **Opción A:** Confirma que es un duplicado; el sistema vincula ambos casos y cierra el nuevo como "Duplicado". |
| 12b | Analista de Triaje | **Opción B:** Confirma que son casos relacionados pero distintos; el sistema los vincula como "Relacionados" y continúa el registro del nuevo caso. |
| 12c | Analista de Triaje | **Opción C:** Confirma que no existe relación; el sistema continúa el registro normalmente sin vincular casos. |

---

### FA-03 — Integración con sistemas externos no disponible

| Paso | Actor | Acción |
|------|-------|--------|
| 4b | Sistema STAQ | Detecta que Core Pólizas o EHR no responden dentro del tiempo de espera definido. |
| 5b | Sistema STAQ | Registra el error de integración, continúa con los datos disponibles y marca los campos no consolidados con nivel de confiabilidad "No disponible". |
| 6b | Analista de Triaje | Puede ingresar los datos manualmente mediante el flujo de "Datos manuales" (extensión). |
| 7b | Sistema STAQ | Programa un reintento automático de consolidación cuando los sistemas externos estén disponibles. |

---

### FA-04 — Adjuntar documentos adicionales

| Paso | Actor | Acción |
|------|-------|--------|
| 6c | Analista de Triaje | Decide adjuntar documentos de soporte al caso (informes médicos, resoluciones previas, formularios). |
| 7c | Sistema STAQ | Activa la extensión "Adjuntar documentos", valida el formato y tamaño de los archivos (PDF, JPG, PNG, TIFF). |
| 8c | Sistema STAQ | Vincula los adjuntos al expediente del caso y los hace disponibles para revisión posterior (CU-019). |

---

## Excepciones

| Código | Situación | Respuesta del sistema |
|--------|-----------|-----------------------|
| **EX-01** | Error al guardar el caso por fallo de base de datos. | El sistema informa el error, conserva la información ingresada como borrador temporal y solicita reintentar la operación. |
| **EX-02** | Usuario sin permisos de registro de casos. | El sistema bloquea la acción, muestra mensaje de acceso denegado y registra el intento en el Audit Trail. |
| **EX-03** | Error al generar el código único del caso. | El sistema cancela el registro, conserva el borrador y genera alerta técnica al administrador. No se crean registros parciales. |
| **EX-04** | Fallo del motor de clasificación durante el procesamiento. | El sistema registra el caso sin clasificación automática, lo marca como "Pendiente de clasificación manual" y alerta al supervisor. |
| **EX-05** | Ambos sistemas externos (Core Pólizas y EHR) no responden. | El sistema registra ambos fallos, el caso queda con datos mínimos del registro inicial y genera alerta operacional al supervisor. |

---

## Postcondiciones

Al finalizar correctamente el caso de uso, se garantiza que:

- El caso queda registrado en el sistema con un código único no repetido.
- La información del afiliado y póliza está consolidada desde Core Pólizas y EHR (o marcada como pendiente si los sistemas no respondieron).
- El caso tiene una clasificación preliminar asignada con nivel de confiabilidad calculado.
- El caso está en estado "Pendiente de derivación" y disponible para CU-004 (Derivar caso) o CU-006 (Validar/corregir clasificación).
- Todas las acciones realizadas durante el registro quedan registradas en el Audit Trail con usuario, fecha, hora y detalle.
- Si se detectaron posibles duplicados, el vínculo queda registrado en el expediente del caso.

---

## Resultado esperado

Al finalizar correctamente el proceso, el caso queda registrado con código único, información consolidada desde sistemas externos, clasificación preliminar y disponible para continuar con la gestión correspondiente. Todas las acciones quedan almacenadas de forma inmutable en el Audit Trail para seguimiento y auditoría regulatoria.

---

## Reglas de negocio aplicables

| Código | Regla |
|--------|-------|
| **RN-001** | El sistema debe reducir el tiempo de triaje inicial en al menos un 50% respecto al proceso actual. |
| **RN-004** | El sistema debe detectar automáticamente al menos el 85% de los casos duplicados o relacionados al momento del registro. |
| **RN-010** | El sistema debe soportar operación bajo alto volumen sin afectar los tiempos de respuesta del proceso de triaje. |
| **RN-011** | El sistema debe permitir la clasificación de casos con información incompleta, utilizando niveles de confiabilidad del dato. |

---

## Requisitos relacionados

| Código | Requisito | Relación |
|--------|-----------|----------|
| **RF-001** | Registro de casos A&G | Directo — flujo principal del caso de uso. |
| **RF-002** | Clasificación automática de casos | Directo — paso 9 y 10 del flujo principal. |
| **RF-003** | Detección de duplicados y relacionados | Directo — flujo alternativo FA-02. |
| **RF-005** | Historial y trazabilidad completa | Transversal — todas las acciones se registran en Audit Trail. |
| **RF-014** | Consolidar datos desde sistemas externos | Directo — paso 4 del flujo principal (CU-018). |
| **RNF-DES-001** | Tiempo de respuesta | El formulario y la consolidación deben responder en máx. 3 segundos. |
| **RNF-FIA-001** | Disponibilidad operativa | El módulo de registro debe estar disponible con 99.5% de uptime. |
| **RNF-SEG-001** | Autenticación obligatoria | El analista debe estar autenticado antes de iniciar el registro. |
| **RNF-SEG-002** | Control de acceso RBAC | Solo usuarios con rol operativo pueden registrar casos. |

---

## Criterios de aceptación

| Código | Criterio |
|--------|----------|
| **CA-01** | Dado un caso con información válida, cuando el analista confirme el registro, entonces el sistema debe asignar un código único no repetido al expediente. |
| **CA-02** | Dado un caso registrado, cuando el sistema ejecute la consolidación, entonces debe mostrar datos de Core Pólizas y EHR con su nivel de confiabilidad. |
| **CA-03** | Dado un caso con información parcial, cuando el analista lo confirme, entonces el sistema debe permitir el registro sin bloquear la operación, señalando los campos faltantes. |
| **CA-04** | Dado un caso nuevo con similitud semántica alta a uno existente, cuando el sistema lo detecte, entonces debe mostrar alerta de duplicidad con información del caso similar. |
| **CA-05** | Dado un caso registrado exitosamente, cuando se consulte el Audit Trail, entonces deben aparecer todas las acciones realizadas con usuario, fecha y hora. |
| **CA-06** | Dado un fallo de integración con sistemas externos, cuando el sistema lo detecte, entonces debe registrar el error, continuar con datos disponibles y no bloquear el registro. |

---

> **Trazabilidad:** NEC-01 (Vista unificada de casos) → OB-01 (Reducir tiempos de triaje) → RF-001, RF-002, RF-014 → CU-001 → CA-01 a CA-06
