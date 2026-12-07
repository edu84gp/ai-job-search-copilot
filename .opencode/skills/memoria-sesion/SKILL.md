---
name: memoria-sesion
description: Ciclo de memoria del proyecto entre sesiones con nexus-memory. Usar al empezar una sesión de continuidad o al cerrar una fase o avance relevante.
---

# Ciclo de memoria de sesión

## Al retomar trabajo

1. Llama a `memory_context` con el scope `project:ai-job-search-copilot` para cargar la foto del proyecto y la memoria global.
2. Antes de proponer cambios que contradigan decisiones previas, usa `memory_search` en el mismo scope.
3. `docs/memoria/estado-actual.md` y `docs/memoria/decisiones.md` son archivo histórico en Git; `docs/memoria/memoria.local.json` es el grafo histórico local, excluido de Git. Consúltalos solo para detalle que no esté en la memoria central.

## Al cerrar un hito

1. Guarda los hechos atómicos y las decisiones con `memory_remember` en `project:ai-job-search-copilot`: qué se decidió, por qué, rutas y verificación.
2. Si el avance cambia la foto operativa, actualiza `docs/memoria/estado-actual.md`; si hay una decisión nueva, añádela a `docs/memoria/decisiones.md` con fecha, decisión, motivo y alternativas descartadas.
3. No escribas en `docs/memoria/memoria.local.json` ni en el Memory MCP local: está deshabilitado y ya no es fuente de verdad.
4. Para el registro completo del avance, usa el comando `/log-progress`.

## Reglas

- No duplicar el CHANGELOG ni los documentos: guarda el hecho atómico y un puntero `repo:archivo#sección`.
- No guardar secretos, credenciales ni datos personales; guarda la ruta donde viven.
- Mantener `estado-actual.md` corto: es una foto, no una cronología.
