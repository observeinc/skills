# Datastream Reference for K8s Explorer

## Datastreams Created by the K8s Connection Flow

| Datastream Name                          | directWrite Flag    | Source Datasets Created             | When Created                                                          | Dataset ID Used For                                                                      |
| ---------------------------------------- | ------------------- | ----------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `Kubernetes Explorer/OpenTelemetry Logs` | `otelLogs: true`    | 1 (OtelLogs)                        | Always                                                                | `otelLogsDatasetId` in `updateKubernetesContent`                                         |
| `Kubernetes Explorer/Prometheus`         | `prometheus: true`  | 2 (Prometheus + PrometheusMetadata) | Always                                                                | `prometheusDatasetId` in `updateKubernetesContent` (default metrics slot)                |
| `Kubernetes Explorer/Kubernetes Entity`  | `k8sEntity: true`   | 1 (K8sEntity)                       | Always                                                                | `entityDatasetId` in `updateKubernetesContent`                                           |
| `Tracing/Span`                           | `otelTrace: true`   | 3 (Span, SpanEvent, SpanLink)       | If traces selected                                                    | `spanRawDatasetId`, `spanEventDatasetId`, `spanLinkDatasetId` in `installTracingContent` |
| `Metrics/OpenTelemetry`                  | `otelMetrics: true` | 1 (OtelMetrics)                     | If traces selected, or created separately for OTel Kubernetes metrics | `otelMetricsDatasetId` in `installTracingContent`; optional KE metrics input (see below) |
| `Observe Agent/Events`                   | `k8sEntity: true`   | 1 (K8sEntity)                       | Always                                                                | Not used in content install                                                              |

## How to Extract Dataset IDs from createDatastream Responses

Each `createDatastream` mutation returns dataset IDs nested under `directWrite`. The exact path depends on the directWrite type:

| directWrite Type | Response Path to Dataset ID                                                 |
| ---------------- | --------------------------------------------------------------------------- |
| `otelLogs`       | `data.createDatastream.directWrite.otelLogs.datasetId`                      |
| `prometheus`     | `data.createDatastream.directWrite.prometheus.datasetId` (metrics)          |
| `prometheus`     | `data.createDatastream.directWrite.prometheus.metadataDatasetId` (metadata) |
| `k8sEntity`      | `data.createDatastream.directWrite.k8sEntity.datasetId`                     |
| `otelTrace`      | `data.createDatastream.directWrite.otelTrace.spanDatasetId`                 |
| `otelTrace`      | `data.createDatastream.directWrite.otelTrace.spanEventDatasetId`            |
| `otelTrace`      | `data.createDatastream.directWrite.otelTrace.spanLinkDatasetId`             |
| `otelMetrics`    | `data.createDatastream.directWrite.otelMetrics.datasetId`                   |

## Content Installation Mapping

### updateKubernetesContent

| Input Field            | Source Datastream                        | Source Path                         |
| ---------------------- | ---------------------------------------- | ----------------------------------- |
| `otelLogsDatasetId`    | `Kubernetes Explorer/OpenTelemetry Logs` | `directWrite.otelLogs.datasetId`    |
| `prometheusDatasetId`  | `Kubernetes Explorer/Prometheus`         | `directWrite.prometheus.datasetId`  |
| `otelMetricsDatasetId` | `Metrics/OpenTelemetry`                  | `directWrite.otelMetrics.datasetId` |
| `entityDatasetId`      | `Kubernetes Explorer/Kubernetes Entity`  | `directWrite.k8sEntity.datasetId`   |

Pass one metrics id per call (`prometheusDatasetId` or
`otelMetricsDatasetId`); both columns may stay set. Omitted fields keep
their stored values. When OTel metrics are enabled for the tenant and the
content is already bound to OTel metrics, a Prometheus-only update is
rejected; pass `otelMetricsDatasetId` to change the binding. Otherwise the
update is accepted and the stored OTel id is kept. This skill's install
flow passes only `prometheusDatasetId` and does not set up OTel metrics.
`otelMetricsDatasetId` is rejected when this tenant does not support OTel
metrics. Explorer uses `otelMetricsDatasetId` once it is set.

