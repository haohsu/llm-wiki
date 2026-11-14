---
source_url: https://github.com/HKUDS/DeepTutor/tree/main/docs-for-dev
ingested: 2026-11-14
sha256: 25e3f755c04bb3ef3e581860a5946bb1e3b1287e4be686a0639ce47127bc5b52
---
> 来源：仓库 docs-for-dev/ 下四篇开发者文档原文拼接（英文，2026-11-14 抓取），未改动正文：ARCHITECTURE.md（架构与源码归属）、RUNTIME_DESIGN.md（运行时设计：惰性激活/短生命周期解析 worker/私有模型历史）、TOOLS_AND_CAPABILITIES.md（工具与能力两套契约与挂载规则）、remote-hermes-backend.md（远程 Hermes Agent 后端）。

## 一、docs-for-dev/ARCHITECTURE.md

# Architecture and source owners

[Handbook](README.md) · [Development](DEVELOPMENT.md) · [Events](EVENTS_AND_PROGRESS.md)

DeepTutor 1.7.0 is one source repository with independently packaged Python
modules. CLI, WebSocket and Python SDK entry points converge on a durable
application service before executing a capability.

```mermaid
flowchart TD
  CLI[Typer CLI] --> APP[TurnApplicationService]
  WS[WebSocket adapter] --> APP
  SDK[DeepTutorApp SDK] --> APP
  APP <--> STORE[Session store and runtime coordinator]
  APP --> ENGINE[TurnEngine]
  ENGINE --> ORCH[ChatOrchestrator]
  ORCH --> CAP[Selected capability]
  CAP --> LOOP[Agent loop or stage pipeline]
  LOOP --> TOOLS[Authorized tool registry]
  CAP --> BUS[Per-turn StreamBus]
  BUS --> STORE
  STORE --> REPLAY[Adapter replay to consumers]
```

## Trace a request

| Responsibility | Source owner |
| --- | --- |
| CLI parsing and commands | [`deeptutor_cli/main.py`](../deeptutor_cli/main.py) |
| SDK facade and application requests | [`deeptutor/app/`](../deeptutor/app/) |
| Durable admission, execution and replay | [`app/service.py`](../deeptutor/app/service.py) |
| WebSocket adaptation | [`unified_ws.py`](../deeptutor/api/routers/unified_ws.py) |
| Lower-level execution | [`runtime/turn_engine.py`](../deeptutor/runtime/turn_engine.py) |
| Context-to-capability routing | [`runtime/orchestrator.py`](../deeptutor/runtime/orchestrator.py) |
| Capability/tool registration | [`runtime/registry/`](../deeptutor/runtime/registry/) |
| Module-owned contributions | [`modules/manifests/`](../deeptutor/modules/manifests/) |
| Shared chat loop | [`agents/loop/`](../deeptutor/agents/loop/) |
| Persistent sessions and turn lifecycle | [`services/session/`](../deeptutor/services/session/) |
| Worker leases and notifications | [`runtime/coordination/`](../deeptutor/runtime/coordination/) |

`UnifiedContext` in [`core/context.py`](../deeptutor/core/context.py) is the
execution context. Entry points should use the application service rather
than instantiate an orchestrator to bypass durable state. Persistence,
submission identity, replay, cancellation and recovery belong to the shared
application/runtime path. See [events](EVENTS_AND_PROGRESS.md) before changing
stream behavior.

## Tools, capabilities and modules

A tool is one model-selected operation. A capability owns a complete turn and
may run a shared loop or a multi-stage pipeline. `chat` is the default;
capability activation and context determine additional tool availability.
Every capability emits the common result envelope, including usage costs.
See [extension contracts](TOOLS_AND_CAPABILITIES.md).

