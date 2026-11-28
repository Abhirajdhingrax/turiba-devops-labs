# Capstone · Abhirajdhingrax/turiba-devops-labs

The course todo app, from a commit to a running cluster: Compose on my laptop, CI on every pull request, a release from a tag, and my Helm chart on a kind cluster.

## Run it from zero

Tested on 28 Nov 2026 in a new folder (`~/capstone-check`) with no kind clusters, on Windows with WSL (Ubuntu) and Docker Desktop. It took about 2 minutes, most of it image downloads.

**You need:** Docker, kind, kubectl and Helm (the course setup from S1, S7 and S9).

```bash
# 1 · Get the code
git clone https://github.com/Abhirajdhingrax/turiba-devops-labs.git
cd turiba-devops-labs

# 2 · The whole app on this laptop, with Compose
cp .env.example .env                 # the practice value is fine for a local run
docker compose up -d --build --wait  # db, api and web
docker compose ps
# open http://localhost:8080 and add a todo
docker compose down -v               # stop it again before the cluster

# 3 · The cluster, the Namespace, the Secret and my chart
kind create cluster
kubectl create namespace course
kubectl -n course create secret generic db-secret --from-literal=password='<choose a password>'
helm install course-app charts/course-app -n course
kubectl -n course rollout status deployment/db
kubectl -n course rollout status deployment/api
kubectl -n course get pods           # 3 api + 1 db, all 1/1 Running

# 4 · Use the app on the cluster (a second terminal for the port-forward)
kubectl -n course port-forward service/api 8081:80
curl -s localhost:8081/
curl -s -X POST -H 'Content-Type: application/json' -d '{"title":"hello"}' localhost:8081/api/todos
curl -s localhost:8081/api/todos

# 5 · Upgrade and roll back
helm upgrade course-app charts/course-app -n course --set api.replicas=2
helm rollback course-app 1 -n course
helm history course-app -n course

# 6 · Clean up
kind delete cluster
```

What my test run showed (copied from the terminal):

```text
$ docker compose ps        (step 2)
SERVICE   STATUS
api       Up 5 seconds (healthy)
db        Up 11 seconds (healthy)
web       Up 5 seconds

$ curl -s localhost:8080/api/todos        (step 2, through web)
[{"id":1,"title":"hello from compose","done":false,"created_at":"2026-11-28T17:08:41.321Z"}]

$ kubectl -n course get pods        (step 3)
NAME                  READY   STATUS    RESTARTS   AGE   IP           NODE                 NOMINATED NODE   READINESS GATES
api-989d4d5bb-hk9fc   1/1     Running   0          74s   10.244.0.6   kind-control-plane   <none>           <none>
api-989d4d5bb-mcdxs   1/1     Running   0          74s   10.244.0.5   kind-control-plane   <none>           <none>
api-989d4d5bb-svmpx   1/1     Running   0          74s   10.244.0.3   kind-control-plane   <none>           <none>
db-864878fdcf-w9vt4   1/1     Running   0          74s   10.244.0.9   kind-control-plane   <none>           <none>

$ kubectl -n course get deployment api -o jsonpath='{.spec.template.spec.containers[0].image}'
ghcr.io/abhirajdhingrax/turiba-devops-labs/api:1.0.0

$ curl -s localhost:8081/        (step 4)
{"name":"course-api","version":"1.0.0"}

$ kubectl -n course delete pod <the db Pod>        (the data test)
pod "db-864878fdcf-w9vt4" deleted from course namespace

$ curl -s localhost:8081/api/todos        (after the new db Pod is ready)
[{"id":1,"title":"survives a new database Pod","done":false,"created_at":"2026-11-28T17:10:26.758Z"}]

$ kubectl -n course get deployment api        (after helm upgrade --set api.replicas=2)
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
api    2/2     2            2           88s

$ kubectl -n course get deployment api        (after helm rollback course-app 1)
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
api    3/3     3            3           90s

$ helm history course-app -n course
REVISION	UPDATED                 	STATUS    	CHART           	APP VERSION	DESCRIPTION     
1       	Sat Nov 28 19:09:07 2026	superseded	course-app-0.2.0	1.0.0      	Install complete
2       	Sat Nov 28 19:10:34 2026	superseded	course-app-0.2.0	1.0.0      	Upgrade complete
3       	Sat Nov 28 19:10:35 2026	deployed  	course-app-0.2.0	1.0.0      	Rollback to 1
```

## Architecture

