# Ejemplo: jugador

**Estado: ejemplo conceptual, no ejecutable.**

```text
obj Jugador
    var velocidad = 5
    var puede_moverse = si
    var puede_mirar = si

    upd
        transformar.mover:
            delante: teclado.W
            atras: teclado.S
            izquierda: teclado.A
            derecha: teclado.D
            velocidad: velocidad
            normalizar: si
        fin
    fin
fin
```

Se ha propuesto que el motor respete automáticamente `puede_moverse` y `puede_mirar` al procesar los controles. Esta regla todavía necesita una especificación formal.
