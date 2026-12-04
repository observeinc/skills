# Content capture

By default neither library records prompts, completions or tool arguments and
results. Spans still carry the model, token counts, timing and error type.

Prompts often hold personal data. Never turn content on without the user's
explicit choice.

## Python

Set the environment variable `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`
(case-insensitive). The libraries read nothing else for this.

| Mode                   | What is recorded                                                         | Prompts and replies shown in Agent Observability |
| ---------------------- | ------------------------------------------------------------------------ | ------------------------------------------------ |
| `NO_CONTENT` (default) | No prompts, replies or tool data                                         | No                                               |
| `SPAN_ONLY`            | Prompts, replies, tool arguments and results, on the spans               | Yes                                              |
| `EVENT_ONLY`           | The same, but only as log events; needs a logs exporter                  | No                                               |
| `SPAN_AND_EVENT`       | The same, on the spans and as log events                                 | Yes                                              |
| `ALLOW_LIST`           | No content, and everything recorded is limited to a fixed, reviewed list | No                                               |

## Node.js

There is no environment variable. Set `contentCaptureMode` on the `Client`
passed to each instrumentation, in the preload file:

| Mode                      | What is recorded                                                         | Prompts and replies shown in Agent Observability |
| ------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------ |
| `metadata_only` (default) | No prompts, replies or tool data                                         | No                                               |
| `no_tool_content`         | Prompts and replies, but no tool arguments or results                    | Yes                                              |
| `full`                    | Prompts, replies, tool arguments and results                             | Yes                                              |
| `allow_list`              | No content, and everything recorded is limited to a fixed, reviewed list | No                                               |
