# Changelog

Cambios de la API, el más reciente primero. Versionado semántico (`vMAJOR.MINOR.PATCH`).

## v0.16.0

Solo añade una operación y un esquema respecto a v0.15.0 (sin cambios incompatibles).

Descargas para escuchar sin conexión (VIBR2-1224). Requiere sesión.

- `getTrackDownload` (`GET /v1/tracks/{id}/download`, 200): devuelve `DownloadResponse` (`url`, `expiresAt`, `availableUntil`). `url` es una URL firmada de corta duración al FLAC completo.
- `availableUntil` es `null` si la pista o su álbum están comprados, y el fin del periodo pagado si el acceso viene de la suscripción. Pasado ese instante, el cliente debe volver a consultar antes de reproducir la descarga.
- 403 `urn:vibra:problem:download-locked` sin derecho a la pista (sin vista previa). 404 si la pista no existe o no tiene audio completo.

## v0.15.0

Solo añade operaciones, esquemas y respuestas respecto a v0.14.0 (sin cambios incompatibles).

Ingesta de audio (VIBR2-1200). Solo para cuentas administradoras: las demás reciben 403.

- `createIngestJob` (`POST /v1/ingest-jobs`, 201): `{ trackId }` de una pista sin audio. Devuelve `CreateIngestJobResponse` (`id`, `trackId`, `status`, `uploadUrl`, `uploadExpiresAt`). El FLAC se sube a `uploadUrl` con `PUT` y `Content-Type: audio/flac`, sin pasar por la API.
- `completeIngestUpload` (`POST /v1/ingest-jobs/{id}/complete`, 200): confirma la subida y deja el trabajo en cola. Repetirlo es seguro.
- `getIngestJob` (`GET /v1/ingest-jobs/{id}`, 200): `IngestJobResponse` (`id`, `trackId`, `status`, `errorMessage`).
- `IngestJobStatus`: `AwaitingUpload`, `Queued`, `Processing`, `Succeeded`, `Failed`.
- 404 si la pista o el trabajo no existen; 409 si la pista ya tiene audio, ya hay un trabajo en curso, el archivo falta o es demasiado grande, o el trabajo falló.
- `trackId` figura como anulable en el cuerpo, pero es obligatorio.

## v0.14.0

Solo añade operaciones y esquemas respecto a v0.13.0 (sin cambios incompatibles).

Biblioteca e historial (VIBR2-1210). Todas las operaciones requieren sesión y solo alcanzan los datos del usuario. Las listas usan `limit` y `cursor`.

- **Listas:** `listPlaylists`, `createPlaylist` (201), `getPlaylist`, `renamePlaylist` y `deletePlaylist` (204) en `/v1/me/playlists`. Devuelven `PlaylistResponse` (`id`, `name`, `trackCount`). `name` es obligatorio y admite hasta 100 caracteres.
- **Pistas de una lista:** `listPlaylistTracks`, `addPlaylistTrack` (201; 409 al superar las 1000 entradas), `movePlaylistTrack` (204; `position` desde 0, más allá del final deja la entrada la última) y `removePlaylistTrack` (204) en `/v1/me/playlists/{id}/tracks`.
  - `PlaylistEntryResponse` es `{ id, track }`. Una pista puede repetirse: cada entrada tiene su propio `id`.
- **Me gusta:** `listLikedTracks` (`PageOfTrackResponse`, de la más reciente a la más antigua), `likeTrack` y `unlikeTrack` (204, idempotentes) en `/v1/me/likes`.
- **Historial:** `recordPlay` (204; `trackId` y `playedMs`, de 0 a 86 400 000) y `listPlayHistory` (`PlayEventResponse`: `id`, `track`, `playedAt`, `playedMs`) en `/v1/me/history`.
- La lista o la entrada de otro usuario responde 404. Las pistas que dejan de verse se omiten: una página puede traer menos elementos que `limit` y aun así tener `nextCursor`. `trackCount` sí las cuenta.
- `trackId`, `playedMs` y `position` figuran como anulables en los cuerpos, pero son obligatorios: sin ellos la respuesta es 400.

## v0.13.0

Solo añade dos operaciones respecto a v0.12.0 (sin cambios incompatibles).

- **Catálogo** (requiere sesión): listas para los estantes de Inicio (VIBR2-1186), con los parámetros `limit` y `cursor` y las mismas respuestas que `listAlbums` y `listArtists`. Admiten `ETag`.
  - `listNewReleases` (`GET /v1/albums/new-releases`): álbumes por fecha de salida, del más reciente al más antiguo. Devuelve `PageOfAlbumResponse`, con `isLocked`.
  - `listFeaturedArtists` (`GET /v1/artists/featured`): artistas según la fecha de su álbum más reciente. Los que solo aparecen en créditos van al final. Devuelve `PageOfArtistResponse`.

