<p align="center">
  <img src="https://raw.githubusercontent.com/tchoupi663/weave/main/docs/images/weave-banner.png" alt="Weave" width="640">
</p>

# Weave

**Observed topology. Retained history. A bounded suspect architecture region for AI investigators.**

Weave is an incident-replay topology app for a Kubernetes application. It constructs a workload graph from Cilium Hubble L4 flows and Grafana Beyla HTTP spans, retains a time-bucketed history, reads the Argo CD desired inventory read-only, and turns a selected incident window into a bounded suspect region.

> An edge exists because traffic was observed crossing the network. A manifest never creates one.

## Why Weave

During an incident, the expensive part is deciding **where to look**. Per-service dashboards show symptoms; they do not show how a slow or failing workload propagates. Weave keeps the observed dependency graph next to its history and produces a **suspect region** — the edges and nodes worth investigating — instead of claiming a single root cause.

The output is deliberately bounded: an anchor from the triggering symptom, the edges whose evidence moved in the incident window, and the lifecycle changes that touched them.

## How it works

| Source | Signal | Role |
| --- | --- | --- |
| Cilium Hubble Relay | L3/L4 flows: forwarded traffic, TCP flags, verdicts | Nodes, edges, connections, events |
| Grafana Beyla | HTTP spans over OTLP HTTP/protobuf | Requests, status classes, p50/p95, routes on five edges |
| Argo CD | Object inventory through a read-only API token | Declared workloads, lifecycle state, change events; never creates an observed edge |
| Chaos Mesh | Injected faults | Incident-replay acceptance only |

Weave runs as four Go services in `weave-system`:

| Service | Owns | State |
| --- | --- | --- |
| `weave-live` | Hubble and Beyla ingest, the observed graph, snapshot/SSE/reset, the observation feed | In memory |
| `weave-history` | Edge metrics, incidents, evidence, timeline, recording gaps | DuckDB + SQLite on `weave-data` |
| `weave-inventory` | Argo inventory reconciliation, lifecycle state, change events | SQLite on `weave-inventory-data` |
| `weave-api` | The built UI and the single browser origin; proxies the frozen `/api/*` contract | None |

No service calls the Kubernetes API. Only `weave-inventory` talks to Argo CD. Only `weave-history` and `weave-inventory` are stateful, each with its own ReadWriteOnce volume.

### Retention

- 5-second edge buckets for **24 hours**
- 1-minute rollups for **7 days**
- Lifecycle change events for **30 days**
- Raw flows and spans are never retained

A recording gap is explicit. Missing history is not the same as zero traffic.

## Architecture

```text
                  Target App — namespace weave
  Simulator ──► Frontend ──► Gateway ──┬──► Auth
                                       ├──► Catalog
                                       ├──► Orders ──► Postgres
                                       └──► Payment ──► External
                          ▲
             Hubble L4    │    Beyla L7 (gateway only)
                          │
                    ┌─────┴─────┐
                    │ weave-live│  in-memory observed graph
                    └─────┬─────┘
          observation feed│
                    ┌─────▼───────┐     ┌──────────────────┐
                    │weave-history│     │ weave-inventory  │◄── Argo CD
                    │DuckDB+SQLite│     │ SQLite           │    (read-only)
                    └─────┬───────┘     └────────┬─────────┘
                          └──────┬───────────────┘
                          ┌──────▼──────┐
     browser ◄────────────│  weave-api  │  SPA + /api BFF proxy
                          └─────────────┘
```

## Incident replay

An incident is created for a selected window:

1. A **15-minute baseline** precedes the window.
2. `weave-history` materializes per-edge evidence for the window: error-rate and latency change against that baseline.
3. The UI shows a scrub timeline, the suspect-region canvas, per-edge evidence, and lifecycle changes.
4. Incidents survive restarts.

The acceptance run is a 20-minute replay against the Target App: 15 minutes healthy, a 2-minute Chaos Mesh `HTTPChaos` fault that turns Catalog `GET /api/products` into HTTP 500s, and 3 minutes of recovery.

The 2026-11-14 acceptance passed on both the single-process and four-service deployments. Suspect edges were `Frontend → Gateway` and `Gateway → Catalog`; Auth, Orders, and Payment stayed outside the region. The four-service run produced 205 timeline frames, no recording gap in the incident context, and an incident that survived a history/inventory restart with identical JSON.

