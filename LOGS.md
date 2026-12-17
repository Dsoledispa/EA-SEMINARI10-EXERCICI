# LOGS

Bitácora del repo de orquestación del Seminario 10: lo que se ha hecho, las decisiones tomadas y qué
prompts de IA se han usado.

## Bitácora

### 2026-12-17 · Ejercicio: imágenes construidas en local

Enunciado: generar las imágenes en local, ejecutar los contenedores en local y grabar un vídeo con las
imágenes, los contenedores y una demo de lo que funciona.

#### Análisis (punto de control)

- Prompt: «Leer el README y el compose de este repo y los Dockerfiles de los tres repos de las apps.
  Explicar cómo está montado hoy el sistema, en qué consiste exactamente el ejercicio y cómo
  desplegarlo, antes de tocar nada».
- Hoy cada app publica su imagen en GitHub Container Registry (ghcr.io) desde su workflow de CI, en cada
  push a `main`, y `docker-compose.yml` solo las descarga. El ejercicio consiste en construir esas tres
  imágenes en la propia máquina, a partir del código de los repos, y levantar el compose con ellas.
- Los tres Dockerfiles son multi-stage: los frontends compilan con `node:24-alpine` y sirven los
  estáticos con `nginx:1.29-alpine`; el backend compila TypeScript y la imagen final solo lleva las
  dependencias de producción.
- No hace falta tocar ningún repo de app.

#### Ejecución

- Prompt: «Hacer el ejercicio tal cual, sin añadir nada más: construir las imágenes en local, levantarlo
  todo, probarlo y decir qué ficheros se han tocado».
- `docker-compose.local.yml` (nuevo): se suma a `docker-compose.yml` y, para `api`, `angular` y `react`,
  cambia la imagen de ghcr.io por un `build:` desde `../EA-Seminari10-DevOps-Backend`, `../DEVOP` y
  `../EA-Seminari10-DevOps-React`, con las etiquetas `seminario10/<servicio>:local`. El compose original
  queda igual, así que `docker compose up -d` sigue usando ghcr.io.
- README: sección «Construir y levantar en local» con los comandos en orden.
- `.env` creado a partir de `env.example` con secretos aleatorios; no se versiona.
- Verificación:
  - `docker images`: `seminario10/api:local`, `seminario10/angular:local` y `seminario10/react:local`.
  - `docker compose ps`: los cuatro contenedores arriba, y ninguna imagen descargada de ghcr.io.
  - Seed: 2 usuarios, 12 autores y 12 libros en `seminari7`.
  - `/api-docs` responde 200; login de `admin@example.com` correcto contra la API y en el backoffice
    Angular, que muestra los autores.
  - Persistencia: un autor creado antes de `docker compose down` sigue ahí después de `up -d` (sin `-v`).
- Limitaciones de las apps, fuera del alcance del ejercicio:
  - El backoffice React no tiene login ni envía token, y la API exige JWT en `/authors` y `/books`: la
    página carga pero muestra «Falta el token». Pasa igual con la imagen de ghcr.io (es el mismo código).
  - Los nginx de los frontends no tienen la regla de SPA: abrir o recargar una ruta interna (por ejemplo
    `/authors`) da 404. Navegando desde la portada funciona.
