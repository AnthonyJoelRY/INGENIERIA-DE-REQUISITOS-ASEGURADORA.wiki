# Layout conceptual de pantallas críticas
## STAQ — Sistema de Triaje Inteligente de Apelaciones, Quejas y Reclamaciones (A&G) — HealthFirst Assurance Group

---

## P-01. Pantalla de inicio de sesión (SSO)

| Campo | Detalle |
|---|---|
| Historia relacionada | US-018 — Autenticación de usuario (Login / SSO) |
| Objetivo | Verificar la identidad del usuario mediante inicio de sesión único (SSO) integrado con LDAP/AD antes de conceder acceso al sistema |

**Elementos de encabezado**

| Elemento | Detalle |
|---|---|
| Logo | Logo de HealthFirst Assurance Group |
| Nombre del sistema | "STAQ — Triaje de Apelaciones, Quejas y Reclamaciones" |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | STAQ — Acceso al sistema | Título |
| 2 | Correo institucional | Campo de texto |
| 3 | Contraseña | Campo de contraseña |
| 4 | Iniciar sesión con SSO | Botón |
| 5 | ¿Olvidaste tu contraseña? (gestionado por el directorio corporativo) | Texto informativo |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Correo institucional | Email | Sí | Formato válido, dominio corporativo |
| Contraseña | Password | Sí | No vacío |

**Botones**

| Botón | Acción |
|---|---|
| Iniciar sesión con SSO | Valida credenciales contra LDAP/AD y redirige al panel según el rol |

**Mensajes de validación**

| Caso | Mensaje sugerido |
|---|---|
| Credenciales incorrectas | Correo o contraseña incorrectos |
| Bloqueo por intentos fallidos | Has superado el número de intentos permitidos. Cuenta bloqueada temporalmente |
| Sesión expirada | Tu sesión ha expirado por inactividad. Inicia sesión nuevamente |
| Cuenta inactiva | Tu cuenta no está habilitada. Contacta al Administrador |

---

## P-02. Pantalla de cuenta bloqueada

| Campo | Detalle |
|---|---|
| Historia relacionada | US-018 — Autenticación de usuario (Login / SSO) |
| Objetivo | Informar al usuario que su cuenta fue bloqueada e indicar la vía de desbloqueo |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Cuenta bloqueada | Título |
| 2 | Tu cuenta fue bloqueada tras 5 intentos fallidos consecutivos | Texto informativo |
| 3 | Desbloqueo automático en: 22 minutos | Texto dinámico (cuenta regresiva) |
| 4 | O solicita desbloqueo inmediato al Administrador si se trata de una sospecha de acceso no autorizado | Texto secundario |
| 5 | Volver al inicio de sesión | Botón |
| 6 | Solicitar desbloqueo al Administrador | Botón |

**Elementos necesarios**

| Elemento | Tipo | Función |
|---|---|---|
| Tiempo restante de bloqueo | Texto informativo | Mostrar cuenta regresiva de 30 minutos |
| Solicitar desbloqueo | Botón | Envía notificación al Administrador |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Bloqueo por intentos fallidos | Desbloqueo automático tras 30 minutos |
| Bloqueo por sospecha de acceso no autorizado | Este bloqueo requiere intervención del Administrador |
| Solicitud enviada | Se notificó al Administrador. Recibirás un correo cuando tu cuenta sea desbloqueada |

---

## P-03. Panel principal del Analista de Triaje

| Campo | Detalle |
|---|---|
| Historia relacionada | Flujo general |
| Objetivo | Mostrar accesos directos a las funciones principales del Analista de Triaje |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Hola, [Nombre del Analista de Triaje] | Saludo |
| 2 | ¿Qué deseas hacer hoy? | Texto |
| 3 | Registrar caso A&G | Botón |
| 4 | Consultar casos | Botón |
| 5 | Casos en espera | Botón |
| 6 | Cerrar sesión | Botón |

**Tarjetas principales**

| Tarjeta | Información | Acción |
|---|---|---|
| Registrar caso | Iniciar el registro de un nuevo caso A&G | Registrar caso |
| Mis casos | Casos asignados al analista con estado actual | Consultar casos |
| Casos en espera | Casos con dependencia externa pendiente | Ver casos en espera |
| Alertas de duplicidad | Casos marcados como posible duplicado o relacionado | Revisar alertas |

**Botones**

| Botón | Acción |
|---|---|
| Registrar caso A&G | Abre el formulario de registro |
| Consultar casos | Abre el listado y buscador de casos |
| Cerrar sesión | Finaliza sesión |

---

## P-04. Pantalla de registro de caso A&G

