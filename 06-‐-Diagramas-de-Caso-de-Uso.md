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