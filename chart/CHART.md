# holidays Helm chart: design

> **Status:** `Chart.yaml`, `values.yaml` and all templates exist, and they render and lint cleanly. Nothing has been installed on the cluster yet. The chart is a copy of errbot's (github.com/ganchdev/errbot, `chart/`), adapted to holidays: one process (web, with Solid Queue inside Puma), Sentry env, no Telegram bot.

A Helm chart is a folder of YAML **templates** plus a file of **values** that fill them in. `helm install` renders the templates with the values and sends the resulting Kubernetes objects to the cluster. The chart in this repo describes *what holidays needs*. Where it runs (hostname, disk size, which version) is decided by the node01 repo.

> **The real hostname is never in this repo.** holidays is public, so `ingress.host` defaults to `""` and only node01 (a private repo) sets it. `holidays.example.com` in this doc is an illustrative placeholder.

---

## 1. Layout of `chart/`

```
chart/
├── Chart.yaml            # identity: chart name, chart version, app version
├── values.yaml           # every knob, with defaults and comments
├── .helmignore           # files `helm package` leaves out
├── CHART.md              # this doc (also helmignored)
└── templates/            # Go templates that render to Kubernetes YAML
    ├── _helpers.tpl      # named snippets: names + labels. Renders nothing on its own
    ├── configmap.yaml    # ConfigMap: non-secret env vars (+ APP_HOST)
    ├── deployment.yaml   # one Deployment per entry in .Values.processes
    ├── service.yaml      # Service: web only
    ├── ingress.yaml      # Ingress: web only, Traefik + cert-manager TLS
    ├── pvc.yaml          # PersistentVolumeClaim: SQLite volume (a hook, kept on uninstall)
    └── migrate-job.yaml  # Job: `bin/rails db:prepare` before every install/upgrade
```

Files starting with `_` are not rendered as objects; they only hold reusable definitions. Every template starts with a short comment saying what it creates and why.

To see exactly what the chart produces without touching the cluster:
```sh
helm lint chart --set ingress.host=holidays.example.com
helm template holidays chart -n holidays --set ingress.host=holidays.example.com
```

---

## 2. Chart.yaml

| Field | Value | Meaning |
|---|---|---|
| `apiVersion` | `v2` | Helm 3 chart format. |
| `name` | `holidays` | Chart name. Also the default base for object names. |
| `type` | `application` | It deploys things (as opposed to a `library` chart of helpers only). |
| `version` | `0.1.0` | Version of the **chart**. Bump it when anything in `chart/` changes. |
| `appVersion` | `"0.6.1"` | Version of the **app**. The image tag defaults to it. |

