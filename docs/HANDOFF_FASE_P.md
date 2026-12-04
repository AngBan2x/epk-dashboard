# HANDOFF — arranque de sesión PressPlay

> **Este es el documento de arranque.** Si solo vas a leer uno, lee este. Se reescribe en cada sesión para que las cifras nunca desfasen.  
> Fecha: 2026-12-04  
> Rama: `main`  
> Último commit: `11434cd docs(P21.2): pata local de E2E verificada contra SQLite`

---

## 1. Estado actual de main

| Dato | Valor | Cómo se mide |
|------|-------|--------------|
| Rama | `main` | `git branch --show-current` |
| Último commit | `11434cd` | `git log --oneline -1` |
| Tests | **1888 pasados / 1888** | `npx vitest run --no-file-parallelism` |
| Archivos de test | 96 | idem |
| TypeScript | limpio | `npx tsc --noEmit` |
| ESLint | sin avisos ni errores | `npx next lint` |
| Build | no ejecutado en esta sesión | `pnpm build` |

**Calidad de esta sesión (verificada justo antes de escribir este documento):**

| Gate | Comando | Resultado |
|------|---------|-----------|
| Tipos | `npx tsc --noEmit` | ✅ limpio |
| Lint | `npx next lint` | ✅ sin avisos ni errores |
| Tests unitarios | `npx vitest run --no-file-parallelism` | ✅ 1888/1888 en 96 archivos, ~150 s |

> ⚠️ **Node 24 obligatorio.** `better-sqlite3` está compilado para ABI 137; el binario portable de Node 22 ya no sirve y `engines.node` en `package.json` está acotado a `"24.x"` (no `">=24"`, que en Vercel resolvería al 26.x y rompería `pnpm install`). Ver `tests/unit/engines-node-acotado.test.ts`.

**Fases (índice en `docs/PHASES.md`):**

| Fase | Estado | Tema | Queda por hacer |
|------|--------|------|-----------------|
| P17 | implementada | Catálogo público seguro (JSON-LD, `/api/search`, `user_id`) | **verificación en producción + release** |
| P18 | completada | Sesión caduca, se suspende y se degrada | — |
| P19 | implementada | Cabeceras de seguridad y CSP | — |
| P20 | completada | Soft delete + purga (nada se borra sin pedirlo) | — |
| P21 | completada (con deuda) | Pipeline: gate único, dos destinos, deploy por tags | **P21.4 deploy por tags** (pendiente), P21.1 gate único, P21.8 migración a `getTursoClientSync()` |
| P22 | implementada | Modelos que existen (4 subagentes apuntaban a modelo retirado) | P22.5 topping up OpenRouter (lo hace la persona) |
| P23 | completada | Calidad: bundle, Lighthouse contra build, prioridad de portadas | — |
| P24 | completada | Documentación legible | — |
| P25 | completada | Frontera social (`scripts/social-publish.ts`, preview sin `--publish`) | — |
| P13 | hasta la frontera | 6 adaptadores sociales escritos, sin llamadas reales | — |
| P16 | pendiente de documentar | Portal de envíos `/submissions` (ya implementado) | escribir `docs/PHASE_P16.md` |
| P14 | vigente (en `AGENTS.md`) | Publicar solo el agente designado (`social-publisher`) | — |

**La numeración no se toca:** P1–P6 ya estaban ocupadas por la Fase P original; las nuevas empiezan en P7. No renumeres.

---

## 2. Comandos de arranque (copia-pega literal)

```bash
node -v                                  # debe decir v24.x
pnpm dev                                 # servidor en :3000 (NUNCA npm run dev)
npx tsc --noEmit                         # debe salir limpio
npx next lint                            # debe salir sin avisos
npx vitest run --no-file-parallelism     # 1888/1888 en 96 archivos, ~87-190 s
```

**Reglas de supervivencia:**

- **`--no-file-parallelism` no es opcional.** Sin él el reciclado de workers dispara una aserción nativa de teardown de V8 (`node::RemoveEnvironmentCleanupHook`) y el run muere con `ERR_IPC_CHANNEL_CLOSED`. No es un test rojo: es un problema de infraestructura de test.
- **No ejecutes `pnpm install` ni `pnpm rebuild`**: destruyen el binario nativo de `better-sqlite3` y no hay prebuild para Node 24.
- **Styled-jsx se resuelve mal vía `.pnpm` con npm**: usa siempre `pnpm`.

Después de arrancar: `docs/PHASES.md` para el índice de fases, `AGENTS.md` para comandos e invariantes.

---

## 3. Invariantes que se rompen en silencio

Estas cuestan un día cada una si alguien las toca sin saber qué son. Están detalladas en `AGENTS.md` (§"Fase P — invariantes que no se pueden romper"); aquí van por si solo llegaste a este fichero.

