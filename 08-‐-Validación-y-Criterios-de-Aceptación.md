# Validación y Criterios de Aceptación

## Descripción

Esta sección define los criterios utilizados para comprobar que el sistema **STAQ - Sistema de Triaje Inteligente de A&G** cumple correctamente con las necesidades establecidas en los requisitos.

La validación permite asegurar que las funcionalidades desarrolladas sean útiles para los usuarios y respondan al problema identificado dentro de la aseguradora.

---

# Criterios generales de aceptación

Para considerar exitoso el sistema se deben cumplir las siguientes condiciones:

- Los requisitos principales del sistema se encuentran implementados.
- Las funcionalidades fueron revisadas mediante pruebas.
- Los errores importantes encontrados fueron corregidos.
- Los usuarios principales validaron los procesos más importantes.
- La documentación necesaria fue entregada.
- El sistema cumple con los controles básicos de seguridad.
- Los usuarios pueden realizar sus actividades principales sin inconvenientes.

---

# Validación por requisito

| Código de requisito | Caso de prueba | Resultado esperado | Responsable |
|--------------------|---------------|-------------------|-------------|
| RF-001 | CP-001 Registro de caso | El sistema permite guardar correctamente un caso A&G. | Equipo de pruebas |
| RF-002 | CP-002 Clasificación inicial | El sistema permite asignar una categoría inicial al caso registrado. | Equipo de pruebas |
| RF-003 | CP-003 Detección de duplicados | El sistema identifica posibles casos repetidos o relacionados. | Equipo de pruebas |
| RF-004 | CP-004 Consulta de estado | El usuario puede visualizar el estado actualizado del caso. | Equipo de pruebas |
| RF-005 | CP-005 Revisión de historial | El sistema muestra las acciones realizadas sobre un caso. | Equipo de pruebas |

---

# Validación mediante historias de usuario

## HU-001 Registro de casos

### Criterio de aceptación

**Dado** que el analista tiene un caso válido,

**cuando** registre la información dentro del sistema,

**entonces** STAQ deberá almacenar correctamente el caso para continuar con el proceso.

---

## HU-002 Seguimiento de casos

### Criterio de aceptación

**Dado** que existe un caso registrado,

**cuando** el supervisor consulte la información,

**entonces** el sistema deberá mostrar el estado actual del caso.

---

## HU-003 Consulta de historial

### Criterio de aceptación

**Dado** que un usuario autorizado necesita revisar un caso,

**cuando** consulte el historial,

**entonces** el sistema deberá mostrar las acciones realizadas y los cambios registrados.

---

# Indicadores de éxito del proyecto

Los resultados esperados después de implementar STAQ son:

| Indicador | Resultado esperado |
|----------|-------------------|
| Tiempo de clasificación | Reducir el tiempo utilizado en la revisión inicial de casos. |
| Precisión | Mejorar la correcta clasificación de apelaciones, quejas y reclamaciones. |
| Duplicados | Disminuir registros repetidos dentro del proceso. |
| Trazabilidad | Registrar las acciones realizadas dentro del sistema. |
| Control operativo | Mejorar la supervisión y seguimiento de casos activos. |

---

# Control de cambios

Durante el desarrollo del sistema, cualquier cambio en los requisitos deberá ser:

1. Registrado.
2. Analizado por el equipo responsable.
3. Validado según su impacto.
4. Aprobado antes de su implementación.

Esto permite mantener el control del alcance y evitar modificaciones que afecten los objetivos principales del proyecto.

---

# Resumen

La validación permite confirmar que STAQ cumple con las funciones esperadas y que responde a las necesidades identificadas durante el análisis del problema.

Cada requisito debe poder comprobarse mediante pruebas, garantizando un sistema funcional, seguro y alineado con los objetivos de la aseguradora.