**version vs appVersion.** They move independently. A template fix bumps `version` only. A new holidays release bumps `appVersion` (and `version`, since the chart's content changed). release-please does **not** bump `appVersion`; that's harmless, because node01 always pins `image.tag`.

**How appVersion drives the image tag.** `image: {{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}`, so with `image.tag: ""` you get `ghcr.io/ganchdev/holidays:0.6.1`.

**It must be a real, immutable tag.** CI (`.github/workflows/ci.yml`) uses release-please. On each release it pushes two tags: `stable` and the bare version (`0.6.1`, no `v`). We never use `stable`. It moves, so two pods could run different code under the same name, and a rollback wouldn't really roll anything back.

---

## 3. values.yaml keys

**Owner:** *chart* = a fact about holidays, set here. *node01* = a fact about the cluster. It gets a placeholder default here, and node01's HelmRelease values override it.

### Image
| Key | Default | Owner | What it does |
|---|---|---|---|
| `image.repository` | `ghcr.io/ganchdev/holidays` | chart | Where the image lives. |
| `image.tag` | `""` (= appVersion) | **node01** | Which version to run. Empty falls back to `appVersion`. |
| `image.pullPolicy` | `IfNotPresent` | chart | Pull only if the node lacks the tag. Safe with immutable tags. |

### Processes (map → one Deployment each)
| Key | Default | Owner | What it does |
|---|---|---|---|
| `processes.web.command` | `bundle exec puma -C config/puma.rb` | chart | Puma web server, with the Solid Queue supervisor as a Puma plugin. |
| `processes.web.replicas` | `1` | chart | Pod count. Keep it at 1: with Solid Queue in Puma, each web pod also runs a job supervisor. |
| `processes.web.port` | `3000` | chart | Container port (Puma's `$PORT` default). Only `web` has one, so only `web` gets a Service and Ingress. |
| `processes.web.resources` | `100m`/`384Mi`, limit `768Mi` | chart | CPU/memory requests and a memory limit (see *Resources and probes* below). |
| `processes.web.probes` | startup, readiness, liveness on `GET /up` | chart | Health checks (see below). |

**Why only web.** `config/puma.rb` loads `plugin :solid_queue` when `SOLID_QUEUE_IN_PUMA` is set, and the old Kamal config (`config/deploy.yml`) set it too. The app enqueues no jobs of its own today (no `perform_later` in `app/`) and `config/recurring.yml` is all comments, so a separate worker pod would mostly sit idle. One process is the simplest thing that works.

**Adding a worker later.** The `processes` map is kept from errbot, so it's one block:
```yaml
processes:
  worker:
    command: ["./bin/jobs"]
    replicas: 1
    resources: { requests: { cpu: 100m, memory: 384Mi }, limits: { memory: 768Mi } }
```
…and remove `SOLID_QUEUE_IN_PUMA` from `env`, or Puma would start a second supervisor. Then lower web's memory.

**Why Puma and not Thruster.** The image's default CMD is `./bin/thrust ./bin/rails server`. Thruster listens on port 80, which a uid-1000 process can't bind without extra privileges, and it duplicates what Traefik already does (TLS, compression). Also, `bin/docker-entrypoint` runs `db:prepare` whenever the command ends in `./bin/rails server`; with Puma directly, migrations happen only in the migrate Job.

Any process may have `replicas: 0`: its Deployment still exists but runs no pods (used during the cutover). The template uses `hasKey` rather than `default 1`, because Helm's `default` treats `0` as empty and would turn it into 1.

Why a **map**: `deployment.yaml` does `{{ range $name, $proc := .Values.processes }}` and emits one Deployment per key. The key (`web`) becomes the object name suffix and the `component` label. With a map, node01 can override one field (`processes.web.replicas: 0`) without restating the rest.

**`command` becomes the container's `args`.** In Kubernetes, `command` replaces the image's ENTRYPOINT and `args` replaces its CMD. Rendering into `args` keeps `/rails/bin/docker-entrypoint` in front (it turns on jemalloc).

### Migrations
| Key | Default | Owner | What it does |
|---|---|---|---|
| `migrate.enabled` | `true` | chart | Render the migration hook Job. |
| `migrate.command` | `./bin/rails db:prepare` | chart | Create missing DBs, load schemas, and run migrations on primary, cache, queue and cable. |
| `migrate.backoffLimit` | `1` | chart | Retries before the Job (and so the deploy) fails. |
| `migrate.resources` | `100m`/`256Mi`, limit `512Mi` | chart | Same idea as the processes' resources. |

`db:prepare` and not `db:migrate`, because a fresh volume has no cache/queue/cable databases. `db:migrate` would only replay `db/*_migrate` folders and would not load `db/{cache,queue,cable}_schema.rb`. `db:prepare` handles both a fresh volume and an existing one. ⚠️ See open question 1 (seeds).

### Environment and secrets
| Key | Default | Owner | What it does |
|---|---|---|---|
| `env` | `RAILS_ENV=production`, `RAILS_LOG_LEVEL=info`, `SOLID_QUEUE_IN_PUMA=true`, `SENTRY_TRACES_SAMPLE_RATE=0.1` | chart | Plain env vars → a ConfigMap → `envFrom` on every container. |
| `existingSecret` | `holidays-secrets` | **node01** | Name of a Secret you create by hand. Loaded with `envFrom`. Keys: `SECRET_KEY_BASE`, `AUTHORIZED_USER_EMAIL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `SENTRY_DSN`. |

What reads them: `SECRET_KEY_BASE` (Rails), `GOOGLE_CLIENT_ID`/`_SECRET` and `APP_HOST` (`config/initializers/omniauth.rb`), `SENTRY_DSN`/`SENTRY_TRACES_SAMPLE_RATE` (`config/initializers/sentry.rb`), `AUTHORIZED_USER_EMAIL` (`db/seeds.rb` only, see open question 1).

`APP_HOST` is **not** in `env`. The ConfigMap template builds it as `https://{{ .Values.ingress.host }}`, so the hostname is typed once. That's the form `OmniAuth.config.full_host` expects: scheme + host, no trailing slash. OmniAuth builds the Google callback URL from it (`https://<host>/auth/google_oauth2/callback`), so that URL must be in the Google OAuth client's allowed redirect URIs.

### Persistence
| Key | Default | Owner | What it does |
|---|---|---|---|
| `persistence.mountPath` | `/rails/storage` | chart | All 4 SQLite files and Active Storage uploads live in `storage/`. |
| `persistence.size` | `5Gi` | **node01** | Requested size. local-path doesn't enforce it. |
| `persistence.storageClass` | `""` (cluster default) | **node01** | `""` → `local-path` on node01. |
| `persistence.accessMode` | `ReadWriteOnce` | chart | "One **node** may mount it read-write". All pods are on node01, so they can all share it. |

### Pod security
| Key | Default | Owner | What it does |
|---|---|---|---|
| `podSecurityContext` | `runAsNonRoot`, uid/gid `1000`, `fsGroup: 1000` | chart | States the image's `rails` user (uid 1000) explicitly. |

### Ingress
| Key | Default | Owner | What it does |
|---|---|---|---|
| `ingress.enabled` | `true` | chart | Make the Ingress. |
| `ingress.className` | `traefik` | chart | k3s's built-in ingress controller. |
| `ingress.host` | `""` (must be set) | **node01** | Public hostname. Also feeds `APP_HOST`. Empty on purpose (public repo); the templates fail fast with Helm's `required` if node01 doesn't set it. |
| `ingress.clusterIssuer` | `letsencrypt-prod` | **node01** | cert-manager issuer (`letsencrypt-staging` while testing). |
| `ingress.tlsSecretName` | `""` → `holidays-tls` | chart | Where cert-manager stores the certificate. |

### Resources and probes
**Resources.** `requests` is what the scheduler reserves for a pod: it only places the pod on a node with that much free. `limits.memory` is the ceiling: above it the container is OOM-killed and restarted. There is **no CPU limit** on purpose. Ruby copes badly with CPU throttling, and on a single node a short burst hurts nobody. Web gets more than errbot's web (`384Mi`/`768Mi`) because the Solid Queue plugin forks a supervisor, a worker and a dispatcher next to Puma. Tune after a few days with `kubectl top pods -n holidays`.

**Probes** (all `GET /up` on the named `http` port). `/up` is Rails' built-in `Rails::HealthController` (`config/routes.rb`). It returns 200 once the app has booted and doesn't touch the database.

| Probe | Settings | If it fails |
|---|---|---|
| `startupProbe` | every 5s, up to 30 failures (150s) | Container restarted. The other two probes only start once this succeeds, so a slow boot isn't mistaken for a hang. |
| `readinessProbe` | every 10s, timeout 3s, 3 failures | Pod removed from the Service (no traffic), **not** restarted. Also gates rolling updates: the old pod keeps serving until the new one is ready. |
| `livenessProbe` | every 20s, timeout 5s, 3 failures (~1 min) | Container restarted. |

The kubelet calls the pod by IP over plain HTTP. `production.rb` has `force_ssl = true`, which would normally redirect that to `https://`, but also `assume_ssl = true`, which makes Rails treat every request as HTTPS. So `/up` answers 200, and Traefik's plain-HTTP hop to the pod works too. `config.hosts` is unset. If `assume_ssl` is ever turned off, or `config.hosts` set, `/up` must be excluded (see the commented `ssl_options` line in `production.rb`).

---

## 4. Templates

### `_helpers.tpl`: names and labels
Defines snippets the other templates `include`:
- `holidays.fullname` → `holidays`. If the release name contains "holidays" it is used as-is, otherwise `<release>-holidays`.
- `holidays.labels` → the standard set, put on **every** object:
  ```yaml
  app.kubernetes.io/name: holidays
  app.kubernetes.io/instance: {{ .Release.Name }}
  app.kubernetes.io/part-of: holidays
  app.kubernetes.io/version: {{ image tag }}
  app.kubernetes.io/managed-by: Helm
  helm.sh/chart: holidays-0.1.0
  ganch.dev/stack: rails
  ```
- `holidays.selectorLabels` → just `name` + `instance` + `component`. These are the labels Deployments and Services match on. They must never change after the first install, because a Deployment's selector is immutable. That's why `version` is not in them.
- `holidays.componentLabels` → `holidays.labels` + `app.kubernetes.io/component`: `web` | `migrate` (| `worker`, if added). The ConfigMap and PVC are shared by all components, so they get only `holidays.labels`.
- Smaller helpers: `holidays.image` (`repository:tag`, tag falling back to appVersion), `holidays.host` (`required` on `ingress.host`), `holidays.appHost` (`https://<host>`), and the shared pod pieces: security context, PVC volume and its mount. The Deployments and the Job use the same ones, so they can't drift apart.

### `configmap.yaml`: ConfigMap `holidays-env`
Every key of `.Values.env`, plus `APP_HOST: https://<ingress.host>`. Every template that reads the host goes through `holidays.host`, i.e. `required "ingress.host must be set …"`. An unset host aborts `helm install`/`helm template` with that message, instead of rendering a broken `https://` URL. (`helm lint` only reports it as `[INFO] Missing required value`.) Containers load the ConfigMap and the Secret with `envFrom`:
```yaml
envFrom:
  - configMapRef: { name: holidays-env }
  - secretRef:    { name: holidays-secrets }   # .Values.existingSecret
```
The Deployments get a `checksum/config` annotation (a hash of the ConfigMap), so changing an env value restarts the pods. Changing the **Secret** does not: after that, `kubectl rollout restart deploy -n holidays`.

### `deployment.yaml`: one Deployment per process
`range` over `.Values.processes` → today only `holidays-web`. Each one has:
- `replicas` (0 renders as 0), the image, `args: <command>`, `envFrom` (above), and `podSecurityContext`.
- a volume from PVC `holidays-storage` mounted at `/rails/storage`.
- `containerPort` **only if** the process has a `port`.
- `strategy.type` from the process's `strategy` value, if set.
- `resources` and the probes, if the process has them.
- the `checksum/config` annotation.

### `service.yaml`: Service `holidays-web`
One ClusterIP Service for **every process with a `port`** (only web). It selects pods with `component: web` and forwards port 80 → `targetPort: http`, the container port *named* `http` (3000).

### `ingress.yaml`: Ingress `holidays`
Tells Traefik "requests for host X go to Service `holidays-web`". The `cert-manager.io/cluster-issuer` annotation and the `tls` block make cert-manager get a Let's Encrypt certificate into `holidays-tls`, which Traefik serves. Only rendered if `ingress.enabled`. It `fail`s with a clear message if `processes.web` has no `port`.

### `pvc.yaml`: PersistentVolumeClaim `holidays-storage` (a hook)
```yaml
helm.sh/hook: pre-install,pre-upgrade
helm.sh/hook-weight: "-10"
helm.sh/resource-policy: keep
```
- **Why a hook:** on the first install, pre-install hooks run **before** normal objects. The migrate Job needs the volume, so the PVC is a hook too, with a lower weight.
- **Why `keep`:** `helm uninstall` must never delete the databases.
- **The `lookup` guard:** Helm creates hook objects with a plain *create*, so a PVC that already exists would fail every upgrade. The file only renders when `lookup` finds no `holidays-storage` in the namespace. Offline (`helm template`, `helm lint`) `lookup` returns nothing, so offline renders always show the PVC. That's expected.

### `migrate-job.yaml`: Job `holidays-migrate` (a hook)
Runs `./bin/rails db:prepare` with the same image, env, security context and volume as the Deployments. Only rendered if `migrate.enabled`.
- **Env is inline**, not from the ConfigMap: on the first install hooks run before the ConfigMap exists. The Secret is loaded with `envFrom` (it's created outside the chart, beforehand).
```yaml
helm.sh/hook: pre-install,pre-upgrade
helm.sh/hook-weight: "0"
helm.sh/hook-delete-policy: before-hook-creation,hook-succeeded
```
On **failure** the Job stays (`kubectl logs job/holidays-migrate`), Helm marks the release failed and **does not touch the Deployment**, so the old version keeps running.

---

## 5. How the pieces connect

```
                 Internet
                    │ https://holidays.example.com
                    ▼
   Traefik ──(Ingress holidays, TLS from Secret holidays-tls ← cert-manager)
                    │
                    ▼
          Service holidays-web ── selects pods labelled component=web
                    │
                    ▼
          Deployment holidays-web (×1)
          Puma + Solid Queue plugin
                    │
          mounts PVC holidays-storage at /rails/storage
          loads ConfigMap holidays-env + Secret holidays-secrets
```

**Hook ordering.**

| | First `helm install` | Every `helm upgrade` |
|---|---|---|
| 0 | *(Secret `holidays-secrets` already exists, created outside the chart)* | |
| 1 | `lookup` finds no PVC → PVC hook (weight −10) is created | PVC exists → not rendered |
| 2 | migrate Job (weight 0) runs `db:prepare` and creates all 4 DBs | migrate Job runs pending migrations |
| 3 | ConfigMap, Deployment, Service, Ingress are created | Deployment rolls to the new image |

**Cutover variant** (moving data from the old server): `migrate.enabled=false` and `processes.web.replicas=0` renders the ConfigMap, the Deployment at 0 replicas, the Service, the Ingress and the PVC, but no Job. See open question 2.

---

## 6. Open questions

1. **Seeds on a fresh volume.** `db:prepare` runs `db/seeds.rb` only when it *creates* the primary DB. The old data is copied onto the volume before the first real migration, so nothing is seeded. On an *empty* volume, the seeds create an `AuthorizedUser` from `AUTHORIZED_USER_EMAIL` (that's the only reason the Secret carries it).
2. **Moving data, and file ownership.** The container runs as uid/gid **1000**, and `fsGroup` has no effect on local-path (hostPath) volumes, so copied files must end up owned by 1000:1000. local-path binds lazily (`WaitForFirstConsumer`): with 0 replicas and no Job, the PVC stays `Pending` until a helper pod mounts it. node01's migration playbook covers the flow.
3. **Ruby version mismatch.** The Dockerfile builds with `RUBY_VERSION=3.3.1`, while `.ruby-version` (what CI tests) is 3.4.x. Worth aligning so production runs the Ruby that CI tests.
4. **Image includes `chart/`.** The Dockerfile's `COPY . .` copies `chart/` into the image. Harmless; adding `/chart` to `.dockerignore` is optional.
