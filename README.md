# Context Firewall

A lightweight security gateway between your application and an OpenAI-compatible LLM endpoint.

Repository: [ameydeshpande30/context-firewall](https://github.com/ameydeshpande30/context-firewall)

**Status: design draft. The service, commands, environment variables, and contracts below are proposed, not implemented or benchmarked.**

Configure the real upstream LLM endpoint and a separate decision-model endpoint. Point your application at the gateway. It checks the incoming context, masks email addresses and phone numbers, blocks rejected requests, and forwards the rest. Requests with nothing to mask are forwarded without changing their JSON bodies.

## How it works

```text
Application
    |
    | POST /v1/chat/completions
    v
Context Firewall
    |
    +-- Validate size, JSON, supported content, and allowed model
    |
    +-- Fast local rules
    |      Email or phone number -> replace with a placeholder, continue
    |      Secret, card number, known injection pattern -> block immediately
    |
    +-- Configurable decision model
    |      Ollama locally, or another compatible endpoint
    |      Deny/error/timeout -> reject
    |
    +-- Allowed -> configured upstream LLM
                       |
Application <----------+ response or SSE stream
```

The decision model is a security gate, not the model answering the application. An allowed request therefore makes two model calls: one to the decision model and one to the upstream LLM.

## MVP scope

| Area | Planned behavior |
|---|---|
| Client API | `POST /v1/chat/completions` |
| Upstream | One configured OpenAI-compatible base URL |
| Content | Text messages and textual tool/function context |
| Streaming | Forward upstream SSE incrementally after security checks pass |
| Fast rules | Mask email/phone patterns; block recognizable secrets, card numbers, and injection heuristics |
| Decision model | Required, configurable URL and model; Ollama first |
| Enforcement | Mask email addresses and phone numbers; block everything else that is flagged |
| Classifier failure | Fail closed; do not forward |
| Gateway authentication | None; loopback binding by default |
| Upstream authentication | Forward the client's Authorization header only to the upstream |
| Storage | No database and no prompt-body persistence |
| Observability | Safe metadata, outcome categories, and phase timings |

Not included: Responses API, multimodal inputs, response scanning, a dashboard, model training, provider-specific SDKs, multi-upstream routing, and automatic rules-only fallback.

## Why Go and Ollama?

**Go** keeps the proxy small: standard-library HTTP transport, streaming, cancellation, bounded concurrency, and no application framework requirement.

**Ollama** provides a local model runtime with an OpenAI-compatible API. The gateway uses that standard interface rather than embedding a model runtime or depending on Ollama-specific native calls.

Ollama is not itself a security classifier. You must select a model that can produce the required verdict, fits your CPU/memory constraints, and performs acceptably on representative security examples. No particular model has been selected or evaluated yet.

## Proposed local setup

These are intended configuration examples for the future implementation. The repository currently has no runnable gateway.

### 1. Prepare the decision-model endpoint

Run Ollama locally and install your chosen model using Ollama's normal setup process.

```text
Classifier base URL: http://127.0.0.1:11434/v1
Classifier model:    your chosen installed model name
```

Verify that the model supports the structured verdict contract described in [ARCHITECTURE.md](./ARCHITECTURE.md#6-decision-model-integration). A model appearing in an endpoint's model list does not prove security accuracy or output-contract support.

### 2. Configure the gateway

The following configuration names are proposed. Required settings have no hidden fallback.

| Variable | Required | Meaning |
|---|---|---|
| `LISTEN_ADDR` | No | Default `127.0.0.1:8080`; no client authentication |
| `UPSTREAM_BASE_URL` | Yes | Upstream API base URL, normally ending in `/v1` |
| `ALLOWED_MODELS` | Yes | Nonempty comma-separated upstream model names |
| `CLASSIFIER_BASE_URL` | Yes | Compatible classifier API base URL |
| `CLASSIFIER_MODEL` | Yes | Explicit decision-model name |
| `CLASSIFIER_API_KEY` | No | Separate credential for a protected classifier endpoint |
| `MAX_BODY_BYTES` | No | Finite request-body limit; concrete default remains to be validated |
| `MAX_INSPECTION_BYTES` | Yes | Maximum complete classifier input; no truncation |
| `CLASSIFIER_TIMEOUT_MS` | Yes | Deadline for one classification attempt |
| `CLASSIFIER_MAX_CONCURRENCY` | Yes | Maximum simultaneous classifier calls |
| `UPSTREAM_HEADER_TIMEOUT_MS` | Yes | Deadline for upstream response headers |
| `UPSTREAM_MAX_DURATION_MS` | Yes | Upper bound on an upstream request/stream |

Timeouts and sizes must be positive and finite. `MAX_INSPECTION_BYTES` must be chosen conservatively for the configured model's context capacity, including the security instructions and verdict budget. Byte length alone does not establish token-context fit.

```sh
# Proposed configuration, not a runnable quickstart.
export LISTEN_ADDR='127.0.0.1:8080'
export UPSTREAM_BASE_URL='https://your-provider.example/v1'
export ALLOWED_MODELS='your-upstream-model'
export CLASSIFIER_BASE_URL='http://127.0.0.1:11434/v1'
export CLASSIFIER_MODEL='your-installed-decision-model'
```

This is a partial configuration example. Set all required size, concurrency, and deadline values after selecting and measuring your local classifier. Startup/build commands will be documented when the service exists; no model input limit or timeout can guarantee sub-100-ms inference.

### 3. Point your client at the gateway

Replace the application's base URL with:

```text
http://127.0.0.1:8080/v1
```

Keep using the upstream API key through your client's normal secret-management mechanism. The gateway forwards it to the configured upstream; it is not gateway authentication.

Example request shape:

```http
POST /v1/chat/completions HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json
Authorization: Bearer <upstream-api-key>

{
  "model": "your-upstream-model",
  "messages": [
    {"role": "user", "content": "Explain how a reverse proxy works."}
  ],
  "stream": true
}
```

An allowed request with nothing masked reaches the upstream with its original body bytes. If an email address or phone number was found, only that text is replaced, for example with `[EMAIL_1]` or `[PHONE_1]`. The original value is not restored in the response, so replies may contain the placeholder. Streaming begins only after the security gate finishes.

## What is inspected?

- Text in system, developer, user, assistant, and tool messages.
- Textual tool-call/function-call arguments.
- Tool/function descriptions and schemas supplied as model context.
- Request shape, body size, supported content types, and upstream model name.

Images, audio, files, unsupported content blocks, ambiguous context fields, and oversized context are rejected. The gateway must not silently inspect only part of a request and then forward the rest.

The classifier request preserves roles and field boundaries. All supplied content, including client-supplied system messages, is untrusted relative to the gateway's security policy.

## Security decisions and errors

Rules run first. Email addresses and phone numbers are masked and processing continues with the masked text, so the classifier and the upstream never receive the original values. A rule denial stops processing immediately. Otherwise the classifier must return a complete valid allow verdict before forwarding is possible.

Example denial:

```json
{
  "error": {
    "message": "Request blocked by context policy.",
    "type": "context_firewall_error",
    "param": null,
    "code": "policy_denied"
  }
}
```

| HTTP status | Gateway condition |
|---|---|
| `400` | Invalid JSON, unsupported content, or disallowed model |
| `403` | Security policy denial |
| `404` / `405` | Unsupported route / method |
| `413` | Request or inspection size limit exceeded |
| `415` | Unsupported request media type or content encoding |
| `502` | Upstream transport failure before response headers |
| `503` | Classifier unavailable, busy, or returning an invalid verdict |
| `504` | Classifier deadline or upstream deadline before headers |

Upstream HTTP responses retain their own status and body; an upstream `403` or `429` is not rewritten into a firewall decision. Error bodies must never echo sensitive matched values.

## Performance target

**Target: p95 added pre-forwarding latency below 100 ms on a documented CPU-only workload. This has not been measured.**

The budget includes validation, rule checks, classifier admission, local network overhead, inference, and verdict parsing. It excludes upstream generation.

Rules may be inexpensive while CPU model inference still exceeds the whole budget. Cold loading, large contexts, and concurrent requests can make the target unrealistic for a selected model.

Measurements must identify:

- CPU, memory, runtime, classifier model, and model settings.
- Prompt sizes, request concurrency, sample count, and warm/cold state.
- p50/p95/p99 phase and total added latency.
- Allow/deny/error rates; fast denials must not hide slow allowed requests.
- Direct-upstream baseline and gateway results against the same fake upstream.

Mock-based benchmarks prove proxy overhead only. End-to-end claims require a real decision model.

## Privacy and deployment limits

- The gateway reads full request context and upstream credentials in memory.
- Do not log request/response bodies, authorization values, matched secrets, or classifier explanations.
- A local Ollama endpoint keeps the decision-model call local; allowed prompts still go to the configured upstream.
- Choosing a remote classifier sends context to another service, even for requests later denied.
- Logs exclude payloads by design; process dumps, swap, external tracing, and classifier logging need separate host/runtime controls.
- No gateway authentication is included. Bind to loopback and do not expose the port to an untrusted network.
- If containerized, publish the port to host loopback only. A container's internal bind address and the host's published interface are different controls.
- Pattern checks and model classification have false positives and false negatives. This is defense in depth, not a guarantee against prompt injection, data leakage, or unsafe upstream behavior.

## Verification plan

After implementation:

```sh
go test ./...
go test -race ./...
go vet ./...
```

Tests will cover rejection without upstream calls, classifier failure handling, sensitive tool context, masking of email addresses and phone numbers, exact request-body preservation when nothing is masked, credential isolation, redirects, SSE chunk delivery, cancellation, and concurrency limits.

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the detailed design, trust boundaries, contracts, and acceptance criteria.
