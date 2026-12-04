# Verification

Report each check as **Verified**, **Not verified** or **Failed**.

## Local check

### Setup checks

1. **Packages.** Re-run the audit. Each library in the plan shows the chosen
   option as `in-range`, or as `overlap` when the installed version is
   covered. No conflicting package from the setup file is left active: in
   Python it is uninstalled; in Node.js it is removed or created with
   `enabled: false`. Without a lock file, also check the installed
   environment (`pip list`, `npm ls`).
2. **Configuration.** Every setting the plan changed is where the plan said,
   in every file it named.
3. **Nothing broke.** The project's own build, typecheck, lint and tests pass,
   run through its package manager.

### Local run: does the app produce GenAI spans?

Start the app once with its spans printed to the console, and send one
request through the instrumented code, as the plan says. If something
unrelated to this change blocks the run, work with the user to get past it,
then go on.

```bash
OTEL_TRACES_EXPORTER=console OTEL_METRICS_EXPORTER=none OTEL_LOGS_EXPORTER=none <start command>
```

Keep prompts and replies out of the output:

- Python: add `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT`
  to the command.
- Node.js: when the `Client`'s `contentCaptureMode` records content, set it
  to `metadata_only` for this run, as a [temporary change](#temporary-changes).

Look for a span with each `gen_ai.operation.name` the app should produce
(`chat`, `invoke_agent`, `execute_tool`, ...), and one `chat` span per model
call.

`opentelemetry-instrument`, `initialize()`, `OpenTelemetryConfigurator` and
Node.js `NodeSDK` read these variables. When the app's own setup builds its
exporters in code, they do nothing; then add a console exporter next to the
existing one, for this run only:

- Python: `tracer_provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))`
  on the app's provider, both from `opentelemetry.sdk.trace.export`.
- Node.js: add
  `{ onStart() {}, onEnd: (span) => console.log(span.name, span.attributes['gen_ai.operation.name']), forceFlush: async () => {}, shutdown: async () => {} }`
  to the app's span processors. It needs no import.

Remove it right after the run, and check that the file is back as it was
(see [Temporary changes](#temporary-changes)).

## Temporary changes

Before any change that is only for a check, copy each file it touches to a
new temporary directory (`mktemp -d`). Once the check ends, however it ends,
undo the change, compare each file with its copy (`cmp -s`), and delete the
directory. Report the result in the summary's "Temporary changes undone" row.

## Real data

Goal: GenAI spans and metrics from this app arrive in the user's tenant. A
missing or broken piece between the app and the tenant is something to fix,
not a reason to stop: find the skill for it below, follow it to the end, and
come back. Stop only when the data arrives, the user stops you, or what is
left is outside what you and these skills can change; then tell the user
exactly what is left. Never write the summary while the cause is unknown.

| When you need to                                                             | Skill                                                 |
| ---------------------------------------------------------------------------- | ----------------------------------------------------- |
| Find datasets, metrics or correlation tags, or run a query                   | `observe-cli`                                         |
| Write OPAL                                                                   | `generate-opal`                                       |
| Run the general OpenTelemetry checks on the data                             | `opentelemetry-validation`                            |
| Set up collection from scratch: Observe resources and the agent              | `deploy-linux-host-explorer`, `deploy-k8s-explorer`   |
| Install or configure the Observe Agent when the Observe resources exist      | `setup-linux-host-collection`, `setup-k8s-collection` |
| Create only the Observe resources an agent needs (datastreams, ingest token) | `setup-linux-host-backend`, `setup-k8s-backend`       |
| Find out why the agent sends nothing or fails                                | `debug-linux-host-collection`, `debug-k8s-collection` |

Use the Observe resources the tenant already has; GenAI data needs no
datastream of its own.

1. **Tenant.** Confirm with the user that the tenant `observe auth status`
   shows is the right one.
2. **The path to the tenant.** For this check, point the app's data at an
   Observe agent on the machine where you run it, for the check's runs only,
   in whatever way this app reads its export settings. The app's own setting
   stays as it is. However the check ends, undo this before the summary and
   confirm that every file it touched is back as it was (see
   [Temporary changes](#temporary-changes)). Take the address
   from the agent's configuration, reading only its receiver address, not
   its token, and check with `observe-agent status` that
   the agent runs and sends to this tenant. An open port or the user's word
   does not count. When there is no such agent, offer to set one up with the
   skills in the table above. An ingest token's value is shown only when it
   is created: unless the user has the value of an existing token, the agent
   needs a new one, from a skill that creates it.
3. **Traffic.** Run the app built from this change and send it real traffic
   through the instrumented code, or ask the user to.
4. **Spans.** In the `Tracing/Span` dataset, filter to the app's
   `service_name`, keep spans that have `attributes."gen_ai.operation.name"`,
   and count them by operation. Expect a row for each operation the app
   performs.
5. **Metrics.** In the `Metrics/OpenTelemetry` dataset, look for
   `gen_ai.client.operation.duration` and `gen_ai.client.token.usage` with
   this service's name in `resource_attributes`.
6. **Something is missing:** find where along the path it is lost, fix it
   once the user agrees, and repeat from step 3.
7. **Spans and metrics arrived, but Agent Observability shows nothing:** the
   rest is tenant-side setup that you cannot check or change. Tell the user to
   contact Observe.
8. Run the general checks with `opentelemetry-validation`.
9. **Where to look.** Fill in the Agent Observability links in the summary:
   take `apiUrl` from `observe auth status --json`, and a conversation id from
   the spans that arrived. Copy each link from the template as it is, and
   percent-encode only the values you put in: the service name and the
   conversation id. Without a conversation id, the Conversations tab is
   empty: give the service link with `tab=Traces` and leave out the
   conversation link.