| Campo | Detalle |
|---|---|
| Historia relacionada | US-001 — Registro de caso A&G |
| Objetivo | Permitir que el Analista de Triaje registre un nuevo caso consolidando automáticamente los datos disponibles de sistemas externos |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Registrar caso A&G | Título |
| 2 | Canal de origen * (Correo / Portal web / Telefónico) | Select |
| 3 | Tipo de caso * (Apelación / Queja / Reclamación) | Radio button |
| 4 | Identificación del afiliado o proveedor * | Campo de texto |
| 5 | Descripción inicial del caso * (contador: 0 / mínimo 30) | Textarea |
| 6 | Póliza: [consultando Core Pólizas...] | Bloque informativo (consolidación automática) |
| 7 | Historial clínico: [consultando EHR...] | Bloque informativo (consolidación automática) |
| 8 | Cancelar | Botón |
| 9 | Registrar caso | Botón |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Canal de origen | Select | Sí | Correo, portal web o telefónico |
| Tipo de caso | Radio button | Sí | Apelación, Queja o Reclamación |
| Identificación del afiliado o proveedor | Texto | Sí | Debe existir en Core Pólizas |
| Descripción inicial | Textarea | Sí | Mínimo 30 caracteres |

**Botones**

| Botón | Estado | Acción |
|---|---|---|
| Registrar caso | Deshabilitado si hay campos inválidos | Crea el caso y dispara la clasificación automática |
| Cancelar | Activo | Descarta el registro en curso |

**Mensajes de validación**

| Caso | Mensaje sugerido |
|---|---|
| Campo vacío | Este campo es obligatorio |
| Descripción muy corta | La descripción debe tener al menos 30 caracteres |
| Afiliado no encontrado | No se encontró información de este afiliado o proveedor en Core Pólizas |
| Timeout de integración | No se pudo consolidar toda la información a tiempo. El caso continúa con datos parciales |

**Mensaje de éxito**

| Caso | Mensaje |
|---|---|
| Registro exitoso | Caso registrado correctamente. Se generó el código CASO-000123 y se inició la clasificación automática |

---

## P-05. Pantalla de consulta y búsqueda de casos

| Campo | Detalle |
|---|---|
| Historia relacionada | US-002 — Consulta y búsqueda de casos |
| Objetivo | Permitir que el Analista de Triaje localice y filtre los casos A&G según sus permisos |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Consulta de casos | Título |
| 2 | Buscar por código o afiliado | Campo de texto + botón Buscar |
| 3 | Estado (Todos ▼) | Filtro select |
| 4 | Canal (Todos ▼) | Filtro select |
| 5 | Fecha de registro (Todos ▼) | Filtro select |
| 6 | Limpiar filtros | Botón |
| 7 | Resultados encontrados: 34 | Contador |
| 8 | Tabla de resultados (Código, Afiliado, Tipo, Estado, Acción) | Tabla |

**Inputs y filtros**

| Campo | Tipo | Función |
|---|---|---|
| Buscador | Texto | Buscar por código de caso o identificación del afiliado |
| Filtro estado | Select | Filtrar por estado del caso |
| Filtro canal | Select | Filtrar por canal de origen |
| Filtro fecha | Select | Filtrar por rango de fecha de registro |

**Tabla de resultados**

| Elemento | Descripción |
|---|---|
| Código | Identificador único del caso |
| Afiliado | Nombre del afiliado o proveedor asociado |
| Tipo | Apelación, Queja o Reclamación |
| Estado | Estado actual del caso |
| Botón Ver | Abre el detalle del caso |

**Botones**

| Botón | Acción |
|---|---|
| Buscar | Aplica la búsqueda |
| Limpiar filtros | Restaura el listado completo según permisos |
| Ver | Abre el detalle del caso |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Sin resultados | No se encontraron casos con los criterios aplicados |
| Acceso restringido | No tienes permisos para consultar este caso |

---

## P-06. Pantalla de detalle y edición de caso

| Campo | Detalle |
|---|---|
| Historia relacionada | US-003 — Edición y actualización de caso |
| Objetivo | Mostrar la información completa del caso y permitir su edición mientras se encuentre en estado editable |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Detalle del caso CASO-000123 | Título |
| 2 | Estado actual: Clasificado | Etiqueta |
| 3 | Afiliado / Tipo de caso / Canal de origen | Bloque informativo |
| 4 | Descripción inicial | Bloque informativo |
| 5 | Póliza / Historial clínico | Bloque informativo (datos consolidados) |
| 6 | Categoría / Prioridad / Confiabilidad | Bloque informativo (clasificación) |
| 7 | Editar caso | Botón |
| 8 | Ver historial de cambios | Botón |
| 9 | Volver al listado | Botón |

**Elementos necesarios**

| Elemento | Tipo | Función |
|---|---|---|
| Estado actual | Etiqueta | Mostrar el estado vigente del caso |
| Datos consolidados | Bloque informativo | Mostrar información de Core Pólizas y EHR |
| Clasificación | Bloque informativo | Mostrar categoría, prioridad y confiabilidad |

**Botones**