## v0.12.0

Solo añade una operación y un esquema respecto a v0.11.0 (sin cambios incompatibles).

- **Catálogo** (requiere sesión): `search` (`GET /v1/search`) busca artistas, álbumes y pistas sin distinguir mayúsculas ni tildes (la `ñ` coincide con la `n`). Artistas por nombre; álbumes y pistas por título.
  - Parámetros: `q` (obligatorio, de 2 a 100 caracteres), `limit` (máximo por tipo, 1–20, 5 por defecto), `type` (`artist`, `album` o `track`) y `cursor` (requiere `type`).
  - Respuesta `SearchResponse`: `artists`, `albums` y `tracks`, cada uno una página `{ items, nextCursor }` con los esquemas del catálogo, incluidos `isLocked` e imágenes. Con `type`, los otros dos grupos llegan vacíos.
  - Orden: coincidencia exacta, después las que empiezan por el texto y después el resto.
  - Responde 400 (parámetro desconocido, repetido o no válido, o `cursor` que no corresponde a la búsqueda) y 401. Admite `ETag`.

## v0.11.0

Solo añade un campo respecto a v0.10.0 (sin cambios incompatibles: en el documento no se quita ni se cambia ninguna propiedad). Pendiente de confirmar con `oasdiff breaking`.

- **Catálogo:** `ArtistResponse` incluye `image`, una lista de `{ width, url }` (el mismo esquema `CoverImage` de las portadas) o `null`. Es `null` si el artista no tiene imagen o el servidor no tiene configurada la CDN.
  - Aparece dondequiera que haya un artista: `listArtists`, `getArtist`, el `artist` de un álbum y los `artists` de una pista.
  - Anchos por defecto: 300, 600 y 800 px. Los `operationId` no cambian.

## v0.10.0

Solo añade campos respecto a v0.9.0 (sin cambios incompatibles: el diff solo contiene líneas añadidas). Pendiente de confirmar con `oasdiff breaking`.

- **Catálogo** (requiere sesión): `TrackResponse` y `AlbumResponse` incluyen `isLocked` (booleano, obligatorio). Indica si el usuario autenticado no puede reproducir ese contenido completo, para dibujar el candado sin que la app aplique reglas de acceso (decisión 009).
  - Pista: `isLocked` es `false` con una suscripción activa, con la compra de la pista o con la compra de su álbum. Es la misma regla de `getTrackStream`: el candado y el 403 no discrepan.
  - Álbum: `isLocked` es `false` con una suscripción activa o con la compra de ese álbum. Comprar pistas sueltas no lo desbloquea.
  - Operaciones afectadas: `listTracks`, `getTrack`, `listAlbums`, `getAlbum`, `listAlbumTracks` y `listArtistAlbums`. Los `operationId` no cambian.
  - `TrackAlbum` (el álbum dentro de una pista) no lleva `isLocked`: el candado de un álbum se lee de las operaciones de álbum.
- **Cambio de comportamiento:** las respuestas del catálogo ahora dependen del usuario. Su ETag es distinto por usuario y cambia al comprar o al caducar la suscripción; una cuenta borrada recibe 401 también en estas lecturas.

## v0.9.0

Solo añade respecto a v0.8.2 (sin cambios incompatibles: el diff solo contiene líneas añadidas).

- **Billing** (requiere sesión): `listPurchases` (`GET /v1/me/purchases`) lista las compras del usuario autenticado, de la más reciente a la más antigua, con paginación por cursor (`limit` 1–50, `cursor` opaco). Cada elemento trae `purchaseId`, `itemType` (`Track` o `Album`), `itemId` (código público de la pista o del álbum), `priceCents`, `currency` y `purchasedAt` (UTC). Responde 400 (parámetro desconocido o repetido, `limit` fuera de rango, o `cursor` que no es de una compra del usuario, por ejemplo una ya reembolsada) y 401. No devuelve compras reembolsadas.

## v0.8.2

Corrige cómo se declaran las enumeraciones. El JSON que viaja no cambia.

- **Billing:** `PlanInterval` y `SubscriptionStatus` declaran ahora `type: string`. Sin él, swift-openapi-generator no generaba el enum y entregaba un valor libre (`OpenAPIValueContainer`) en el cliente.

## v0.8.1

Corrige cómo se declara un campo anulable. El JSON que viaja no cambia.

- **Billing:** `EntitlementsResponse.subscription` pasa de `oneOf: [null, SubscriptionResponse]` a una referencia a `SubscriptionResponse`, que ahora es `["null", "object"]`. Con la forma anterior, swift-openapi-generator omitía la propiedad en el cliente generado.

## v0.8.0

Solo añade respecto a v0.7.0 (sin cambios incompatibles según `oasdiff`).

