# Framework notes

What the package docs do not cover, for each framework the audit found: the
traps that belong in the plan, and the questions to ask the user. Read the package docs first
for what each one records, how to turn it on, its options and its identity
fields (see [python/setup.md](python/setup.md#package-docs) and
[nodejs/setup.md](nodejs/setup.md#package-docs)).

## Python

### OpenAI SDK (Python)

Package `observe-instrumentation-genai-openai`.

- With LangChain's `ChatOpenAI`, each call can be recorded twice; decide as
  [LangChain (Python)](#langchain-and-langgraph-python) says.

### OpenAI Agents SDK (Python)

Package `observe-instrumentation-genai-openai-agents`.

- It records no model calls. When the agents use the `openai` package as their
  model client (the default), add `observe-instrumentation-genai-openai` too.
  With another client, such as `LitellmModel`, say that model calls are not
  recorded.
- With `OPENAI_API_KEY` set, the SDK also uploads its traces to OpenAI's hosted
  tracing (without one it skips the upload). Ask the user whether to stop that
  with `disable_openai_trace_export=True`, which needs start option B. The
  SDK's own switches are not a substitute: `OPENAI_AGENTS_DISABLE_TRACING` and
  `set_tracing_disabled(True)` stop our spans too, and so does a
  `set_trace_processors([])` the app calls after the instrumentation starts.
- The conversation id comes only from `group_id` in the run's `RunConfig`. If
  the app keeps its own conversation or session id but sets no `group_id`,
  ask whether to pass it.

### LangChain and LangGraph (Python)

Package `observe-instrumentation-genai-langchain`. Its README also covers the
known limitations.

- **Calls counted twice.** When the provider SDK under the chat model is
  instrumented too (our OpenAI package under `ChatOpenAI`, `botocore` under
  `ChatBedrock`, and others), each call gets a second `chat` span. The audit
  lists that provider SDK too, because the LangChain integration depends on
  it. Follow the README's "Using with model-provider instrumentations" section
  to pick which one to turn off. When both must stay on, say in the plan that
  LangChain chat calls are counted twice.
- **The Anthropic SDK records its own spans.** Under `ChatAnthropic`, the
  `anthropic` package sends a `chat` span of its own
  (`anthropic.messages.create`) through the app's OpenTelemetry SDK. It is on
  by default, so each call shows up twice. Say so in the plan, and turn it off
  with `ANTHROPIC_OPEN_TELEMETRY=false` where the app runs.
- Recording the user id from run metadata needs an opt-in flag (README,
  "Recording the User"). If the app passes `user_id` there, mention that the
  flag exists, but leave it off unless the user asks for it.

### Claude Agent SDK (Python)

Package `observe-instrumentation-genai-claude-agent-sdk`. Its README also
covers the import order.

- `include_partial_messages=True` gives accurate per-call token counts, and
  `forward_subagent_text=True` records subagent text. Both add messages to the
  app's own message loop, so they change app behavior: ask the user, never set
  them on your own.
- The root agent span is named `claude-agent-sdk`. Renaming it with
  `agent_name` needs start option B; do not change the start option for that
  alone.

## Node.js

### OpenAI SDK (Node.js)

- With LangChain's `ChatOpenAI`, each call can be recorded twice; decide as
  [LangChain.js](#langchainjs-and-langgraph-nodejs) says.

### OpenAI Agents SDK (Node.js)

- On the default OpenAI model paths, register `OpenAIInstrumentation` next to
  `OpenAIAgentsInstrumentation`: the `chat` spans come from it. Models passed
  through `aisdk(model)` get their `chat` spans from the Agents
  instrumentation, so `OpenAIInstrumentation` is needed only if the app also
  uses the OpenAI paths.
- The SDK keeps exporting to the OpenAI dashboard. Ask the user whether to
  stop it with `setTraceProcessors([])` from `@openai/agents`.
- The conversation id comes from the `conversationId` the app passes to
  `run()`, else the `Runner`'s `groupId`. If the app passes neither but keeps
  its own conversation id, ask whether to pass it, and how: as `groupId`, which
  only labels the traces, or as `conversationId`, which also hands the
  conversation to OpenAI's server to keep its history.

### LangChain.js and LangGraph (Node.js)

- **Calls counted twice.** If the provider SDK under the chat model is
  instrumented too, each call gets a second `chat` span and its tokens are
  counted twice in the metrics. Do not register `OpenAIInstrumentation` when
  the app reaches OpenAI only through LangChain.
  Keep it if the app also calls the `openai` client directly or uses the
  OpenAI Agents SDK; then say in the plan that LangChain chat calls are
  counted twice.
- A preload that registers the loader hook for another framework (OpenAI) also
  covers `@langchain/core`, which the docs say breaks LangSmith interop. If the
  app uses LangSmith, say so in the plan and check that it still works.

### Claude Agent SDK (Node.js)

The docs also cover the loader hook it needs and `wrapQuery` for CommonJS.

- `includePartialMessages: true` gives exact per-call token counts, and
  `forwardSubagentText: true` records subagent text. Both change what the
  app's own loop receives: ask the user, never set them on your own.
- Under content capture `full`, tool arguments and results are shell commands,
  file paths and file bodies. Say so when the user picks the mode.

### Vercel AI SDK (Node.js)

- Only `ai` v7 is traced. Older versions need an upgrade (the user's
  decision) or recording by hand.
- Use the instrumentation or `registerTelemetry(...)`, never both: both
  together trace every call twice.
- The agent name and conversation id come only from each call's options: the
  agent name from `telemetry.functionId`, the conversation id from
  `runtimeContext.conversationId`, which the AI SDK passes on only when
  `telemetry.includeRuntimeContext` lists it. An app that sets none of these
  gets spans with neither. If it keeps its own conversation id, ask whether to pass it.

### Anthropic SDK (Node.js)

- There is no instrumentation class: each client is wrapped, which is always a
  code change. Name the files it touches.
- The wrapped `messages.create` returns a plain promise, and
  `messages.stream()` is not traced. Check whether the app uses
  `.withResponse()`, `.asResponse()` or `messages.stream()`, and say what
  changes.
