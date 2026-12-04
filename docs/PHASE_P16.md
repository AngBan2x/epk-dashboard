# FASE P16 — El portal de envíos `/submissions`

**Período:** implementado → 2026-11-27   **Estado:** completada  
**Rama:** main   **Issue:** —   **Commits:** `2c1bc76` (infra), `54fab65` (docs P20/21), `a42055f` (cierre P20)

> Esta fase se documenta **después de implementada**: la funcionalidad ya estaba en
> `main` antes de que se escribiera este fichero. `app/submissions/page.tsx` (la UI),
> `app/api/submissions/route.ts` (la API) y `lib/artist-promotion.ts` (la lógica de
> promoción) ya existían. Lo que faltaba era el documento de fase: por qué existe,
> cómo fluye el dato y por qué **no** se toca `/api/releases` ni `/api/shows`.

## Por qué existe esta página

El flujo de promoción de `subscriber` → `artist` estaba muerto en la práctica aunque
TODO el backend estuviera escrito y funcionando:

- `POST /api/submissions` solo exige sesión, toma el `userId` de la sesión (nunca de
  un header falsificable), fuerza `status: "pending"` y escribe en `track_submissions`.
- `createArtistProfileForUser` (`lib/artist-promotion.ts:208`) ya sabe crear la fila
  en `artists` cuando el admin aprueba.
- `userHasApprovedContent` (`lib/artist-promotion.ts:129`) lee `track_submissions` y
  dispara la promoción.

Lo que faltaba era la UI: esta página no existía y ningún cliente hacía POST a
`/api/submissions`. El único `fetch("/api/submissions")` del repo era el GET del
admin (`app/admin/page.tsx:239`). Un suscriptor que entraba a crear un release por
`/releases/new` recibía un 403 de `POST /api/releases` (exige rol admin/artist) y
de `/api/shows` (idem), sin ninguna ruta alternativa a la que ir.

## La promoción vía show es estructuralmente imposible

No es un bug pendiente de arreglar aquí, y **NO se debe "arreglar" cerrando más
endpoints**. En `lib/artist-promotion.ts`:

- `userHasApprovedContent` (`:129-151`) solo mira `track_submissions` para el caso
  subscriber.
- Para shows exige `getArtistByUserId(userId)` (`:141`), que un subscriber no tiene
  porque la fila en `artists` se crea precisamente como efecto de la promoción: no
  hay perfil de artista que pueda tener un show aprobado antes de ser artista. Es
  un círculo vicioso, no un hueco.

Conclusión: **solo un track submission puede promover**. Por eso este portal es de
tracks. Queda escrito aquí para que nadie lo descubra por el camino difícil, ni lo
"solucione" aflojando el rol de `POST /api/shows` — eso escribiría filas `pending`
en `shows` sin disparar la promoción y reabriría la superficie de escritura que P6
cerró.

## Por qué NO se aflojó `/api/releases` ni `/api/shows`

Habría sido el arreglo de dos líneas y el error: la promoción seguiría sin
dispararse (sus lecturas no miran `tracks` ni `shows`), y además dejaría filas
`pending` en las tablas del catálogo en vez de en la cola de revisión de
`track_submissions`, que es donde la revisión vive.

## La decisión de seguridad que no se ve

`app/api/submissions/route.ts:27-31` no hace `session.role || "artist"`. Un token al
que le falte el rol (o con un valor corrupto) llegaría a esta ruta como si fuera
artista, y en el `GET` eso abre la rama de admin: `isAdmin` compara contra `"admin"`,
así que ahí el daño era nulo. Pero es una bomba de relojería: en cuanto esta ruta
comprobara el rol en algún punto —y P16 la acaba de convertir en el portal de
entrada de todo suscriptor— el valor inventado pasa a ser el que decide. Un default
permisivo no es un default, es una falta.

## Checklist

| # | Tarea | Estado | Commit | Evidencia |
|---|-------|--------|--------|-----------|
| P16.1 | `POST /api/submissions`: session-only, `userId` de la sesión, `status: "pending"`, escritura en `track_submissions` | ✅ hecha | — | `app/api/submissions/route.ts:157-181` |
| P16.2 | UI del portal: formulario con iTunes, lista de envíos propios, estados pendiente/aprobado/rechazado/revisión | ✅ hecha | — | `app/submissions/page.tsx` |
| P16.3 | `userHasApprovedContent` detecta submission aprobada y dispara promoción vía `lib/artist-promotion.ts` | ✅ hecha | — | `lib/artist-promotion.ts:129-151`, aprobaciones en `POST /api/admin/approvals/[id]` |
| P16.4 | No se aflojó `/api/releases` ni `/api/shows` para suscriptores | ✅ hecha | — | Decisión documentada en el comentario de cabecera de `app/submissions/page.tsx` |

## Criterio de cierre

Un suscriptor entra a `/submissions`, envía un track, el admin lo aprueba desde la
consola de aprobaciones, y la cuenta pasa a `artist` con perfil en `artists`. Todo el
backend ya existía; P16 puso la puerta por la que entra el suscriptor.
