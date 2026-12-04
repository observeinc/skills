# Recording calls by hand

Use Observe's library, not raw OpenTelemetry spans, so the data has the shape
Agent Observability reads: `TelemetryHandler` in Python, `Client` in Node.js
(both below).

## Rules

- **Wrap the model call once**, where the client is called (a model helper, a
  client wrapper, a repository class), not at every caller.
- **Record failures.** Mark the operation as failed with the error type, then
  re-raise.
- **Streamed responses:** keep the recording open until the stream ends, and
  close it if the caller stops reading early. Otherwise time to first token
  and token counts are wrong, or the span never ends.
- **No double recording.** Do not wrap a call that an installed instrumentation
  package already records.
- **Record what the response says**, not what the request asked for: the
  response model, the token counts the provider returned, the finish reasons.
- **Agents and tools:** record an agent run around the loop and a tool call
  around each tool, so model calls nest under the agent. Only add these when
  the app has an agent loop.
- **Identity:** pass the agent name and conversation id the user agreed to.

## Python: `TelemetryHandler`

Use `TelemetryHandler` from `observe-util-genai`. Read its README first (see
[python/setup.md](python/setup.md#package-docs)): "Usage" for the handler
methods, "Context Management and Propagation", "Conversation ID on Every Span"
and "Agent Name on Child Operations" for nesting, and "User ID" for
`using_user_id`.

- Create one handler per process, after the OpenTelemetry SDK is set up and
  after the capture mode is set.
- Always use the `handler.*()` methods; never build invocation classes or
  touch the span yourself.
- Calls to the `anthropic` package: it records its own `chat` span (see
  LangChain (Python) in `frameworks.md`), so a call recorded by hand shows up
  twice. Turn it off as that section says, or with `open_telemetry=False` on
  the client; a client given any `open_telemetry` option ignores the
  environment variable.

## Node.js: `Client`

Use `Client` from `@snowflake/observe-otel-genai`. Read the package README's
"Without auto-instrumentation" section, the `examples/basic-chat` example it
links (on GitHub only; examples are not in the npm package), and
`docs/blueprint.md` for the other `Client` methods, span parenting and naming
(see [nodejs/setup.md](nodejs/setup.md#package-docs)).

- Create the `Client` after the SDK has started: one created earlier records
  spans but no metrics.
- End every recorder in `finally`, and call `setCallError(err)` before
  rethrowing, so a failed call still ends its span and the error still reaches
  the caller.
- A recorder started on its own does not become the parent of later spans. To
  nest calls under an agent, use the callback form, such as
  `invokeAgent(seed, fn)`.
- `await using` needs TypeScript or a project that already uses `using`; plain
  JavaScript on Node 22 does not accept it.
