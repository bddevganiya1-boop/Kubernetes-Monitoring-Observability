# Kubernetes Monitoring & Observability Stack

A complete monitoring and alerting stack on a local multi-node Kubernetes
cluster — built to answer one question: **when an application gets slow or
starts failing, how do you know, and how fast?**

**Stack:** Kubernetes (Kind) · Helm · Prometheus Operator · Grafana ·
Alertmanager · Nginx · Python (Flask) · Bash

---

## What this does

Most beginner Kubernetes projects stop at "the app is running." This project
goes one step further: it watches the app the way a production team would.

- A **3-node Kind cluster** (1 control-plane + 2 workers) runs a small
  two-service application: an Nginx frontend and an instrumented Python
  backend that exposes real metrics on `/metrics`.
- **Prometheus** (installed via Helm, `kube-prometheus-stack`) discovers and
  scrapes the backend automatically using a **ServiceMonitor** custom
  resource — no static scrape config to maintain when pods move.
- **PrometheusRule** alerts fire when the error rate crosses 5% or P95
  latency crosses 500ms, and when pods restart.
- **Grafana** dashboards are provisioned automatically through a ConfigMap
  sidecar — no manual dashboard import, ever.
- A **synthetic load generator** creates normal traffic, slow requests and
  HTTP 500 errors, so the dashboards and alerts can be tested on demand
  instead of waiting for a real failure.

## How it deploys

Prerequisites: Docker, Kind (≥ v0.20), kubectl (≥ v1.28), Helm (≥ v3.12).

```bash
make all
```

One command provisions the cluster, installs the monitoring stack, deploys
the app and load generator, and applies the ServiceMonitor and alert rules.
Step by step, it runs:

| Step | Command | What happens |
|---|---|---|
| 1 | `make up` | Creates the 3-node Kind cluster with host port mappings |
| 2 | `make monitoring` | Helm-installs `kube-prometheus-stack` with custom values |
| 3 | `make app` | Deploys frontend, backend and load generator into namespace `app` |
| 4 | (in scripts) | Applies ServiceMonitor + PrometheusRule from `manifests/monitoring/` |

Then open:

| Service | URL |
|---|---|
| Grafana (admin / admin) | http://localhost:30000 |
| Prometheus | http://localhost:30090 |
| Alertmanager | http://localhost:30093 |
| Frontend app | http://localhost:30080 |
| Backend metrics | http://localhost:30081/metrics |

Verify it worked:

```bash
kubectl get nodes -o wide
kubectl get pods -n monitoring
kubectl get pods -n app
kubectl get servicemonitor -n app
kubectl get prometheusrule -n app
```

Prometheus → Status → Targets should show
`serviceMonitor/app/backend-service-monitor/0` as **UP (1/1)**.

## Architecture

```
Load Generator ──► Nginx Frontend ──► Flask Backend ──► /metrics
                                            │
                          ServiceMonitor (discovery)
                                            ▼
   Grafana ◄── Prometheus ──► Alertmanager
      ▲            ▲
      └── ConfigMap sidecar (auto-provisioned dashboards)
```

Data flow: the backend counts every request with `prometheus_client`
(`http_requests_total`, `http_request_duration_seconds`, `app_active_users`).
Prometheus scrapes it via the ServiceMonitor, evaluates the alert rules,
and Grafana visualises request rate, error rate, P95/P99 latency and pod
CPU/memory.

## Problems this project solves — and what breaks

### 1. "Prometheus isn't scraping my app"
The most common failure in this stack. Prometheus Operator only scrapes
what a ServiceMonitor selects, and only if the operator's selectors allow
it. Fixes applied here: the Helm values open the CRD discovery selectors
across namespaces, the ServiceMonitor lives in the `app` namespace next to
the service it selects, and the service port is named so the endpoint
matches. Debug path: Prometheus Targets page → `kubectl get endpoints -n app
backend-service` → check labels on the Service vs the ServiceMonitor
selector.

### 2. "The Grafana dashboard never appears"
Manual dashboard import does not survive a reinstall. This project ships
the dashboard as a ConfigMap labelled `grafana_dashboard: "1"`, which the
Grafana sidecar watches and loads automatically. If it doesn't appear,
check the sidecar logs:
`kubectl logs -n monitoring -l app.kubernetes.io/name=grafana -c grafana-sc-dashboard`

### 3. "I can't reach anything from my laptop"
Kind nodes are Docker containers, so NodePorts are unreachable unless the
cluster config maps them out. `kind/kind-cluster-config.yaml` declares
`extraPortMappings` for Grafana, Prometheus, Alertmanager and the app, so
everything is reachable on localhost. Port mappings must exist at cluster
creation time — adding them later means recreating the cluster.

