# Fotos boda N & S · 12·12·2026

Web para que los invitados suban fotos y vídeos (calidad original, hasta 2 GB por archivo) escaneando un QR.
Web estática en GitHub Pages (`index.html`) + Cloudflare Worker (`worker.js`) + bucket R2 `boda-ns-fotos`.

## Cómo funciona

1. El navegador del invitado genera una **miniatura JPEG de unos 480 px** (también de los vídeos).
2. Pide al Worker una **URL firmada** (`POST /presign`) y sube el **original directamente a R2**. El archivo no pasa por el Worker, así que no hay límite de 100 MB.
3. Registra la subida (`POST /register`), enviando la miniatura, el autor y el comentario. Desde ese momento aparece en la galería.
4. La galería solo descarga miniaturas, unos 40 KB cada una. El original se abre al tocar la foto y se puede descargar.

Estructura del bucket:

```
fotos-boda/originals/<id>_<nombre>   ← archivos originales (los tuyos)
fotos-boda/thumbs/<id>.jpg           ← miniaturas + metadatos (autor, comentario)
```

## Despliegue en Cloudflare (una sola vez)

### 1. Binding y secretos del Worker
Ve a **Workers & Pages → proud-poetry-a0c7 → Settings**.

- **Bindings → Add → R2 bucket**: Variable name `BUCKET`, bucket `boda-ns-fotos`.
- **Variables and Secrets** (todas de tipo **Secret**):
  - `R2_ACCESS_KEY_ID`: ya existe.
  - `R2_SECRET_ACCESS_KEY`: ya existe.
  - `R2_ENDPOINT`: ya existe. Tiene la forma `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`.
  - `ADMIN_SECRET`: nuevo. Usa una contraseña larga (mínimo 8 caracteres) y **no la escribas en ningún sitio del repo**.

El token de R2 (`R2_ACCESS_KEY_ID`) debe tener permiso **Object Read & Write** sobre el bucket.

### 2. Código del Worker
**Edit code** → borra todo → pega el contenido de `worker.js` → **Deploy**.

Para comprobarlo, abre `https://proud-poetry-a0c7.salherm1.workers.dev/`. Debe responder:
`"config":{"bucketBinding":true,"s3Keys":true,"adminSecret":true}`.

### 3. Política CORS del bucket R2
Ve a **R2 → boda-ns-fotos → Settings → CORS Policy → Edit** y pega:

```json
[
  {
    "AllowedOrigins": ["https://salherm1.github.io"],
    "AllowedMethods": ["PUT", "GET", "HEAD"],
    "AllowedHeaders": ["content-type"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3600
  }
]
```

### 4. Borrar los archivos de prueba antiguos
En **R2 → boda-ns-fotos → Objects**, selecciona lo que haya suelto en `fotos-boda/` (las subidas antiguas de prueba) y pulsa **Delete**. La nueva galería ya no las muestra, porque solo lista `fotos-boda/thumbs/`.

### 5. Comprobación final
Abre `https://salherm1.github.io/fotos-boda-ns/?test=1`.

- Deben salir **9 ✅** y T10 saltado.
- Entra como admin (⚙) y recarga con `?test=1`. Así T10 también hace una subida real a R2 y la borra al terminar: deben salir **10 ✅**.

## Admin
Botón ⚙ (abajo a la derecha) → contraseña `ADMIN_SECRET`. Así aparecen la ✕ en cada miniatura y el botón «Eliminar» en la vista ampliada. Al borrar se eliminan el original y la miniatura.

## Descargar todo después de la boda
Desde el panel de R2 puedes descargar archivo a archivo. Para bajarlo todo de golpe:

```
rclone copy r2:boda-ns-fotos/fotos-boda/originals ./boda
```

Configura `rclone` con las mismas claves S3.

## Costes
El plan gratuito de Workers es suficiente. En R2 se incluyen 10 GB-mes gratis. Por encima se paga unos 0,015 $/GB-mes, con descargas gratis: por ejemplo, 60 GB ≈ 0,75 $/mes mientras estén guardados.

## Tests (local)
La carpeta `tests/` contiene:

- `sig.test.mjs`: la firma SigV4 coincide con la del SDK oficial de AWS (`@smithy/signature-v4`).
- `api.test.mjs`: 34 tests del Worker sobre Miniflare (R2 simulado) más un emulador S3 que verifica las firmas y aplica la misma política CORS.
- `e2e.test.mjs`: 35 tests de navegador (Chromium con Playwright) emulando iPhone SE/13/15 Pro Max, Pixel 7, Galaxy S9+, iPad Mini y escritorio, en es/ca/en.

```
cd tests && npm install && node run-mf.mjs &      # Worker + R2 + S3 simulados en :8787
python3 -m http.server 8080 --directory ..        # la web en :8080
node api.test.mjs && DEVICE="iPhone 13" node e2e.test.mjs
```
(Requiere `127.0.0.1 api.localhost s3.localhost` en `/etc/hosts` y los fixtures descritos en `e2e.test.mjs`).