| Botón | Condición | Acción |
|---|---|---|
| Editar caso | Solo si el caso está en estado editable | Habilita los campos modificables |
| Ver historial de cambios | Siempre | Abre la línea de tiempo de auditoría |
| Volver al listado | Siempre | Regresa a la consulta de casos |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Caso no editable | Este caso no se encuentra en un estado que permita edición |
| Cambios guardados | Los cambios fueron guardados y registrados en el historial |

---

## P-07. Pantalla de resultado de clasificación automática

| Campo | Detalle |
|---|---|
| Historia relacionada | US-004 — Clasificación automática del caso |
| Objetivo | Mostrar la categoría, prioridad y nivel de confiabilidad que el motor de clasificación asignó automáticamente al caso |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Clasificación automática — CASO-000123 | Título |
| 2 | Categoría sugerida | Texto |
| 3 | Subcategoría sugerida | Texto |
| 4 | Prioridad sugerida | Texto |
| 5 | Nivel de confiabilidad: 0.88 | Indicador (barra/semáforo) |
| 6 | Estado de revisión (confiabilidad suficiente / revisión manual obligatoria) | Etiqueta |
| 7 | Ver detalle del caso | Botón |
| 8 | Ir a validar / corregir clasificación | Botón |

**Elementos necesarios**

| Elemento | Tipo | Función |
|---|---|---|
| Categoría / subcategoría / prioridad | Texto | Resultado de la clasificación automática |
| Indicador de confiabilidad | Barra o semáforo | Visualizar el nivel de confianza del modelo |
| Etiqueta de revisión manual | Etiqueta | Indicar si el caso requiere revisión obligatoria |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Confiabilidad baja (< 0.75) | Este caso requiere revisión manual obligatoria antes de continuar |
| Confiabilidad suficiente (≥ 0.75) | Clasificación aplicada automáticamente. Puede corregirse si es necesario |

---

## P-08. Pantalla de validación o corrección de clasificación

| Campo | Detalle |
|---|---|
| Historia relacionada | US-005 — Validación o corrección de la clasificación |
| Objetivo | Permitir que el Analista de Triaje confirme o corrija la clasificación automática, registrando justificación cuando corrija |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Validar clasificación — CASO-000123 | Título |
| 2 | Categoría / Prioridad sugeridas por el sistema | Bloque informativo |
| 3 | Categoría * | Select |
| 4 | Prioridad * | Select |
| 5 | Confirmo la clasificación sugerida / Corrijo la clasificación | Radio button |
| 6 | Justificación (obligatoria si corriges) * | Textarea |
| 7 | Cancelar | Botón |
| 8 | Guardar clasificación | Botón |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Categoría | Select | Sí | Debe seleccionarse una categoría válida |
| Prioridad | Select | Sí | Debe seleccionarse una prioridad válida |
| Justificación | Textarea | Sí, si se corrige | No vacío, mínimo de caracteres |

**Botones**

| Botón | Acción |
|---|---|
| Guardar clasificación | Valida y guarda la confirmación o corrección |
| Cancelar | Descarta los cambios en curso |

**Mensajes de validación**

| Caso | Mensaje sugerido |
|---|---|
| Corrección sin justificación | Debes registrar una justificación para corregir la clasificación |
| Clasificación confirmada | Clasificación confirmada sin cambios |
| Clasificación corregida | Clasificación corregida y justificación registrada |

---

## P-09. Pantalla de registro de justificación de triaje

| Campo | Detalle |
|---|---|
| Historia relacionada | US-006 — Registro de justificación de triaje |
| Objetivo | Registrar de forma auditable el fundamento de una decisión de triaje sobre el caso |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Registrar justificación de triaje — CASO-000123 | Título |
| 2 | Decisión a justificar (ej. Corrección de clasificación) | Bloque informativo |
| 3 | Justificación * (contador: 0 / mínimo 20) | Textarea |
| 4 | Cancelar | Botón |
| 5 | Registrar justificación | Botón |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Justificación | Textarea | Sí | Mínimo 20 caracteres, no vacío |

**Botones**

| Botón | Acción |
|---|---|
| Registrar justificación | Guarda la justificación de forma inmutable |
| Cancelar | Regresa sin registrar |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Campo vacío | Debes registrar una justificación para continuar |
| Justificación registrada | La justificación fue registrada en la trazabilidad del caso |

---

## P-10. Pantalla de alerta de casos duplicados o relacionados

| Campo | Detalle |
|---|---|
| Historia relacionada | US-007 — Detección de casos duplicados o relacionados |
| Objetivo | Alertar al Analista de Triaje sobre posibles casos duplicados o relacionados con el caso recién registrado |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Posibles coincidencias detectadas — CASO-000123 | Título |
| 2 | Tabla de coincidencias (Código, Similitud, Clasificación, Acción) | Tabla |
| 3 | Continuar con el caso actual | Botón |
| 4 | Marcar como duplicado del seleccionado | Botón |

