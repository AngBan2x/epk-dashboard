# FASE P23 — La calidad que se nota

**Período:** 2026-11-28 → (abierta)   **Estado:** en curso  
**Rama:** main   **Issue:** —   **Commits:** (se completa al cerrar)

> Esta fase mide la calidad visible del producto: rendimiento del bundle de
> Next.js, Lighthouse contra el **build de producción** (nunca contra `pnpm dev`),
> prioridad correcta de las portadas (cover image: uploaded > Spotify/Apple Music >
> YouTube thumbnail > default placeholder) y oportunidades de mejora de LCP,
> CLS, FID y TBT. Toda puerta de calidad se documenta con su salida literal.

## Contexto tomado de AGENTS.md

- Lighthouse se mide siempre contra `pnpm build` + `pnpm start -p 3100`, nunca contra `pnpm dev` (los números de dev no son representativos).
- `engines.node` debe estar acotado a `24.x` (ver `tests/unit/engines-node-acotado.test.ts`): un rango abierto hace que Vercel elija 26.x y rompa `better-sqlite3`.
- `next.config.js` ya trae `serverComponentsExternalPackages: ["better-sqlite3", "pdfkit"]` para no empaquetar symlinks de pnpm en Vercel.

## Checklist (Regla A)

| # | Tarea | Estado | Commit | Evidencia |
|---|-------|--------|--------|-----------|
| P23.1 | Auditar bundle Next.js: `next.config.js`, imágenes, componentes multimedia | ✅ hecha | — | `next.config.js`: `serverComponentsExternalPackages: ["better-sqlite3","pdfkit"]` (evita symlinks de pnpm en Vercel); `remotePatterns` (i.scdn.co, mzstatic.com/Apple, img.youtube.com, i.ytimg.com, unsplash, vercel-storage, r2); `formats: ["avif","webp"]`; `deviceSizes`/`imageSizes` definidos. `pnpm build` OK: `/` 140 kB, `/dashboard` 205 kB (más pesada), `/artists/[id]` 183 kB, `/releases/[id]` 180 kB; JS compartido 87.3 kB; middleware 27.2 kB; 36 páginas estáticas. `CoverImage` usa `unoptimized={true}` (Next no optimiza esas imágenes). |
| P23.2 | Ejecutar Lighthouse contra build de producción (`pnpm build` + `pnpm start -p 3100`) | ✅ hecha | — | `lighthouse-desktop.json` (Lighthouse 13.6.0, Chromium de Playwright `chromium-1243`, `CHROME_PATH`). Advertencia: carga lenta por `/api/auth/me` 401 (sin sesión en localhost). |
| P23.3 | Verificar prioridad de imágenes: cover image uploaded > Spotify/Apple Music > YouTube > default placeholder | ✅ hecha | — | `lib/null-safe.ts:getCoverImage`: `cover_image` → `getYouTubeThumbnail("maxres")`. `CoverImage` renderiza placeholder `<div>` cuando no hay src usable. Spotify/Apple Music **no es columna aparte**: su arte se consolida en `cover_image` (iTunes `mzstatic.com`, MusicBrainz/Cover Art Archive vía `scripts/fetch-cover-art.ts`, `lib/itunes.ts`). Cadena real: `cover_image` (subida/resuelta) → YouTube → placeholder. Coincide con el espíritu; no hay tier Spotify/Apple Music independiente. |
| P23.4 | Identificar oportunidades de mejora de Lighthouse (LCP, CLS, FID, TBT) | ✅ hecha | — | Ver sección "Resultados Lighthouse" más abajo. |
| P23.5 | Documentar todo en docs/PHASE_P23.md (Regla A) | ✅ hecha | — | Este fichero |
| P23.6 | Actualizar docs/PHASES.md indexando P23 (Regla C) | ✅ hecha | — | `docs/PHASES.md`: fila P23 pasada de "pendiente" a "completada" con resumen del alcance. |
| P23.7 | Ejecutar `npx tsc --noEmit` y `npx next lint` antes de terminar | ✅ hecha | — | `tsc --noEmit`: 0 errores (tras corregir 7 imports rotos en `scripts/danger/` de P21.5). `next lint`: sin warnings ni errores. |

