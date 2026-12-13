<div align="center">

[![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md) · [![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README_FR.md)

# NeoMundi Measurement

Measure an existing AI execution with REST or follow signals during generation with SSE.

[![Get an API key — 500 free observations](https://img.shields.io/static/v1?label=API&message=500%20free%20observations&color=1d4ed8&style=flat)](https://controltower.neomundi.io/welcome)

[First measurement](QUICKSTART.md) · [Choose a path](START_HERE.md) · [Use cases](https://github.com/neomundi-io/neomundi-use-cases)

</div>

---

## Documentation and integrations

[Start here](START_HERE.md) · [First measurement](QUICKSTART.md) · [API guide](API_INTEGRATION_GUIDE.md) · [Signals](docs/MEASUREMENT_CONTRACT.md) · [Interoperability](docs/INTEROPERABILITY.md) · [Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) · [Framework integrations](https://github.com/neomundi-io/neomundi-integrations) · [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp)

Technical capability status (REST, SSE, interoperability, SDK and MCP) is covered under [Integration status](#integration-status).

---


## Attach it to the stack you already run

**Integrate with your existing AI stack.** One measurement API. Published integrations. Verifiable evidence.

If your application already runs one of these hosts, attach the measurement at the hook the host
already gives you. The integration speaks the contracts documented here for you, and every
observation carries the latency and token count **that host actually observed**.

| Your stack | Package | Evidence |
|---|---|---|
| LangChain | [`langchain-neomundi`](https://pypi.org/project/langchain-neomundi/) | **E2** |
| LiteLLM | [`litellm-neomundi`](https://pypi.org/project/litellm-neomundi/) | **E2** |
| MLflow | [`mlflow-neomundi`](https://pypi.org/project/mlflow-neomundi/) | **E2** |
| Microsoft Agent Framework | [`agent-framework-neomundi`](https://pypi.org/project/agent-framework-neomundi/) | **E2** |
| OpenAI Agents SDK | [`openai-agents-neomundi`](https://pypi.org/project/openai-agents-neomundi/) | **E2** |
| OpenTelemetry | [`otel-neomundi`](https://pypi.org/project/otel-neomundi/) | **E2** |
| Langfuse | [`langfuse-neomundi`](https://pypi.org/project/langfuse-neomundi/) | **E2** |

The table lists the hosts whose integration carries evidence level **E2**; the library also
publishes integrations at **E1**. The generated [catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)
is the source of truth for the full list and for each level.

**E2** is computed by CI: it opens a proof file under the integration's `evidence/` and
compares its numbers to what the manifest asserts. E2 means real calls executed against this API and
re-read as persisted.

**[Integration library](https://github.com/neomundi-io/neomundi-integrations)** ·
**[Catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)**

## From an AI interaction to an inspectable measurement

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-en-dark.svg">
    <img alt="Measurement journey: input, evaluators and coverage, versioned observation with provenance, and independent consumption under the user's own policy." src="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-en-light.svg" width="100%">
  </picture>
</p>

The same instrument measures an existing response over REST and streams generation with measurements over SSE. Every record states which signals were measured and with what coverage, and your system keeps full authority over interpretation and action.

---

## The NeoMundi product chain

**Measurement → Station → Evidence** — three complementary products, one coherent route from measuring AI behaviour to independently checking its technical evidence.

| Step | Product | Purpose |
|---|---|---|
| **1 · Measure** | [Measurement](https://github.com/neomundi-io/neomundi-runtime-measurement) | Capture versioned measurement results, status and evaluator coverage. Access through [REST API](https://github.com/neomundi-io/neomundi-runtime-measurement), [Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) or [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp). |
| **2 · Contextualise** | [Station](https://github.com/neomundi-io/neomundi-station-public) | Organise controlled observations and campaigns, retain provenance and export records. |
| **3 · Verify** | [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) | Check archive integrity, trace artefacts and verify signed attestations. [User guide](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.md) · [Technical demo](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.md#verify-our-figures--the-four-commands). |

**Take the next step:** [Explore Station](https://github.com/neomundi-io/neomundi-station-public) · [Verify with Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) · [Discuss a pilot](mailto:contact@neomundi.io).

The full chain has run end to end on a real experimental case (Q-2) with an Ed25519 attestation: every technical check passed, and the global Q-2 verdict, **PARTIAL**, is reported exactly as measured. The frozen Q-2 corpus is kept private.

---

NeoMundi measures an AI execution under declared conditions and returns a structured, timestamped measurement record. Your system can retain the record, compare compatible observations, and request a signed interoperability contract that anyone can verify.

NeoMundi measures; your system decides. Interpretation, policy and execution stay with the consuming system.

```text
Measurement → Interpretation → Policy → Execution
   NeoMundi   └──────────── your system ────────────┘
```

## Choose your path

| Goal | Path | Start |
|---|---|---|
| Measure an answer you already produced | REST `POST /v1/govern` | [Quickstart](QUICKSTART.md) |
| Generate through NeoMundi and receive streamed events | SSE `POST /v1/govern/stream` | [API guide](API_INTEGRATION_GUIDE.md#3-step-1--v1governstream-get-the-model-response) |
| Integrate from Python | Python SDK | [SDK](https://github.com/neomundi-io/neomundi-python-sdk) |
| Measure from an agent | MCP connector | [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp) |
| Validate a portable record | JSON Schema + signature verification | [Interoperability](docs/INTEROPERABILITY.md) |
| Use the hosted instrument | NeoMundi Station | [Station](https://github.com/neomundi-io/neomundi-station-public) |

## Get your first measurement

The primary path measures an execution you already hold. No provider API key is needed, and NeoMundi does not regenerate the answer.

```bash
curl -X POST "https://api.neomundi.io/v1/govern" \
  -H "X-API-Key: YOUR_NEOMUNDI_KEY" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{
    "source_type": "llm",
    "mode": "OBS",
    "llm_prompt": "What is the capital of France?",
    "llm_response": "Paris.",
    "raw_metrics": {"token_count": 1, "latency_ms": 120}
  }'
```

Set `raw_metrics.token_count` and `raw_metrics.latency_ms` to the values your stack observed. Keep the full response: it carries its versions and the explicit state of every signal, including partial and unavailable ones.

Anyone can then verify the record, no key needed:

```bash
curl https://api.neomundi.io/v1/rgc/verify/<request_id>
```

[**Follow the complete REST path →**](QUICKSTART.md)

## What NeoMundi measures

NeoMundi reports bounded behavioral and operational signals for each observation. Depending on the deployed measurement version and enabled checks, records expose signals related to stability, coherence, factuality, semantic variability or risk.

The Metric Contract vocabulary, the experimental `G`/`g_score`/`∆G` material and the RGC fields are each documented on their own terms in the [Measurement Contract](docs/MEASUREMENT_CONTRACT.md) and the [Interpretation Table](docs/MEASUREMENT_INTERPRETATION_TABLE.md).

## How it works

```text
Your AI execution
       ↓
NeoMundi Measurement API
       ↓
Versioned measurement record
       ├──── signed interoperability contract (on request)
       ↓
Your storage, interpretation, policy and action
```

`governance.decision` is an advisory signal — `ALLOW`, `FLAG`, `REROUTE`, `HUMAN_REVIEW` or `STOP` — that your system acts on under its own policy. The interoperability schema fixes `execution_permission_changed` to `false`: the signal informs, your system executes.

## What your system receives

A response carries an identifier and timestamp, version and provenance information, measured values, status and coverage, limitations, and advisory fields. For portable exchange, request a versioned JSON contract with `POST /v1/rgc/contracts/{request_id}`, validate it against the matching schema, and verify its SHA-256 fingerprint and Ed25519/JWS signature.

## Integration status

Checked against the linked repositories on **28 November 2026**.

| Path | Status | Evidence |
|---|---|---|
| REST API | **Available — primary path** | Route and fields confirmed by integration code. |
| SSE API | **Available** | NeoMundi calls the provider with your configured credential and streams the answer with measurements. |
| Python SDK 2.2.0 | **Live-qualified 2026-11-26: REST passed, SSE passed** | Qualified against production at `measurement_version` 3.5.0 — four authorised REST calls covering both runtime metrics present, each absent and both absent, plus one authenticated SSE stream. [Evidence](https://github.com/neomundi-io/neomundi-python-sdk/tree/main/docs/evidence/) |
| Local MCP plugin 0.2.0 | **Pilot-evaluated** | REST/SSE live qualification completed on 26 October 2026. |
| MCP 0.3.0-rc.1 source | **Release candidate** | Adds response-schema validation. |
| Hosted MCP | **Transport validated** | Served separately from the local plugin. |
| Interop v0.1 | **Signed, re-verified** | Two bundled examples pass schema, hash and signature checks. |
| Interop v0.2 | **Schema available** | Enforces explicit partial and unavailable states; bundled fixtures illustrate the structure. |

## Data, privacy and provenance

Three clear boundaries:

1. **Data submitted for measurement.** REST carries the prompt and response text. SSE carries generation arguments and your configured provider credential.
2. **Internal processing.** Submitted material is processed by the enabled evaluators and services of the deployment.
3. **Interoperability disclosure.** The signed exchange contract excludes raw prompts, responses and provider/model identifiers by schema design.

Processing destinations and retention are detailed in [Data and confidentiality](https://github.com/neomundi-io/neomundi-io-data-protection).

## Trust, Compliance & Data Protection

Runtime Measurement supplies technical evidence — measurements, coverage, provenance, explicit unavailable states and signed exchange records — that your governance and compliance teams can build on.

- [**AI Act & GDPR — Operational Evidence**](https://github.com/neomundi-io/ai-act-rgpd) — maps the technical contribution to compliance processes, with legal responsibilities kept with the organisation.
- [**Data Protection & Confidentiality**](https://github.com/neomundi-io/neomundi-io-data-protection) — documents what is transmitted to the API and evaluators, what Station records or withholds, and how retention is checked per deployment.

## Evidence

- Two v0.1 contracts are independently re-verified for schema, SHA-256 hash and Ed25519/JWS signature.
- v0.2 schemas enforce explicit partial and unavailable states.
- The Python verifier is cross-checked on the signed v0.1 examples.
- Any record can be checked publicly with `GET /v1/rgc/verify/{request_id}`, no key needed.

See [source status](source-notes/SOURCE_STATUS.md) for provenance and evidentiary weight.

## Reading the signals

Each signal measures one thing, and the record says how much was measured:

- stability and factual correctness are separate signals;
- `FLAG` and `ALLOW` are advisory signals for your policy;
- a missing signal is reported as unavailable, never as zero;
- drift and trends are read across a series of observations.

## Documentation

| Document | Purpose |
|---|---|
| [START_HERE.md](START_HERE.md) | Select an integration path. |
| [QUICKSTART.md](QUICKSTART.md) | Obtain a REST measurement and a signed contract. |
| [API_INTEGRATION_GUIDE.md](API_INTEGRATION_GUIDE.md) | REST, SSE, errors and verification. |
| [Measurement Contract](docs/MEASUREMENT_CONTRACT.md) | Signal meanings and scope. |
| [Interoperability](docs/INTEROPERABILITY.md) | Contract, versions and verification. |
| [Consumer Boundaries](docs/CONSUMER_BOUNDARIES.md) | How measurement feeds your policy and action. |
| [VERSIONING.md](VERSIONING.md) | Version schemes. |
| [schema/](schema/) | Authoritative v0.1 and v0.2 schemas. |
| [reference/python/](reference/python/) | Reference integration and verifier. |

## Infrastructure & Program Support

NeoMundi's independent AI observation and measurement initiative benefits from infrastructure and startup program support:

- **[Infomaniak](https://www.infomaniak.com/)** — Infrastructure partner supporting the development of NeoMundi's independent AI observation instrument.
- **[OVHcloud Startup Program](https://startup.ovhcloud.com/)** — Startup support program participant.
- **[NVIDIA Inception](https://www.nvidia.com/en-us/startups/)** — Member of NVIDIA's program for innovative startups.

---

**One measurement layer.**  
**Multiple use cases.**  
**Multiple infrastructures.**

> **Your system. Your decisions. Our measurement signal.**
