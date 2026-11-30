# Project 1 — Basic AI Platform

> Month 1 of the [learning plan](../Learn_Labs_Plan.md). A self-hosted AI platform
> that fronts an existing local model server with a **governed gateway**, a chat
> UI, vector-capable storage, response caching, and full **observability** (app +
> host + GPU).

Users only ever touch the chat UI; every model call is funnelled through a single
OpenAI-compatible gateway where auth, caching, logging, and (later) cost controls
live. The model server is treated as an internal "Bedrock equivalent" and is **not**
part of this stack — the platform *consumes* it.

Run with Docker Compose first to learn the stack end-to-end, then port to
Kubernetes / GitOps (ArgoCD) on Talos.

## Architecture

```mermaid
flowchart TB
    user(["User / Browser"])

    subgraph host["Docker Compose — dev host"]
        webui["Open WebUI<br/>:3000"]
        litellm["LiteLLM Gateway<br/>:4000"]
        pg[("PostgreSQL + pgvector<br/>:5432")]
        redis[("Redis<br/>:6379")]
        prom["Prometheus<br/>:9090"]
        graf["Grafana<br/>:3001"]
    end

    subgraph ai["ai-server — RTX PRO 6000 96GB / 128GB RAM"]
        ollama["Ollama<br/>:11434"]
        node["node_exporter<br/>:9100"]
        dcgm["dcgm-exporter<br/>:9400"]
        gpu{{"NVIDIA RTX PRO 6000 Blackwell Max-Q"}}
    end

    user --> webui
    webui -->|"OpenAI API + Bearer master key"| litellm
    litellm -->|"/v1 OpenAI-compatible"| ollama
    litellm -->|"keys · spend · logs"| pg
    litellm -->|"response cache"| redis
    ollama --- gpu

    prom -. scrape .-> litellm
    prom -. scrape .-> node
    prom -. scrape .-> dcgm
    graf --> prom

    classDef store fill:#e8f0fe,stroke:#4285f4,color:#000;
    class pg,redis store;
```

### Request flow

1. A user signs into **Open WebUI** (session signed with `WEBUI_SECRET_KEY`).
2. Open WebUI calls **LiteLLM** using the OpenAI API, authenticating with the
   `LITELLM_MASTER_KEY` — it has no direct knowledge of the model server.
3. **LiteLLM** routes the request to **Ollama** on `ai-server` over the
   OpenAI-compatible `/v1` API, caching responses in **Redis** and writing keys,
   spend, and request logs to **PostgreSQL**.
4. **Prometheus** scrapes LiteLLM (gateway metrics), `node_exporter` (host), and
   `dcgm-exporter` (GPU); **Grafana** visualizes all three.

## Components

| Service | URL | Role |
|---|---|---|
| **Open WebUI** | http://localhost:3000 | Chat UI — the only user-facing entry point |
| **LiteLLM** | http://localhost:4000 | OpenAI-compatible gateway: routing, auth, caching, audit |
| **PostgreSQL + pgvector** | internal `:5432` | Keys, spend, request logs; vector store for RAG (Project 2) |
| **Redis** | internal `:6379` | LiteLLM response cache |
| **Prometheus** | http://localhost:9090 | Metrics scraping (app + host + GPU) |
| **Grafana** | http://localhost:3001 | Dashboards (default datasource pinned to `uid: prometheus`) |
| **Ollama** *(external)* | `ai-server:11434` | Model server on the RTX PRO 6000 box — consumed, not managed here |

## Models

Exposed through the gateway (`litellm/config.yaml`). Names are gateway aliases;
they map to real Ollama models on `ai-server`.

| Gateway name | Backend model | Notes |
|---|---|---|
| `llama3` | qwen3.8:27b | **Alias** for the current daily driver (was Llama 3 8B) |
| `qwen3.8` | qwen3.8:27b | 27B (~18GB) — daily driver; tools, thinking, vision |
| `gemma4` | gemma4:e4b | Small/fast — titles, tagging, classification |
| `coder` | qwen3-coder:30b | **Alias** for the current coding model (was qwen2.5-coder:14b) |
| `qwen3-coder` | qwen3-coder:30b | 30B MoE (~19GB) — agentic coding, 256K ctx |
| `llama3.1` / `gemma2` / `phi4` / `qwen2.5` / `deepseek-coder` / `qwen3-8b` | (2024-era 8–16B) | Legacy, kept for comparison; slated for removal |
| `qwen3` | qwen3.6:latest | 36B MoE (~24GB) — fully in VRAM |
| `qwen3-next` | qwen3-next:80b | 80B MoE (~50GB) |
| `gpt-oss` | gpt-oss:120b | 120B MoE (~65GB MXFP4) — reasoning; tools |
| `qwen3.5` | qwen3.5:122b | 122B MoE (~81GB) — VRAM-exclusive, highest quality |
| `embed-nomic` | nomic-embed-text | 768-dim embeddings (RAG default) |
| `embed-bge-m3` | bge-m3 | 1024-dim, hybrid (dense+sparse) |
| `embed-qwen3` | qwen3-embedding:4b | 2560-dim, 32k ctx — benchmark contender |
| `embed-arctic2` | snowflake-arctic-embed2 | 1024-dim, benchmark contender |

> `kimi-k2` (cloud-proxied) is present but commented out — it needs `ollama signin`
> on `ai-server`. GPU sizing: the RTX PRO 6000's 96 GB holds every listed model fully in
> VRAM (largest, `qwen3.5`, is ~81 GB); big models evict smaller residents rather than
> spilling to RAM. (The original 16 GB RTX 5080 forced CPU/RAM offload above 14B.)

## Quick start