### 3.1 `vitest.config.ts:7-8` — los dos `delete`

```ts
delete process.env.TURSO_DATABASE_URL;
delete process.env.TURSO_AUTH_TOKEN;
```

**NO los borres.** Parecen higiene de test y no lo son. Bajo vitest el env está ausente, así que `isTursoEnabled()` es falso y los **95 guards `if (isTursoEnabled())` de `lib/db.ts` nunca saltan**: están muertos. Si se restaura el env, cualquier import mal resuelto pasa de latente a destructivo: `createUser()` escribiría filas de QA en producción y el fallo sería **verde**. Si alguna vez hay que tocar ese fichero, verifica los conteos con `scripts/turso-check.ts` antes y después.

### 3.2 Una sola fuente de verdad para decidir el backend

Ramificar sobre **`getTursoClientSync() !== null`** (`lib/turso.ts`), **nunca** sobre `isTursoConfigured()` de `@/lib/db`.

- `getTursoClientSync()` lee `process.env` en **tiempo de llamada**.
- `isTursoConfigured()` captura un snapshot del env al **importar el módulo**.

Con el env llegando tarde (caso normal en un bundle de Vercel), el primero decía "turso" y el segundo `null`, la ruta lanzaba y respondía **500**. Ya no queda ninguna ruta con este patrón roto.

El handle local (`getLocalDb()` para leer, `getLocalDbWrite()` para escribir) se abre **solo en el brazo sin cliente** (`getTursoClientSync() === null`), nunca antes. `getDbWrite()` / `getLocalDbWrite()` son legítimos en scripts (`scripts/*`) y en el camino local de una ruta, siempre detrás del `=== null`. Lo prohibido es usarlos como fuente de decisión.

**Deuda conocida:** `lib/artist-promotion.ts:139` sigue llamando `getDbWrite()` en el camino de aprobación de releases y shows. Funciona porque lo protege un `isTursoEnabled()`, pero es el patrón anterior y merece su propia ola.

### 3.3 `/track/[id]` es un shim de 301, no una segunda puerta

Un single es fila de `tracks` **y** cabecera de release con el **mismo id** (`getReleaseWithTracks` = `getTrackById` + `getTracksByReleaseId`, sin tabla aparte). Por eso `/track/<id>` y `/releases/<id>` son la misma página y solo queda una: la de release. Las cuatro salidas de `resolveTrackRoute` son `missing`, `release`, `orphan` (hija sin padre: se renderiza **con aviso**, no 404) y `track` (rama de seguridad inalcanzable hoy).

### 3.4 `"00:00"` es relleno del seed, no disco de cero segundos

`sumDurations` lo parsea bien y devuelve `{seconds: 0}`, así que **ningún `isNaN` salta**: el filtro compara contra el relleno. No se filtre por `isNaN` en duraciones.

### 3.5 `engines.node` acotado

`package.json` declara `"node": "24.x"`. Un rango abierto como `">=24"` hace que Vercel elija el major más nuevo (26.x en 2026-11-26), donde `better-sqlite3` no tiene prebuilt y `node-gyp` no compila: `pnpm install` sale 1 y **todos los deploys fallan**. Producción estuvo congelada 13 días por esto (`49b8830`). El guard es `tests/unit/engines-node-acotado.test.ts`.

---

## 4. Puntos de trabajo abiertos

Ordenados por dependencia, no por número.

| # | Tarea | Estado | Commit | Evidencia |
|---|-------|--------|--------|-----------|
| P17.1–P17.8 | Catálogo público seguro (8 tareas) | ✅ hecha | `974d8d1` | tests verdes |
| P17.9 | Verificación en producción | ⬜ pendiente | — | ejecutar E2E contra `PLAYWRIGHT_BASE_URL=https://epk-dashboard.vercel.app` |
| P17.10 | Release de la fase | ⬜ pendiente | — | `gh release create` + notas |
| P21.4 | Deploy por tags | ⬜ pendiente | — | restaurar pipeline de tags en Vercel |
| HANDOFF_FASE_P.md | Reescribir este documento | ✅ hecha (esta sesión) | — | este commit |

**P17 (en curso):** el código está implementado en `974d8d1`; falta la verificación en producción (matriz + funcional + headed + screenshots contra `https://epk-dashboard.vercel.app`) y el release. Hasta que ambas estén hechas, la fase no se da por cerrada.

**P21 (completada con deuda):** la CI ya se ejecuciones verdes (antes: 0 en todo el historial) y el deploy a producción se restauró tras 13 días roto (`engines.node`). Quedan P21.1 (gate único `pnpm gate`), P21.4 (deploy por tags), P21.5 (`scripts/danger/` con `--apply` obligatorio, ya en `d1c2088`) y P21.8 (migración de una ruta a `getTursoClientSync()`).

