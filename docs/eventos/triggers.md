# Triggers

**Estado: diseño conceptual; límite de activaciones propuesto.**

Un Trigger sería un objeto con un collider configurado para detectar contactos. No requiere un tag especial llamado `Trigger`.

Los tags pertenecen a los objetos y se configuran en el Inspector. Un objeto puede tener múltiples tags.

Ejemplo conceptual:

```text
obj ZonaCinematica
    al tocar
        contacto.tag es Jugador
            evento activar_cinematica
        fin
    fin
fin
```

## Límite de activaciones

Se propuso que el motor cuente las activaciones automáticamente:

- Si no se configura un máximo, el Trigger puede activarse ilimitadamente.
- Si se configura un máximo, solo acepta esa cantidad.
- No hace falta escribir una función de conteo.
- La acción ejecutada y el límite deben ser independientes.

Ejemplo de configuración conceptual:

```text
var max_activaciones = 5
```

Falta decidir la sintaxis definitiva y si se cuenta cada entrada nueva al Trigger o también la permanencia dentro de él. La recomendación actual es contar cada entrada nueva, no cada frame.
