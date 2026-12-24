# Variables

**Estado: propuesta; reglas incompletas.**

Ejemplo conceptual:

```text
var velocidad = 5
var puede_moverse = si
var nombre = "Jugador"
```

Se quiere que el Inspector pueda mostrar y editar variables configurables sin tener que localizar cada declaración en el código.

## Acceso y exposición

Se discutieron `public var` y `private var`, pero todavía falta decidir si visibilidad entre scripts y exposición en Inspector son el mismo atributo o propiedades separadas.

También falta definir cómo se guardan los valores predeterminados del script y las modificaciones individuales de cada instancia.
