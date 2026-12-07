# sdk-conformance

Canonical cross-SDK conformance fixtures for the Solti client SDKs (`solti-sdk`,
`@solti/sdk`, `solti-sdk-go`, and future SDKs). Every first-party SDK's test
suite asserts its request/response behavior against these JSON files, so all
SDKs stay wire-identical to the REST API (`constitution/system/api/spec.md`).

## Layout

```
fixtures/
├── jobs/         create/get/list/cancel payloads + responses
├── workflows/    create/get/list payloads + responses (both node shapes)
├── cronjobs/     create/patch/list payloads + responses (snake_case wire keys)
├── connections/  create (flat credentials)/list payloads + responses
├── keys/         create/list payloads + responses (clear-text token shown once)
├── resources/    discovery endpoint responses (storages/repositories/vm-pools)
├── agent-sessions/ change 134 REST surface: create/get/list payloads + responses, 202 send/stop
│                 responses, storage-backed history cursor page, usage/metrics/logs readers,
│                 and per-case error bodies/ (new {"error":{code,message}} envelope; delete is
│                 204 no-body — no fixture)
└── errors/       per-status error bodies (FastAPI detail shapes, incl. 422 list form)
```

Shapes are derived from the live API implementation (`solti-api-go`, Change 073
port of the Python surface) and the API spec. `*.request.json` files are what a
conformant SDK must SEND (exact wire keys); `*.response.json` files are what an
SDK must be able to PARSE (unknown fields may be dropped in typed languages).

## Consuming from an SDK

SDKs keep a synced snapshot under their test-data directory and assert golden
payloads against it:

- Go: `scripts/sync-conformance.sh` copies `fixtures/` into
  `testdata/conformance/` in `solti-sdk-go`; tests decode the snapshots and
  compare marshaled requests / parsed responses.
- Other SDKs: copy the same fixtures into their test fixtures and reference
  this repo in the SDK README.

To update fixtures after an API change: edit here, bump the API spec, then
re-run each SDK's sync script and fix failures — the fixtures are the contract.
