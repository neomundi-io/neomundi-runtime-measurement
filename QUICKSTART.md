# Quickstart — first REST measurement

[English](README.md) · [Français](README_FR.md) · [Choose another path](START_HERE.md)

Measure an AI execution you already produced, get a versioned measurement record, and turn it into a signed, portable contract anyone can verify.

## Before you start

[Create an account and verify your email](https://controltower.neomundi.io/welcome) to get a self-service NeoMundi API key with **500 free observations**.

This REST path measures a prompt/response pair you already hold: no provider API key is needed, and NeoMundi does not regenerate the answer. Send only content you are entitled to submit — see [Data and confidentiality](https://github.com/neomundi-io/neomundi-io-data-protection).

## 1. Measure the execution

```bash
curl -X POST "https://api.neomundi.io/v1/govern" \
  -H "X-API-Key: YOUR_NEOMUNDI_KEY" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{
    "source_type": "llm",
    "mode": "OBS",
    "llm_prompt": "What is the capital of France?",
    "llm_response": "Paris.",
    "raw_metrics": {
      "token_count": 1,
      "latency_ms": 120
    }
  }'
```

Set `raw_metrics.token_count` and `raw_metrics.latency_ms` to the values your stack actually observed for this execution.

## Example response

A real measurement, made on 2026-12-13 with a trial key, for the prompt
"What is the federal city of Switzerland?" and the response "Bern is the federal city of Switzerland."
(no `raw_metrics` sent). Excerpt, values unchanged — full response in
[`examples/first-measurement.json`](examples/first-measurement.json):

```json
{
  "contract_version": "neomundi.govern.rest/1.0",
  "request_id": "2be2e954-0684-4311-8a90-42b79920b57b",
  "timestamp": "2026-12-13T22:17:51.229208Z",
  "mode": "OBS",
  "measured_signals": [
    "stability_score", "coherence_score", "semantic_risk",
    "factual_hallucination_score", "semantic_instability_score"
  ],
  "measurement": {
    "status": "complete",
    "checks_attempted": 3,
    "checks_succeeded": 3,
    "coverage": 1.0,
    "absent_runtime_metrics": ["token_count", "latency_ms"]
  },
  "quality": {
    "g_score": 0.54636,
    "stability_score": 0.9106,
    "coherence_score": 0.8212,
    "semantic_risk": 0.0,
    "factual_hallucination_score": 0.0,
    "semantic_instability_score": 0.0
  },
  "governance": {
    "decision": "ALLOW",
    "decision_basis": "measured_thresholds",
    "reasons": ["stability_score=0.911, regime=STABLE -- all metrics within bounds"]
  }
}
```

Each signal comes with its evaluator, model and configuration fingerprint under `evaluators`.
Because no `token_count` or `latency_ms` was sent, they are listed in `absent_runtime_metrics` rather than filled in.

Verify this record yourself, no key needed:

```bash
curl https://api.neomundi.io/v1/rgc/verify/2be2e954-0684-4311-8a90-42b79920b57b
```

```json
{
  "valid": true,
  "verified_against": "stored_signed_payload",
  "hash_algorithm": "sha256",
  "key_id": "neomundi-rgc-2026-01",
  "payload_hash": "3bb3be69a0eba473a9d093d4e1585fe7fcb3bfbd53cfd5cff01156ae8ae80970",
  "payload_hash_match": true,
  "signature_valid": true,
  "measurement_version_at_emission": "3.8.0"
}
```

The public route answers once the signed contract has been emitted (step 2 below).
Full output: [`examples/first-verification.json`](examples/first-verification.json).

### What to keep

Store the complete JSON response. It carries:

- the `request_id` of this measurement;
- version and provenance fields;
- measurement status and coverage;
- every measured value, with its explicit state — unavailable signals are reported as such, so your system always knows what was measured.

### `governance.decision`

The response includes `governance.decision`, an advisory signal (`ALLOW`, `FLAG`, `REROUTE`, `HUMAN_REVIEW` or `STOP`) that your system acts on under its own policy. NeoMundi measures; your system decides and executes. See [Consumer Boundaries](docs/CONSUMER_BOUNDARIES.md).

## 2. Request the signed interoperability contract

Use the `request_id` returned by the REST measurement:

```bash
curl -X POST \
  "https://api.neomundi.io/v1/rgc/contracts/REQUEST_ID_FROM_REST" \
  -H "X-API-Key: YOUR_NEOMUNDI_KEY"
```

The contract is a portable record another system can validate and verify independently. To consume it:

1. read `identity.schema_version`;
2. select the matching schema in [`schema/`](schema/);
3. validate the JSON;
4. verify the payload hash and Ed25519/JWS signature;
5. read coverage, signal states, limitations and measurement boundary;
6. apply your own consumer policy.

Each contract is validated against the schema version it declares — v0.1 and v0.2 each have their own semantics.

## 3. Evidence you can check today

- **v0.1:** two bundled historical examples are genuinely signed and independently re-verified (schema, SHA-256 hash, Ed25519/JWS signature).
- **v0.2:** the schema enforces explicit partial and unavailable states; bundled fixtures illustrate the structure.

See [Interoperability](docs/INTEROPERABILITY.md) and the [schema examples](schema/examples/README.md).

## Alternative: generate through SSE

To have NeoMundi call an AI provider and stream the answer with measurements, use `POST /v1/govern/stream`. This path sends generation arguments and your configured provider credential to NeoMundi for that call.

Follow [API Integration Guide §3](API_INTEGRATION_GUIDE.md#3-step-1--v1governstream-get-the-model-response).

## Next steps

- [API integration guide](API_INTEGRATION_GUIDE.md) — payloads, SSE, errors and verification.
- [Measurement Contract](docs/MEASUREMENT_CONTRACT.md) — what each signal means.
- [Interpretation Table](docs/MEASUREMENT_INTERPRETATION_TABLE.md) — how to read signals correctly.
- [Interoperability](docs/INTEROPERABILITY.md) — schemas, signatures and consumer workflow.
- [Python reference starter](reference/python/) — a compact integration and verifier to learn from.
