# Nova Script — Documentación oficial (borrador inicial)

Repositorio inicial para documentar el lenguaje **Nova Script**, diseñado como parte de Nova Engine.

> **Estado del proyecto:** diseño conceptual. Este repositorio no contiene un compilador, intérprete ni API ejecutable. Los ejemplos muestran la sintaxis propuesta y pueden cambiar.

## Objetivos

- Explicar el lenguaje de forma clara y progresiva.
- Mantener una referencia de sintaxis, tipos, funciones y API.
- Documentar decisiones, propuestas y características pendientes.
- Evitar documentar como existentes funciones que todavía no están implementadas.

## Ver la documentación localmente

Requiere Python 3.10 o posterior.

```bash
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Abrí la dirección local que indique MkDocs.

## Compilar el sitio

```bash
python -m mkdocs build --strict
```

El sitio generado queda en `site/`.

## Estado de exactitud

Cada página debe indicar si una característica está:

- **Diseñada:** concepto acordado o suficientemente definido.
- **Propuesta:** idea en evaluación; puede cambiar.
- **Pendiente:** falta especificación.
- **Implementada:** existe en una versión verificable del motor.

No uses la etiqueta **Implementada** hasta que exista una versión comprobable del compilador o runtime.

## Estructura

- `docs/`: documentación en español.
- `mkdocs.yml`: configuración del sitio.
- `requirements.txt`: dependencias de documentación.
- `.github/workflows/documentation.yml`: validación y publicación en GitHub Pages.
- `CONTRIBUTING.md`: reglas para colaborar.
- `ARCHITECTURE.md`: arquitectura documental y relación con Nova Engine.
- `LIBRARIES.md`: bibliotecas de herramientas documentales; no confundirlas con dependencias del motor.

## Licencia

La licencia del lenguaje y del futuro motor todavía debe decidirse. No se asigna una licencia automáticamente.
