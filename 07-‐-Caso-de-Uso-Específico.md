# Caso de Uso Específico

## Descripción

En esta sección se presenta el detalle de uno de los casos de uso principales del sistema **STAQ - Sistema de Triaje Inteligente de A&G**.

El caso seleccionado corresponde al registro y clasificación inicial de un caso A&G, ya que representa una de las funcionalidades principales del sistema.

---

# CU-001 Registro y Clasificación de Caso A&G

## Información general

| Campo | Descripción |
|-------|-------------|
| Código | CU-001 |
| Nombre | Registro y clasificación de casos A&G |
| Actor principal | Analista de triaje |
| Objetivo | Registrar la información del caso recibido y realizar su clasificación inicial para enviarlo al área correspondiente. |
| Prioridad | Alta |

---

# Diagrama del caso de uso específico

Este diagrama representa el proceso que realiza el analista de triaje al registrar y clasificar un caso dentro del sistema.

## Imagen del diagrama

AQUÍ INSERTAR IMAGEN

---

# Actores involucrados

| Actor | Participación |
|------|---------------|
| Analista de triaje | Ingresa información, revisa datos y valida la clasificación del caso. |
| Sistema STAQ | Organiza información, apoya la clasificación y registra los cambios realizados. |
| Supervisor operativo | Puede consultar el avance y estado del caso registrado. |

---

# Precondiciones

Antes de ejecutar este caso de uso deben cumplirse las siguientes condiciones:

- El usuario debe estar registrado en el sistema.
- El usuario debe iniciar sesión correctamente.
- Debe existir información inicial del caso A&G.

---

# Flujo principal

1. El analista ingresa al sistema STAQ.

2. El analista selecciona la opción para registrar un nuevo caso.

3. El sistema muestra el formulario de ingreso de información.

4. El analista registra los datos del afiliado y la información relacionada con la apelación, queja o reclamación.

5. El sistema valida la información ingresada.

6. El sistema organiza la información del caso.

7. El sistema sugiere una clasificación inicial.

8. El analista revisa la clasificación propuesta.

9. El analista confirma o modifica la clasificación.

10. El sistema guarda el caso y registra la acción realizada.

11. El caso queda disponible para seguimiento o derivación.

---

# Flujos alternativos

## FA-01 Información incompleta

1. El sistema detecta que existen datos faltantes.
2. Se muestra una alerta al analista.
3. El analista completa la información necesaria.
4. El proceso continúa normalmente.

---

## FA-02 Caso posiblemente duplicado

1. El sistema identifica un caso similar registrado anteriormente.
2. Se muestra una alerta de posible duplicidad.
3. El analista revisa la información.
4. Se decide continuar o relacionar los casos.

---

# Excepciones

| Código | Situación | Respuesta del sistema |
|--------|-----------|-----------------------|
| EX-01 | Error al guardar información | El sistema informa el problema y solicita intentar nuevamente. |
| EX-02 | Usuario sin permisos | El sistema bloquea la acción solicitada. |

---

# Requisitos relacionados

| Requisito | Descripción |
|----------|-------------|
| RF-001 | Registro de casos A&G |
| RF-002 | Clasificación inicial de casos |
| RF-003 | Detección de duplicados |
| RF-004 | Seguimiento de estado |
| RF-005 | Historial y trazabilidad |

---

# Resultado esperado

Al finalizar correctamente el proceso, el caso queda registrado, clasificado y disponible para continuar con la gestión correspondiente.

Además, todas las acciones quedan almacenadas para permitir seguimiento y auditoría.