```mermaid
flowchart LR
  Dev["My laptop<br/>docker compose up"] --> PR["Pull request<br/>in my fork"]
  PR --> CI["ci.yml<br/>lint · unit · integration · image<br/>(smoke test + Trivy) · gitleaks"]
  CI --> Main["main<br/>(protected by a ruleset)"]
  Main --> Tag["tag v1.0.0"]
  Tag --> Rel["release.yml<br/>api:1.0.0 on GHCR<br/>+ GitHub Release"]
  Rel --> Helm["helm install / upgrade<br/>charts/course-app"]
  Helm --> K["kind cluster<br/>3 × API + PostgreSQL on a PVC"]
```

Every change starts on a branch and reaches `main` only through a pull request, and only when the five required checks (`lint`, `unit`, `integration`, `image`, `gitleaks`) are green. The `image` job builds the image, starts it and asks `GET /` (the smoke test), scans it with Trivy, and only on `main` pushes it to GHCR for `amd64` and `arm64`. A tag `v1.x.y` on `main` starts `release.yml`, which pushes `api:<version>` and creates the GitHub Release with generated notes. The Helm chart names that exact image tag, so `helm install` runs the release that CI tested. On the cluster, three API Pods sit behind one Service, they get their settings from a ConfigMap and the password from a Secret that is not in Git, and PostgreSQL keeps its data on a PVC.

## What is where

| Path | What it is |
|------|------------|
| `api/Dockerfile` | Multi-stage build of the API (`deps` → `runtime`), runs as the user `node`, no npm in the runtime image (Lab 2) |
| `api/.dockerignore` | Keeps `.env`, `node_modules` and the tests' output out of the build context |
| `compose.yaml`, `.env.example` | The app on my laptop: `db` (named volume, healthcheck), `api` and `web` on port 8080 (Lab 4) |
| `web/nginx.conf` | The front end's proxy from `/api/` to `api:5000` (Lab 4) |
| `api/eslint.config.js`, `api/test/` | ESLint rules, the unit tests and the integration test (Lab 5) |
| `.github/workflows/ci.yml` | CI on every PR and on `main`: `lint`, `unit`, `integration`, `image` (smoke test, Trivy, push from `main`), `gitleaks` |
| `.github/workflows/release.yml` | On a `v*` tag: the `amd64` + `arm64` image on GHCR and the GitHub Release (Lab 6) |
| `.github/dependabot.yml` | Weekly update PRs for `npm` (`/api`), `github-actions` and `docker` |
| `charts/course-app/` | The Helm chart: API and PostgreSQL Deployments, Services, ConfigMap `app-config`, PVC `db-data`, probes and resources (Missions 7–9) |
| `lab1/` … `lab9/` | My mission write-ups |

**Course files I used:** `api/eslint.config.js` and `api/test/todos.integration.test.js` are the course files from `lab05-ci-pipeline/`. `api/.dockerignore` is `lab05-ci-pipeline/reference/.dockerignore`. `ci.yml` started from `lab06-test-and-release/reference/ci.yml`, and I added the smoke test, the Trivy scan, the `gitleaks` job and the SHA pins. In Missions 7–9 my chart used the course fallback image `ghcr.io/martinsturiba/…`; it now runs my own `ghcr.io/abhirajdhingrax/turiba-devops-labs/api:1.0.0`.

## Level and evidence

I claim **Minimum (M1–M7), plus the Target item T2** (the security gates). I don't claim T1 or T3: see `## Known issues`.

