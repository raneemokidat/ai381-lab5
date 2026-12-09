# AI381 Lab 5 starter · a working Lab 3 service

Dr. Tariq Al-Omari · AI381 Machine Learning Operations · JUST · Fall 2026/27

Use this only if your own Lab 3 repository is not working. It contains a complete Lab 3 solution for the
churn model: the tested FastAPI service and container from Lab 2, MLflow tracking with three candidates
(`src/train/experiment.py`), the promotion gate (`src/train/promote.py`), Docker Compose with MLflow, and the
training workflow that deploys to Azure Container Apps with OIDC. The full Lab 5 instructions, checkpoints
and rubric are on e-learning. If you use this starter, say so in your video.

## Run it
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt -r requirements-mlops.txt
python -m src.train.train && pytest -q
docker build -t churn-api:local .
```
For Lab 5 you need the image in GHCR: push to `main` once and let the `ci` workflow publish it, then make
the package public (GitHub → Packages → Package settings → Change visibility).

## What Lab 5 adds (your work)
- minikube with metrics-server; a `deploy/` folder: Deployment with probes, requests and limits, Service, HPA,
  Gateway API `HTTPRoute`, a restricted non-root security context
- Argo CD syncing `deploy/`; CI updates the image tag by commit; a bad rollout and a rollback
- `/metrics`, Prometheus and Grafana (install settings for minikube are in `monitoring/values.yaml`) with four panels, one SLO with an alert, a k6 or Locust load test
- An Evidently drift report and `COST.md` for the same setup on AKS

## Lab 5: Kubernetes, GitOps and observability

| Folder / file | What it does |
|---|---|
| `deploy/base/` | Namespace (restricted, non-root), Deployment (probes, requests/limits), Service, HPA, Gateway + HTTPRoute, ServiceMonitor, kustomization (image tag) |
| `deploy/platform/gatewayclass.yaml` | The Envoy Gateway class, applied once per cluster |
| `deploy/argocd/application.yaml` | Argo CD watches `deploy/base` on `main` (auto sync, prune, self-heal) |
| `.github/workflows/gitops-bump.yml` | After `ci` publishes an image on `main`, writes the new tag into `deploy/base/kustomization.yaml` |
| `monitoring/values.yaml` | kube-prometheus-stack settings for minikube |
| `monitoring/dashboard.json` | Grafana dashboard: requests per second, p95 latency, error rate, prediction distribution |
| `monitoring/slo-rules.yaml` | SLO (99% success, p95 < 300 ms) as recording rules and two alerts |
| `loadtest/k6.js` | k6 load test (20 → 60 users) |
| `drift/drift_report.py` | Evidently drift report on shifted requests → `reports/drift_report.html` |
| `COST.md` | Monthly cost on AKS vs Azure Container Apps |
