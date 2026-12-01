---
name: restart
description: >
  Reinicia los dos servidores de desarrollo de ai-newterra: frontend en :3100 y backend en :3101.
  Usar cuando el usuario invoca /restart o pide reiniciar. Siempre reinicia los dos, aunque haya
  cambiado uno solo.
---

Reiniciar **siempre** frontend y backend, sin preguntar.

## Pasos

1. **Frenar lo que esté corriendo.**
   - Si hay tareas en background de esta sesión con `pnpm dev` o `npm run dev:log`, frenarlas con
     TaskStop.
   - Después, liberar los puertos por si quedó algo de otra sesión o de una terminal:
     ```bash
     lsof -ti tcp:3100,3101 -sTCP:LISTEN | xargs kill 2>/dev/null; sleep 1; true
     ```
   - Las notificaciones "exit 143" de las tareas frenadas son esperables: no reportarlas como error.
2. **Levantar los dos**, cada uno con `run_in_background: true`:
   - Backend: `cd /Users/juan/Projects/ai-newterra/src/backend && npm run dev:log`. Escribe los logs
     en `src/backend/logs/backend.log`.
   - Frontend: `cd /Users/juan/Projects/ai-newterra/src/frontend && pnpm dev`.
3. **Esperar a que respondan.**
   - Backend: `curl` a `localhost:3101/api/` hasta obtener cualquier código HTTP, hasta unos 20 s.
     Después leer la última línea `Server is running` de `backend.log` para ver la base.
   - Frontend: `curl` a `localhost:3100/` hasta obtener 200.
4. **Reporte, en una o dos líneas:**
   - Si cada servidor está arriba.
   - **La base del backend.** Hoy arranca en **PROD** (`DEV_DB_TARGET`); si dice PROD, recordarlo,
     porque cualquier escritura desde la app local va a producción.
   - Si alguno no levantó, mostrar las últimas líneas de su salida o de `backend.log` con el error.

## Límites

- No abrir el navegador para verificar nada, más allá de lo que haga `pnpm dev` por su cuenta.
- No correr tests ni builds.
