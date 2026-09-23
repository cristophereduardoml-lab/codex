# Post mortems de incidentes de software

Este repositorio guarda los análisis post mortem de incidentes de software. El usuario pega en el chat logs, errores, alertas y notas; Claude los analiza y redacta el informe. El procedimiento completo está en la skill `/postmortem`.

## Reglas

- Escribe siempre en español.
- Sin culpables: el análisis habla de sistemas, procesos y decisiones, nunca de la culpa de una persona.
- Cada afirmación se apoya en evidencia que dio el usuario. Lo que no esté probado se marca como hipótesis o va a "Supuestos y preguntas abiertas".
- Todas las horas van en UTC. Si el usuario usa otra zona horaria, conviértela e indica la original.
- Los logs crudos se guardan en `datos/`, que git ignora. En los informes solo van extractos cortos.
- Antes de escribir cualquier archivo, reemplaza por `[REDACTADO]` los secretos (tokens, contraseñas, claves, cadenas de conexión) y los datos personales (correos, nombres de clientes, IPs de usuarios).
- No hagas commit de un informe si el repositorio es público; avisa al usuario.

## Estructura

- `postmortems/PLANTILLA.md`: plantilla de cada informe.
- `postmortems/AAAA-MM-DD-titulo-corto.md`: un informe por incidente.
- `datos/`: material crudo de trabajo; no se sube a git.