**Modal de confirmación crítico (obligatorio antes de cerrar por duplicidad)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | ⚠ Confirmar cierre por duplicidad | Título del modal |
| 2 | Esta acción cerrará de forma inmutable el caso CASO-000123 y lo vinculará como duplicado de CASO-000098 | Texto de advertencia |
| 3 | El cierre no podrá deshacerse. El historial de auditoría registrará esta decisión de forma permanente | Texto de advertencia |
| 4 | Cancelar | Botón |
| 5 | Sí, cerrar caso como duplicado | Botón |

| Elemento del modal | Función |
|---|---|
| Texto de advertencia | Explicitar que la acción es irreversible sobre el caso actual |
| Botón Cancelar | Cierra el modal sin ejecutar ningún cambio |
| Botón Sí, cerrar caso como duplicado | Única acción que confirma el cierre y dispara el registro en auditoría |

**Elementos necesarios**

| Elemento | Tipo | Función |
|---|---|---|
| Porcentaje de similitud | Texto / barra | Mostrar el grado de coincidencia calculado |
| Etiqueta de clasificación | Etiqueta | Distinguir duplicado (≥90%) de relacionado (60%-89%) |
| Acción por coincidencia | Botones | Ver, vincular o cerrar por duplicidad |
| Modal de confirmación crítico | Diálogo modal | Bloquear el cierre accidental de un caso por duplicidad |

**Botones**

| Botón | Acción |
|---|---|
| Marcar como duplicado del seleccionado | Abre el modal de confirmación crítico antes de cualquier cambio |
| Sí, cerrar caso como duplicado (dentro del modal) | Cierra el caso actual por duplicidad de forma inmutable y lo vincula al original |
| Vincular como relacionado | Mantiene ambos casos activos y los vincula |
| Continuar con el caso actual | Descarta las coincidencias sugeridas y continúa el flujo normal |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Confirmación requerida | Esta acción es irreversible. Confirma que deseas cerrar el caso actual como duplicado |
| Caso cerrado por duplicidad | El caso fue cerrado de forma inmutable y vinculado como duplicado de CASO-000098 |
| Sin coincidencias | No se detectaron casos duplicados o relacionados |

---

## P-11. Pantalla de derivación de caso

| Campo | Detalle |
|---|---|
| Historia relacionada | US-008 — Derivación de caso al área correspondiente |
| Objetivo | Permitir que el Analista de Triaje derive un caso clasificado al área o especialista responsable |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Derivar caso — CASO-000123 | Título |
| 2 | Categoría / Prioridad (clasificación confirmada) | Bloque informativo |
| 3 | Área o especialista sugerido | Select |
| 4 | Cancelar | Botón |
| 5 | Confirmar derivación | Botón |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Área o especialista | Select | Sí | Debe existir clasificación confirmada previamente |

**Botones**

| Botón | Acción |
|---|---|
| Confirmar derivación | Asigna el caso al área o especialista seleccionado |
| Cancelar | Descarta la derivación en curso |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Sin clasificación confirmada | Debes confirmar la clasificación antes de derivar el caso |
| Derivación confirmada | El caso fue derivado correctamente a Especialista de Cobertura Clínica |

---

## P-12. Pantalla de reasignación de caso

| Campo | Detalle |
|---|---|
| Historia relacionada | US-009 — Reasignación de caso |
| Objetivo | Permitir que el Supervisor Operativo cambie el responsable asignado a un caso activo |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Reasignar caso — CASO-000123 | Título |
| 2 | Responsable actual: Ana Torres (Analista de Triaje) | Texto informativo |
| 3 | Nuevo responsable * | Select |
| 4 | Motivo de reasignación * | Textarea |
| 5 | Cancelar | Botón |
| 6 | Confirmar reasignación | Botón |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Nuevo responsable | Select | Sí | Debe ser un Analista de Triaje habilitado |
| Motivo de reasignación | Textarea | Obligatorio | No vacío; todo cambio de responsable en un caso de salud debe quedar justificado para la auditoría |

**Botones**

| Botón | Acción |
|---|---|
| Confirmar reasignación | Valida que el motivo esté completo y actualiza el responsable del caso |
| Cancelar | Descarta la reasignación en curso |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Analista no habilitado | El analista seleccionado no está habilitado para recibir casos |
| Motivo vacío | Debes registrar el motivo de la reasignación antes de confirmar |
| Reasignación confirmada | El caso fue reasignado a [nuevo responsable] y el motivo quedó registrado en la trazabilidad |
| Caso no activo | No se pueden reasignar casos cerrados o inactivos |

---

## P-13. Pantalla de visualización del estado de los casos

| Campo | Detalle |
|---|---|
| Historia relacionada | US-010 — Visualización del estado de los casos |
| Objetivo | Mostrar al Supervisor Operativo el estado actual de los casos A&G en tiempo real |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Estado de casos | Título |
| 2 | Equipo / Estado / Prioridad | Filtros select |
| 3 | Tabla de casos (Código, Analista, Estado, Prioridad, SLA) | Tabla |
| 4 | Última actualización: hace 3 segundos | Texto dinámico |

