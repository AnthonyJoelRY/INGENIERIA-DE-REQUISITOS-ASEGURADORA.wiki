# Actores y Usuarios

## Descripción

Esta sección identifica las personas, áreas y usuarios que participan o se relacionan con el sistema **STAQ - Sistema de Triaje Inteligente de A&G**.

El objetivo es conocer quiénes utilizarán el sistema, qué necesidades tienen y cuál será su participación dentro del proyecto.

---

# Interesados del proyecto

Los interesados son las personas o áreas que tienen relación directa o indirecta con el desarrollo y funcionamiento del sistema.

| Código | Interesado | Rol | Interés principal | Influencia |
|--------|------------|-----|-------------------|------------|
| STK-01 | Dirección de Operaciones | Responsable principal del área A&G | Que el proceso sea más rápido, ordenado y tenga menos retrasos. | Alta |
| STK-02 | Equipo Legal y Compliance | Área encargada del cumplimiento de normas | Tener trazabilidad, control y evitar problemas regulatorios. | Alta |
| STK-03 | Analistas de triaje | Usuarios principales del sistema | Clasificar y revisar casos de manera más sencilla reduciendo trabajo manual. | Media |
| STK-04 | Equipo de desarrollo | Construcción y mantenimiento del sistema | Crear una solución que cumpla con las necesidades definidas. | Media |
| STK-05 | Equipo de calidad | Validación del sistema | Verificar que las funcionalidades trabajen correctamente. | Media |

---

# Clases de usuarios

Los usuarios del sistema se dividen según las actividades que realizan.

| Código | Usuario | Descripción | Frecuencia de uso |
|--------|---------|-------------|-------------------|
| USR-01 | Administrador | Gestiona usuarios, permisos y configuraciones generales del sistema. | Media |
| USR-02 | Analista de triaje | Registra, revisa y clasifica los casos recibidos. | Alta |
| USR-03 | Supervisor operativo | Consulta información, controla tiempos y revisa el avance de casos. | Alta |
| USR-04 | Usuario consultor | Revisa reportes e información sin modificar datos principales. | Media |

---

# Necesidades principales de los usuarios

Las necesidades representan los problemas que el sistema busca solucionar.

| Código | Usuario | Necesidad | Prioridad |
|--------|---------|-----------|-----------|
| NEC-01 | Analista de triaje | Contar con una pantalla donde pueda revisar y clasificar los casos recibidos de forma ordenada. | Alta |
| NEC-02 | Supervisor operativo | Consultar el estado de los casos para identificar retrasos y controlar tiempos. | Alta |
| NEC-03 | Equipo de compliance | Acceder al historial de cambios para revisiones y auditorías. | Alta |
| NEC-04 | Administrador | Controlar usuarios, accesos y configuraciones del sistema. | Media |

---

# Matriz RACI

La matriz RACI define la participación de cada rol dentro de las actividades principales del proyecto.

- **R = Responsable**
- **A = Aprueba**
- **C = Consultado**
- **I = Informado**

| Actividad | Cliente | Usuario clave | Analista | Arquitecto | QA | Patrocinador |
|----------|---------|---------------|----------|------------|----|--------------|
| Levantamiento de requisitos | C | R | A/R | C | C | I |
| Priorización de requisitos | C | C | R | C | C | A |
| Validación de requisitos | A | R | R | C | C | I |
| Aprobación de cambios | C | C | R | C | C | A |
| Aceptación del sistema | A/R | R | C | I | C | I |

---

# Resumen

La identificación de actores permite conocer las necesidades de cada usuario y asegurar que el sistema STAQ entregue una solución adecuada para las áreas involucradas.

Los usuarios principales son los analistas y supervisores, ya que interactúan directamente con la clasificación y seguimiento de casos A&G.