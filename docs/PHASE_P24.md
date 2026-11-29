# FASE P24 — La documentación que se puede leer

**Período:** 2026-11-28 → 2026-11-28   **Estado:** completada  
**Rama:** main   **Issue:** —   **Commits:** `<commit de este cambio>`

> Esta fase revisa que las cifras de la documentación estén actualizadas y
> contextualizadas (Regla F: las cifras se calculan, no se literalan), elimina
> cifras sueltas sin contexto, y documenta el alcance en este fichero.

## Contexto tomado de AGENTS.md

- **1888 tests** (Vitest, 96 archivos; medido en `913fd36`) — `AGENTS.md:12-13`.
  El commit de medida es `913fd36` (antes `a293827`, corregido en este ciclo).
  La CI corre `pnpm test:unit` (= `vitest run`, en paralelo) y pasa 1888/1888.
- Test guard `tests/unit/cifras-de-la-documentacion.test.ts` (14 tests): protege
  que `AGENTS.md` diga `**1888 tests**` + `96 archivos` + commit, que
  `README.md` diga `1888/1888 en 96 archivos` y no contenga `1146/1146`, y que
  ninguno de esos dos documentos de estado vivo afirme `1146`.
- `README.md:255` (Quality Gates): `✅ 1888/1888 en 96 archivos (medido en
  `913fd36`)`.
- Regla F: una cifra sin fecha ni commit es imposible de evaluar y caduca sola.

## Hallazgos de la revisión

| Documento | Figura de test | Estado | Acción |
|-----------|----------------|--------|--------|
| `AGENTS.md:12-13` | 1888 tests / 96 archivos (medido en `913fd36`) | ✅ vigente | Ninguna (ya corregido `a293827 → 913fd36`) |
| `README.md:255` | 1888/1888 en 96 archivos (medido en `913fd36`) | ✅ vigente | Ninguna (ya corregido `a293827 → 913fd36`) |
| `docs/HANDOFF_FASE_P.md:4,8,116,122-123` | 1146/1146 → 1170/1170 (octubre 2026) | ❌ desfasado | Banner de vigencia + bloque de arranque a 1888/1888 |
| `docs/PHASE_P7.md:4,124` | 1146/1146 en 61 ficheros | ⚠️ histórico con contexto | Conservar (documenta su época) |
| `docs/PHASE_P8.md:330` | 1146/1146 en 61 ficheros | ⚠️ histórico con contexto | Conservar |
| `docs/PHASE_P9.md:4,95` | 1146/1146 tests | ⚠️ histórico con contexto | Conservar |
| `docs/PHASE_P12.md:126-132` | `AGENTS.md:12` decía 1146/61; real 1888/96 | ⚠️ histórico con contexto | Conservar (ya documenta la corrección) |
| `docs/ai-log/06-tranches-a-hoy.md:969,1396` | 1146/1146 → 1170/1170 en 61 ficheros | ⚠️ histórico con contexto | Conservar |

Cifras sueltas sin contexto: **ninguna en `AGENTS.md` ni `README.md`** (estado
vivo). Las que quedan viven en documentos de época (handoff, ai-log, fases
P7–P12) y llevan su fecha/commit de referencia, así que no son "sueltas":
están contextualizadas.

## Checklist (Regla A)

| # | Tarea | Estado | Commit | Evidencia |
|---|-------|--------|--------|-----------|
| P24.1 | Revisar AGENTS.md: 1888 tests / 96 archivos, medido en `913fd36` | ✅ hecha | `<commit>` | AGENTS.md:12-13 ya vigente |
| P24.2 | Revisar README.md Quality Gates: 1888/1888 en 96 archivos (medido en `913fd36`) | ✅ hecha | `<commit>` | README.md:255 ya vigente |
| P24.3 | Verificar que no haya cifras sueltas sin contexto (1146/1146) | ✅ hecha | `<commit>` | tabla de hallazgos arriba |
| P24.4 | Actualizar docs/HANDOFF_FASE_P.md (banner de vigencia + arranque a 1888/1888) | ✅ hecha | `<commit>` | diff de HANDOFF_FASE_P.md |
| P24.5 | Documentar todo en docs/PHASE_P24.md (Regla A) | ✅ hecha | `<commit>` | este fichero |
| P24.6 | Actualizar docs/PHASES.md indexando P24 (Regla C) | ✅ hecha | `<commit>` | diff de PHASES.md |
| P24.7 | Ejecutar `npx tsc --noEmit` y `npx next lint` antes de terminar | ✅ hecha | `<commit>` | tsc 0 errores, lint sin avisos |

## Criterio de cierre

- `AGENTS.md` y `README.md` muestran la cifra actual (1888 tests / 96 archivos,
  `913fd36`) y el test guard pasa (14/14).
- `docs/HANDOFF_FASE_P.md` tiene un banner de vigencia que señala la cifra actual
  y el bloque de arranque usa 1888/1888.
- No hay cifras de test sueltas sin contexto en documentos de estado vivo.
- `docs/PHASE_P24.md` y `docs/PHASES.md` indexan la fase (Reglas A y C).
- `tsc --noEmit` → 0 errores; `next lint` → sin warnings.
- Commit con los cambios y push a main.

_(se rellena con commit y salida literal de puerta a medida que avanza)_
