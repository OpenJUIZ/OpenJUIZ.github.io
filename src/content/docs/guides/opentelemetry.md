---
title: Observe with OpenTelemetry
description: How to send juiz's process calls, connections, broker requests and EC cycles over OpenTelemetry and view them in Jaeger and Prometheus (an OTel Collector, Jaeger and Prometheus with docker compose).
sidebar:
  order: 9.9
---

juiz can turn process calls, connections, requests over brokers and EC cycles into [OpenTelemetry](https://opentelemetry.io/) (OTel) traces, metrics and logs, and send them over OTLP. With OTel tools such as [Jaeger](https://www.jaegertracing.io/), Grafana Tempo or Prometheus you can see which call went through which System and broker, and where the time went.

- **Traces**: `call`, `invoke` and `execute` of processes, push and pull of connections, publishing to and receiving from topics, and requests over brokers become spans. A call across HTTP, IPC, QUIC (`qmp`) or Zenoh brokers stays in one trace. It works the same whatever language the process is written in (Rust, Python, C++, Haskell, Zig). Spans you create inside Python processes can be connected as its children ([7](#7-connect-spans-inside-python-processes)).
- **Metrics**: process durations and counts, EC period, lateness and overruns, broker request durations and frame sizes, and topic push failures.
- **Logs**: juiz's logs, with the trace_id and span_id of the moment (off by default).

:::note[Included in the pip and cargo juiz from 0.10.0]
The `juiz` from `pip install juiz-cli` and `cargo install juiz_app` includes OTel (the feature `otel`). It sends nothing until you turn it on in the config file or with `--otel`.
:::

## 1. Start a collector, Jaeger and Prometheus

juiz does not bundle an OTLP receiver (collector). Here docker compose starts the OTel Collector, Jaeger for traces and Prometheus for metrics. Put these three files in a working directory.

`compose.yaml`:

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.166.0
    command: ["--config=/etc/otelcol/config.yaml"]
    volumes:
      - ./otel-collector.yaml:/etc/otelcol/config.yaml:ro
    ports:
      - "4317:4317"   # OTLP/gRPC (where juiz sends by default)
      - "4318:4318"   # OTLP/HTTP
    depends_on: [jaeger]

  jaeger:
    image: jaegertracing/jaeger:2.23.0
    ports:
      - "16686:16686" # Jaeger UI

  prometheus:
    image: prom/prometheus:v3.16.0
    command: ["--config.file=/etc/prometheus/prometheus.yml"]
    volumes:
      - ./prometheus.yaml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"   # Prometheus UI
```

`otel-collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch: {}

exporters:
  # Traces go to Jaeger (Jaeger also takes OTLP)
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true
  # Prometheus scrapes the metrics from here
  prometheus:
    endpoint: 0.0.0.0:8889
  # Logs go to the collector's stdout (see them with docker compose logs otel-collector)
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/jaeger]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

`prometheus.yaml`:

```yaml
scrape_configs:
  - job_name: otel-collector
    scrape_interval: 5s
    static_configs:
      - targets: ["otel-collector:8889"]
```

Start them:

```sh
docker compose up -d
```

The Jaeger UI is at <http://localhost:16686> and the Prometheus UI at <http://localhost:9090>.

:::tip[Jaeger alone is enough for traces]
Jaeger takes OTLP directly, so for traces only, `docker run --rm -p 16686:16686 -p 4317:4317 jaegertracing/jaeger:2.23.0` is enough. Jaeger does not take metrics or logs, so juiz warns that it could not send them (set `option.telemetry.metrics: false` to stop sending them).
:::

## 2. Start juiz with `--otel`

With `--otel`, `juiz -f` (and `juiz run`) sends over OTLP/gRPC to `http://localhost:4317`. Try it with the image processing sample of [juiz_examples_python](https://github.com/OpenJUIZ/juiz_examples_python) (`image_pipeline.conf`, four processes joined by Pull connections).

```sh
cd juiz_examples_python
juiz -f image_pipeline.conf -d --otel
# [... INFO  juiz_core::telemetry::otel] OpenTelemetry traces, metrics sent to the endpoint of OTEL_EXPORTER_OTLP_* or the default by grpc as service.name=image_pipeline.
```

From another terminal, `execute` the last process of the chain, `ratio0`:

```sh
curl -X PATCH "http://127.0.0.1:8000/api/process/execute?identifier=http://127.0.0.1:8000/process/ratio0::image_white_ratio_python" -H "Content-Type: application/json" -d "{}"
```

juiz sends in batches every few seconds, so wait a moment before it shows up in Jaeger.

To turn it on in the config file, write `option.telemetry`:

```yaml
option:
  telemetry:
    enable: true
```

## 3. View the trace in Jaeger

In the Jaeger UI, choose `image_pipeline` (the System's name) as the Service and press Find Traces. Open the `process/execute` trace: under the request the HTTP broker received (`process/execute`) come the `execute` of `ratio0`, the Pull connections fetching values from upstream (`connection.pull binarize0->ratio0.img`) and the `invoke` of each upstream process, nested. You can see at a glance which stage took the time.

![The Jaeger trace view. Under process/execute, process.execute ratio0 and four levels of connection.pull and process.invoke are nested; 6.2ms in total](../../../assets/opentelemetry/jaeger-pipeline.png)

Span names look like this:

| Span | Example names |
|---|---|
| Process calls | `process.call increment0`, `process.execute ratio0`, `process.invoke load0` |
| Connections | `connection.pull load0->resize0.img`, `connection.push capture0->filter0.image` |
| Topics | `topic.publish chatter`, `topic.receive chatter` |
| Requests over brokers (caller and receiver) | `process/call`, `container_process/execute`, `system/profile` |
| One EC cycle | `ec.cycle ec0` |

Span attributes hold the process ID, type name, language and so on. Argument and return values are never recorded.

## 4. Watch EC cycles

An EC always records its period, execution time, lateness and overruns as metrics. By default a span per cycle is sent only for the cycles whose work ran past the period (`ec_spans: overrun`), so you can follow just the slow cycles in Jaeger.

Try it by running a Python process that is sometimes slow with a 10 Hz TimerEC.

`process/work_python.py`:

```python
import random
import time

from juiz import juiz_process


@juiz_process
def work_python(load: float = 0.08) -> float:
    """Work that is sometimes slow. Varies around load seconds"""
    t = random.uniform(0.0, 2.0 * load)
    time.sleep(t)
    return t
```

`otel_demo.conf`:

```yaml
name: otel_demo
option:
  http_broker:
    start: true
    port: 8000
  telemetry:
    enable: true
plugins:
  process_factories:
    work_python:
      language: python
      path: "./process"
processes:
  - type_name: work_python
    name: work0
ecs:
  - name: ec0
    type_name: TimerEC
    rate: 10.0
    bind:
      - name: work0
        type_name: work_python
    auto_start: true
```

```sh
juiz -f otel_demo.conf -d
```

Choose `otel_demo` in Jaeger: only `ec.cycle ec0` traces are listed, and every one of them ran past the period (100ms). Cycles that kept the period are not sent.

![Jaeger search results. Only ec.cycle ec0 traces of otel_demo are listed, all longer than 100ms (109ms to 157ms)](../../../assets/opentelemetry/jaeger-ec-overrun.png)

View the metrics in Prometheus. In Prometheus the `.` in metric names becomes `_` and the unit is appended (`juiz.ec.period` → `juiz_ec_period_seconds`). Metrics are sent every 60 seconds, the OTel default; start juiz with `OTEL_METRIC_EXPORT_INTERVAL=5000` (milliseconds) to see them sooner.

The mean of the actual period:

```text
rate(juiz_ec_period_seconds_sum[1m]) / rate(juiz_ec_period_seconds_count[1m])
```

![A Prometheus graph. The mean actual period of the TimerEC stays around 0.137 to 0.139 seconds (set to 10 Hz = 0.1 seconds)](../../../assets/opentelemetry/prometheus-ec.png)

| Metric (OTel name) | Name in Prometheus | Meaning |
|---|---|---|
| `juiz.process.duration` | `juiz_process_duration_seconds` | Duration of one process call (the count is `_count`) |
| `juiz.ec.period` | `juiz_ec_period_seconds` | Actual period of an EC |
| `juiz.ec.execution.duration` | `juiz_ec_execution_duration_seconds` | Time the EC's work took in one cycle |
| `juiz.ec.lateness` | `juiz_ec_lateness_seconds` | Delay from the scheduled start |
| `juiz.ec.overrun` | `juiz_ec_overrun_total` | Cycles whose work ran past the period |
| `juiz.ec.rate.target` | `juiz_ec_rate_target_hertz` | The configured rate |
| `juiz.broker.request.duration` | `juiz_broker_request_duration_seconds` | Duration of requests over brokers |
| `juiz.broker.frame.size` | `juiz_broker_frame_size_bytes` | Frame sizes of IPC and C ABI brokers |
| `juiz.topic.publish` / `juiz.topic.push.failures` | `juiz_topic_publish_total` / `juiz_topic_push_failures_total` | Topic publishes and push failures |

## 5. Across Systems

When you call a process of another System over a broker, and both the caller and the receiver run with `--otel`, they join into one trace (juiz carries the W3C Trace Context `traceparent`).

- HTTP: carried in headers.
- IPC, QUIC (`qmp`), Zenoh, and juiz-to-juiz over the ROS 2 broker: carried in the header of juiz's frames. You do not need to reinstall the broker plugins.
- The bridge to ROS 2 topics and services: not carried (ROS 2 messages have no place for it). On the juiz side the trace ends at the publish span, and values from ROS 2 start a new trace.
- Mixing with older juiz or juiz without OTel works; the trace just stops there.

In Jaeger each System shows up as its own Service within the one trace.

## 6. Send logs too

With `logs: true`, juiz's logs (what it prints to stderr) are also sent as OTel logs. Logs written inside a span carry its trace_id and span_id, so in tools like Grafana Loki you can go from a trace to its logs. With the collector config above, the collector's stdout shows how many arrived (`docker compose logs otel-collector`); set `verbosity: detailed` on `debug` in `otel-collector.yaml` to print their contents.

```yaml
option:
  telemetry:
    enable: true
    logs: true
```

The level of logs sent follows `RUST_LOG`. Logs from inside processes (Python's `print`, the language SDKs' logs) and from plugins are not sent.

## 7. Connect spans inside Python processes

From juiz 0.10.1, spans you create with the [opentelemetry-python](https://opentelemetry.io/docs/languages/python/) API inside a Python process become children of juiz's process span (such as `process.call detect0`). You can see the time of each stage inside a process, like "preprocess" and "inference", within juiz's trace.

```text
process.call detect0      (created and sent by juiz)
  ├ detect.preprocess     (created in Python, sent by the Python SDK)
  └ detect.infer
```

While juiz calls a Python function, it hands the current span context to opentelemetry-python. The spans created inside are sent by the Python SDK, so you set where they go on the Python side.

Install the SDK and the OTLP exporter into the Python that runs your processes (the same venv if you used `pip install juiz-cli`).

```sh
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-grpc
```

`process/detect_python.py`:

```python
import time

from juiz import juiz_process
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# Where the spans inside Python go (runs once, when this file is loaded)
provider = TracerProvider(resource=Resource.create({"service.name": "otel_python"}))
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(endpoint="http://localhost:4317", insecure=True)))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("detect_python")


@juiz_process
def detect_python(n: int = 3) -> int:
    """Create spans for the preprocess and inference stages"""
    with tracer.start_as_current_span("detect.preprocess"):
        time.sleep(0.01)
    found = 0
    with tracer.start_as_current_span("detect.infer") as span:
        for i in range(n):
            time.sleep(0.005)
            found += i % 2
        span.set_attribute("detect.found", found)
    return found
```

`otel_python.conf`:

```yaml
name: otel_python
option:
  http_broker:
    start: true
    port: 8000
  telemetry:
    enable: true
plugins:
  process_factories:
    detect_python:
      language: python
      path: "./process"
processes:
  - type_name: detect_python
    name: detect0
```

```sh
juiz -f otel_python.conf -d
```

Call it from another terminal.

```sh
juiz process call "http://127.0.0.1:8000/process/detect0::detect_python" '{"n": 3}' -p
```

Select `otel_python` in Jaeger and `detect.preprocess` and `detect.infer` appear under `process.call detect0`. juiz and the Python SDK send to the same collector, so they form one trace.

- Whether the Python SDK samples a span follows juiz's span with the default sampler (ParentBased). Under an EC with `ec_spans: overrun`, only the spans of overrun cycles are sent.
- When juiz runs without `--otel`, spans inside Python become separate traces without a parent (the Python SDK still sends them).
- `trace.set_tracer_provider` takes effect only once (a second call is ignored with a warning). When one juiz loads several Python processes, create it in one of the files (or a shared module).
- When `juiz -f` exits, juiz calls `force_flush` on the global TracerProvider to send the remaining spans. Flush a provider you keep yourself (not global) on your own.
- If opentelemetry-api is not installed in that Python, juiz logs once at info level and does nothing more. Process calls are not affected.
- When a Python process calls another juiz process, that call is connected as a child of the calling process's span (`process.call detect0`), not of the Python span. Spans inside C++, Haskell, Zig and Rust processes are not connected yet.

## Configuration

```yaml
option:
  telemetry:
    enable: true                      # default false
    protocol: grpc                    # grpc (default) or http/protobuf
    endpoint: http://localhost:4317   # where to send
    service_name: robot0              # default: the System's name
    traces: true                      # default true
    metrics: true                     # default true
    logs: false                       # default false
    sample_ratio: 1.0                 # ratio of root spans sampled (0.0 to 1.0)
    ec_spans: overrun                 # off / overrun (default) / all
```

| Key | Default | Meaning |
|---|---|---|
| `enable` | `false` | Turn it on. Same as `--otel` |
| `protocol` | `grpc` | `grpc` or `http/protobuf`. The released `juiz` does not include `http/protobuf` (see "Building it yourself" below) |
| `endpoint` | `http://localhost:4317` for gRPC, `http://localhost:4318` for HTTP | Where to send. Also `--otel-endpoint <URL>` |
| `service_name` | The System's name | The name shown in Jaeger and others (`service.name`) |
| `traces` / `metrics` / `logs` | `true` / `true` / `false` | Turn each signal on or off |
| `sample_ratio` | `1.0` | Ratio of trace roots that are sampled. Lower it for very frequent calls. Spans with a parent follow the parent |
| `ec_spans` | `overrun` | EC cycle spans. `off` sends none (and no process spans under the EC), `overrun` only the cycles past the period, `all` every cycle (for investigating only) |

- The order of precedence is command-line options > the config file > the standard OTel environment variables (`OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_SERVICE_NAME` and so on) > the defaults.
- Authentication headers, TLS and timeouts are not config keys; pass them with environment variables such as `OTEL_EXPORTER_OTLP_HEADERS` and `OTEL_EXPORTER_OTLP_CERTIFICATE`.
- `OTEL_SDK_DISABLED=true` overrides `enable: true`.
- Invalid values (such as `sample_ratio: 2`) stop juiz at startup. Failing to reach the collector is not an error: juiz warns at most once a minute and keeps running.
- You can check the values in effect under `option.telemetry` of `system/profile`.

## Cost

- When not turned on, the time of one `process call` grows by less than can be measured.
- When turned on, a call grows by about 0.3µs when not sampled and about 4µs when sampled and sent (Linux x86_64, calling a Rust process that does nothing). Lower `sample_ratio` for calls well above 1 kHz.
- EC metrics are not sent per cycle; they are added up in the process and sent in batches, so a 1 kHz EC sends no more than a slow one.
- Sending happens on another thread, never on the path of a process call.

## Building it yourself

- `cargo install juiz_app` includes the feature `otel` by default. To leave it out, use `--no-default-features` and list the other features you need (for example `cargo install juiz_app --no-default-features --features embed-python,swagger-ui,webui,ipc-broker`). A `juiz` without the feature warns once and ignores `--otel`.
- To send over OTLP/HTTP (`protocol: http/protobuf`), build with the feature `otel-http` (`cargo install juiz_app --features otel-http`). Use it when your collector only accepts HTTP.
