# Node.js setup

Shared steps for every framework. Node.js 22 or later.

## Package docs

The docs of `@snowflake/observe-otel-genai` are the source of truth for what
each integration records, how to turn it on, its options, its traps and its
identity fields:

- `README.md`: install, the supported OpenTelemetry versions, content
  capture, and creating the `Client`.
- `docs/integrations.md`: one section per framework (OpenAI SDK, OpenAI Agents
  SDK, Anthropic SDK, LangChain.js / LangGraph, Claude Agent SDK, Vercel AI
  SDK), plus the shared Content capture and Identity sections.
- `docs/exporting.md` and `docs/content-retention.md`: exporting, redaction
  and the `allow_list` mode.

Read the copy that matches the installed version. The package ships its docs,
so once it is installed read them under the app's `node_modules`
(`node_modules/@snowflake/observe-otel-genai/README.md` and `docs/`; in a
monorepo, wherever the workspace resolves the package). Before it is
installed, during the plan, read them on GitHub at the tag of the version to
install:
`https://github.com/snowflakedb/observe-otel-genai-js/blob/observe-otel-genai-nodejs/<version>/`. Re-read the
installed copy before the Action step if the versions differ.

## Install

Install with the command in the package README, through the package manager
the lock file shows, into the app's own `package.json` (in a monorepo, the
workspace member), pinned to the version the plan names. Use 0.2.0 or later: 0.1.0 supports only OpenTelemetry JS
SDK 2.x, so npm refuses to install it next to SDK 3.x (`@opentelemetry/sdk-node`
0.300 or later, `@opentelemetry/auto-instrumentations-node` 0.82 or later). If
the lock file pins 0.1.0, put the upgrade in the plan. SDK 3.x needs Node.js
22.15 or later; on an older Node.js 22, keep the app on SDK 2.x (`sdk-node`
0.2xx, `auto-instrumentations-node` 0.81.x). If the app already starts an OpenTelemetry
SDK, skip `@opentelemetry/sdk-node` and keep its existing versions.

## Preload file (recommended)

One file starts the SDK and registers the instrumentations before the app loads. Put each framework's instrumentation in the list.

```js
// preload.mjs
import {register} from "node:module";
import {registerInstrumentations} from "@opentelemetry/instrumentation";
import {NodeSDK} from "@opentelemetry/sdk-node";
import {Client} from "@snowflake/observe-otel-genai";
import {OpenAIInstrumentation} from "@snowflake/observe-otel-genai/openai/instrumentation";

// Needed under ESM for OpenAI, OpenAI Agents and the Claude Agent SDK.
register("@opentelemetry/instrumentation/hook.mjs", import.meta.url);

const sdk = new NodeSDK();
sdk.start();
// Create the Client after sdk.start(), or it records no metrics.
const client = new Client({contentCaptureMode: "metadata_only"});
registerInstrumentations({instrumentations: [new OpenAIInstrumentation({client})]});

process.once("beforeExit", () => sdk.shutdown().catch(() => {}));
process.once("SIGTERM", async () => {
    const appHandlesSignal = process.listenerCount("SIGTERM") > 0;
    await sdk.shutdown().catch(() => {});
    if (!appHandlesSignal) process.kill(process.pid, "SIGTERM");
});
```

On SIGTERM the preload flushes telemetry, then leaves the exit to the app's own handler, or re-sends the signal when there is none.

When the user picks OpenTelemetry for GenAI only, this file is the whole setup.

Start the app with `node --import ./preload.mjs app.mjs`. For TypeScript, preload the compiled output, or use `NODE_OPTIONS="--import ./preload.mjs"`.

Setup at the top of the entry file works under CommonJS, before the first framework `require`. Under ESM, static imports load before the entry file's code runs, so a loader hook registered there comes too late. Use the preload file.

## Apps that already set up OpenTelemetry

Add our instrumentations to the existing setup. Never start a second SDK.

- An existing `NodeSDK`: after its `sdk.start()`, create the `Client` and register ours with `registerInstrumentations`, as the preload file does. Do not add ours to the `NodeSDK` constructor: the `Client` would be created before the SDK starts and record no metrics.
- An existing `registerInstrumentations(...)` that runs after the SDK starts: add ours to that list.
- `@opentelemetry/instrumentation-openai`, `@opentelemetry/instrumentation-langchain` or `@opentelemetry/instrumentation-openai-agents` in the list: remove it, or create it with `enabled: false`. It records the same calls as ours.
- `getNodeAutoInstrumentations()` in the list: turn off its OpenAI instrumentation, which records the same calls (`{ '@opentelemetry/instrumentation-openai': { enabled: false } }`), or set `OTEL_NODE_DISABLED_INSTRUMENTATIONS=openai`.

## Apps started with `auto-instrumentations-node/register`

`node --require @opentelemetry/auto-instrumentations-node/register` (or `--import`) starts its own SDK, and nothing can be added to it. `OTEL_NODE_DISABLED_INSTRUMENTATIONS=openai` turns off the duplicate, but ours still cannot join. Replace it with one preload file, and change the start command from `.../register` to `--import ./preload.mjs`:

```js
// preload.mjs
import {register} from "node:module";
import {getNodeAutoInstrumentations} from "@opentelemetry/auto-instrumentations-node";
import {registerInstrumentations} from "@opentelemetry/instrumentation";
import {NodeSDK} from "@opentelemetry/sdk-node";
import {Client} from "@snowflake/observe-otel-genai";
import {OpenAIInstrumentation} from "@snowflake/observe-otel-genai/openai/instrumentation";

register("@opentelemetry/instrumentation/hook.mjs", import.meta.url);

const sdk = new NodeSDK({
    instrumentations: [
        getNodeAutoInstrumentations({"@opentelemetry/instrumentation-openai": {enabled: false}}),
    ],
});
sdk.start();
const client = new Client({contentCaptureMode: "metadata_only"});
registerInstrumentations({instrumentations: [new OpenAIInstrumentation({client})]});

process.once("beforeExit", () => sdk.shutdown().catch(() => {}));
process.once("SIGTERM", async () => {
    const appHandlesSignal = process.listenerCount("SIGTERM") > 0;
    await sdk.shutdown().catch(() => {});
    if (!appHandlesSignal) process.kill(process.pid, "SIGTERM");
});
```

## Environment

Set `OTEL_SERVICE_NAME` where the app really runs. `NodeSDK` reads it and the
other standard `OTEL_*` variables. Before `@opentelemetry/sdk-node` 0.209.0 it exports only traces; on those versions also set `OTEL_METRICS_EXPORTER=otlp`, or no `gen_ai.client.*` metrics arrive.