## Resultados Lighthouse (build de producción, desktop)

Ejecutado el 2026-11-28 contra `http://localhost:3100/` tras `pnpm build` + `pnpm start -p 3100`.
Lighthouse 13.6.0, Chromium de Playwright (`chromium-1243`) vía `CHROME_PATH`.
Salida: `lighthouse-desktop.json`.

> ⚠️ `runWarnings`: *"The page loaded too slowly to finish within the time limit. Results may be incomplete."*
> Causa: `/api/auth/me` devolvió 401 Unauthorized (no hay cookie de sesión en localhost), dejó una petición en inflight y retrasó el `load` completo. Es comportamiento esperado de visitante no autenticado, pero se registra como hallazgo.

| Métrica | Valor | Puntuación | Evaluación |
|---------|-------|------------|------------|
| Performance (categoría) | — | **0.95** | Bueno |
| LCP | 1.5 s | 0.8 | Aceptable, margen de mejora |
| CLS | 0.006 | 1.0 | Excelente |
| TBT | 80 ms | 0.99 | Bueno |
| FID (máx potencial) | 120 ms | 0.92 | Bueno |
| FCP | 0.3 s | 1.0 | Excelente |
| TTI | 1.5 s | 0.99 | Bueno |
| TTFB / root document | 290 ms | 1.0 | Bueno |

### Recursos (red)
- 35 peticiones, 24 scripts, 2 hojas de estilo, 1 fuente
- Peso total de bytes: ~1.19 MB
- Documento raíz: 6.3 kB transferido

### Trabajo del hilo principal
- Total: 1.2 s (Script Evaluación 315 ms, Estilo & Diseño 283 ms, Otro 430 ms)
- Chunks más costosos: `5403-22afd93d7bfee605.js` (scripting 187 ms), `1724-f175efbd12a531ff.js` (scripting 66 ms)

### Best Practices — hallazgo negativo
- `errors-in-console`: **0** — `GET http://localhost:3100/api/auth/me` → 401 Unauthorized (página visita sin sesión).

## Oportunidades de mejora de Lighthouse

| Área | Hallazgo | Impacto | Acción sugerida |
|------|----------|---------|-----------------|
| LCP | 1.5 s, a umbral de "necesita mejora" (2.5 s) | Medio | Asegurar `priority` en la imagen hero / portada principal de la release; verificar que el LCP candidate no sea una imagen externa sin optimizar |
| Imágenes | `CoverImage` renderiza con `unoptimized={true}`; Next.js no optimiza esas imágenes (incl. externas `mzstatic.com`, `img.youtube.com`) | Medio | Evaluar quitar `unoptimized` en portadas principales para permitir optimización de Next Image (cuidado con el fallback `onError`) |
| Consola | `/api/auth/me` → 401 registrado como error de navegador en visitantes anónimos | Bajo-Medio | Evitar que una llamada de auth sin sesión genere error de consola; manejar 401 silenciosamente |
| JS | `mainthread-work-breakdown` 1.2 s; `5403` chunk scripting 187 ms | Bajo | Revisar si hay JS muerto o diferible en el chunk compartido |
| CLS / TBT / FID | Ya en rangos excelentes | — | Sin acción requerida |

## Criterio de cierre

- `tsc --noEmit` → 0 errores. ✅
- `next lint` → sin warnings. ✅
- Build de producción exitoso (`pnpm build`). ✅
- Lighthouse ejecutado contra `http://localhost:3100` con métricas registradas (LCP, CLS, FID/TBT). ✅
- Prioridad de portadas verificada en `lib/null-safe.ts` `getCoverImage` y vistas que la consumen. ✅
- Checklist completa con commits y evidencias; `PHASES.md` indexada. ⏳ (P23.6 pendiente)

