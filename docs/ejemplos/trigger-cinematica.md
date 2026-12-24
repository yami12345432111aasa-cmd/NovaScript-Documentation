# Ejemplo: Trigger de cinemática

**Estado: ejemplo conceptual, no ejecutable.**

```text
obj ZonaCinematica
    var max_activaciones = 1

    al tocar
        contacto.tag es Jugador
            evento activar_cinematica
        fin
    fin
fin
```

El contador automático de activaciones es una propuesta. La secuencia de cámara, el bloqueo del jugador, las tareas asíncronas y la recuperación ante errores aún necesitan especificación.
