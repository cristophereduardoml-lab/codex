# Post mortems de incidentes

Análisis post mortem de incidentes de software, hechos con Claude Code en la nube.

## Cómo hacer uno

1. Abre [claude.ai/code](https://claude.ai/code) o la pestaña **Code** de la app Claude y elige este repositorio.
2. Escribe `/postmortem` y pega lo que tengas: logs, mensajes de error, alertas y notas de qué pasó y a qué hora.
3. Claude arma la línea de tiempo, busca la causa raíz y redacta el informe en `postmortems/`.
4. Revisa el pull request, pide correcciones en el chat y haz merge cuando esté listo.

Los logs crudos no se suben al repositorio: cada informe incluye solo extractos cortos y saneados.

**Este repositorio debe ser privado**: los informes describen fallos internos de tus sistemas.
