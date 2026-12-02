---
name: commit
description: >
  Prepara un commit completo en ai-newterra: arma la nueva versión del frontend con sus novedades
  (DOCUMENTATION/12-RELEASES.md), commitea frontend y backend, crea el tag local y actualiza los
  punteros de los submódulos. Nunca hace push. Usar cuando el usuario invoca /commit o pide
  commitear los cambios.
argument-hint: "[patch|minor|major] [nota opcional sobre el cambio]"
---

Commitear los cambios pendientes de ai-newterra con su versión. **Sin push**: lo hace el usuario aparte.

Argumentos opcionales: `$ARGUMENTS`. Si traen un nivel (`patch` / `minor` / `major`), usarlo en vez de
decidirlo. El resto del texto es contexto para los mensajes de commit y las novedades.

## 1. Relevar qué hay para commitear

- Correr `git status --short` en `src/frontend`, `src/backend` y en la raíz (punteros de los submódulos).
- Si no hay cambios ni commits sin versionar, avisarlo y terminar.
- Se commitean **todos** los archivos modificados y nuevos de los tres repos, también los que no
  salen de esta sesión (otras sesiones editan en paralelo): no preguntar por eso.
- Leer igual los diffs, para escribir los mensajes y las novedades. La única excepción son archivos
  que podrían tener secretos (`.env`, credenciales, `settings.local.json`): esos se dejan afuera y se
  avisa en el reporte.

## 2. Chequeos del frontend (si cambió)

- Typecheck: `npx tsc --noEmit -p tsconfig.json`. La base es 0 errores fuera de `__tests__`.
- Lint: `npm run lint`.
- Si fallan por algo de estos cambios, corregirlo. Si el error ya existía, avisarlo y seguir.

## 2b. Tests (antes de cualquier commit)

- La máquina tiene 8 GB: la suite completa en paralelo la deja sin memoria. Correr **solo los tests
  relacionados con los archivos cambiados**, con pocos workers y **un submódulo a la vez** (nunca los
  dos en paralelo ni en background).
- Archivos cambiados de cada submódulo: `{ git diff --name-only HEAD; git ls-files --others --exclude-standard; } | grep -E '\.(js|jsx|ts|tsx)$'`.
  Pasarlos a Jest con `xargs` (el shell es zsh: una variable `$FILES` sin comillas **no** se separa
  en palabras y Jest responde "No tests found" aunque haya tests).
- Backend (`src/backend`): `<lista> | NODE_ENV=test xargs npx jest --runInBand --passWithNoTests --findRelatedTests`
  (`--runInBand`: un solo MongoDB en memoria a la vez).
- Frontend (`src/frontend`): `<lista> | xargs npx jest --maxWorkers=2 --passWithNoTests --coverage=false --findRelatedTests`
  (`--coverage=false`: con una parte de los tests no se llega al umbral global de cobertura y Jest
  sale con código 1 aunque todos los tests pasen).
- Si no hay archivos de código cambiados en un submódulo, no correr sus tests.
- **Si falla algún test, no commitear nada** (ni versión, ni tag, ni punteros): frenar y reportar qué
  suites y tests fallaron. No arreglar ni editar tests por cuenta propia.

## 3. Armar la versión (DOCUMENTATION/12-RELEASES.md del frontend)

1. **Qué entra en la versión.** Ver qué cambió para el usuario desde el último release:
   - Commits desde el último cambio de versión: `git log -S'"version": "<actual>"' --format=%h -- package.json`
     da el commit; después `git log <commit>..HEAD`.
   - Más lo pendiente sin commitear.
   - Muchos commits viejos tienen mensaje `-`: leer los diffs, no solo los mensajes.
   - Lo que ya figura en el release actual de `src/releaseNotes.ts` no se repite.
2. **Decidir el nivel** con la tabla del doc:
   - MENOR: hay funcionalidad nueva o un cambio visible en cómo se usa una pantalla.
   - PATCH: solo fixes o ajustes.
   - MAYOR: cambio que obliga a reaprender la app.
   - Si el cambio no llega al usuario (solo docs, tests, config, o backend sin efecto visible),
     **no se sube versión**: decirlo y seguir con el commit.
3. **Subir la versión:** en `src/frontend`, `pnpm version <nivel> --no-git-tag-version`. Puede tocar
   también `package-lock.json`, que va en el mismo commit.
4. **Novedades:** en MENOR o MAYOR, agregar un release **al principio** de `RELEASES` en
   `src/releaseNotes.ts`. En PATCH es opcional: solo si el fix vale la pena contarlo.
   - Usar `id` = la nueva versión y `date` = hoy (dd/mm/aaaa).
   - Agrupar en secciones por área: Website, Clientes, Presupuestos, Dashboard, etc.
   - Escribir una línea por funcionalidad, impersonal: "Se agregó … que permite …", "Se corrigió …".
     Nunca "sumé" ni "sumamos".
   - Contar solo lo que ve el usuario y para qué le sirve, nada técnico. Usar `**negrita**` para el
     nombre de botones, campos y solapas.
   - Cambios de backend con efecto visible también van.

## 4. Commitear (sin push)

Mensajes en español, Conventional Commits (`feat:`, `fix:`, `chore:`…). Primera línea corta y
cuerpo con viñetas si hay varios cambios. Agregar al final la línea de atribución que indique el
sistema (Co-Authored-By).

1. **Backend** (`src/backend`), si cambió: un commit con sus cambios.
2. **Frontend** (`src/frontend`):
   - Un commit con el código. Si las novedades no se pueden separar del código, la versión va en ese
     mismo commit; si no, va en un commit aparte `chore: release X.Y.Z` con `package.json`,
     `package-lock.json` y `src/releaseNotes.ts`.
   - Si se subió versión, crear el tag **local**: `git tag vX.Y.Z`.
3. **Raíz** (ai-newterra): `git add src/frontend src/backend` (solo los que cambiaron) y commit
   `chore: bump frontend/backend (…)`.
4. Verificar con `git status --short` en los tres repos que todo quedó limpio.

**Nunca** `git push` ni `git push --tags`, aunque el doc de releases lo mencione.

## 5. Reporte final (corto, en español)

- Hashes de cada commit y el tag creado.
- Versión nueva y nivel elegido, con una línea de por qué.
- Resumen de las novedades agregadas, para que el usuario las revise.
- Lo que quedó afuera o necesita confirmación: archivos dudosos, un nivel discutible, errores de
  lint previos.
- Recordar que falta el push, que lo hace el usuario: `git push && git push --tags` en
  `src/frontend`, más `src/backend` y la raíz si cambiaron.
