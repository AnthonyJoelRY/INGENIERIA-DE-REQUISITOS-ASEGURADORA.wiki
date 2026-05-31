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
  <img width="514" height="388" alt="image" src="https://github.com/user-attachments/assets/2b6be7b8-de21-4a5d-9229-0cc6e0b8eca5" />
</p>

---

### CU-002 — Consultar y buscar casos

<p align="center">
  <img width="558" height="375" alt="image" src="https://github.com/user-attachments/assets/7118cef7-c0c2-4799-8339-5a4cb44bbaf6" />
</p>

---

### CU-003 — Editar y actualizar caso

<p align="center">
  <img width="546" height="358" alt="image" src="https://github.com/user-attachments/assets/158c44e5-fec4-4ee8-9407-ea883e285ffd" />
</p>

---

### CU-004 — Derivar caso al área correspondiente

<p align="center">
  <img width="598" height="435" alt="image" src="https://github.com/user-attachments/assets/7fcc638e-cc06-4f1c-b586-bcf48db3a364" />
</p>

---

## Clasificación y triaje

### CU-005 — Clasificar caso automáticamente

<p align="center">
  <img width="567" height="412" alt="image" src="https://github.com/user-attachments/assets/6dea9ae3-05eb-476d-a906-af088a5fb697" />
</p>

---

### CU-006 — Validar / corregir clasificación

<p align="center">
  <img width="592" height="433" alt="image" src="https://github.com/user-attachments/assets/e25c1d96-dc42-4002-b484-51d853558a74" />
</p>

---

### CU-007 — Detectar casos duplicados o relacionados

<p align="center">
  <img width="572" height="396" alt="image" src="https://github.com/user-attachments/assets/8c21f4bb-0735-424e-a76e-8fe1676da4e4" />
</p>

---

### CU-008 — Registrar justificación de triaje

<p align="center">
  <img width="554" height="294" alt="image" src="https://github.com/user-attachments/assets/7b6078e7-a644-425c-8f35-3e9716c53180" />
</p>

---

## Seguimiento operativo

### CU-009 — Visualizar estado y tablero operativo

<p align="center">
  <img width="940" height="578" alt="image" src="https://github.com/user-attachments/assets/b84369d1-3331-444d-986b-76d5f9f7ecfe" />
</p>

---

### CU-010 — Gestionar alertas de SLA y criticidad

<p align="center">
  <img width="539" height="332" alt="image" src="https://github.com/user-attachments/assets/e6411262-9f33-42c9-90cb-8e4ee7349633" />
</p>

---

### CU-011 — Reasignar caso

<p align="center">
  <img width="484" height="307" alt="image" src="https://github.com/user-attachments/assets/76245b37-1348-4931-a7ef-8e8514328d75" />
</p>

---

### CU-012 — Gestionar caso en espera (bloqueo)

<p align="center">
  <img width="530" height="345" alt="image" src="https://github.com/user-attachments/assets/5070297d-0867-4955-9ca1-4117a06118b8" />
</p>

---

## Auditoría y trazabilidad

### CU-013 — Consultar historial de cambios

<p align="center">
  <img width="470" height="314" alt="image" src="https://github.com/user-attachments/assets/b985ce06-73f1-4dc3-82ed-ac2be1b03a1b" />
</p>

---

### CU-014 — Exportar trazas de auditoría

<p align="center">
  <img width="544" height="376" alt="image" src="https://github.com/user-attachments/assets/7d7e0883-351f-4e4f-824f-a4e553f7ca14" />
</p>

---

## Configuración y seguridad

### CU-015 — Administrar usuarios y roles (RBAC)

<p align="center">
  <img width="484" height="347" alt="image" src="https://github.com/user-attachments/assets/43f63e3a-d650-425f-9d02-78d9e5c85e5c" />
</p>

---

### CU-016 — Configurar reglas de negocio y SLAs

<p align="center">
  <img width="469" height="320" alt="image" src="https://github.com/user-attachments/assets/a30aac47-a69b-4b04-82d2-90e941696389" />
</p>

---

### CU-017 — Autenticar usuario (Login / SSO)

<p align="center">
  <img width="480" height="318" alt="image" src="https://github.com/user-attachments/assets/806a834f-a6e4-4e48-8f89-343fae1f8d59" />
</p>

---

## Integración con sistemas externos

### CU-018 — Consolidar datos desde sistemas externos

<p align="center">
  <img width="536" height="369" alt="image" src="https://github.com/user-attachments/assets/28010019-cab0-44a1-a9ca-986ceafe641c" />
</p>

---

### CU-019 — Visualizar adjuntos clínicos

<p align="center">
  <img width="476" height="334" alt="image" src="https://github.com/user-attachments/assets/d0c20438-2f92-48df-8271-b72d951c3159" />
</p>