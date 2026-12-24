# Sintaxis

**Estado: propuesta experimental.**

## Palabras discutidas

| Palabra | Significado propuesto |
|---|---|
| `scene` | Declarar o identificar una escena |
| `obj` | Declarar un objeto |
| `var` | Declarar una variable |
| `const` | Declarar una constante (por confirmar) |
| `ini` | Bloque de inicialización |
| `upd` | Bloque de actualización |
| `func` | Declarar una función |
| `public` / `private` | Acceso entre scripts |
| `escribir` | Escribir en la consola |
| `si` / `no` | Valores booleanos |
| `es` | Comparación de igualdad |
| `fin` | Cerrar un bloque |
| `ret` | Devolver un valor |

## Bloques

Se ha propuesto usar `fin` para cerrar bloques en lugar de llaves. Falta definir reglas formales de anidamiento, indentación, comentarios, errores sintácticos y precedencia de operadores.

## Cadenas

Los textos usarían comillas, por ejemplo:

```text
var nombre = "Jugador"
```

Los booleanos se escribirían sin comillas: `si` y `no`.
