# horizon-sever

Rama por defecto en GitHub: `main`. `master` está obsoleta: no se trabaja ni se abren PR contra ella.

## Proyecto

API del juego (NestJS). En local corre en el puerto 3010: `PORT=3010 pnpm start`.

- `pnpm dev` · `pnpm build` · `pnpm lint` · `pnpm test` · `pnpm test:e2e`
- Borrado lógico con `deletedAt`. Renombrar columnas necesita una migración escrita a mano.
- Los nombres de query params siguen a la librería del cliente; no cambiarlos solo en un lado.
- No subir credenciales ni `.env`.
- Montar en local: pasos en `README.md`. `config.yaml` no va en git; su plantilla es `config.example.yaml`. Si añades una clave a `config.yaml`, añádela también a `config.example.yaml` (sin contraseñas reales).
- Las imágenes subidas desde el dashboard se guardan en `public/images/` y hay que commitearlas.

### Código viejo en `master`

`master` guarda 31 commits de 2022 (de `SitoNumbis/horizon-sever`) que no se pasaron a `main`: batallas, chat y mensajes por sockets, ventajas, defensas, barcos, flujo de elegir nación, base de datos en español, logout. Están obsoletos, pero ante cualquier duda sobre cómo funcionaba algo de eso, revisar ahí:

```sh
git log --oneline main..origin/master
git show origin/master:<ruta>
```

## Trabajo en equipo (Claude Code y Codex)

En este repo trabajan dos personas: una con Claude Code y otra con Codex. Las dos leen este fichero (`CLAUDE.md` solo lo importa), así que las reglas van aquí.

- Nunca se hace push directo a la rama por defecto: rama propia + PR, y la PR la mergea una persona, no el agente.
- Nombres de rama: `<tipo>/<tema>` (p. ej. `feat/armoury-panel`, `fix/login-loop`). Una rama por tarea; no se reutiliza la rama de otro.
- Antes de empezar: `git fetch -p` y partir de la rama por defecto actualizada. Si la rama vive varios días, rebase sobre ella antes de abrir la PR.
- Commits semánticos (`feat:`, `fix:`, `refactor:`, `chore:`…), en inglés, pequeños.
- PR mergeada con `--merge --delete-branch` (nunca squash).
- No hay que reescribir historia ya subida (`push --force` solo sobre tu propia rama y avisando).
- Gestor de paquetes: `pnpm` (no `npm` ni `yarn`; no subir otros lockfiles).

## Pull requests

- Usar la plantilla `.github/pull_request_template.md`. Con `gh pr create --body` no se aplica sola: copiarla y rellenar todas sus secciones.
- Escribir para una persona: frases cortas y concretas, sin relleno ni listas de ficheros tocados.
- "Cómo probarlo" son pasos que se puedan seguir tal cual (ruta, botón, dato de prueba, resultado esperado).
- Marcar solo los checks que se corrieron de verdad; no inventar pruebas.

## Al terminar

1. Volver a la rama por defecto, `git fetch -p`, `git pull --ff-only`, borrar la rama local ya mergeada.
2. Correr el build para confirmar que compila.
3. Borrar lo regenerable: `node_modules`, `dist`, `.DS_Store`, ficheros temporales.
