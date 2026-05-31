# Requisitos Funcionales e Historias de Usuario

## Descripción

En esta sección se presentan las funciones principales que debe cumplir el sistema **STAQ - Sistema de Triaje Inteligente de A&G**.

Los requisitos funcionales describen las acciones que el sistema debe permitir realizar a los usuarios para mejorar la recepción, clasificación y seguimiento de los casos.

---

# Requisitos funcionales

| Código | Nombre | Descripción | Usuario relacionado | Prioridad |
|--------|--------|-------------|---------------------|-----------|
| RF-001 | Registro de casos A&G | El sistema deberá permitir registrar apelaciones, quejas y reclamaciones recibidas por diferentes canales. | Analista de triaje | Alta |
| RF-002 | Clasificación inicial de casos | El sistema deberá ayudar a clasificar los casos según tipo, prioridad y categoría correspondiente. | Analista de triaje | Alta |
| RF-003 | Detección de duplicados | El sistema deberá identificar posibles casos repetidos o relacionados antes de continuar el proceso. | Analista de triaje | Alta |
| RF-004 | Seguimiento de estado | El sistema deberá permitir consultar el avance y estado actual de cada caso registrado. | Supervisor operativo | Alta |
| RF-005 | Historial y trazabilidad | El sistema deberá guardar las acciones realizadas sobre cada caso para futuras consultas. | Equipo de calidad | Alta |
| RF-006 | Gestión de usuarios | El sistema deberá permitir administrar usuarios, roles y permisos de acceso. | Administrador | Media |

---

# Detalle de requisito principal

## RF-001 - Registro de casos A&G

| Campo | Descripción |
|-------|-------------|
| Actor principal | Analista de triaje |
| Objetivo | Registrar correctamente los casos recibidos para iniciar su proceso de clasificación. |
| Entrada | Información del afiliado, descripción del caso y documentos relacionados. |
| Proceso | El sistema valida y almacena la información ingresada. |
| Salida | Caso registrado correctamente y disponible para revisión. |
| Prioridad | Alta |

---

# Historias de usuario

Las historias de usuario describen las necesidades desde el punto de vista de las personas que utilizarán el sistema.

---

## HU-001 Registro de casos

**Como** analista de triaje,  
**quiero** registrar casos de apelaciones, quejas y reclamaciones,  
**para** mantener la información organizada y continuar con su clasificación.

### Criterio de aceptación

- Dado un caso con información válida.
- Cuando el analista registre los datos.
- Entonces el sistema deberá guardar correctamente el caso.

Requisito asociado: **RF-001**

---

## HU-002 Seguimiento de casos

**Como** supervisor operativo,  
**quiero** consultar el estado actual de los casos,  
**para** controlar avances, retrasos y tiempos de atención.

### Criterio de aceptación

- Dado un caso existente.
- Cuando el supervisor realice una consulta.
- Entonces el sistema deberá mostrar la información actualizada.

Requisito asociado: **RF-004**

---

## HU-003 Historial del caso

**Como** equipo de calidad y cumplimiento,  
**quiero** revisar el historial de cambios realizados,  
**para** verificar las acciones ejecutadas durante el proceso.

### Criterio de aceptación

- Dado un caso registrado.
- Cuando se consulte el historial.
- Entonces el sistema deberá mostrar los cambios realizados, fechas y usuarios responsables.

Requisito asociado: **RF-005**

---

# Validación de requisitos

Para considerar correctamente definidos los requisitos se verifica que:

- El requisito describe una función del sistema.
- La acción puede ser comprobada mediante pruebas.
- Tiene un usuario relacionado.
- Posee un criterio de aceptación.
- Está asociado con una necesidad del negocio.

---

# Resumen

Los requisitos funcionales definidos permiten que STAQ cubra las actividades principales del proceso A&G, reduciendo tareas manuales y mejorando la organización, seguimiento y control de los casos.