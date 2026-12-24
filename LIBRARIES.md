# Bibliotecas y herramientas

Esta página registra herramientas del **sitio de documentación**. No afirma que Nova Engine use estas bibliotecas.

## Sitio de documentación

| Herramienta | Uso | Estado |
|---|---|---|
| Python | Entorno para ejecutar MkDocs | Requisito de documentación |
| MkDocs | Generar el sitio desde Markdown | Seleccionado para este repositorio |
| Material for MkDocs | Tema, navegación y búsqueda | Seleccionado para este repositorio |
| PyMdown Extensions | Extensiones Markdown y bloques de código | Seleccionado para este repositorio |
| GitHub Actions | Validar y publicar el sitio | Configuración incluida |
| GitHub Pages | Alojar el sitio estático | Requiere habilitar Pages en el repositorio |

Las versiones se mantienen en `requirements.txt`. Se recomienda actualizarlas de forma deliberada y revisar el resultado.

## Bibliotecas del motor

Todavía no se declara ninguna biblioteca como dependencia confirmada de Nova Script o Nova Engine. Las bibliotecas de renderizado, físicas, audio, scripting y herramientas deberán documentarse cuando se elijan formalmente.

## Regla de mantenimiento

Para cada dependencia del motor, registrar: nombre, versión, licencia, propósito, plataforma, si es obligatoria u opcional y quién mantiene la integración.