- **Billing** (requiere sesión): `registerStoreKitTransaction` (`POST /v1/storekit/transactions`) registra una compra o una suscripción con su pago a partir de `{ productId, transactionId, expiresDate }` y devuelve lo mismo que `getEntitlements`. `expiresDate` es obligatoria en las suscripciones y `null` (u omitida) en las compras. Exige la cabecera `Idempotency-Key` (UUID). Responde 400, 401, 403 (`demo-mode-disabled`: el backend no tiene `Billing:DemoMode=true`), 404 (`product-not-found`), 409 (`duplicate-purchase`) y 422 (`idempotency-key-reused`). La app debe dar por terminada la transacción con 200 y con `duplicate-purchase`.
- **Billing** (requiere sesión): `cancelSubscription` (`DELETE /v1/subscriptions/current`) cancela al final del periodo y devuelve los derechos. Repetirlo no cambia nada. Responde 400 con cualquier parámetro de consulta, 401 y 404 (`no-active-subscription`). No hay reembolsos.
- **Cambio de comportamiento:** en `getEntitlements`, una suscripción cancelada cuyo periodo ya terminó se lee como `Canceled`; sin cancelación, como `Expired`.

Los valores entre paréntesis son el final de `type` (`urn:vibra:problem:…`).

## v0.7.0

Añade una respuesta respecto a v0.6.0. **Cambia el comportamiento:** quien no tiene derecho sobre una pista ya no recibe 200.

- **Reproducción:** `getTrackStream` (`GET /v1/tracks/{id}/stream`) solo devuelve 200 con una suscripción activa o con la compra de la pista o de su álbum. Si no, responde 403 (`urn:vibra:problem:playback-locked`) con el esquema `PlaybackLockedProblemDetails`, que añade `previewUrl`: una URL firmada de corta duración a la vista previa AAC de 30 s. `previewUrl` se omite si la pista no tiene vista previa. El 401 incluye ahora las cuentas que ya no existen.

## v0.6.0

Solo añade respecto a v0.5.0.

- **Billing** (requiere sesión): `getEntitlements` (`GET /v1/me/entitlements`) devuelve `{ hasActiveSubscription, subscription, purchasedTrackIds, purchasedAlbumIds }`. `subscription` es `null` si el usuario nunca se ha suscrito; si no, `{ planId, interval, status, currentPeriodEnd, cancelAtPeriodEnd }`, con `status` `Active`, `Canceled`, `PastDue` o `Expired`. Las listas no se paginan. Responde 400 con cualquier parámetro de consulta y 401 sin sesión válida o si la cuenta ya no existe.

## v0.5.0

Solo añade respecto a v0.4.0.

- **Billing** (requiere sesión): `listPlans` (`GET /v1/plans`) devuelve `{ items }` con los planes de suscripción `{ id, interval, priceCents, currency, storeProductId }`, del más barato al más caro. `interval` es `Monthly` o `Annual`. Es una lista sin paginar. Responde 400 con cualquier parámetro de consulta y 401 sin sesión.

## v0.4.0

Solo añade respecto a v0.3.0.

- **Identidad:** `register`, `login` y `refreshSession` pueden responder 429 (Problem Details, con `Retry-After`) al superar el límite de solicitudes por IP.

## v0.3.0

Solo añade respecto a v0.2.0.

- **Identidad** (requiere sesión): `getCurrentUser` (`GET /v1/me`) devuelve `{ id, email, displayName }`; `id` es el código público del usuario. Responde 401 sin sesión válida o si la cuenta ya no existe.
- **Reproducción** (requiere sesión): `getTrackStream` (`GET /v1/tracks/{id}/stream`) devuelve `{ url, expiresAt }`, una URL firmada de corta duración. Responde 400 con cualquier parámetro de consulta, 401 y 404 si la pista o su audio no están disponibles. El 403 con `previewUrl` todavía no existe.

## v0.2.0

Primera versión generada desde `vibra-backend`. Solo añade respecto a v0.1.0, que no tenía endpoints.

- **Catálogo** (requiere sesión): `listArtists`, `getArtist`, `listArtistAlbums`, `listAlbums`, `getAlbum`, `listAlbumTracks`, `listTracks` y `getTrack`.
  - Las listas usan `limit` (1 a 50; 20 por defecto) y `cursor`, y responden `{ items, nextCursor }`. Los parámetros desconocidos o repetidos dan 400.
  - Todas las lecturas devuelven `ETag` y responden 304 con `If-None-Match`.
  - Álbumes y pistas incluyen `priceCents`, `currency` y `storeProductId`.
- **Identidad:** `register`, `login` y `refreshSession`.
- El documento ya no incluye la descripción provisional de `info`.

## v0.1.0

- Esqueleto inicial del contrato: `openapi.json` (OpenAPI 3.1.0) con el esquema `ProblemDetails`, sin endpoints todavía.
- Reglas de lint en `.spectral.yaml`.