Official [module manifests](MODULES.md#ownership-and-assembly) own package
paths, dependencies, capabilities, routers, CLI groups, navigation and
lifecycle callbacks. Installed, enabled and ready are separate states.
Metadata must be readable without importing unavailable feature packages.
Third-party [plugins](PLUGINS.md) add review and lifecycle rules of their own;
they are not the same as official module wheels.

## Configuration and isolation

[`runtime/home.py`](../deeptutor/runtime/home.py) resolves the runtime home;
[`services/config/runtime_settings.py`](../deeptutor/services/config/runtime_settings.py)
owns settings and supported process overrides. Runtime settings live under
`data/user/settings/`; `.env` is not an application configuration source.
Container startup has its own JSON-to-environment handling, described in
[Containerization](CONTAINERIZATION.md#runtime-configuration).

Account authorization and workspace selection are separate checks. Paths and
services resolve through [`services/workspace/`](../deeptutor/services/workspace/)
and [`services/path_service.py`](../deeptutor/services/path_service.py).
Selected workspace data, account credentials and shared resource grants have
different lifetimes; consult [storage](DATA_STORAGE.md) and
[workspace contracts](workspaces.md) before touching migrations or caches.

## Frontend boundaries

The Next.js App Router in [`web/app/`](../web/app/) composes pages. Domain,
store and transport slices live under [`web/features/`](../web/features/).
Reusable UI and transport primitives live under [`web/shared/`](../web/shared/).
[`web/contracts/`](../web/contracts/) holds generated API and turn contracts.

The [dependency rules](../web/.dependency-cruiser.cjs) prohibit cycles,
imports of route `page.tsx` modules, upward dependencies from shared code,
and rendering-layer imports from feature domain/store/transport code except
for the named settings-store exception. Prefer existing transport and store
owners to component-local WebSocket, retry or persistence implementations.

[`web/proxy.ts`](../web/proxy.ts) forwards API/WebSocket traffic to the
backend. Browser settings and runtime server configuration are different
boundaries; do not bake deployment addresses or secrets into client code.

## Experimental engine path

The Python scheduler remains the default. `DEEPTUTOR_CHAT_ENGINE` can select
experimental TypeScript paths implemented in
[`packages/chat-engine/`](../packages/chat-engine/) and
[`runtime/ts_engine/`](../deeptutor/runtime/ts_engine/). The native path has
compatibility checks and Python integration points. An old migration plan is
not evidence that the whole backend has moved to TypeScript. Changes here
must preserve the application service, storage and public event contracts;
see the dedicated engine jobs in [Testing](TESTING.md).

---

## 二、docs-for-dev/RUNTIME_DESIGN.md

# Runtime design: activation, workers and model history

[Handbook](README.md) · [Architecture](ARCHITECTURE.md) · [Events](EVENTS_AND_PROGRESS.md)

This page retains implemented decisions from earlier design notes. It describes
current boundaries; historical memory measurements and one-machine test counts
are not performance guarantees.

## Lazy activation

Tool/capability catalogs use import-light descriptors. Registry inspection must
not eagerly import unused providers, parsers or optional modules. Registries
load implementations on demand; module selection and plugin approval remain
effective at activation. Compatibility exports may use lazy wrappers to retain
existing import paths.

The frontend similarly defers settings editors. Preserve anchor/navigation
activation and authentication single-flight behavior when changing loading.
Verify with import-boundary tests and frontend route budgets, not only a warm
process timing. Source owners: [registries](../deeptutor/runtime/registry/),
[module assembly](../deeptutor/modules/), and [settings](../web/features/settings/).

## Short-lived parsing workers

Heavy synchronous extraction can retain native-library memory in a long-lived
API process even when run in a thread. The
[isolated-worker boundary](../deeptutor/runtime/isolated_worker.py) launches a
short-lived interpreter through
[`worker_process.py`](../deeptutor/runtime/worker_process.py), using an internal
importable callable and private temporary input/result files.

This is trusted internal IPC. Its serialized Python objects are not an API for
untrusted upload or network input. Clients cannot select an arbitrary callable.
The child process boundary releases its memory on exit, but is not by itself an
OS security sandbox for untrusted code.

Timeout and cancellation must terminate and join the process tree before
returning. Concurrency is bounded by `DEEPTUTOR_ISOLATED_WORKERS` (default two);
call sites can override the default timeout. Keep platform-specific cleanup
and result/error restoration covered by
[worker tests](../tests/runtime/test_isolated_worker.py). Parser failures must
remain distinguishable from empty successful extraction.

## Private model history

Display messages and provider-ready model history serve different purposes.
[`model_history.py`](../deeptutor/services/session/model_history.py) retains a
versioned private `model_turn` with prepared input, snapshots, model/tool
messages, replay metadata and request fingerprints. Public session responses
and exports redact it. Legacy rows without valid model metadata retain their
display-history fallback.

The shared loop appends changing runtime facts as named snapshots while
keeping standing instructions stable. Replacing one snapshot changes that
section; it must not reinterpret source material as system policy. Tool
availability, workspace paths and resource permissions still come from their
normal authorities.

Retention/compaction must keep a model turn's tool calls and results together.
Interrupted tools get an explicit unavailable-outcome result rather than a
fabricated successful response. Route changes remove incompatible private
provider replay fields while retaining public evidence. Changes must preserve
stored conversation content and account/workspace isolation.

## Cache evidence

Request-cache diagnostics compare canonical request fingerprints and unchanged
prefix messages. They do not prove that a provider served cached tokens.
Actual provider usage counters are the evidence for billed/cache-hit behavior;
route changes, eviction, tool changes and compaction can invalidate reuse.

Start with [model-history regressions](../tests/services/session/test_model_history.py)
and [request-cache tests](../tests/services/llm/test_request_cache.py). The
opt-in [prompt-cache integration test](../tests/integration/test_prompt_cache.py)
uses synthetic inputs with the configured real provider:

```bash
DEEPTUTOR_CACHE_E2E=1 python -m pytest tests/integration/test_prompt_cache.py -q
```

This can incur provider usage. A passing synthetic cache probe is not a
production latency or cost benchmark, and stage-specific pipelines may have
different history contracts from the shared chat loop.

---

## 三、docs-for-dev/TOOLS_AND_CAPABILITIES.md

# Tools and capabilities

[Handbook](README.md) · [Architecture](ARCHITECTURE.md) · [Modules](MODULES.md) · [Plugins](PLUGINS.md)

## The two contracts

[`BaseTool`, `ToolDefinition`, and `ToolResult`](../deeptutor/core/tool_protocol.py)
describe one operation selected by a model. A tool validates arguments,
performs the operation and returns content plus structured metadata/error
state. Availability is not equivalent to permission to access every resource.

[`TurnCapability` and `CapabilityManifest`](../deeptutor/core/capability_protocol.py)
describe a pipeline that owns a turn. A capability consumes `UnifiedContext`
and emits stream events. Capabilities converge on
[`emit_capability_result()`](../deeptutor/agents/_shared/capability_result.py) for the
response payload and `cost_summary`; do not invent another completion envelope.

The built-in catalog is derived from
[`modules/manifests/`](../deeptutor/modules/manifests/) by
[`builtin_capabilities.py`](../deeptutor/runtime/bootstrap/builtin_capabilities.py).
Use `deeptutor module list`, `deeptutor plugin list` and `deeptutor plugin info`
to inspect the current installation rather than assuming every source feature
is available in a core-only wheel environment.

## Mounting rules

The eight user-toggleable tools are `brainstorm`, `web_search`, `paper_search`,
`zotero_search`, `reason`, `geogebra_analysis`, `imagegen` and `videogen`.
`USER_TOGGLEABLE_TOOL_NAMES` in
[`tools/builtin/__init__.py`](../deeptutor/tools/builtin/__init__.py) is the
authoritative list; CLI `--tool` selects from it.

`CONFIGURABLE_BUILTIN_TOOL_NAMES` declares context-gated tools, including
research, retrieval, memory, notebook, execution and deferred tool discovery.
[`tool_composition.py`](../deeptutor/agents/_shared/tool_composition.py) owns
mount flags and always-available workspace tools. Capability-owned solve,
mastery and other specialized tools follow their activation contracts.
The Partner allow/deny surface can further narrow access.

Account grants, workspace resource policies, module selection and capability
activation must all remain effective at discovery and dispatch. A tool name
in a UI or a manifest must not bypass those checks. MCP/CLI deferred discovery
must use the existing loader rather than installing a parallel registry.

## Add or change a built-in

1. Implement the typed operation or capability in its owning module. Keep
   optional libraries out of metadata-only imports.
2. Update the tool spec or capability declaration, aliases and the owning
   module manifest. The lazy tool descriptors live in
   [`builtin_specs.py`](../deeptutor/tools/builtin_specs.py).
3. Put mounting logic in the existing composition/activation owner. Decide
   explicitly whether a tool is user-toggleable, context-gated or
   capability-owned.
4. Update request validation and translated prompts where needed. Capability
   prompts live under [`capabilities/prompts/`](../deeptutor/capabilities/prompts/);
   some agent implementations own additional prompts in their own directory.
5. Test metadata/implementation parity, missing-module behavior, authorized
   resource scope, failure and cancellation, and the public result envelope.
   Follow [Testing](TESTING.md) for schema regeneration and broader checks.

For an independently distributed package, use the [plugin contract](PLUGINS.md)
and [Learning Echo example](examples/learning_echo/README.md) instead of
modifying built-in registration. Reading toolbar actions have a separate
[Reading extension protocol](READING_EXTENSIONS.md).

## Diagnose an unexpected tool call

Compare the active module state, capability, selected resources, user tool
selection and workspace policies with the actual schemas admitted to the
model request. Then inspect dispatch and the returned evidence. A selected KB
does not prove retrieval ran; a retrieved URL does not prove pixels reached
the model. See [source visuals](SOURCE_VISUALS.md) and
[answer-quality diagnosis](REASONING_SAFETY_CHECKLIST.md).

---

## 四、docs-for-dev/remote-hermes-backend.md

# Remote Hermes Agent backend

[Handbook](README.md) · [Related guide](ARCHITECTURE.md)

DeepTutor Connected Agents can call a Hermes Agent gateway without installing a
Hermes CLI in the DeepTutor container. The backend kind is `hermes_remote` and
its display name is **Hermes Agent (remote)**.

## Configuration

The per-backend settings live under `backends.hermes_remote` in the normal
`subagent.json` settings document:

- `enabled`: whether chat may delegate to this backend.
- `base_url`: gateway root, for example `http://hermes-uni:8642`.
- `api_key_env`: environment-variable name containing the gateway bearer. It
  defaults to `DEEPTUTOR_HERMES_REMOTE_API_KEY`.
- `profile`: informational deployment/profile label; it is not a credential and
  is not used to construct a URL.
- `model`, `effort`, `system_prompt`, `auto_approve`: the run controls shared
  with local backends.
- `idle_timeout_seconds`: maximum idle interval between SSE frames (default
  `600`). Keepalives from the gateway reset this watchdog.

The API key is environment-only. It is never accepted as an inline settings
field, persisted, or returned by `GET /api/subagents/settings`.
The gateway URL must be HTTP(S) without credentials, query text, or fragments.
An optional `/p/<profile>` prefix supports Hermes multi-profile routing.
Redirects are never followed.

## HTTP contract

The adapter uses authenticated bearer requests (`Authorization: Bearer ...`)
with explicit connect/read/write/pool timeouts. The endpoints and machine-
readable feature contract are documented in the
[Hermes API Server guide](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server/).

1. `GET /v1/capabilities` detects availability and verifies that the configured
   gateway advertises run submission, event streaming, stopping, approval
   responses, and session resources. Detection reports distinct
   `not_configured`, `key_missing`, `unreachable`, `unauthorized`, and
   `incompatible` details.
2. `POST /v1/runs` starts a run. The request uses `input` for the user prompt,
   `instructions` for the optional first-session system instruction, `model`
   when configured, `model_options.reasoning_effort` when configured, and
   `session_id` when resuming. The server returns HTTP 202 with
   `{ "run_id": "...", "status": "started" }`. A fresh run uses its run id as
   the session id; a resumed run keeps the supplied session id.
   Before a resumed run, the adapter fetches
   `GET /api/sessions/{session_id}/messages`. It keeps only non-empty
   user/assistant rows, excludes tool rows, and sends at most the last 40 rows
   as `conversation_history`. A 404 means the session is gone: the old session
   id and headers are dropped, and the run starts fresh without history while
   applying `system_prompt` again.
3. `GET /v1/runs/{run_id}/events` is an SSE stream. Frames contain JSON in a
   `data:` line. The adapter consumes these event objects:
   `message.delta` (`delta`), `tool.started` (`tool`, `preview`),
   `tool.completed` (`tool`, `error`), `reasoning.available` (`text`),
   `approval.request`, `run.completed` (`output`), `run.failed` (`error`), and
   `run.cancelled`. Tool lifecycle events become tool/tool-result rows;
   answer deltas become cumulative text under merge id
   `hermes_remote:final`; other lifecycle events become log/error rows. The
   gateway emits tool/reasoning, text/completion, and approval events through
   the same stream.
4. `POST /v1/runs/{run_id}/approval` resolves a pending approval. The body is
   `{ "choice": "once" }` for auto-approve and `{ "choice": "deny" }` when
   `auto_approve` is false. A failed approval response is surfaced and the run
   is stopped instead of waiting indefinitely.
5. `POST /v1/runs/{run_id}/stop` interrupts a run. Cancellation posts this
   request with a shielded, bounded cleanup window, then re-raises cancellation;
   an SSE idle timeout posts it and returns an error.

Session continuity uses both the gateway's documented
`X-Hermes-Session-Id` header and `session_id` request field. The adapter also
sends the compatibility `X-Hermes-Session` header. Custom `system_prompt` is
sent on a fresh session or when the history lookup reports that the session is
gone (404). Every request carries the fixed
`CONSULT_ORIGIN_INSTRUCTION` recursion guard identifying DeepTutor Connected
Agents and telling the gateway agent to answer directly rather than delegate
back to DeepTutor.

The `/v1/runs` API has no image upload field. Attachments and their DeepTutor-
local paths are therefore not sent to the remote gateway.

## Isolation and security

This backend keeps the Hermes gateway outside the DeepTutor process/container:
tools run on the gateway host, not in DeepTutor. Scope each DeepTutor chat to
its own returned session id; do not share session ids across users or chats.
Keep `API_SERVER_KEY` (the gateway's server-side secret) and
`DEEPTUTOR_HERMES_REMOTE_API_KEY` (the DeepTutor-side env name's value) out of
settings files, logs, event text, and frontend payloads.

Streaming is quiet except for the structured SSE lifecycle exposed by the
adapter. It does not poll or retry `POST /v1/runs`; a caller cancellation or
idle watchdog always attempts a bounded stop.

## Implementation and verification

- [deeptutor/services/subagent/hermes_remote.py](../deeptutor/services/subagent/hermes_remote.py)
- [deeptutor/services/subagent/hermes_remote_client.py](../deeptutor/services/subagent/hermes_remote_client.py)
- [deeptutor/services/subagent/hermes_remote_events.py](../deeptutor/services/subagent/hermes_remote_events.py)
- [tests/services/test_hermes_remote_backend.py](../tests/services/test_hermes_remote_backend.py)