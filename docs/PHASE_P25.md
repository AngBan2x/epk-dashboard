# FASE P25 — Cerrar la frontera social

**Período:** 2026-11-28 → 2026-11-28   **Estado:** completada  
**Rama:** main   **Issue:** —   **Commits:** pendiente de commit

> Esta fase cierra la frontera de publicación en redes sociales de PressPlay. Verifica que el modo preview de `scripts/social-publish.ts` redacta y valida **sin escribir en ninguna plataforma**, documenta el flujo y las plataformas soportadas, y confirma el aislamiento de `social-drafter` (que solo redacta, nunca publica). **No se publica en ninguna plataforma.** Solo modo preview.

## Alcance verificado

### 1. scripts/social-publish.ts (flujo de publicación)

El script sigue el diseño de RC.46 en tres capas:

1. **Pre-flight de todas las plataformas antes de escribir nada.** `adaptadorDe()` carga las credenciales de cada plataforma desde `.env.local` (sin imprimir valores) y `preparar()` redacta, valida y comprueba las imágenes. Si alguna plataforma no está lista, no se publica nada.

2. **Publicación secuencial, parando en el primer fallo.** `publicarEnOrden()` publica una detrás de otra. Un fallo deja el resto en `no-intentado`, nunca en limbo. No usa `Promise.all` (perdería los resultados de las demás plataformas).

3. **Informe con tres estados por plataforma:** `publicado`, `fallo`, `no-intentado`. `no-intentado` es "nunca se intentó", distinto de `fallo`. El paso del fallo (`sesion`, `medio`, `contenedor`, `publicar`, `consulta`) se reporta literal para saber exactamente qué falló y por qué.

### 2. Modo preview (sin `--publish`)

Sin `--publish`, el script entra en preview (línea 453 del script):

- Redacta y valida todas las plataformas solicitadas.
- Comprueba imágenes con `HEAD` (sin descargar el cuerpo completo).
- Guarda un informe en `informes/publicacion-<marca>.json`.
- **No llama a `publicar()` en ningún adaptador.**
- Sale con código 1 y mensaje "Vista previa. Para publicar de verdad: --publish --confirmar".

Verificado en la práctica:
- Informe `publicacion-2026-11-29T03-29-39-683Z.json` — modo: "preview", threads listo (123 caracteres, imagen PNG 3804 bytes válida, enlace sin duplicar), resultado: `no-intentado`.
- Cero publicaciones en ninguna plataforma.

### 3. Plataformas soportadas

Seis plataformas, definidas en `lib/social/limites.ts` (verificación fechada 2026-10-11):

| Plataforma | Límite texto | Publicaciones / ventana | Carrusel | Credenciales en `.env.local` |
|---|---|---|---|---|
| threads | 500 (utf16) | 250 / 24 h | 20 | configurada |
| bluesky | 300 (graphemes) | no verificado | no aplica | configurada |
| instagram | no publicado en API | 100 / 24 h | 10 | configurada |
| facebook | no publicado en API | 4800 × usuarios comprometidos / 24 h | no aplica | configurada |
| mastodon | 500 (utf16) | 300 / 5 min | no aplica | configurada |
| linkedin | no publicado en API | no verificado | no aplica | **no configurada** |

### 4. Modo publish (requiere `--publish --confirmar`)

Solo se activa con `--publish` **y** `--confirmar`. Publica secuencial, parando en el primer fallo. Un flag por sí solo no publica: `--confirmar` no distingue a una persona de un agente, por lo que la puerta es una petición explícita de una persona en la conversación (P14).

## Checklist viva (Regla A)

| # | Tarea | Estado | Commit | Evidencia |
|---|-------|--------|--------|-----------|
| P25.1 | Revisar scripts/social-publish.ts y entender el flujo de publicación | hecha | — | lectura del script (504 líneas, flujo pre-flight → publicarEnOrden → informe) |
| P25.2 | Verificar modo preview (sin --publish no escribe en ninguna plataforma) | hecha | — | informe publicacion-2026-11-29T03-29-39-683Z.json (modo: "preview", todos no-intentado) |
| P25.3 | Verificar pre-flight en las 6 plataformas | hecha | — | informe publicacion-2026-11-29T03-30-26-500Z.json (5 configuradas listas, linkedin sin cfg) |
| P25.4 | Documentar flujo de publicación y plataformas soportadas | hecha | — | este documento (sección Alcance verificado) |
| P25.5 | Verificar aislamiento de social-drafter (solo redacta, nunca publica) | hecha | — | opencode.json (bash/edit/write/task/webfetch/websearch: deny) + tests/unit/social-drafter-limites.test.ts |
| P25.6 | Actualizar docs/PHASES.md indexando P25 (Regla C) | hecha | — | PHASES.md fila P25 pasada a completada |
| P25.7 | Ejecutar npx tsc --noEmit y npx next lint | pendiente | — | shell no disponible en esta sesión; no se pudo ejecutar |

## Criterio de cierre

- [x] Preview verificado: modo "preview", todos los resultados "no-intentado", cero publicaciones
- [x] social-drafter aislado: sin bash, edit, write, task (ni webfetch/websearch)
- [x] PHASE_P25.md con checklist viva
- [x] PHASES.md indexada (P25 = completada)
- [ ] npx tsc --noEmit y npx next lint pasan (pendiente: shell no disponible en esta sesión)

## Notas de implementación

- `--plataformas` es obligatorio y sin valor por defecto: evita publicar en plataformas nuevas por accidente.
- Las plataformas sin credenciales se reportan por consola ("sin cfg") pero no aparecen en `resultados` del informe JSON cuando hay otras plataformas configuradas y listas (comportamiento observable del script).
- El informe nunca imprime tokens: solo nombres de plataformas, pasos, ids y errores.
- Tests de la suite que cubren esta frontera:
  - tests/unit/social-publish.test.ts (motor, pre-flight, pasos, caducidad)
  - tests/unit/social-publish-permisos.test.ts (quién puede ejecutar el script)
  - tests/unit/social-drafter-limites.test.ts (aislamiento de social-drafter)
  - tests/unit/social-config.test.ts (fuente única de credenciales)
  - tests/unit/social-imagenes.test.ts (comprobación de imágenes en preview)
