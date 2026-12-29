# tekitla-web — contexto para agentes

Tekitla: app frontend Angular. Las reglas comunes del front y de la
plataforma están en los `CLAUDE.md` de las carpetas padre; acá sólo lo propio.

## Stack

- Angular 21 standalone, zoneless, control flow (`@if`/`@for`), signal inputs
- Estado: signals + stores propios por feature (sin NgRx)
- Design system **vrb** (`@vrojas1015/vrb`): clases `vrb-*` en los templates y variables `--vrb-*`
  (`dist/vrb.css` cargado en `angular.json`). SCSS propio en BEM sólo para lo que vrb no trae;
  `src/styles/_tokens.scss` son alias a `--vrb-*`
- Auth: Firebase Auth con Google. El gateway valida el **ID token de Firebase**
  directo (`Authorization: Bearer <idToken>`): no hay JWT propio ni refresh de la app;
  Firebase persiste la sesión y renueva el token. 401 → token nuevo y un reintento;
  403 → pantalla «sin acceso» (cuenta fuera de la allowlist del gateway)
- Textos: @ngx-translate, `public/i18n/es.json` (idioma por defecto `es`)
- Tests: vitest (unit) + Playwright (e2e y visuales: `e2e/visual/`, capturas base generadas siempre en Docker) · Formato: prettier

## Estructura (`src/app`)

| Carpeta | Qué va |
|---|---|
| `api/` | Cliente HTTP base (`RestClient`), errores (`DomainError`), interceptores, `SKIP_AUTH`, y el cliente tipado del `IssueService` (`clients/issues/`, compartido por varias features) |
| `core/` | Singletons de infraestructura (auth: FirebaseAuthGateway, SessionStore, AuthService, guards), i18n, `Viewport` |
| `features/<x>/` | Una carpeta por feature: `<x>.routes.ts`, `data-access/` (client, contracts, store, specs), `pages/` |
| `layout/` | Marco de la app: `shell` (header, nav, outlet) |
| `ui/` | Componentes visuales reutilizables, sin lógica de negocio (selector `ui-*`) |

Otros: `src/environments` (dev/qa/prod), `src/styles` (base global), `src/types` (`.d.ts`), `e2e/`.

## Convenciones

- **Standalone** siempre; `ChangeDetectionStrategy.OnPush`; `inject()` en vez de constructor.
- **Inputs/outputs** con `input()`, `input.required()`, `output()`.
- **Flujo de datos**: página → store → client → `RestClient`. Las páginas no llaman HTTP;
  los clients no guardan estado; los stores exponen sólo lectura (`asReadonly`, `computed`).
- **Store**: `@Injectable()` provisto en la ruta de la feature; protege contra respuestas
  viejas con un requestId (ver `features/board/data-access/board.store.ts`).
- **Contratos** en `<x>.contracts.ts`. Los de Tekitla (`api/clients/issues/issues.contracts.ts`)
  se derivan de los tipos de `@tekitla/tekitla-protos` (`import type`: nada llega al bundle), así que
  un campo nuevo o renombrado en el proto rompe `npm run typecheck`. grpc-gateway omite campos con
  valor por defecto, por eso se normalizan en `issues.mappers.ts`.
- **Paquetes privados** (`@tekitla/*`, `@vrojas1015/vrb`) desde GitHub Packages: `.npmrc` lee
  `NODE_AUTH_TOKEN` (en local `NODE_AUTH_TOKEN=$(gh auth token) npm ci`; en el CI, el secret `NPM_TOKEN`).
- **Mobile first**: estilos base = celular; `@include m.from-tablet` (≥ 768px) agrega lo de desktop.
  Lo que se toca mide al menos `var(--touch-target)`.
- **Errores**: todo error HTTP llega como `DomainError` (`isNotFound()`, `isValidation()`, …).
- **BEM**: un bloque por componente (`.item-list`, `.item-list__row`, `.item-list__row--active`),
  sólo `var(--token)` para colores/espacios. Detalle en `docs/estilos-bem.md`.
