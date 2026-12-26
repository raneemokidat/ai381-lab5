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
## Lab 6: the LLM (Qwen on Ollama; the cloud size is qwen2.5:3b on CPU)

Numbers from `python -m llm.benchmark` on my laptop (Part 1) and the cloud-size run (Part 2, Option B:
the GHCR image from `llm-image.yml` run on my laptop with `--cpus 2 --memory 4g`, port 8003).
Price: Azure Container Apps, 2 vCPU / 4 GiB while running = **$0.216 per hour**.
Formula: $ per 1M tokens = price per hour ÷ (tokens per second × 3600) × 1,000,000.

| Where | Model | Concurrency | TTFT (s) | Total tokens/s | Cost while running | $ per 1M tokens |
|---|---|---|---|---|---|---|
| My laptop (Apple Silicon Mac GPU, Ollama app) | qwen3:4b-instruct | 1 | 0.03 | 48.2 | electricity only | about 0 |
| My laptop (Apple Silicon Mac GPU, Ollama app) | qwen3:4b-instruct | 4 | 5.06 | 48.7 | electricity only | about 0 |
| Cloud size: CPU only, 2 threads (see note) | qwen3:4b-instruct | 1 | 0.04 | 26.8 | $0.216 per hour | **$2.24** |
| Cloud size: CPU only, 2 threads (see note) | qwen3:4b-instruct | 4 | 7.01 | 27.5 | $0.216 per hour | **$2.18** |

My number: 0.216 ÷ (27.5 × 3600) × 1,000,000 = **$2.18 per 1M tokens** (at concurrency 4).

**How I measured the cloud size (note):** the GHCR image from `llm-image.yml` runs on my laptop with `--cpus 2 --memory 4g`
and answers on port 8003 (cold start 5.4 s), but it is amd64 and my Mac is arm64, so under emulation one short answer took
more than 20 minutes and the benchmark never finished. So I measured CPU-only speed natively instead: the Ollama app with
`num_gpu 0` and `num_thread 2` (like 2 vCPU). The qwen2.5:3b download failed, so I used qwen3:4b-instruct, which was already
on my laptop. Apple Silicon cores are faster than one cloud vCPU, so a real Azure 2 vCPU would probably be slower, which
makes the real cost per 1M tokens higher than $2.18.

**Cold start:** the cloud-size container answered `/v1/models` after about **5.4 seconds**, because the model is baked
into the image (no download at start). The first real question waits longer, while the model loads into memory.
Scale to zero costs nothing while idle, but after idle the first user pays this wait.

**amd64 vs arm64:** the image was built by GitHub Actions on an amd64 runner, and my laptop is an Apple Silicon (arm64) Mac,
so `docker pull` failed with *no matching manifest*. I ran it with `--platform linux/amd64` (Rosetta emulation), so my
cloud-size tokens/s is probably a bit lower than on a real amd64 cloud CPU like Azure's.

**Concurrency 4 on 2 vCPU:** total tokens/s barely grows and TTFT grows a lot, because the 4 requests share the
same 2 CPU cores and wait in a queue. CPU-only serving does not scale with concurrency; a GPU (or more replicas) does.

**When is a hosted API cheaper?** For our small, spiky traffic, a hosted pay-per-token API is cheaper: we pay only for
the tokens we use, with no cold start and a stronger model, while our own server costs $0.216 for every running hour
even when it generates few tokens. Running our own server pays off only with steady, high traffic that keeps it busy,
or when the data must not leave our own infrastructure (privacy).
