<div align="center">

# Requisitos del Sistema

</div>

---

## Requisitos funcionales

Los requisitos funcionales representan las acciones principales que el sistema debe permitir realizar a los usuarios.

| Código | Requisito | Descripción |
|--------|-----------|-------------|
| **RF-001** | Registro de casos A&G | El sistema deberá permitir registrar apelaciones, quejas y reclamaciones recibidas por diferentes canales. |
| **RF-002** | Clasificación inicial de casos | El sistema deberá apoyar la clasificación de los casos según su tipo, prioridad y características. |
| **RF-003** | Detección de duplicados | El sistema deberá identificar posibles casos repetidos o relacionados antes de continuar el proceso. |
| **RF-004** | Seguimiento de casos | El sistema deberá permitir consultar el estado actual y avance de cada caso registrado. |
| **RF-005** | Historial de acciones | El sistema deberá guardar los cambios realizados sobre cada caso para mantener trazabilidad. |

---

## Requisitos no funcionales

Los requisitos no funcionales describen características de calidad que debe cumplir el sistema.

| Código | Requisito | Descripción |
|--------|-----------|-------------|
| **RNF-001** | Rendimiento | El sistema deberá responder de manera rápida durante la consulta y registro de información. |
| **RNF-002** | Disponibilidad | El sistema deberá mantenerse disponible durante los horarios establecidos por la organización. |
| **RNF-003** | Usabilidad | La interfaz deberá ser sencilla para facilitar el trabajo diario de los usuarios. |
| **RNF-004** | Mantenibilidad | El sistema deberá permitir realizar mejoras y correcciones futuras de forma controlada. |

---

## Requisitos de datos

El sistema manejará información necesaria para la gestión de casos A&G.

Entre los principales datos se encuentran:

- Información del afiliado.
- Datos del caso registrado.
- Categoría asignada.
- Estado del proceso.
- Usuario responsable.
- Historial de modificaciones.

---

## Requisitos de interfaz

La interfaz del sistema deberá permitir:

- Visualizar los casos registrados.
- Registrar nueva información.
- Consultar estados.
- Revisar historial.
- Gestionar usuarios según permisos.

> El diseño debe ser claro y permitir que los usuarios realicen sus actividades con facilidad.

---

## Reglas de negocio

Las reglas principales del sistema son:

- Cada caso registrado debe tener un identificador único.
- Solo usuarios autorizados pueden modificar información.
- Todos los cambios realizados deben quedar registrados.
- Los casos deben asignarse según su clasificación.
- La información sensible debe estar protegida.

---

## Requisitos de seguridad

El sistema deberá implementar controles para proteger la información.

Incluye:

- Inicio de sesión mediante usuario y contraseña.
- Control de permisos según el rol.
- Registro de accesos y cambios.
- Protección de información personal y sensible.
- Recuperación segura de credenciales.

---

## Requisitos de operación

Para asegurar el correcto funcionamiento, el sistema deberá contar con:

- Documentación de instalación.
- Manual de usuario.
- Manual técnico.
- Ambiente de pruebas.
- Ambiente de producción.
- Registro y monitoreo de errores.