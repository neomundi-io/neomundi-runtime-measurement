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
| Integrate from Python | [Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) | 2.2.0 live-qualified (REST and SSE) |
| Connect an agent through MCP | [MCP connector](https://github.com/neomundi-io/neomundi-measurement-mcp) | Local 0.2.0 pilot-evaluated; source 0.3.0-rc.1 |
| Validate a portable contract | [Interoperability](docs/INTEROPERABILITY.md) | v0.1 signed examples; v0.2 schema and fixtures |
| Understand signal meaning | [Measurement Contract](docs/MEASUREMENT_CONTRACT.md) | Draft v0.0 semantic contract |
| Use the hosted instrument | [NeoMundi Station](https://github.com/neomundi-io/neomundi-station-public) | Access granted case by case |

## Primary path

```text
Your existing prompt and response
            ↓
      POST /v1/govern
            ↓
 Versioned measurement response
            ↓
 Signed interoperability contract (on request)
            ↓
 Your interpretation, policy and action
```

NeoMundi measures; your system decides. `governance.decision` is an advisory signal your system acts on under its own policy.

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

Every signal arrives with its own status, so you always know what was measured. A missing signal is reported as unavailable — read it as unavailable, not as zero. Stability, factuality and drift are distinct measurements; trends come from series of observations. Each contract is read under the schema version it declares.
