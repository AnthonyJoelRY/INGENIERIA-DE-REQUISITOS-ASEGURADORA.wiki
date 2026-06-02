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
  <img src="https://github.com/user-attachments/assets/9d427124-fa34-4bca-8ae6-836b40d35ece" alt="Diagrama Casos de Uso" width="850">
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
  <img width="948" height="613" alt="image" src="https://github.com/user-attachments/assets/c021c1d3-2024-45be-9d94-c749e5de4705" />
</p>

---

### CU-002 — Consultar y buscar casos

<p align="center">
   <img width="950" height="639" alt="image" src="https://github.com/user-attachments/assets/b5bbb112-0989-4ce9-89cf-6de29009ee49" />
</p>

---

### CU-003 — Editar y actualizar caso

<p align="center">
   <img width="1058" height="690" alt="image" src="https://github.com/user-attachments/assets/ec0c3bf9-8567-4a9e-8e40-69ebdf5f154d" />
</p>

---

### CU-004 — Derivar caso al área correspondiente

<p align="center">
   <img width="1060" height="739" alt="image" src="https://github.com/user-attachments/assets/2e8e793d-623e-49d1-8ede-71af98bd3a15" />
</p>

---

## Clasificación y triaje

### CU-005 — Clasificar caso automáticamente

<p align="center">
   <img width="1032" height="741" alt="image" src="https://github.com/user-attachments/assets/79fe7de7-385e-499b-9f96-1b51434c2444" />
</p>

---

### CU-006 — Validar / corregir clasificación

<p align="center">
  <img width="1034" height="651" alt="image" src="https://github.com/user-attachments/assets/a47e33b0-c4de-4f75-b4ee-bf07b4a3ae34" />
</p>

---

### CU-007 — Detectar casos duplicados o relacionados

<p align="center">
  <img width="1069" height="658" alt="image" src="https://github.com/user-attachments/assets/1b476efc-f7bf-4a49-8a01-4c3421255e8a" />
</p>

---

### CU-008 — Registrar justificación de triaje

<p align="center">
  <img width="1070" height="654" alt="image" src="https://github.com/user-attachments/assets/0da851f1-a87d-4dc8-a5e3-c6b7c4a12c1d" />
</p>

---

## Seguimiento operativo

### CU-009 — Visualizar estado y tablero operativo

<p align="center">
  <img width="1090" height="660" alt="image" src="https://github.com/user-attachments/assets/d07b3abb-d722-4622-9272-10b324b82551" />
</p>

---

### CU-010 — Gestionar alertas de SLA y criticidad

<p align="center">
  <img width="1085" height="600" alt="image" src="https://github.com/user-attachments/assets/11fc9d02-dfa4-46a9-ad00-91a5cdf2f485" />
</p>

---

### CU-011 — Reasignar caso

<p align="center">
  <img width="1081" height="652" alt="image" src="https://github.com/user-attachments/assets/301d04c9-72ff-4885-b98f-0afa8027071c" />
</p>

---

### CU-012 — Gestionar caso en espera (bloqueo)

<p align="center">
  <img width="1082" height="635" alt="image" src="https://github.com/user-attachments/assets/924af9ea-85ba-4d84-989f-3a49d23c038f" />
</p>

---

## Auditoría y trazabilidad

### CU-013 — Consultar historial de cambios

<p align="center">
  <img width="1107" height="617" alt="image" src="https://github.com/user-attachments/assets/a5f08d20-e99c-43a7-8978-d25376c69fb2" />
</p>

---

### CU-014 — Exportar trazas de auditoría

<p align="center">
  <img width="1112" height="625" alt="image" src="https://github.com/user-attachments/assets/fce405aa-69e3-45f2-bb2b-99af93c4b3d3" />
</p>

---

## Configuración y seguridad

### CU-015 — Administrar usuarios y roles (RBAC)

<p align="center">
  <img width="1057" height="617" alt="image" src="https://github.com/user-attachments/assets/e533a2da-a92e-46e9-84a9-fec58835847a" />
</p>

---

### CU-016 — Configurar reglas de negocio y SLAs

<p align="center">
  <img width="1067" height="661" alt="image" src="https://github.com/user-attachments/assets/673d64f6-9897-4df2-b261-772f30db2306" />
</p>

---

### CU-017 — Autenticar usuario (Login / SSO)

<p align="center">
  <img width="1115" height="590" alt="image" src="https://github.com/user-attachments/assets/45556d69-1cec-47b6-924d-240dc9382fbb" />
</p>

---

## Integración con sistemas externos

### CU-018 — Consolidar datos desde sistemas externos

<p align="center">
  <img width="1115" height="680" alt="image" src="https://github.com/user-attachments/assets/3d9a74cc-59d5-40ee-842e-243460d90197" />
</p>

---

### CU-019 — Visualizar adjuntos clínicos

<p align="center">
  <img width="1161" height="534" alt="image" src="https://github.com/user-attachments/assets/16dd40b0-2baf-4815-823a-26a1bbab755f" />
</p>