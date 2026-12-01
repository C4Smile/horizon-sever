# horizon-sever

API del juego Horizon (NestJS + MySQL). La usan `horizon-browser-game` y `horizon-dashboard`.

## Montar en local

Necesitas Node, pnpm y MySQL 9.

1. Crea la base de datos:

   ```sh
   mysql -u root -p -e "CREATE DATABASE horizon"
   ```

2. Copia la configuración y pon tu usuario y contraseña de MySQL en `db`:

   ```sh
   cp config.example.yaml config.yaml
   ```

   `config.yaml` no se sube a git: lleva tu contraseña.

3. Instala y arranca el server una vez. Al arrancar crea todas las tablas solo:

   ```sh
   pnpm install
   PORT=3010 pnpm start
   ```

   Cuando veas `Nest application successfully started`, páralo con `Ctrl+C`.

4. Carga el catálogo del juego (edificios, barcos, cañones, techs, naciones, recursos, imágenes y el admin):

   ```sh
   mysql -u root -p horizon < migrations/003-seed-defaults.sql
   ```

5. Arranca de nuevo con `PORT=3010 pnpm start`.

Para comprobar que funciona:

```sh
curl -X POST localhost:3010/auth/login -H 'content-type: application/json' \
  -d '{"username":"administrador","password":"horizon123"}'
```

Devuelve un `token`. Ese mismo usuario entra al dashboard.

### Migraciones

En una base nueva solo hace falta `003-seed-defaults.sql`. Las demás (`001`, `002`, `004`, `005`) son para actualizar bases creadas antes de septiembre de 2026; en una base nueva `001` falla y el resto no cambia nada.

### Imágenes

Las imágenes del juego están en `public/images/` y van en git. Las que se suben desde el dashboard también se guardan ahí: hay que commitearlas para que el resto del equipo las tenga.

## Comandos

- `pnpm dev`: arranca con recarga automática.
- `pnpm build`: compila.
- `pnpm lint`: revisa y corrige el estilo.
- `pnpm test` y `pnpm test:e2e`: pasan los tests.
