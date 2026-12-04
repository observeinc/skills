# Python setup

Applies to every Observe Python package. Python 3.11 or later.

## Package docs

Each package's README is the source of truth for what it records, how to turn
it on, its options, its traps and its identity fields. Read the README of
every package in the plan.

| Framework               | Package                                          | README in the repo                                                                |
| ----------------------- | ------------------------------------------------ | --------------------------------------------------------------------------------- |
| `openai`                | `observe-instrumentation-genai-openai`           | `instrumentation/opentelemetry-instrumentation-genai-openai/README.rst`           |
| `openai-agents`         | `observe-instrumentation-genai-openai-agents`    | `instrumentation/opentelemetry-instrumentation-genai-openai-agents/README.rst`    |
| `langchain`, LangGraph  | `observe-instrumentation-genai-langchain`        | `instrumentation/opentelemetry-instrumentation-genai-langchain/README.rst`        |
| `claude-agent-sdk`      | `observe-instrumentation-genai-claude-agent-sdk` | `instrumentation/opentelemetry-instrumentation-genai-claude-agent-sdk/README.rst` |
| recording calls by hand | `observe-util-genai`                             | `util/opentelemetry-util-genai/README.rst`                                        |

Read the copy that matches the installed version. Once a package is installed,
print its README from the app's environment (prefix with `uv run` or
`poetry run` as the app does):

```bash
python -c "import importlib.metadata as m; print(m.metadata('observe-instrumentation-genai-openai').get_payload())"
```

Before it is installed, during the plan, read it on GitHub at the tag of the
version to install:
`https://github.com/snowflakedb/observe-otel-genai-python/blob/observe-otel-genai-python/<version>/<path>`.
Re-read the installed copy before the Action step if the versions differ.

## Install rules

Our packages replace upstream's, they do not sit next to them. `observe-util-genai` and upstream's `opentelemetry-util-genai` write the same files, so an environment with both ends up with a mix of the two.

1. Uninstall the conflicting packages first: `opentelemetry-util-genai`, any `opentelemetry-instrumentation-genai-*`, `opentelemetry-instrumentation-openai-v2`, `opentelemetry-instrumentation-openai-agents-v2` and `opentelemetry-instrumentation-vertexai`. Turning one off with `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS` turns ours off too, so uninstall it. Find how each one got in from the audit's `via` field. If another dependency pulls it in, say so in the plan; uninstalling it alone will not stick.
2. Install our packages pinned to the version the plan names (`<package>==<version>`). Each one pulls in `observe-util-genai`.
3. Never run `opentelemetry-bootstrap -a install`. It installs `opentelemetry-instrumentation-openai-v2` whenever `openai` is present (and `opentelemetry-instrumentation-vertexai` for `google-cloud-aiplatform`), which brings back `opentelemetry-util-genai`. If the app also uses bootstrap for its other libraries, filter those two lines out of its requirements, here and in the Dockerfile:

    ```bash
    opentelemetry-bootstrap -a requirements | grep -v -E '^opentelemetry-instrumentation-(openai-v2|vertexai)' > otel-requirements.txt
    pip install -r otel-requirements.txt
    ```

Install through the package manager the lock file shows, into the app's own manifest, so the lock file stays current.

| Package manager          | Remove                                         | Add                                                  |
| ------------------------ | ---------------------------------------------- | ---------------------------------------------------- |
| pip + `requirements.txt` | delete the line, then `pip uninstall -y <pkg>` | add the line, then `pip install -r requirements.txt` |
| uv                       | `uv remove <pkg>`                              | `uv add <pkg>`                                       |
| poetry                   | `poetry remove <pkg>`                          | `poetry add <pkg>`                                   |

## Start options

Use the one the plan picked, not a mix.

- **Option A:** start the app with `opentelemetry-instrument` (no code change).
- **`initialize()`:** option A from code. Call
  `opentelemetry.instrumentation.auto_instrumentation.initialize()` first in
  the entry file, before other imports. For when the start command cannot
  change.
- **Option B:** set up the SDK in code and call each instrumentor's
  `instrument()`. Add ours to the app's existing OpenTelemetry setup; never
  start a second SDK.

- Option A and `initialize()` turn on every installed instrumentation. To
  leave one off, list its name in `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS`:
  `openai`, `openai_agents`, `langchain`, `claude-agent-sdk`.
- Options passed to `instrument()`, such as `agent_name` or
  `disable_openai_trace_export`, need option B.

## No OpenTelemetry yet

When the user picks OpenTelemetry for GenAI only, add `opentelemetry-distro`
and `opentelemetry-exporter-otlp` next to our packages, whichever start option
the plan picks. The distro starts traces and metrics from the standard
`OTEL_*` variables. With option B, start it in code before calling
`instrument()`, and call the distro first: it sets the `otlp` exporter
defaults, and without it nothing is exported.

```python
from opentelemetry.distro import OpenTelemetryConfigurator, OpenTelemetryDistro

OpenTelemetryDistro().configure()
OpenTelemetryConfigurator().configure()
# Then call instrument() on each instrumentor in the plan, imported as its README shows.
```

Do not build the providers and exporters by hand: those ignore the `OTEL_*`
variables, so the local run in `verification.md` cannot print the spans.

## Environment

Set `OTEL_SERVICE_NAME` to the agreed `service.name` and
`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` to the chosen mode, where
the app really runs: the Dockerfile, the deployment config, or the shell that
starts it.

With option A, a variable the app sets itself comes too late, because
`opentelemetry-instrument` sets up the SDK before app code runs: a `.env`
loaded with `load_dotenv()` or an `os.environ` value set in code is ignored,
and spans show `unknown_service:python`. Set it where the app starts, or load
the file first (`dotenv run -- opentelemetry-instrument python app.py`, from
`python-dotenv[cli]`). With option B, set it or call `load_dotenv()` before
setting up the SDK and before `instrument()`.
