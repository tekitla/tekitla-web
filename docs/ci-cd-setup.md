# CI/CD — setup de una vez

Pipeline en GitHub Actions (`.github/workflows/`):

| Evento | Qué corre |
|---|---|
| PR | `npm ci` → `lint` → `test:unit` → `build:prod` |
| Push a `main` | lo anterior + deploy a **producción** (`tekitla-app`) |
| Tag `qa-vX.Y.Z` | `build:qa` + deploy a **QA** (`tekitla-app`) |

El deploy es **keyless**: el CI pide un token OIDC de corta duración, GCP lo valida
con Workload Identity Federation (WIF) y deja impersonar a un service account de
deploy **sólo desde este repo**. No hay claves JSON en ningún lado.

## 1. GCP: pool WIF + service account (por cada ambiente)

Correr **dos veces**: una con el proyecto de producción y otra con el de QA.
Requiere `gcloud` autenticado con permisos de IAM en el proyecto (`roles/owner`, o
`iam.workloadIdentityPoolAdmin` + `iam.serviceAccountAdmin` + `resourcemanager.projectIamAdmin`).
Los comandos son PowerShell; en bash cambiá `$VAR = "x"` por `VAR="x"`.

```powershell
$PROJECT  = "tekitla-app"        # luego repetir con "tekitla-app"
$REPO     = "tekitla/tekitla-web"                # owner/repo en GitHub
$ISSUER   = "https://token.actions.githubusercontent.com"
$POOL     = "github-pool"
$PROVIDER = "github-provider"
$ATTR     = "repository"
$SA_NAME  = "ci-deployer"

gcloud services enable iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com firebasehosting.googleapis.com --project=$PROJECT

gcloud iam workload-identity-pools create $POOL --project=$PROJECT --location=global --display-name="CI"

gcloud iam workload-identity-pools providers create-oidc $PROVIDER --project=$PROJECT --location=global `
  --workload-identity-pool=$POOL --issuer-uri=$ISSUER `
  --attribute-mapping="google.subject=assertion.sub,attribute.$ATTR=assertion.$ATTR,attribute.ref=assertion.ref" `
  --attribute-condition="assertion.$ATTR == '$REPO'"

gcloud iam service-accounts create $SA_NAME --project=$PROJECT --display-name="CI deployer (tekitla-web)"
$SA     = "$SA_NAME@$PROJECT.iam.gserviceaccount.com"
$NUMBER = gcloud projects describe $PROJECT --format="value(projectNumber)"

gcloud projects add-iam-policy-binding $PROJECT --member="serviceAccount:$SA" --role="roles/firebasehosting.admin" --condition=None
gcloud projects add-iam-policy-binding $PROJECT --member="serviceAccount:$SA" --role="roles/serviceusage.serviceUsageConsumer" --condition=None
gcloud iam service-accounts add-iam-policy-binding $SA --project=$PROJECT --role="roles/iam.workloadIdentityUser" `
  --member="principalSet://iam.googleapis.com/projects/$NUMBER/locations/global/workloadIdentityPools/$POOL/attribute.$ATTR/$REPO"

# Valores para el paso 2:
"GCP_WIF_PROVIDER = projects/$NUMBER/locations/global/workloadIdentityPools/$POOL/providers/$PROVIDER"
"GCP_SA_EMAIL     = $SA"
```

Endurecimiento opcional: en producción, sumar a `--attribute-condition`
`&& assertion.ref == 'refs/heads/main'`, y en QA `&& assertion.ref.startsWith('refs/tags/qa-v')`.

## 2. Variables del CI

Dos variables **por ambiente** (no son secretos, pero tampoco van en el repo):

| Variable | Valor |
|---|---|
| `GCP_WIF_PROVIDER` | `projects/<NÚMERO>/locations/global/workloadIdentityPools/<POOL>/providers/<PROVIDER>` |
| `GCP_SA_EMAIL` | `ci-deployer@<proyecto>.iam.gserviceaccount.com` |

En GitHub: *Settings › Environments* → crear `production` y `qa`, y en cada uno
*Environment variables* → `GCP_WIF_PROVIDER` y `GCP_SA_EMAIL`. En `production`,
opcionalmente, *Deployment branches and tags* = sólo `main`.

## 3. Ajustes del repo en GitHub

- *Rulesets* de `main`: requerir PR, requerir el check `CI / verify`, bloquear force push.
- *Rulesets* de tags: `qa-v*` restringido a maintainers.

## 4. Firebase

- Cada proyecto GCP tiene que tener Firebase habilitado y el sitio de Hosting por
  defecto (`<proyecto>.web.app`). Los alias `production`/`qa` están en `.firebaserc`.
- Dominio propio: *Firebase Console › Hosting › Agregar dominio personalizado*.
- Auth: habilitar el proveedor **Google** (*Authentication › Sign-in method*) y agregar
  en *Authentication › Settings › Authorized domains*: `localhost`,
  `tekitla.victorrb1015.com` y el dominio de QA (y `<proyecto>.web.app` si se usa).
- Config web: *Configuración del proyecto › General › Tus apps* → registrar una app web
  (si no existe) y copiar `apiKey` y `appId` (y verificar `authDomain`/`projectId`) al bloque
  `firebase` de `src/environments/environment*.ts`. No es secreta (termina en el bundle).
- El login usa **popup** (también en el celular) y sólo cae a redirect si el popup está
  bloqueado. El redirect, con `authDomain` en otro dominio que la app, falla en navegadores
  que bloquean storage de terceros; si algún día se usa siempre redirect, poner como
  `authDomain` el dominio propio servido por Firebase Hosting.
- El gateway valida el ID token de Firebase y aplica la allowlist (403 → pantalla
  «Tu cuenta no tiene acceso»). El CORS del gateway tiene que permitir el origen del front
  (`http://localhost:4200` en dev).

## 5. Probar

```bash
git tag qa-v0.1.0 && git push origin qa-v0.1.0   # despliega QA
```

Para producción, mergear a `main`. Si el job de deploy falla con
`Permission 'iam.serviceAccounts.getAccessToken' denied`, revisar que `$REPO` del
paso 1 coincida exactamente con la ruta del repo.

## Deploy manual (sólo emergencias)

`npm run deploy:qa` / `npm run deploy:prod` usan tus credenciales locales
(`npx firebase-tools@15 login`). El canal normal es el CI.

## Paquetes privados (design system vrb)

`npm ci` instala `@vrojas1015/vrb` desde GitHub Packages. `.npmrc` (versionado, sin
token) apunta el scope `@vrojas1015` a `npm.pkg.github.com` y lee el token de
`NODE_AUTH_TOKEN`; el CI lo llena con `NPM_TOKEN`:

1. Crear un token **clásico** de GitHub con scope `read:packages` (idealmente de una
   cuenta de servicio con acceso al paquete, no personal).
2. *Settings › Secrets and variables › Actions › Secrets* → `NPM_TOKEN`. Sin él, los
   workflows intentan con el `GITHUB_TOKEN` (`packages: read`), que sólo alcanza si el
   paquete le dio acceso a este repo (*Package settings › Manage Actions access*); el
   `GITHUB_TOKEN` de un repo de otra cuenta u organización no puede leerlo.
3. En local: `NODE_AUTH_TOKEN=$(gh auth token) npm ci` (el token de `gh` necesita
   `read:packages`: `gh auth refresh -s read:packages`).