The Observe agent sends Kubernetes metrics to Prometheus by default.
`otelMetricsDatasetId` is only valid when the agent or a custom OTel
collector sends those metrics to OTLP. This skill does not create
`Metrics/OpenTelemetry` for Kubernetes metrics. If the datastream is absent
(traces were not selected) and the user wants OTel metrics, ask them; do
not guess an id. The id comes from `directWrite.otelMetrics.datasetId` of
that datastream.

### installTracingContent

| Input Field            | Source Datastream       | Source Path                                |
| ---------------------- | ----------------------- | ------------------------------------------ |
| `spanRawDatasetId`     | `Tracing/Span`          | `directWrite.otelTrace.spanDatasetId`      |
| `spanEventDatasetId`   | `Tracing/Span`          | `directWrite.otelTrace.spanEventDatasetId` |
| `spanLinkDatasetId`    | `Tracing/Span`          | `directWrite.otelTrace.spanLinkDatasetId`  |
| `otelMetricsDatasetId` | `Metrics/OpenTelemetry` | `directWrite.otelMetrics.datasetId`        |

## Legacy Datastream Detection

If a datastream named exactly `"Kubernetes Explorer"` (no slash) exists, this is the **legacy monolithic datastream**. The UI handles this by:

1. Reusing the legacy datastream's dataset IDs for content binding
2. Creating datastream tokens on it instead of ingest tokens

The skill should **warn the user** about this and ask whether to migrate to the new multi-stream setup.

## Execution Order

```
1. getKubernetesContent (check the existing binding before creating anything)
2. createDatastream × 4 (core K8s) or × 6 (with traces)
3. updateKubernetesContent (using dataset IDs from step 2)
4. installTracingContent (if traces, using dataset IDs from step 2)
5. createIngestToken (for helm chart secret)
```

Step 1 decides whether step 3 sends `prometheusDatasetId`. Content is
installed when the view shows `otelLogsDatasetId` or `entityDatasetId`.

- Not installed: send it.
- Installed and `otelMetricsDatasetId` set: leave it out.
- Installed, `prometheusDatasetId` set and `otelMetricsDatasetId` not set:
  send it. Current CLI releases do not print `otelMetricsDatasetId`, so a
  hidden OTel binding is possible; the retry below covers it.
- Installed and both metrics ids null or absent: ambiguous. This is either
  OTel-only content with OTel metrics turned off, or content whose
  Prometheus id was removed. Before creating anything, ask the user. Sending
  a Prometheus id makes Prometheus the active metrics source for the whole
  tenant while OTel metrics are off, so clusters that send metrics over OTLP
  would stop showing in Explorer. Leaving it out keeps Explorer without a
  Prometheus source. Send it only if the user confirms; the default is to
  leave it out.

Always run step 3 so the new logs and entity datasets are bound. When the
Prometheus id is left out, send only `otelLogsDatasetId` and
`entityDatasetId`, and tell the user before creating anything: Explorer
keeps its existing metrics binding. If that binding is OTLP metrics, this
cluster's metrics only show up in Explorer if its collector sends them over
OTLP to the bound `Metrics/OpenTelemetry` dataset.

Steps 2 to 5 depend on the previous ones. If step 3 is rejected because the
content is bound to OTel metrics, retry it once without `prometheusDatasetId`.
The id was then dropped, so show the same warning and ask the user whether
to continue or stop before deploying anything; the datastreams from step 2
already exist and the CLI cannot delete them. If the user stops, do not run
steps 4 and 5: print the datastreams created with their IDs, and say that
tracing content and the ingest token were not created and the cluster was
not deployed. The calling skill then does not deploy. If step 3 fails with
an error starting `nothing to do:` (the backend sends `nothing to do: the
current content is already up to date`), the content already points at
these datasets; continue. If any other step fails, stop and report.
