# Visión general

**Estado: Diseñada como objetivo general.**

Nova Script busca combinar palabras cortas en inglés (`scene`, `obj`, `var`, `func`) con instrucciones legibles en español (`escribir`, `esperar`, `delante`). La mezcla exacta todavía debe normalizarse.

El lenguaje pretende reducir símbolos innecesarios y favorecer bloques claros. No se busca traducir absolutamente todas las palabras ni sacrificar precisión técnica.

## Ejemplo de estilo

```text
obj Jugador
    var velocidad = 5

    upd
        transformar.mover:
            delante: teclado.W
            atras: teclado.S
            velocidad: velocidad
            normalizar: si
        fin
    fin
fin
```

Este ejemplo es una ilustración de sintaxis propuesta, no código ejecutable.
