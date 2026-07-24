# arkiv-providers

`providers.json` para el hot-update de definiciones de trackers de la app Arkiv (on-device).

La app baja este archivo en cada arranque y lo mergea por `id` sobre las definiciones bundled del APK (el remoto gana). Sin red, usa las bundled.

Para arreglar un tracker roto: edita `providers.json` aquí (ajusta el selector / `baseUrl` / `hostAlt` / `enabled`) y haz commit a `main`; los dispositivos lo recogen al siguiente arranque.