**Tabla necesaria**

| Columna | Descripción |
|---|---|
| Código | Identificador del caso |
| Analista | Responsable actual |
| Estado | Estado vigente del caso |
| Prioridad | Prioridad asignada |
| SLA | Cuenta regresiva dinámica en formato Horas:Minutos (ej. "⚠ 1h 45m") cuando el caso está próximo a vencer; "✓ En tiempo" cuando no hay riesgo de incumplimiento. Se recalcula en tiempo real, no es un ícono estático |

**Notas de diseño / UX**

| Aspecto | Detalle |
|---|---|
| Columna SLA | Nunca debe mostrarse solo como un ícono de advertencia sin valor numérico: el supervisor necesita el tiempo restante exacto (horas y minutos) para priorizar entre varios casos en riesgo con precisión matemática, no solo visual |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Sin casos activos | No hay casos activos para los filtros seleccionados |
| Actualización fallida | No se pudo actualizar la vista. Reintentando... |

---

## P-14. Pantalla de tablero operativo

| Campo | Detalle |
|---|---|
| Historia relacionada | US-011 — Visualización del tablero operativo |
| Objetivo | Proveer al Supervisor Operativo un tablero consolidado con indicadores de volumen, tiempos de triaje y alertas de SLA |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Tablero operativo | Título |
| 2 | Periodo / Equipo | Filtros select |
| 3 | Casos registrados: 412 | Indicador KPI |
| 4 | Tiempo promedio de triaje: 3.2 h | Indicador KPI |
| 5 | Tasa de clasificación correcta: 91% | Indicador KPI |
| 6 | Duplicados detectados: 86% | Indicador KPI |
| 7 | Alertas de SLA activas: 7 | Texto + botón Ver alertas |
| 8 | Gráfico de volumen de casos por día | Gráfico |
| 9 | Gráfico de distribución por categoría | Gráfico |

**Elementos necesarios**

| Elemento | Tipo | Función |
|---|---|---|
| Indicadores clave (KPI) | Tarjetas numéricas | Mostrar métricas de OB-01 a OB-06 |
| Sección de alertas | Bloque destacado | Resumir alertas de SLA activas |
| Gráficos | Visualización | Mostrar tendencias de volumen y clasificación |

**Botones**

| Botón | Acción |
|---|---|
| Ver alertas | Redirige a la gestión de alertas de SLA |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Datos insuficientes | No hay datos suficientes para el periodo seleccionado |

---

## P-15. Pantalla de gestión de alertas de SLA

| Campo | Detalle |
|---|---|
| Historia relacionada | US-012 — Gestión de alertas de SLA |
| Objetivo | Permitir que el Supervisor Operativo revise y gestione las alertas de casos próximos a vencer su SLA |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Alertas de SLA | Título |
| 2 | Tabla de alertas (Código, Tipo de caso, Tiempo restante, Acción) | Tabla |
| 3 | Reasignar caso / Escalar a Director Médico / Marcar como en gestión | Radio button |
| 4 | Justificación (si corresponde) | Textarea |
| 5 | Cancelar | Botón |
| 6 | Confirmar acción | Botón |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Acción sobre la alerta | Radio button | Sí | Debe ser una acción permitida |
| Justificación | Textarea | Según acción seleccionada | — |

**Botones**

| Botón | Acción |
|---|---|
| Confirmar acción | Ejecuta la acción y actualiza la alerta |
| Cancelar | Descarta la gestión en curso |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Acción no permitida | Esta acción no está disponible para el estado actual de la alerta |
| Gestión registrada | La gestión de la alerta fue registrada en la trazabilidad del caso |

---

## P-16. Pantalla de gestión de caso en espera

| Campo | Detalle |
|---|---|
| Historia relacionada | US-013 — Gestión de caso en espera |
| Objetivo | Permitir que el Analista de Triaje coloque un caso en espera por dependencia externa y vigile su SLA |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Colocar caso en espera — CASO-000123 | Título |
| 2 | Motivo de espera * (Documentación pendiente / Respuesta de proveedor / Otro) | Select |
| 3 | Detalle del motivo | Textarea |
| 4 | Tiempo estimado de espera: 24 h (según tipo de caso) | Texto informativo |
| 5 | Cancelar | Botón |
| 6 | Confirmar espera | Botón |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Motivo de espera | Select | Sí | Debe seleccionarse un motivo válido |
| Detalle del motivo | Textarea | No | — |

**Botones**

| Botón | Acción |
|---|---|
| Confirmar espera | Coloca el caso en espera y activa la vigilancia del SLA |
| Cancelar | Descarta la acción en curso |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Caso en espera confirmado | El caso quedó en espera y su SLA está siendo vigilado |
| Tiempo de espera superado | El tiempo en espera superó el umbral definido. Se notificó al Supervisor Operativo |

---

## P-17. Pantalla de consulta de historial de cambios

