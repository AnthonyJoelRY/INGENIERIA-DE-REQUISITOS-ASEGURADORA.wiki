<div align="center">

# Diagramas de Caso de Uso

</div>

---

## Actores del sistema

Los actores representan los usuarios y sistemas que interactúan con STAQ durante el proceso de gestión de casos A&G.

| Actor | Descripción |
|------|-------------|
| **Analista de triaje** | Usuario principal encargado de registrar, consultar, editar y derivar los casos recibidos. |
| **Supervisor operativo** | Usuario encargado de supervisar casos, revisar alertas, controlar tiempos y realizar seguimiento operativo. |
| **Equipo de calidad** | Encargado de revisar auditorías, historial de cambios y cumplimiento de los procesos establecidos. |
| **Administrador** | Responsable de gestionar usuarios, permisos, reglas y configuraciones generales del sistema. |
| **Director médico** | Usuario encargado de apoyar la revisión de información clínica cuando el caso lo requiere. |
| **Sistemas externos** | Sistemas conectados con STAQ para enviar o recibir información necesaria del proceso. |

---

## Diagrama general de casos de uso

Este diagrama muestra las principales funcionalidades disponibles dentro del sistema y la relación que tiene cada usuario con ellas.

Las funciones principales representadas son:

- Registrar, consultar y modificar casos A&G.
- Derivar casos al área correspondiente.
- Consolidar información recibida desde diferentes fuentes.
- Adjuntar documentación clínica.
- Realizar clasificación inicial del caso.
- Detectar posibles duplicados.
- Validar la clasificación realizada.
- Registrar justificación del triaje.
- Consultar tableros operativos.
- Generar alertas y seguimiento.
- Revisar historial de cambios.
- Exportar información de auditoría.
- Administrar usuarios, roles y reglas del sistema.

---

## Imagen del diagrama

<p align="center">
  <img width="816" height="1169" alt="Diagrama General" src="https://github.com/user-attachments/assets/69d831ee-7bed-434b-9794-475e97a920f9" />
</p>

---

## Descripción general del funcionamiento

El flujo principal inicia cuando un analista recibe un nuevo caso de apelación, queja o reclamación.

El analista registra la información dentro del sistema y STAQ permite organizar la información para realizar una clasificación inicial.

Después de la clasificación, el caso puede ser asignado al área correspondiente y supervisado hasta finalizar esta etapa del proceso.

---

## Relaciones principales

| Actor | Casos de uso relacionados |
|------|---------------------------|
| **Analista de triaje** | Registrar caso, consultar caso, editar información, derivar caso, validar clasificación y justificar triaje. |
| **Supervisor operativo** | Consultar tablero operativo, revisar alertas, reasignar casos y dar seguimiento. |
| **Equipo de calidad** | Revisar historial de cambios y exportar información para auditoría. |
| **Administrador** | Gestionar usuarios, roles, reglas de negocio y configuración del sistema. |
| **Director médico** | Revisar información clínica relacionada con los casos. |
| **Sistemas externos** | Enviar información para consolidación de datos y documentos asociados. |

---

## Diagramas específicos por caso de uso

Los siguientes diagramas muestran de manera individual los procesos principales que forman parte del funcionamiento de STAQ.

---

## Gestión de casos A&G

### CU-001 — Registrar caso A&G

<p align="center">
  <img width="677" height="358" alt="CU-001 — Registrar caso A G" src="https://github.com/user-attachments/assets/929e5149-1540-48b9-bdab-fc24ebf2d371" />
</p>

---

### CU-002 — Consultar y buscar casos

<p align="center">
   <img width="578" height="459" alt=" CU-002 — Consultar y buscar casos" src="https://github.com/user-attachments/assets/a55463d1-7209-47a7-b47a-3311a99fcf9e" />
</p>

---

### CU-003 — Editar y actualizar caso

<p align="center">
   <img width="672" height="490" alt="CU-003 — Editar y actualizar caso" src="https://github.com/user-attachments/assets/1153d5ee-291c-4cb6-b2f0-7ac239cf077b" />
</p>

---

### CU-004 — Derivar caso al área correspondiente

<p align="center">
   <img width="788" height="596" alt="CU-004 — Derivar caso al área correspondiente" src="https://github.com/user-attachments/assets/81290eec-0f6f-480a-ab60-e38fa9d81663" />
</p>

---

## Clasificación y triaje

### CU-005 — Clasificar caso automáticamente

