# Movimiento

**Estado: API conceptual; no implementada.**

Ejemplo propuesto:

```text
transformar.mover:
    delante: teclado.W
    atras: teclado.S
    izquierda: teclado.A
    derecha: teclado.D
    velocidad: velocidad
    normalizar: si
fin
```

Comportamiento esperado:

- Movimiento relativo a la orientación del objeto.
- Diagonales normalizadas para evitar velocidad extra.
- Integración independiente de los FPS.
- El motor administra el tiempo de actualización.

Falta definir vectores, unidades, física, aceleración, gravedad y colisiones.
