# The plan

Run the audit and read the app's dependencies and entry files, then ask the
user each open question, one at a time. Once all are answered, post the plan
for a final yes.

## Asking the user

- Ask one question per message and wait for the answer. An earlier answer
  can change the questions after it.
- Skip a question only when it does not apply to this app, as the list or
  its section says. Ask every other one, even when you recommend an answer.
- For each question, say what is being decided, then explain every option
  (all of them, not a subset), the recommended one included, and mark the
  recommended one. Explain them by what the user will see in Observe and what
  changes in their app, not by how it works.
- If you have a tool for asking the user a question with options, use it.

The questions, in order:

1. Which app, only when the audit finds several.
2. How to set up OpenTelemetry, only when the app has neither an OpenTelemetry SDK
   nor another vendor's SDK: for GenAI only (recommended), or guide the user to use
   `opentelemetry-auto-instrumentation` first for HTTP, database and other
   instrumentation. An app that has OpenTelemetry setup just gets ours added to it.
3. The runtime version. Show what the project declares and what production
   runs (the Dockerfile `FROM` image, CI, the deployment config), and let the
   user confirm it. Below what Observe's package needs, the user upgrades it
   or picks the upstream package.
4. Which lock file to follow, when they conflict.
5. Instrumentation for each GenAI library. Recommend the first that fits:
    1. Observe's package, when the audit shows it `in-range` or `overlap`
       (then say which versions it covers). With `out-of-range`, offer
       upgrading the library to a covered version.
    2. The upstream OpenTelemetry package. Observe does not support it, so
       its data may not look right in Agent Observability.
    3. Recording calls by hand (`manual.md`), for full control over what is
       recorded. The only option for a library the audit does not list.
6. [How the app starts](#how-the-app-starts).
7. [Service name](#service-name).
8. Content capture. Always asked, with no recommendation; see
   `content-capture.md`.
9. The agent name and conversation id, when the framework does not fill them
   (see the package docs). Agent Observability groups calls by them; without
   a conversation id, its Conversations view shows nothing for the app. Say
   what is missing and what that breaks, then ask whether to pass a value
   the app already has, through the framework (`frameworks.md`) or by hand.
   Never invent a value. Leave the user id alone unless the user asks for it,
   and even then never use an email or another personal identifier as it
   without their say-so.
10. The questions in `frameworks.md` for each library the audit found.

### How the app starts

Recommend the first option that works. The setup file for the language
describes each one.

- Python: the app's existing OpenTelemetry setup (nothing to choose if it
  already starts with `opentelemetry-instrument`), then
  `opentelemetry-instrument` (option A), then `initialize()`, then option B.
- Node.js: the app's existing setup, then a preload file, then setup at the
  top of the entry file (CommonJS only).

Name every file a new start command touches: `package.json` scripts,
Dockerfile `CMD` or `ENTRYPOINT`, Procfile, Kubernetes manifests, CI files.

### Service name

Suggest the name the app already sets (`OTEL_SERVICE_NAME`,
`OTEL_RESOURCE_ATTRIBUTES`, those two lines of `.env` files, Docker or Kubernetes manifests, a
default set in code); otherwise suggest one from the repository, directory, or
module name. The real-data check finds the data by this name. Check whether a
service with this name already sends data to Observe:

```bash
observe dataset list --filter 'label == "Tracing/Service"' --json
observe query --input <tracing-service-id> --interval 4h --limit 20 --json --pipeline '
filter service_name = "<service-name>"
pick_col @."Valid From", @."Valid To", service_name, environment, service_namespace, language'
```

- No rows: the name is free.
- Rows, and it is the name the app already sets: that is this app's own data.
  Keep the name.
- Rows from another app: tell the user who uses the name (its language and
  environment) and recommend a different one. Keep it only if the user
  confirms.
- The check cannot run, for example when not logged in: tell the user the
  name was not checked.

## Writing the plan

- Post it as Markdown so it renders.
- Write each line as what will happen or as what the user chose, in plain
  words. Say the result, not how you found it: not what the audit reported
  when the lock file says otherwise. Say what a check does, not how: the
  settings it uses only for itself stay out of the plan. When the Dockerfile
  or CI installs with a different tool than the lock file, say so.
- Ask nothing new in the plan: ask any open question before posting it. If
  the user changes a choice, update the plan and post it again.
- Write the command a script alias such as `npm start` runs, not the alias.
- Leave out any line or section that does not apply.

## Template

```markdown
**Plan: add GenAI instrumentation to `<path>`**

<language> <runtime version>, packages installed with <package manager>.
<OpenTelemetry is already set up in <file>, and ours joins it. | The app has no OpenTelemetry yet.>

**What gets recorded**

| Library in your app | Version   | Recorded by                                                                        |
| ------------------- | --------- | ---------------------------------------------------------------------------------- |
| <library>           | <version> | <Observe's package for it, the upstream package, "already covered by <framework>"> |

**What will happen**

- Install: `<exact command, with each package pinned to the version to install>`.
- Remove: `<exact command>`, because <reason>.
- Change: <file>: <what changes>, one line per file.
- Start: the app starts with `<new command>`, in <files>.
- Checks: `<the project's build, typecheck, lint and test commands>`.
- Check: run the app once on your machine with `<the app's start command>` to see that its model calls are recorded. It makes one real model call. It uses your current shell environment, so it can reach real databases and APIs; use a dev or test configuration if you have one. <Nothing is sent to Observe. | The app's own exporter stays on, so this run's data also goes to <endpoint>.> <For this run only, a line is added to <file> and removed after it.>

**Your choices**

- **Service name:** `<name>`
- **Content capture:** `<mode>`, <what it records>. <Set in <where>.>
- **<Conversation id | Agent name>:** <passed from <where> | not passed>
- **<A question from `frameworks.md`>:** <the answer>

**Known gaps:** <what this setup will not record>

Reply "yes" to go ahead, or tell me what to change. Nothing changes until you
approve.
```