---

## 5. Estado de producción

Consultado por SQL directo (`scripts/turso-check.ts`), que es la fuente de verdad; no las lecturas de API (la réplica va retrasada).

| Dato | Valor |
|------|-------|
| tracks / artistas / shows | 83 / 12 / 2 |
| usuarios por rol | 7 artist · 1 admin · 1 subscriber (cuenta de pruebas creada en P21 / C6) |
| vídeos con `video_kind` | 29 de 74 |
| canales oficiales verificados | 5 |
| banners / fotos de perfil | 3 / 0 |
| huérfanas / datos de QA | 0 / 0 |
| `suggestions` | tabla creada, 0 filas (buzón anónimo, P10) |

**Vercel:** deploy restaurado tras 13 días roto por `engines.node` (2026-11-12 → 2026-11-26). La integración Git de Vercel deja un estado `Vercel` en cada commit (`gh api repos/…/commits/<sha>/status`). Los dos pasos `amondnet/vercel-action` de `deploy.yml` se quitaron en P21.16: nunca funcionaban (`Project not found`).

**Turso:** dual-mode (Turso en producción, SQLite local en dev). `isTursoEnabled()` lee el env en tiempo de llamada; `getTursoClientSync()` devuelve `null` si y solo si Turso no está habilitado.

**Cron de limpieza:** `cleanup-shows` armado en P21.6 (ventana de gracia de 90 días, `--days N`, `--apply` para escribir). `scripts/purge-deleted-shows.ts` es la única puerta al borrado real (D5), dry-run por defecto. `scripts/qa-cleanup.ts --apply` limpia datos de QA de producción (dry-run por defecto; revisar el dry-run antes de aplicar).

---

## 6. Las 5 invariantes de AGENTS.md (Fase P)

Desde `docs/AGENTS.md` (§"Fase P — invariantes que no se pueden romper"):

| # | Invariante | Dónde vive | Por qué no se toca |
|---|-----------|------------|-------------------|
| P7 | Las credenciales de test no tienen default | `scripts/lib/credentials.ts` (única definición); `tests/e2e/credentials.ts` es reexport puro | `TEST_ARTIST_EMAIL` sin default porque es cuenta de persona real; `TEST_ADMIN_EMAIL` default `admin@epk.local` (dominio inventado) |
| P7bis | Path inválido `Directrices del Proyecto Final.md:Zone.Identifier` (flujo de datos alternativo de NTFS) | Historia de git, 16 de 342 commits | Rompe `git filter-repo` (`fatal: invalid path` en `fast-import`) y `filter-branch` (`Could not initialize the index`) en Windows. Quitar con `node scripts/git/rewrite-invalid-path.js` |
| P8 | `/track/[id]` es un shim de 301, no segunda puerta | `resolveTrackRoute` | Un single es fila de `tracks` y cabecera de release con el mismo id; solo queda una página |
| P9 | El correo tiene tres estados, no dos: `sent` / `failed` / `not_attempted` | `lib/resend.ts` | "No se intentó" ≠ "falló": sin `FROM_EMAIL` no hay llamada. `RESEND_SMOKE=1` es la única puerta al envío real |
| P10 | El buzón no distingue qué capa rechazó; las 5 capas viven en el servidor | `app/api/suggestions/route.ts` | Las 4 capas de descarte devuelven exactamente el mismo `201 {ok:true}`; solo el 429 se distingue. `ip_hash` es HMAC con `SESSION_SECRET`, no SHA |

---

## 7. Convenciones que no se deducen del código

- **Stagear con rutas explícitas:** `git add app components lib` una vez se tragó `middleware.ts` en RC.31.
- **Ningún fichero en dos agentes a la vez.** Los commits los hace el orquestador.
- **Ninguna escritura en producción sin dry-run revisado**, y con la lista de descartes a la vista.
- **Nada de secretos en logs, errores ni prompts.** PII tampoco: correos y mensajes de usuario no salen.
- **Conventional commits:** `feat:`, `fix:`, `docs:`.
- **Nunca quitar los TODO** de los documentos de fase.
- **Verificar que un test falla al revertir el arreglo.** Un check que siempre pasa no protege de nada.

---

## 8. Los otros handoffs

`docs/handoffs/` tiene ficheros escritos en momentos distintos del proyecto. Este los sustituye a efectos de arranque. Los demás siguen siendo el registro de lo que se decidió en su momento; no los borres.

El historial de una iteración concreta está en `docs/AI_LOG.md` (índice de 7 KB; el texto troceado por época está en `docs/ai-log/`) y en los tags de Git.