| Item | Evidence |
|------|----------|
| M1 · Containers | [api/Dockerfile](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/api/Dockerfile) · [compose.yaml](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/compose.yaml) · [PR #20](https://github.com/Abhirajdhingrax/turiba-devops-labs/pull/20) · test output in `## Run it from zero` |
| M2 · Version control | [ruleset on `main`](https://github.com/Abhirajdhingrax/turiba-devops-labs/rules/26046375) · [all closed PRs](https://github.com/Abhirajdhingrax/turiba-devops-labs/pulls?q=is%3Apr+is%3Aclosed) · Conventional Commits in [the history](https://github.com/Abhirajdhingrax/turiba-devops-labs/commits/main) |
| M3 · CI | [ci.yml](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/.github/workflows/ci.yml) · [a green ci run on `main`](https://github.com/Abhirajdhingrax/turiba-devops-labs/actions/runs/46168393127) · [PR #21](https://github.com/Abhirajdhingrax/turiba-devops-labs/pull/21) |
| M4 · Release 1.0.0 | [Release v1.0.0](https://github.com/Abhirajdhingrax/turiba-devops-labs/releases/tag/v1.0.0) · [the release run](https://github.com/Abhirajdhingrax/turiba-devops-labs/actions/runs/46168627160) · [the image on GHCR](https://github.com/Abhirajdhingrax/turiba-devops-labs/pkgs/container/turiba-devops-labs%2Fapi) (public, `amd64` and `arm64`) |
| M5 · Kubernetes with Helm | [values.yaml, `tag: "1.0.0"`](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/charts/course-app/values.yaml) · [PR #22](https://github.com/Abhirajdhingrax/turiba-devops-labs/pull/22) · install, the data test, upgrade and rollback in `## Run it from zero` · [lab9/README.md](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/lab9/README.md) |
| M6 · No secrets in Git | [gitleaks over the whole history](https://github.com/Abhirajdhingrax/turiba-devops-labs/actions/runs/46169077957) (started by hand with `workflow_dispatch`) — see `## Known issues` |
| M7 · This file | `## Run it from zero` tested on 28 Nov 2026 in a new folder |
| T2 · gitleaks | [ci.yml, job `gitleaks`](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/.github/workflows/ci.yml) · required in the [ruleset on `main`](https://github.com/Abhirajdhingrax/turiba-devops-labs/rules/26046375) |
| T2 · Trivy | [ci.yml, the step "Trivy scan of the image"](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/.github/workflows/ci.yml) runs before the push and fails on fixable CRITICAL · [a run where it passed](https://github.com/Abhirajdhingrax/turiba-devops-labs/actions/runs/46168393127) |
| T2 · Dependabot | [dependabot.yml](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/.github/dependabot.yml) — no Dependabot PR handled yet, see `## Known issues` |
| T2 · SHA pins | [ci.yml](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/.github/workflows/ci.yml) and [release.yml](https://github.com/Abhirajdhingrax/turiba-devops-labs/blob/main/.github/workflows/release.yml): every action is pinned to a full commit SHA, with the version in a comment · [PR #21](https://github.com/Abhirajdhingrax/turiba-devops-labs/pull/21) |

## When it breaks

The three faults I think are most likely on my cluster, and the command that shows each one:

| Fault | What you see | The command that shows the cause |
|-------|--------------|----------------------------------|
| The image tag in `values.yaml` doesn't exist on GHCR (a typo, or a failed release) | A new API Pod in `ErrImagePull` / `ImagePullBackOff` while the old Pods keep serving; `helm upgrade` still says `deployed` | `kubectl -n course describe pod -l app=api` → Events: `Failed to pull image … not found` |
| The Secret `db-secret` is missing, or a key name is wrong | API and db Pods stuck in `CreateContainerConfigError` | `kubectl -n course describe pod -l app=api` → Events: `secret "db-secret" not found` or `couldn't find key …` |
| The API can't reach the database (`DB_HOST` wrong, or the db Pod not ready) | API Pods stuck in `Init:0/1` | `kubectl -n course logs deploy/api -c wait-for-db` → `db:5432 - no response` |

## Known issues

- **T1 (OpenTofu) is not done.** I didn't finish Mission 10, so there is no `infra/`; the cluster is made with `kind` and the chart with `helm` (`## Run it from zero`).
- **T3 (Grafana dashboard) is not done.** No kube-prometheus-stack and no `observability/dashboard.json`.
- **The `web` front end runs only in Compose,** not on the cluster (the brief makes it optional).
- **`.github/workflows/lab05-graph.yml`** still uses version tags. It is a course file, and rule 5 says not to change course files; all my own workflows are pinned to SHAs.
- **Dependabot:** `dependabot.yml` is on `main`, but no Dependabot PR had arrived when I wrote this, so none is handled yet.
- **gitleaks over the whole history** did not pass in [this run](https://github.com/Abhirajdhingrax/turiba-devops-labs/actions/runs/46169077957). I will read its report and, if it found a real secret, rotate it first and then remove it.
- **Missions 5 and 6** (CI and the release workflow) were finished late, as part of this capstone.

## AI use

I used Claude (Anthropic's AI assistant) a lot for this capstone. It wrote the script that added Compose, the CI and release workflows and the security gates to my fork, and it drafted this file from the output of my own runs. I ran everything on my own laptop and in my own fork, and checked the results. I'm going through every file so that I can explain each line at the exam.

