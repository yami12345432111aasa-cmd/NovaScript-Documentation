# Arquitectura de Nova Script

**Estado: propuesta de arquitectura; no es una descripción de código ya implementado.**

Nova Script está pensado como uno de los sistemas de scripting de Nova Engine.

## Componentes conceptuales

1. **Editor:** edición de scripts, Inspector, diagnósticos y documentación contextual.
2. **Nova Script Intelligence / Analyzer:** análisis estático y sugerencias basadas en documentación real.
3. **Compilador o intérprete:** componente futuro que analiza y ejecuta o compila el lenguaje.
4. **Runtime:** ejecuta scripts durante el juego.
5. **API de Nova Engine:** interfaz controlada entre scripts y funcionalidades del motor.

## Principios

- Sintaxis legible y consistente.
- Errores con archivo, línea y posición cuando sea posible.
- No inventar funciones ni modificar código sin autorización.
- Esperas y tareas asíncronas sin bloquear el hilo principal.
- Referencias a objetos sin ambigüedades.

## Decisiones pendientes

Modelo de ejecución, sistema de tipos, ámbitos, serialización por instancia, referencias, concurrencia, cancelación, manejo de errores y compatibilidad de versiones.
