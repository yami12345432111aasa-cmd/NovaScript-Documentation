# Arquitectura de Nova Script

**Estado:** propuesta de arquitectura; no es una descripción de código ya implementado.

## Relación con Nova Engine

Nova Script está pensado como uno de los sistemas de scripting de Nova Engine. La intención es que los scripts puedan interactuar con escenas, objetos, componentes, eventos y servicios del motor a través de una API estable.

Arquitectura conceptual:

1. **Editor:** edición de scripts, Inspector, diagnósticos y documentación contextual.
2. **Nova Script Intelligence / Analyzer:** análisis estático, mensajes de error y sugerencias basadas en documentación real.
3. **Compilador o intérprete:** componente futuro que analiza y ejecuta/compila el lenguaje.
4. **Runtime:** ejecuta scripts durante el juego.
5. **API de Nova Engine:** interfaz controlada entre scripts y funcionalidades del motor.

## Principios

- La sintaxis debe ser legible y consistente.
- Los errores deben señalar archivo, línea y posición cuando sea posible.
- Las sugerencias no deben inventar funciones.
- El análisis no debe modificar código sin autorización.
- Las esperas y tareas asíncronas no deben bloquear el hilo principal.
- Los valores configurables deben distinguirse de las variables internas.
- Las referencias a objetos deben resolverse sin ambigüedades.

## Estados de especificación

Cada característica debe llevar uno de estos estados:

- Diseñada
- Propuesta
- Pendiente
- Implementada (requiere evidencia de una versión)

## Decisiones pendientes

- Modelo de ejecución: compilado, interpretado o híbrido.
- Sistema de tipos y conversiones.
- Ámbito y ciclo de vida de variables.
- Serialización de valores por instancia.
- Resolución de referencias a objetos.
- Modelo de concurrencia, tareas, cancelación y errores.
- Compatibilidad de versiones del lenguaje.
