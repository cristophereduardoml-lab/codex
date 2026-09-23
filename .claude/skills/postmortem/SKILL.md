---
name: postmortem
description: Analiza un incidente de software a partir de los logs, errores y notas que el usuario pega en el chat, y redacta un post mortem sin culpables con postmortems/PLANTILLA.md. Úsala cuando el usuario pida un post mortem, un análisis de incidente o la causa raíz de una caída, o cuando pegue logs de un fallo.
---

# Post mortem de un incidente

Aplica en todo momento las reglas de `CLAUDE.md`.

## 1. Reúne el contexto

Usa lo que el usuario ya pegó. Si falta algo de esta lista, pídelo en un solo mensaje y avanza con lo que haya:

- Qué vieron los usuarios o qué dejó de funcionar.
- Hora aproximada de inicio y de fin, con su zona horaria.
- Sistemas o servicios afectados.
- Cambios recientes: despliegues, configuración, dependencias, picos de tráfico.
- Qué se hizo para arreglarlo.

Lo que el usuario no sepa queda como "Pendiente" en el informe. No lo inventes.

## 2. Guarda el material crudo

Guarda cada bloque pegado en `datos/AAAA-MM-DD-titulo-corto/` para analizarlo con `rg`, `jq` o `python3`. Esa carpeta está en `.gitignore`: nunca la agregues a un commit.

## 3. Analiza

- Convierte todas las horas a UTC.
- Ubica el primer síntoma, el pico, la mitigación y la recuperación.
- Agrupa los errores por tipo: cuántas veces aparece cada uno y en qué intervalo.
- Relaciona el inicio del incidente con los cambios recientes.
- Llega a la causa raíz con cinco porqués, separando lo que prueba la evidencia de lo que es hipótesis.

## 4. Redacta el informe

Copia `postmortems/PLANTILLA.md` a `postmortems/AAAA-MM-DD-titulo-corto.md` y completa todas las secciones. Cada fila de la línea de tiempo lleva su evidencia: un extracto corto de log o la fuente del dato. Las acciones correctivas tienen que ser concretas y verificables. Sanea el texto antes de escribir el archivo.

## 5. Verifica que el repositorio sea privado

Antes de hacer commit, ejecuta:

```bash
repo=$(git remote get-url origin | sed -E 's#^.*github\.com[:/]##; s#\.git$##')
curl -s -w '\nHTTP %{http_code}\n' "https://api.github.com/repos/$repo" | grep -E '^  "private"|^HTTP'
```

- `"private": false`: el repositorio es público. No hagas commit. Muestra el informe en el chat y pide al usuario que lo haga privado (Settings → Danger Zone → Change visibility → Make private).
- `"private": true` o `HTTP 404` (la API oculta los repositorios privados a quien no inició sesión): puedes hacer commit.
- Cualquier otro resultado: pregunta al usuario antes de hacer commit.

Si es privado, haz commit y push del informe y abre un pull request para que el usuario lo revise.

## 6. Resume en el chat

Termina con la causa raíz en una frase, el impacto, las tres acciones más importantes y las preguntas abiertas.