| Campo | Detalle |
|---|---|
| Historia relacionada | US-014 — Consulta del historial de cambios |
| Objetivo | Permitir que el Equipo de Calidad consulte el historial cronológico e inmutable de las acciones sobre un caso |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Historial de cambios — CASO-000123 | Título |
| 2 | Tipo de evento / Rango de fechas | Filtros select |
| 3 | Tabla de eventos (Fecha/Hora, Usuario, Evento, IP de origen, Detalle) | Tabla |

**Tabla necesaria**

| Columna | Descripción |
|---|---|
| Fecha/Hora | Momento en que ocurrió el evento |
| Usuario | Usuario que ejecutó la acción |
| Evento | Tipo de acción realizada |
| IP de origen | Dirección IP de la sesión desde la que se ejecutó la acción; se muestra en la vista web para mantener consistencia con la columna de IP incluida en la exportación CSV descrita en US-015 |
| Detalle | Valor anterior y nuevo del campo modificado |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Sin eventos | Este caso aún no registra eventos en su historial |

---

## P-18. Pantalla de exportación de trazas de auditoría

| Campo | Detalle |
|---|---|
| Historia relacionada | US-015 — Exportación de trazas de auditoría |
| Objetivo | Permitir que el Equipo de Calidad genere y descargue el Audit Trail de los casos en formato PDF o CSV |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Exportar trazas de auditoría | Título |
| 2 | Rango de casos | Campo de texto / selección múltiple |
| 3 | Periodo (dd/mm/aaaa a dd/mm/aaaa) | Rango de fechas |
| 4 | PDF (con firma digital) / CSV (incluye IP de origen) | Radio button |
| 5 | Cancelar | Botón |
| 6 | Generar exportación | Botón |

**Detalle de la firma digital en el PDF (obligatorio, al pie del documento)**

| Elemento de la firma | Ubicación | Función |
|---|---|---|
| Etiqueta "Documento firmado digitalmente por STAQ" | Pie de la última página del PDF | Declarar explícitamente el carácter de documento firmado |
| Sello / hash de integridad (ej. SHA-256) | Debajo de la etiqueta de firma | Permitir verificar que el contenido no fue alterado |
| Fecha y hora de generación | Debajo del sello | Fijar el momento exacto de emisión del reporte |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Rango de casos | Texto o selección múltiple | Sí | Al menos un caso seleccionado |
| Periodo | Rango de fechas | Sí | Fecha inicial anterior a la final |
| Formato | Radio button | Sí | PDF o CSV |

**Botones**

| Botón | Acción |
|---|---|
| Generar exportación | Genera el archivo en el formato seleccionado, incluyendo la firma digital al pie si es PDF |
| Cancelar | Descarta la exportación en curso |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Exportación generada | El archivo fue generado correctamente y está disponible para descarga |
| Volumen alto de datos | La exportación puede tardar unos minutos debido al volumen de eventos |

---

## P-19. Pantalla de administración de usuarios y roles

| Campo | Detalle |
|---|---|
| Historia relacionada | US-016 — Administración de usuarios y roles |
| Objetivo | Permitir que el Administrador gestione el ciclo de vida de los usuarios y la asignación de roles |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Administración de usuarios | Título |
| 2 | Buscar usuario | Campo de texto + botón Buscar |
| 3 | Tabla de usuarios (Usuario, Rol, Estado, Acción) | Tabla |
| 4 | Crear nuevo usuario | Botón |

**Inputs necesarios**

| Campo | Tipo | Función |
|---|---|---|
| Buscador | Texto | Buscar usuario por nombre o correo |
| Filtro por rol | Select | Filtrar el listado por rol asignado |

**Tabla necesaria**

| Columna | Descripción |
|---|---|
| Usuario | Nombre del usuario |
| Rol | Rol asignado |
| Estado | Activo o inactivo |
| Acción | Editar o desactivar usuario |

**Botones**

| Botón | Acción |
|---|---|
| Crear nuevo usuario | Abre el formulario de alta de usuario |
| Editar | Modifica rol o estado del usuario |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Usuario desactivado | El acceso del usuario fue revocado inmediatamente |
| Rol actualizado | El rol del usuario fue actualizado sin requerir nuevo inicio de sesión |

---

## P-20. Pantalla de configuración de reglas de negocio y SLAs

| Campo | Detalle |
|---|---|
| Historia relacionada | US-017 — Configuración de reglas de negocio y SLAs |
| Objetivo | Permitir que el Administrador actualice las reglas de clasificación y los SLAs del sistema sin intervenir el código fuente |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Configuración de reglas y SLAs | Título |
| 2 | Regla interna / SLA regulatorio | Radio button (tipo de regla) |
| 3 | Regla seleccionada / Valor actual | Bloque informativo |
| 4 | Nuevo valor | Campo numérico o de texto |
| 5 | Estado de aprobación de Compliance: Pendiente (si es SLA regulatorio) | Etiqueta |
| 6 | Advertencia: este valor quedará en estado "Solo Lectura / Pendiente" y no se aplicará en producción hasta que Compliance ingrese su firma digital o aprobación formal | Texto de advertencia |
| 7 | Cancelar | Botón |
| 8 | Guardar cambio | Botón |

