# Diagramas de Caso de Uso

## Descripción

Los diagramas de caso de uso permiten representar la interacción entre los usuarios y el sistema **STAQ - Sistema de Triaje Inteligente de A&G**.

Mediante estos diagramas se identifican los actores principales, las funcionalidades disponibles y la relación entre los usuarios y el sistema.

---

# Actores del sistema

Los actores representan las personas que interactúan con STAQ.

| Actor | Descripción |
|------|-------------|
| Analista de triaje | Usuario encargado de registrar, revisar y clasificar los casos A&G. |
| Supervisor operativo | Usuario encargado de consultar estados, revisar avances y controlar tiempos del proceso. |
| Equipo de calidad | Usuario encargado de revisar trazabilidad, historial y cumplimiento. |
| Administrador | Usuario encargado de gestionar accesos y configuraciones del sistema. |

---

# Diagrama general de casos de uso

Este diagrama muestra las principales funcionalidades disponibles dentro del sistema y la relación que tiene cada usuario con ellas.


Las funciones principales representadas son:

- Iniciar sesión.
- Registrar casos A&G.
- Clasificar casos.
- Detectar posibles duplicados.
- Consultar estado de casos.
- Revisar historial de acciones.
- Administrar usuarios.

## Imagen del diagrama

<img width="3060" height="4163" alt="Diagrama Casos de Uso" src="https://github.com/user-attachments/assets/9d427124-fa34-4bca-8ae6-836b40d35ece" />

---

# Descripción general del funcionamiento

El flujo principal inicia cuando un analista recibe un nuevo caso de apelación, queja o reclamación.

El analista registra la información dentro del sistema y STAQ permite organizar la información para realizar una clasificación inicial.

Después de la clasificación, el caso puede ser asignado al área correspondiente y supervisado hasta finalizar esta etapa del proceso.

---

# Relaciones principales

| Actor | Casos de uso relacionados |
|------|---------------------------|
| Analista de triaje | Registrar caso, clasificar caso, revisar información y derivar caso. |
| Supervisor operativo | Consultar estado, revisar avance y controlar tiempos. |
| Equipo de calidad | Revisar historial y generar seguimiento. |
| Administrador | Gestionar usuarios y permisos. |

---

# Beneficio del diagrama

El diagrama permite comprender de manera visual cómo los usuarios interactúan con STAQ y qué responsabilidades tiene cada actor dentro del proceso.

Además, ayuda a validar que las funcionalidades definidas cubren las necesidades principales identificadas en los requisitos.