![Weave incident workspace](https://raw.githubusercontent.com/tchoupi663/weave/main/docs/images/weave-incident-workspace.png)

## Quick start

Prerequisites:

- Docker with Compose
- Go 1.26+ for Weave; Go 1.24+ for the Target App and Simulator
- Node 20+ for local frontend builds
- `kind`, `kubectl`, `helm`
- A kind cluster with Cilium/Hubble, Argo CD, Chaos Mesh, and Beyla

Bring the whole stack up:

```bash
git clone https://github.com/tchoupi663/weave.git
cd weave
./scripts/weave-up.sh
```

The script builds and kind-loads the four services, installs the umbrella chart, waits for the deployments, and port-forwards the UI to <http://127.0.0.1:8090>.

Drive traffic:

```bash
kubectl -n weave port-forward svc/frontend 8443:8000
(cd services/simulator && go run ./cmd/sim run --config run.yaml)
```

Run the 20-minute incident replay:

```bash
./scripts/incident-replay.sh
```

See [Run Weave](https://github.com/tchoupi663/weave#run-weave) and [deploy/README.md](https://github.com/tchoupi663/weave/blob/main/deploy/README.md) for the manual steps, including the read-only Argo CD token.

![Weave topology](https://raw.githubusercontent.com/tchoupi663/weave/main/docs/images/weave-topology.png)

## Key ideas

- **Observed, not declared.** The graph is built from traffic; Declared Architecture only annotates lifecycle.
- **L4 and L7 are separate.** Connections/events and HTTP requests are never summed.
- **Latency provenance.** Every edge carries `latency_source`: `client`, `server`, or `mixed`.
- **Bounded answer.** The output is a suspect region, not a single root cause.
- **Gaps are data.** A recording outage is shown as a gap, not as zero traffic.

## Repository map

| Path | Contains |
| --- | --- |
| `services/app/` | Target App: Frontend, Gateway, Auth, Catalog, Orders, Payment, Postgres, External |
| `services/simulator/` | Traffic generator and Expected Topology reports |
| `services/weave/` | The four Weave services and the operator UI |
| `services/agent/` | Investigator CLI and five read-only MCP servers |
| `deploy/` | Helm charts, kind + Cilium bootstrap, Argo CD, Chaos Mesh, Beyla |
| `docs/` | Contracts, ADRs, acceptance, benchmark, specs |
| `scripts/` | Up, integration, degradation, and incident-replay harnesses |

## Status

- **Incident replay:** PASS on 2026-11-14 for both deployments. Evidence in [docs/acceptance.md](https://github.com/tchoupi663/weave/blob/main/docs/acceptance.md).
- **Agent benchmark:** the fresh three-arm pass identified root cause and failure mode 27/27 times across no-graph, confined-graph, and unconfined-graph arms. The no-graph arm used roughly 21–24% fewer tokens. That is **one repetition**, not a settled conclusion. See [docs/agent-benchmark.md](https://github.com/tchoupi663/weave/blob/main/docs/agent-benchmark.md).

Not included in this slice:

- Authentication; the API is internal and port-forward only.
- An Agent UI; the read API is shared with the investigator.
- Historical full-topology reconstruction at an arbitrary `at=...`; the incident timeline is built from suspect-edge frames, and `Live topology` opens the current graph.
- A statistical single-root-cause claim.
- Phone layout.

## Documentation

- [README](https://github.com/tchoupi663/weave#readme)
- [Weave contract](https://github.com/tchoupi663/weave/blob/main/docs/weave-contract.md)
- [Internal service contract](https://github.com/tchoupi663/weave/blob/main/docs/weave-internal-api.md)
- [Acceptance record](https://github.com/tchoupi663/weave/blob/main/docs/acceptance.md)
- [Agent benchmark](https://github.com/tchoupi663/weave/blob/main/docs/agent-benchmark.md)
- [Glossary](https://github.com/tchoupi663/weave/blob/main/GLOSSARY.md)
- [Product](https://github.com/tchoupi663/weave/blob/main/PRODUCT.md)
- [Design](https://github.com/tchoupi663/weave/blob/main/DESIGN.md)
- [ADRs](https://github.com/tchoupi663/weave/tree/main/docs/adr)
- [Specs](https://github.com/tchoupi663/weave/tree/main/docs/specs)

## Development

Weave uses Spec-Driven Development with [GitHub Spec Kit](https://github.com/github/spec-kit). The toolkit is installed locally and not versioned; the artifacts it produces live under [`docs/specs/`](https://github.com/tchoupi663/weave/tree/main/docs/specs).

The project constitution holds non-obvious rules a plan can silently violate: observed edges only, L4/L7 never summed, `latency_source` always exposed, gaps are missing data, and the output is a region.

## License

MIT. See [LICENSE](https://github.com/tchoupi663/weave/blob/main/LICENSE).