### 4. "Alerts never fire"
An alert needs three things: a rule Prometheus actually loaded
(PrometheusRule label must match the operator's rule selector), traffic
that crosses the threshold, and time (the latency alert needs P95 > 500ms
sustained for over a minute). The load generator plus the `/api/slow` and
`/api/error` endpoints exist precisely to create that traffic on demand:

```bash
curl -i http://localhost:30080/api/slow    # triggers BackendHighLatency
curl -i http://localhost:30080/api/error   # triggers BackendHighErrorRate
```

### 5. Breaking it on purpose
Delete a backend pod and watch the system react:

```bash
kubectl get pods -n app
kubectl delete pod -n app <backend-pod-name>
kubectl get pods -n app -w
```

Kubernetes reschedules the pod, Prometheus marks the old target down and
discovers the new one through the ServiceMonitor, and the dashboard shows
the dip and recovery. That loop — failure, detection, recovery, visibility
— is the whole point of the project.


## Troubleshooting flow: where it broke, the command, the fix

### Problem 1: Prometheus showed no targets for my app
**Symptom:** Prometheus → Status → Targets had no `backend` target. No error anywhere — silent failure.
**Debug commands:**
```bash
kubectl get servicemonitor -n app
kubectl get svc -n app --show-labels
kubectl get endpoints -n app backend-service
kubectl describe servicemonitor -n app backend-service-monitor
```
**Root cause:** The ServiceMonitor `selector.matchLabels` did not match the labels on the Service, so Prometheus Operator ignored it.
**Fix:** Aligned the Service labels with the ServiceMonitor selector (and named the service port so the endpoint matches), then re-applied:
```bash
kubectl apply -f manifests/monitoring/
```
**Verify:** Prometheus → Targets shows `serviceMonitor/app/backend-service-monitor/0` as **UP (1/1)**.

### Problem 2: Grafana dashboard never appeared
**Symptom:** Dashboard ConfigMap existed, but Grafana showed no dashboard.
**Debug commands:**
```bash
kubectl get configmap -n monitoring --show-labels | grep dashboard
kubectl logs -n monitoring -l app.kubernetes.io/name=grafana -c grafana-sc-dashboard --tail=50
```
**Root cause:** The ConfigMap was missing the label the Grafana sidecar watches for.
**Fix:** Labelled the dashboard ConfigMap `grafana_dashboard: "1"` so the sidecar auto-provisions it — no manual import, survives reinstalls.
**Verify:** Dashboard appears in Grafana automatically after apply; sidecar logs show it loaded.

### Problem 3: Nothing reachable from my laptop
**Symptom:** Pods were Running, but localhost URLs for Grafana/Prometheus/app did not open.
**Debug commands:**
```bash
kubectl get svc -A | grep NodePort
docker ps --format '{{.Names}} {{.Ports}}'
```
**Root cause:** Kind nodes are Docker containers; NodePorts stay inside unless the cluster config maps them out at creation time.
**Fix:** Declared `extraPortMappings` in `kind/kind-cluster-config.yaml` for Grafana (30000), Prometheus (30090), Alertmanager (30093) and the app (30080/30081), then recreated the cluster — port mappings cannot be added later.
**Verify:** All URLs open on localhost; `make all` rebuilds the whole setup from scratch.

### Problem 4: Alerts never fired
**Symptom:** Rules existed, but BackendHighErrorRate / BackendHighLatency stayed inactive.
**Debug commands:**
```bash
kubectl get prometheusrule -n app --show-labels
curl -i http://localhost:30080/api/error
curl -i http://localhost:30080/api/slow
```
**Root cause:** An alert needs a loaded rule (label must match the operator rule selector), traffic crossing the threshold, and time (P95 > 500ms sustained over a minute).
**Fix:** Matched the PrometheusRule labels to the operator selector and used the load generator plus `/api/error` and `/api/slow` endpoints to create real failing traffic on demand.
**Verify:** Alerts move Pending → Firing in Prometheus/Alertmanager during the test traffic.

### Break test: delete a pod on purpose
```bash
kubectl get pods -n app
kubectl delete pod -n app <backend-pod-name>
kubectl get pods -n app -w
```
Kubernetes reschedules the pod, Prometheus marks the old target down and discovers the new one through the ServiceMonitor, and Grafana shows the dip and recovery. Failure → detection → recovery → visibility: that loop is the point of this project.
## Key metrics (PromQL)

| Question | Query |
|---|---|
| Request rate | `sum(rate(http_requests_total{namespace="app"}[1m]))` |
| 5xx error rate % | `(sum(rate(http_requests_total{namespace="app", http_status=~"5.."}[1m])) / sum(rate(http_requests_total{namespace="app"}[1m]))) * 100` |
| P95 latency | `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{namespace="app"}[1m])) by (le))` |
| Pod CPU | `sum(rate(container_cpu_usage_seconds_total{namespace="app", container!=""}[1m])) by (pod)` |
| Pod memory | `sum(container_memory_working_set_bytes{namespace="app", container!=""}) by (pod)` |

## Repository structure

```
kind/         3-node Kind cluster config with port mappings
helm/         kube-prometheus-stack values (Prometheus, Grafana, Alertmanager)
manifests/    app/ (namespace, backend, frontend, load generator)
              monitoring/ (ServiceMonitor, PrometheusRule)
dashboards/   Grafana dashboard JSON + provisioning ConfigMap
app-src/      backend (instrumented Flask) and frontend (Nginx) sources
scripts/      setup / install / deploy / teardown (Bash + PowerShell)
Makefile      one-command workflow: make all / make down
```

## What I learned

- Observability is a system, not a tool: instrumentation, discovery,
  storage, alerting and visualisation each fail in their own way, and the
  labels/selectors connecting them are where most bugs live.
- Declarative beats manual: ServiceMonitor, PrometheusRule and dashboard
  ConfigMaps mean the whole stack rebuilds from Git with one command.
- If you can't trigger an alert on purpose, you don't know it works.
  The load generator and error endpoints are as important as the alerts.

## Teardown

```bash
make down
```

## License

MIT