```bash
cd project-1-basic-ai-platform
./scripts/gen-env.sh           # writes .env with random secrets (chmod 600)
```

Override the connectivity values if your model server differs from the default:
- `AI_SERVER_IP=<ip> ./scripts/gen-env.sh` — the AI server's IP (LiteLLM target
  + Prometheus exporter scrapes)
- `LOCAL_AI_BASE_URL=http://<host>:11434/v1` for a non-default endpoint

Bring it up and verify:

```bash
docker compose up -d
docker compose ps
./scripts/smoke-test.sh        # exercises every model + cache + UI + metrics
```

Open **http://localhost:3000**, create the first (admin) account, pick a model
(start with `llama3`), and chat. If a model is missing, confirm the names in
`litellm/config.yaml` match what `ai-server` actually serves
(`curl http://<ai-server>:11434/api/tags`).

## Observability

- **Grafana** → http://localhost:3001 → folder **AI Platform** →
  **"LiteLLM — AI Gateway Overview"**. Panels: request rate, token throughput,
  p95 latency (model vs gateway overhead), cache hit ratio, plus **GPU** (VRAM vs
  the 96 GB ceiling, utilization, temp, power) and **host** (CPU, memory, disk).
- **Host + GPU metrics** require `node_exporter` and `dcgm-exporter` running on
  `ai-server` — see [`docs/ai-server-monitoring.md`](docs/ai-server-monitoring.md).
- Check scrape health at http://localhost:9090/targets — `litellm`,
  `node-ai-server`, and `dcgm-ai-server` should all be **up**.

Tip: load `qwen3.5` in Open WebUI and watch the VRAM gauge climb toward 96 GB — you
can *see* it evict the smaller residents, right next to the latency panel.

## Repository layout

```
project-1-basic-ai-platform/
├── docker-compose.yml          all services + the aiplat network
├── litellm/config.yaml         gateway: model routing, Redis cache, Postgres, metrics
├── postgres/init/01-init.sql   creates litellm/openwebui/knowledge DBs + pgvector
├── prometheus/prometheus.yml   scrape jobs: litellm, node-ai-server, dcgm-ai-server
├── grafana/provisioning/       datasource (pinned uid) + auto-loaded dashboard
├── scripts/smoke-test.sh       end-to-end verification through the gateway
└── docs/ai-server-monitoring.md  install node_exporter + dcgm-exporter on ai-server
```

## Configuration notes

- **Secrets** live only in `.env` (gitignored, `chmod 600`). `LITELLM_SALT_KEY`
  encrypts stored provider keys — set once, never rotate.
- **AI server address** is kept out of committed files: `prometheus.yml` scrapes
  the hostname `ai-server`, which the Prometheus container resolves via
  `extra_hosts: ["ai-server:${AI_SERVER_IP}"]` from `.env`.
- **Adding a model:** pull it on `ai-server` (`ollama pull <name>`), add a
  `model_list` entry in `litellm/config.yaml`, then `docker compose restart litellm`.

## Security model

- LiteLLM is the **single trust boundary**: Ollama has no auth, so the gateway is
  where authentication, audit logging, and cost control are enforced.
- Only Open WebUI (`:3000`) and the dashboards are meant for users; the data
  stores (`:5432`, `:6379`) stay on the internal `aiplat` network.
- Prometheus exporters serve unauthenticated metrics — keep `:9100`/`:9400`
  firewalled to the monitoring host, and `:11434` (unauthenticated inference +
  model management) to the k8s nodes + admin host (see the monitoring doc).
- Full analysis: [`docs/threat-model.md`](docs/threat-model.md) (OWASP LLM
  Top 10 2025 — trust boundaries, controls, accepted-risk register).
- **Variant divergence (deliberate, k8s-first):** the Compose stack still uses
  the LiteLLM master key from Open WebUI and has no NetworkPolicy/Kyverno
  equivalent; scoped virtual keys, CNPs, and admission policy are enforced in
  the [k8s variant](../project-1-basic-ai-platform-k8s). The two
  `litellm/config.yaml` files (and the guardrail hook) stay byte-identical —
  CI enforces the parity.

## Roadmap

Synced with the [learning plan](../Learn_Labs_Plan.md) (2026 revision) — the
remaining items are its Month 1 "hardening pass."

- [x] Gateway + UI + Postgres/pgvector + Redis on Compose
- [x] App, host, and GPU observability (Prometheus + Grafana)
- [x] Port to Kubernetes + ArgoCD on Talos → [`../project-1-basic-ai-platform-k8s`](../project-1-basic-ai-platform-k8s)

### Hardening pass (Month 1)

- [x] Per-user LiteLLM virtual keys + budgets + per-key model allow-lists
      (master key retired from Open WebUI — k8s variant; Compose stays on the
      master key by design, see Security model)
- [x] NetworkPolicies in the k8s variant: default-deny CNPs, egress pinhole to
      `ai-server:11434` + DNS; exporter + Ollama firewall documented
- [x] Kyverno policies: image digests, no root/privileged, resource requests +
      memory limits; cosign verify (LiteLLM — the only signing upstream) +
      Trivy SBOMs in CI
- [x] LiteLLM guardrail hook (heuristic prompt-injection detection, blocking +
      flagging tiers) + audit logs in SpendLogs with 90d retention
- [x] CI: helm template + kubeconform, Trivy config/image gates, shellcheck,
      SBOM artifacts (prompt-injection regression suite lands with the Month 2
      red-team harness)
- [x] Threat model at [`docs/threat-model.md`](docs/threat-model.md)

### Later (per plan)

- [ ] RAG ingestion into pgvector (Month 1 compressed RAG exercise)