- **Toda interfaz usa el design system vrb; lo que falte se agrega a vrb, no CSS suelto en el
  proyecto.** Antes de escribir estilos, buscar la clase en vrb (`vrb-button`, `vrb-card`,
  `vrb-field`, `vrb-dialog`, `vrb-sidebar`, `vrb-breadcrumb`…; catálogo en
  `node_modules/@vrojas1015/vrb/design-system/scss/`). Si no existe, se agrega al repo de vrb
  (PR y versión nueva) y aquí se sube la dependencia; nunca colores, fuentes ni componentes
  visuales propios en el SCSS del proyecto.
- **Pantallas: si el diseño no está aprobado, no se programa.** Una pantalla nueva o un cambio
  visual se implementa sólo desde la `version_aprobada` de un diseño con `estado: aprobado` en el
  repo de documentación (`docs/contenido/disenos/<slug>/`), el que nombra el issue en `disenos`. No
  se abren otras versiones, borradores ni diseños descartados como referencia; si falta el diseño
  aprobado, se para y se avisa en vez de inventar la interfaz.
- **Diseño y UX** (`docs/16-diseno-y-ux.md` de dev-plantillas): `/ux` antes de cualquier
  pieza visual (pantalla, sección, campaña, post, historia, volante; también un borrador, que no se
  programa hasta que una persona lo apruebe) y `/revisar-ux` antes del MR/PR o de entregarla (capturas a 375, 768 y 1440 px y axe). Sólo tokens del design
  system, los 5 estados (vacío, cargando, error, éxito, parcial), contraste AA, botones con verbo y
  errores que dicen qué hacer. Capturas sólo con
  datos de prueba.
- **Nombres**: archivos kebab-case sin sufijo (`item-list.ts`, clase `ItemList`); prefijo `app-` en
  features/layout y `ui-` en `ui/`.
- **Imports** absolutos con `@/` (`@/app/api`, `@/environments/environment`).
- **Secretos**: nunca al repo (`.env*`, claves, cuentas de servicio); gitleaks los busca en cada commit (`pre-commit install`) y en el CI, y uno filtrado se rota primero (`SECURITY.md`). Título del MR/PR: `feat(issue-<n>): …` (salvo `chore(deps)`).
- **Textos de UI** siempre con `translate`; nunca strings sueltos en templates.
- Cada store/función con lógica lleva su `*.spec.ts` al lado (vitest).

## Comandos

```bash
npm start              # dev server en http://localhost:4200 (gateway local en :8080)
npm run build          # build de producción (= build:prod); build:qa para QA
npm run test:unit      # vitest
npm run test:e2e       # Playwright (1ra vez: npx playwright install chromium)
npm run test:visual:docker  # capturas del panel en la imagen de Playwright (Docker); -- --update-snapshots las regenera
npm run lint           # prettier --check + typecheck
npm run format         # prettier --write
npx ng generate component features/<x>/pages/<nombre>
```

## Deploy

- Firebase Hosting, desde CI (GitHub Actions), **sin claves** (Workload Identity Federation).
- Push/merge a `main` → **producción** (`tekitla-app`).
- Tag `qa-vX.Y.Z` → **QA** (`tekitla-app`).
- **No desplegar a mano** (`npm run deploy:*` es sólo fallback de emergencia).
- Setup y variables de CI: `docs/ci-cd-setup.md`.

## Backend: si falta un endpoint

**No inventarlo** ni mockearlo en el código productivo. Si la pantalla necesita datos
que el API no expone:

1. Confirmar en la documentación del API que la ruta no existe.
2. Abrir un issue en el repo de documentación (`docs`) con: qué endpoint, request/response
   esperados, para qué pantalla, y quién lo implementa.
3. Seguir con el front sólo cuando el contrato esté acordado; referenciar el issue en el MR.
