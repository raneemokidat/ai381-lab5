# COST.md: the churn API on Azure, per month

Prices from the Azure pricing calculator, region **East US**, pay-as-you-go, 730 hours per month, USD.
Same setup as on minikube: 2 to 6 pods (100m CPU / 256Mi each), a load balancer in front, Prometheus and Grafana.

## Option A: AKS (two small nodes)

| Item | Choice | Price | Per month |
|---|---|---|---|
| Control plane | AKS Free tier (no SLA) | $0 | $0.00 |
| Nodes | 2 × Standard_B2s (2 vCPU, 4 GB) | $0.0416 / hour each | $60.74 |
| OS disks | 2 × Standard SSD E10 (128 GiB) | $9.60 each | $19.20 |
| Load balancer | Standard LB, first 5 rules (for the Gateway's Envoy service) | $0.025 / hour | $18.25 |
| Public IP | 1 × Standard static IP | $0.005 / hour | $3.65 |
| Monitoring | kube-prometheus-stack inside the cluster (same as Lab 5) | runs on the nodes | $0.00 |
| **Total** | | | **≈ $102 / month** |

Notes: data processed by the load balancer ($0.005 per GB) is close to $0 for a small API. With the Standard tier (uptime SLA)
the control plane adds $0.10 per hour, about $73, so a production cluster is about $175. Two B2s nodes (8 GB in total)
are enough for 6 API pods (6 × 256Mi) plus Prometheus, Grafana, Argo CD and Envoy.

## Option B: Azure Container Apps, scaled to zero

| Item | Assumption | Price | Per month |
|---|---|---|---|
| vCPU | 0.5 vCPU, active about 3 hours a day (90 h = 162,000 vCPU-seconds) | first 180,000 vCPU-s free | $0.00 |
| Memory | 1 GiB, same time (324,000 GiB-seconds) | first 360,000 GiB-s free | $0.00 |
| Requests | 1 million per month | first 2 million free | $0.00 |
| **Total** | | | **≈ $0 / month** |

If the app never scales to zero (one replica active all month), it is about 1,134,000 billable vCPU-s × $0.000024
+ 2,268,000 billable GiB-s × $0.000003 ≈ **$34 / month**, still cheaper than AKS.

## When each choice wins

AKS wins when traffic is steady all day, when we run several services that share the same nodes, or when we need full
Kubernetes control (Argo CD, HPA tuning, our own Prometheus and Gateway), because then the fixed ≈ $102 is spread over everything.
Container Apps wins for one small model API with quiet periods, because it scales to zero and the free grant covers a student
or demo workload, so we pay almost nothing and do not manage nodes at all.
The trade-off is cold starts and less control on Container Apps, against a fixed monthly bill and more operations work on AKS.
