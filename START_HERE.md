# Start here

[English](START_HERE.md) · [Français](START_HERE_FR.md)

[Station — Observe & Experiment](https://github.com/neomundi-io/neomundi-station-public) · [Runtime Measurement — Measure & Integrate](README.md) · [Use Cases — Applications, Pilots & Evidence](https://github.com/neomundi-io/neomundi-use-cases) · [Get an API key — 500 free observations](https://controltower.neomundi.io/welcome)

[NeoMundi GitHub organization](https://github.com/neomundi-io)

NeoMundi Runtime Measurement is the developer entry point: measure an AI execution, receive a versioned record, and consume the signal in your own infrastructure.

## Choose your path

| You want to… | Start here | Status |
|---|---|---|
| Measure an answer you already have | [REST Quickstart](QUICKSTART.md) | Primary path |
| Generate through NeoMundi and consume SSE | [API guide §3](API_INTEGRATION_GUIDE.md#3-step-1--v1governstream-get-the-model-response) | Available |
| Integrate from Python | [Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) | [REST 3.8.0 checks](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/docs/COMPATIBILITY_380.md) |
| Connect an agent through MCP | [MCP connector](https://github.com/neomundi-io/neomundi-measurement-mcp) | [Releases](https://github.com/neomundi-io/neomundi-measurement-mcp/releases) |
| Validate a portable contract | [Interoperability](docs/INTEROPERABILITY.md) | v0.1 signed examples; v0.2 schema and fixtures |
| Understand signal meaning | [Measurement Contract](docs/MEASUREMENT_CONTRACT.md) | Draft v0.0 semantic contract |
| Use the hosted instrument | [NeoMundi Station](https://github.com/neomundi-io/neomundi-station-public) | Access granted case by case |
| Connect self-hosted n8n | [n8n node](https://github.com/neomundi-io/n8n-nodes-neomundi) | [Published npm package](https://www.npmjs.com/package/n8n-nodes-neomundi) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-en-dark.svg">
    <img alt="Measurement journey: input, evaluators and coverage, versioned observation with provenance, and independent consumption under the user's own policy." src="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-en-light.svg" width="100%">
  </picture>
</p>

## What you send

REST carries the prompt and response you want measured. SSE also carries generation arguments and your configured provider credential, so NeoMundi can call the provider for you. The signed interoperability contract excludes raw prompts, responses and provider/model identifiers by schema design.

[Data and confidentiality](https://github.com/neomundi-io/neomundi-io-data-protection) details processing and retention.

## Read in this order

1. [Quickstart](QUICKSTART.md)
2. [API integration guide](API_INTEGRATION_GUIDE.md)
3. [Measurement Contract](docs/MEASUREMENT_CONTRACT.md)
4. [Consumer Boundaries](docs/CONSUMER_BOUNDARIES.md)
5. [Interoperability](docs/INTEROPERABILITY.md)
6. [Versioning](VERSIONING.md)
7. [Source status](source-notes/SOURCE_STATUS.md)

## Reading the signals

Each signal has a status. Preserve missing values as unavailable. Stability, factuality and drift are distinct measurements; trends come from series of observations. Each contract is read under the schema version it declares.

The measurement contract distinguishes stability, coherence, factuality, semantic variability and risk. Consult the [interpretation table](docs/MEASUREMENT_INTERPRETATION_TABLE.md) for experimental fields such as `G`, `g_score` and `∆G`.

Depending on the contract, `governance.decision` may report `ALLOW`, `FLAG`, `REROUTE`, `HUMAN_REVIEW` or `STOP`. The schema fixes `execution_permission_changed` to `false`. Your application retains control over each action.

## Verify and review a measurement

- The [schemas](schema/) describe v0.1 and v0.2 contracts. The signed v0.1 examples exercise the [Python verifier](reference/python/) and SHA-256 and Ed25519/JWS checks. The v0.2 fixtures illustrate partial and unavailable states.
- [Station](https://github.com/neomundi-io/neomundi-station-public) keeps observations in the context of a campaign. [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.md) checks archives and attestations.
- **E2** in the [catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md) documents real API calls with confirmed persistence. Automated checks compare the recorded results against each integration’s manifest.
- [AI Act and GDPR](https://github.com/neomundi-io/ai-act-rgpd) explains where technical evidence can help. Your organisation remains responsible for compliance.

The full chain has run end to end on a real experimental case (Q-2) with an Ed25519 attestation: every technical check passed, and the global Q-2 verdict, **PARTIAL**, is reported exactly as measured. The frozen Q-2 corpus is kept private.

## Integration status

Historical snapshot from **28 November 2026**. For current releases, follow the links in the table at the top of this page.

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

## Infrastructure & Program Support

NeoMundi's independent AI observation and measurement initiative benefits from infrastructure and startup program support:

- **[Infomaniak](https://www.infomaniak.com/)** — Infrastructure partner supporting the development of NeoMundi's independent AI observation instrument.
- **[OVHcloud Startup Program](https://startup.ovhcloud.com/)** — Startup support program participant.
- **[NVIDIA Inception](https://www.nvidia.com/en-us/startups/)** — Member of NVIDIA's program for innovative startups.