**Bloqueo de modificaciones de SLA regulatorio no aprobadas (obligatorio)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Historial de la regla: Umbral de SLA — Apelación clínica urgente | Título de bloque |
| 2 | Valor vigente en producción: 2 horas | Texto |
| 3 | Nuevo valor propuesto por Admin. Ana Ríos: 3 horas | Texto |
| 4 | Estado: 🔒 Solo Lectura / Pendiente de aprobación de Compliance | Etiqueta |
| 5 | Ver solicitud de aprobación | Botón |

| Estado del valor propuesto | Comportamiento del sistema |
|---|---|
| Solo Lectura / Pendiente | El nuevo valor queda visible pero bloqueado; el sistema sigue operando con el valor vigente en producción |
| Aprobado por Compliance (firma digital) | El nuevo valor se libera y sustituye al valor vigente en producción |
| Rechazado por Compliance | El nuevo valor se descarta y el campo vuelve a estado editable |

**Inputs necesarios**

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| Tipo de regla | Radio button | Sí | Interna o regulatoria |
| Nuevo valor | Numérico o texto | Sí | Según el tipo de parámetro |

**Botones**

| Botón | Acción |
|---|---|
| Guardar cambio | Si es regla interna, aplica el cambio de inmediato. Si es SLA regulatorio, lo guarda en estado "Solo Lectura / Pendiente" y bloquea su aplicación en producción |
| Cancelar | Descarta el cambio en curso |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Cambio aplicado (regla interna) | La regla fue actualizada sin interrupción del servicio |
| Requiere aprobación de Compliance | Este cambio de SLA regulatorio requiere la firma digital o aprobación formal de Compliance antes de aplicarse |
| Valor bloqueado en producción | El valor vigente en producción se mantiene sin cambios mientras la aprobación esté pendiente |
| Aprobación registrada | Compliance aprobó el cambio. El nuevo valor entró en vigor en producción |

---

## P-21. Pantalla de estado de integración con sistemas externos

| Campo | Detalle |
|---|---|
| Historia relacionada | US-019 — Consolidación de datos desde sistemas externos |
| Objetivo | Mostrar el estado de la consolidación automática de información desde Core Pólizas, EHR y correo para el caso consultado |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Estado de integración — CASO-000123 | Título |
| 2 | Tabla de fuentes (Fuente, Estado, Tiempo de respuesta, Nivel de confiabilidad) | Tabla |
| 3 | Reintentar consolidación | Botón |
| 4 | Continuar con datos disponibles | Botón |

**Tabla necesaria**

| Columna | Descripción |
|---|---|
| Fuente | Sistema externo consultado |
| Estado | Disponible o con fallo |
| Tiempo de respuesta | Tiempo que tardó la consulta |
| Nivel de confiabilidad | Confiabilidad del dato incorporado |

**Botones**

| Botón | Acción |
|---|---|
| Reintentar consolidación | Vuelve a consultar la fuente con fallo |
| Continuar con datos disponibles | Avanza el flujo con la información parcial obtenida |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Timeout de integración | La fuente no respondió dentro del tiempo definido. Se continúa con datos parciales |
| Consolidación completa | Toda la información fue consolidada correctamente |

---

## P-22. Pantalla de visor de adjuntos clínicos

| Campo | Detalle |
|---|---|
| Historia relacionada | US-020 — Visualización de adjuntos clínicos |
| Objetivo | Permitir que el Analista de Triaje o el Director Médico revisen los documentos clínicos adjuntos de un caso con control de acceso |

**Elementos de pantalla (orden visual)**

| # | Elemento | Tipo |
|---|---|---|
| 1 | Adjuntos clínicos — CASO-000123 | Título |
| 2 | Tabla de adjuntos (Documento, Formato, Fecha, Acción) | Tabla |
| 3 | Visor integrado | Componente de visualización |
| 4 | ◀ Anterior / Siguiente ▶ / Zoom + / Zoom - | Controles de navegación |
| 5 | Descargar (formato no soportado) | Botón |
| 6 | Volver al caso | Botón |

**Elementos necesarios**

| Elemento | Tipo | Función |
|---|---|---|
| Listado de adjuntos | Tabla | Mostrar documentos clínicos disponibles |
| Visor integrado | Componente de visualización | Mostrar PDF, JPEG, PNG o TIFF sin salir del sistema |
| Controles de navegación | Botones | Zoom y desplazamiento entre páginas o imágenes |

**Mensajes**

| Caso | Mensaje |
|---|---|
| Sin permisos | No tienes autorización para ver los adjuntos clínicos de este caso |
| Formato no soportado | Este formato no puede visualizarse en el visor integrado. Se ofrece descarga directa |
| Formato DICOM | El formato DICOM se considera para una fase 2 del sistema |

