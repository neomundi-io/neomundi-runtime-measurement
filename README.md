<div align="center">

[![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md) · [![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README_FR.md)

# NeoMundi Measurement

Measure an answer your chatbot has already produced. Inspect the available signals and request a signed contract to share the result.

[![Get an API key — 500 free observations](https://img.shields.io/static/v1?label=API&message=500%20free%20observations&color=1d4ed8&style=flat)](https://controltower.neomundi.io/welcome)

</div>

## Get your first measurement

**Without a key**, open [a real API response](examples/first-measurement.json) and [its verification receipt](examples/first-verification.json). Both files carry the same `request_id`.

**With a [Control Tower key](https://controltower.neomundi.io/welcome)**, run this example in Bash with curl 7.76 or later. This request uses one observation. It sends both texts to NeoMundi without calling your AI provider. Use sample data.

```bash
read -rsp 'Control Tower API key: ' NEOMUNDI_API_KEY
printf '\n'
curl --fail-with-body --silent --show-error https://api.neomundi.io/v1/govern \
  -H 'Content-Type: application/json; charset=utf-8' -H @- \
  -d '{
    "source_type": "llm",
    "mode": "OBS",
    "llm_prompt": "What is the capital of France?",
    "llm_response": "Paris."
  }' <<EOF
X-API-Key: $NEOMUNDI_API_KEY
EOF
unset NEOMUNDI_API_KEY
```

## Reading the signals

Keep the full JSON response. Start with these three entries.

| Field | How to use it |
|---|---|
| `request_id` | Find the measurement in the console and request its contract. |
| `measurement.status` and `measurement.coverage` | Check whether the measurement is complete and how much it covers. |
| `measured_signals` | See which signals were computed. Keep unavailable values as `null`. |

Only send `raw_metrics.token_count` and `raw_metrics.latency_ms` if you observed them. This example omits them, so the API lists them in `measurement.absent_runtime_metrics`. Compare records with the same measurement version. Your application decides how to act on an advisory signal such as `ALLOW` or `FLAG`.

## Evidence

1. [Request a signed contract](QUICKSTART.md#2-request-the-signed-interoperability-contract) for this ID with `POST /v1/rgc/contracts/{request_id}`.
2. Once issued, check it without a key using `GET /v1/rgc/verify/{request_id}`. Match the ID and digest against the exported contract.
3. To verify the file contents, follow the [interoperability guide](docs/INTEROPERABILITY.md). A signature attests to the origin and integrity of the contract. The accuracy of the answer remains a separate question.

## Choose your path

| Goal | Start here |
|---|---|
| Add a measurement to a self-hosted n8n workflow | [n8n node and example](https://github.com/neomundi-io/n8n-nodes-neomundi) |
| Instrument a chatbot in Python | [Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) or [framework integrations](https://github.com/neomundi-io/neomundi-integrations) |
| Measure from an agent | [MCP connector](https://github.com/neomundi-io/neomundi-measurement-mcp) |
| Follow an answer during generation | [SSE streaming API](API_INTEGRATION_GUIDE.md#3-step-1--v1governstream-get-the-model-response) |
| Study a series or verify an archive | [Station](https://github.com/neomundi-io/neomundi-station-public) and [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) |

## Data, privacy and provenance

REST measurement sends your question and answer. Some observations retain excerpts of the response.
For SSE, NeoMundi also receives generation parameters and your configured provider credential. [Processing and retention](https://github.com/neomundi-io/neomundi-io-data-protection).

## Integration status

[Python SDK REST 3.8.0 checks](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/docs/COMPATIBILITY_380.md) · [Integration catalogue and evidence levels](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md) · [Historical checks](START_HERE.md#integration-status)

## Documentation

[Measurement guide](START_HERE.md) · [Full REST walkthrough](QUICKSTART.md) · [Signal definitions](docs/MEASUREMENT_CONTRACT.md) · [Use cases](https://github.com/neomundi-io/neomundi-use-cases) · [Discuss a pilot](mailto:contact@neomundi.io)
