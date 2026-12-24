# Inspector de variables

**Estado: diseñado conceptualmente.**

El Inspector debería detectar variables configurables del script y mostrar controles adecuados según su tipo.

Objetivos:

- Editar valores sin buscar la línea en el código.
- Reflejar cambios del código en el Inspector y viceversa.
- Distinguir valores configurables de variables internas.
- Permitir valores por instancia.
- Aplicar cambios en vivo cuando sea seguro.

Falta decidir atributos de exposición, serialización, valores predeterminados, overrides por instancia y cuándo es necesaria una recompilación.