---

## Resumen de pantallas críticas del prototipo

| Código | Pantalla | Historias que cubre |
|---|---|---|
| P-01 | Inicio de sesión (SSO) | US-018 |
| P-02 | Cuenta bloqueada | US-018 |
| P-03 | Panel principal del Analista de Triaje | Flujo general |
| P-04 | Registro de caso A&G | US-001 |
| P-05 | Consulta y búsqueda de casos | US-002 |
| P-06 | Detalle y edición de caso | US-003 |
| P-07 | Resultado de clasificación automática | US-004 |
| P-08 | Validación o corrección de clasificación | US-005 |
| P-09 | Registro de justificación de triaje | US-006 |
| P-10 | Alerta de casos duplicados o relacionados | US-007 |
| P-11 | Derivación de caso | US-008 |
| P-12 | Reasignación de caso | US-009 |
| P-13 | Visualización del estado de los casos | US-010 |
| P-14 | Tablero operativo | US-011 |
| P-15 | Gestión de alertas de SLA | US-012 |
| P-16 | Gestión de caso en espera | US-013 |
| P-17 | Consulta de historial de cambios | US-014 |
| P-18 | Exportación de trazas de auditoría | US-015 |
| P-19 | Administración de usuarios y roles | US-016 |
| P-20 | Configuración de reglas de negocio y SLAs | US-017 |
| P-21 | Estado de integración con sistemas externos | US-019 |
| P-22 | Visor de adjuntos clínicos | US-020 |

---

## Elementos transversales obligatorios

**Navegación principal por rol**

| Rol | Ítems de navegación |
|---|---|
| Analista de Triaje | Inicio · Registrar caso · Consultar casos · Casos en espera · Cerrar sesión |
| Supervisor Operativo | Estado de casos · Tablero operativo · Alertas de SLA · Cerrar sesión |
| Equipo de Calidad | Historial de cambios · Exportar auditoría · Cerrar sesión |
| Administrador | Usuarios y roles · Reglas de negocio y SLAs · Cerrar sesión |

**Estados visuales del caso**

| Estado | Uso visual sugerido |
|---|---|
| Registrado | Etiqueta neutra |
| Clasificado | Etiqueta azul |
| Derivado | Etiqueta morada |
| En espera | Etiqueta amarilla |
| Reasignado | Etiqueta celeste |
| Cerrado | Etiqueta verde |
| Cerrado por duplicidad | Etiqueta gris |

**Estados visuales de alerta de SLA**

| Estado | Uso visual sugerido |
|---|---|
| Normal | Verde |
| Próxima a vencer | Amarillo |
| Vencida | Rojo |

---

## Reglas que deben reflejarse en el prototipo

| # | Regla |
|---|---|
| 1 | El botón "Registrar caso" debe estar deshabilitado si el formulario no es válido. |
| 2 | La descripción inicial del caso no debe aceptar menos de 30 caracteres. |
| 3 | El sistema debe marcar para revisión manual obligatoria toda clasificación con confiabilidad inferior a 0.75. |
| 4 | Toda corrección de clasificación debe exigir una justificación antes de guardarse. |
| 5 | Un caso con similitud igual o superior al 90% debe marcarse como duplicado; entre 60% y 89%, como relacionado. |
| 6 | Cerrar un caso como duplicado es una acción inmutable y debe exigir un modal de confirmación explícito antes de ejecutarse. |
| 7 | Un caso no puede derivarse sin una clasificación confirmada previamente. |
| 8 | La reasignación solo debe permitir seleccionar analistas habilitados y casos activos, y el motivo de reasignación es obligatorio en todos los casos. |
| 9 | El tablero operativo y la vista de estado de casos deben mostrar el tiempo restante de SLA como cuenta regresiva dinámica en formato Horas:Minutos, no solo como ícono de advertencia. |
| 10 | Las alertas de SLA deben gestionarse sin modificar el estado del caso si la acción no puede completarse. |
| 11 | Un caso en espera debe vigilar su SLA según el umbral definido por tipo de caso. |
| 12 | El historial de cambios debe ser inmutable y mostrar usuario, fecha, IP de origen, valor anterior y nuevo. |
| 13 | La exportación de auditoría en PDF debe incluir la etiqueta de firma digital del sistema al pie del documento; en CSV, la IP de origen de la sesión. |
| 14 | El Analista de Triaje solo debe ver los casos permitidos según su perfil de acceso. |
| 15 | Los cambios en SLAs regulatorios deben quedar en estado "Solo Lectura / Pendiente" y no aplicarse en producción hasta que Compliance ingrese su firma digital o aprobación formal. |
| 16 | El acceso al sistema debe bloquearse automáticamente tras 5 intentos fallidos consecutivos, y la sesión debe cerrarse automáticamente tras 15 minutos de inactividad. |
| 17 | El visor de adjuntos clínicos debe aplicar control de acceso según el perfil del usuario. |