<p align="center">
   <img width="807" height="596" alt="CU-005 — Clasificar caso automáticamente" src="https://github.com/user-attachments/assets/275e15af-1bfa-4b98-b754-874c11cc5c95" />
</p>

---

### CU-006 — Validar / corregir clasificación

<p align="center">
  <img width="930" height="592" alt="CU-006 — Validar _ corregir clasificación" src="https://github.com/user-attachments/assets/59d6a9b7-c1e5-4208-b977-695d44eeaa2e" />
</p>

---

### CU-007 — Detectar casos duplicados o relacionados

<p align="center">
  <img width="909" height="549" alt="CU-007 — Detectar casos duplicados o relacionados" src="https://github.com/user-attachments/assets/73fc104a-b502-4abd-b577-406bc926ce91" />
</p>

---

### CU-008 — Registrar justificación de triaje

<p align="center">
  <img width="709" height="513" alt="CU-008 — Registrar justificación de triaje" src="https://github.com/user-attachments/assets/bd91c387-5679-4148-a3b1-8a5a671ccb92" />
</p>

---

## Seguimiento operativo

### CU-009 — Visualizar estado y tablero operativo

<p align="center">
  <img width="859" height="487" alt="CU-009 — Visualizar estado y tablero operativo" src="https://github.com/user-attachments/assets/7e4dc7df-dfd9-49d8-9a9c-e939845931e0" />
</p>

---

### CU-010 — Gestionar alertas de SLA y criticidad

<p align="center">
  <img width="1017" height="580" alt="CU-010 — Gestionar alertas de SLA y criticidad " src="https://github.com/user-attachments/assets/4b85a050-73f6-4a06-865c-20f13b9a3934" />
</p>

---

### CU-011 — Reasignar caso

<p align="center">
  <img width="830" height="471" alt="CU-011 — Reasignar caso " src="https://github.com/user-attachments/assets/2cbaa619-2e39-4fba-b7c7-630b374a1450" />
</p>

---

### CU-012 — Gestionar caso en espera (bloqueo)

<p align="center">
  <img width="797" height="464" alt="CU-012 — Gestionar caso en espera" src="https://github.com/user-attachments/assets/ecbbd194-2cff-4d7a-aabf-03e1efa3399d" />
</p>

---

## Auditoría y trazabilidad

### CU-013 — Consultar historial de cambios

<p align="center">
  <img width="816" height="494" alt="CU-013 — Consultar historial de cambios " src="https://github.com/user-attachments/assets/f565181e-80ea-44c0-aeca-f2c22095e001" />
</p>

---

### CU-014 — Exportar trazas de auditoría

<p align="center">
  <img width="891" height="426" alt="CU-014 — Exportar trazas de auditoría " src="https://github.com/user-attachments/assets/cb9281ce-fb7b-4257-8cf8-81a2ab07c053" />
</p>

---

## Configuración y seguridad

### CU-015 — Administrar usuarios y roles (RBAC)

<p align="center">
  <img width="888" height="515" alt="CU-015 — Administrar usuarios y roles " src="https://github.com/user-attachments/assets/4fc4db93-7e95-423c-8329-ed6401c815d4" />
</p>

---

### CU-016 — Configurar reglas de negocio y SLAs

<p align="center">
  <img width="986" height="503" alt="CU-016 — Configurar reglas de negocio y SLAs " src="https://github.com/user-attachments/assets/9ca28603-efce-4b1d-9995-eda6678b1707" />
</p>

---

### CU-017 — Autenticar usuario (Login / SSO)

<p align="center">
  <img width="923" height="498" alt="CU-017 — Autenticar usuario (Login _ SSO) " src="https://github.com/user-attachments/assets/52de556d-ab6c-4d6d-8421-3fc6c18f9e9c" />
</p>

---

## Integración con sistemas externos

### CU-018 — Consolidar datos desde sistemas externos

<p align="center">
  <img width="839" height="569" alt="CU-018 — Consolidar datos desde sistemas externos " src="https://github.com/user-attachments/assets/ce302f43-53a0-41e3-9938-4213e8876e3c" />
</p>

---

### CU-019 — Visualizar adjuntos clínicos

<p align="center">
  <img width="950" height="460" alt="CU-019 — Visualizar adjuntos clínicos " src="https://github.com/user-attachments/assets/0315ceb1-f895-4bdc-a566-90e3fc0eb8f3" />
</p>