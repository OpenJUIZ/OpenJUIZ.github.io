---
title: OpenTelemetry で見る
description: juiz の Process の呼び出し・接続・ブローカー・EC の周期を OpenTelemetry で送り、Jaeger と Prometheus で見る手順(docker compose で collector・Jaeger・Prometheus を立てる)を説明します。
sidebar:
  order: 9.9
---

juiz は、Process の呼び出し・接続・ブローカー越しの要求・EC の周期を [OpenTelemetry](https://opentelemetry.io/)(OTel)のトレース・メトリクス・ログにして、OTLP で送れます。[Jaeger](https://www.jaegertracing.io/)・Grafana Tempo・Prometheus など、OTel に対応した道具で「どの呼び出しが、どの System・どのブローカーを通って、どこで時間を使ったか」を見られます。

- **トレース**: Process の `call`・`invoke`・`execute`、接続の push・pull、Topic の publish と受け取り、ブローカー越しの要求が span になります。HTTP・IPC・QUIC(`qmp`)・Zenoh のブローカーをまたいでも 1 本のトレースにつながります。Process を書いた言語(Rust・Python・C++・Haskell・Zig)によらず同じに取れます。Python の Process の中で作った span も、その子としてつなげます([7](#7-python-の-process-の中の-span-をつなぐ))。
- **メトリクス**: Process の時間と回数、EC の周期・遅れ・超過、ブローカーの要求の時間とフレームの大きさ、Topic の push の失敗。
- **ログ**: juiz のログを、その時の trace_id・span_id を付けて送ります(既定はオフ)。

:::note[juiz 0.10.0 から pip・cargo の juiz に入っています]
`pip install juiz-cli` と `cargo install juiz_app` で入る `juiz` には、OTel の機能(feature `otel`)が入っています。設定ファイルか `--otel` で有効にするまで何も送りません。
:::

## 1. collector・Jaeger・Prometheus を立てる

juiz は OTLP の送り先(collector)を同梱しません。ここでは docker compose で、OTel Collector と、トレースを見る Jaeger、メトリクスを見る Prometheus を立てます。作業用のディレクトリに次の 3 つのファイルを置きます。

`compose.yaml`:

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.166.0
    command: ["--config=/etc/otelcol/config.yaml"]
    volumes:
      - ./otel-collector.yaml:/etc/otelcol/config.yaml:ro
    ports:
      - "4317:4317"   # OTLP/gRPC(juiz の既定の送り先)
      - "4318:4318"   # OTLP/HTTP
    depends_on: [jaeger]

  jaeger:
    image: jaegertracing/jaeger:2.23.0
    ports:
      - "16686:16686" # Jaeger の画面

  prometheus:
    image: prom/prometheus:v3.16.0
    command: ["--config.file=/etc/prometheus/prometheus.yml"]
    volumes:
      - ./prometheus.yaml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"   # Prometheus の画面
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
  # トレースは Jaeger へ(Jaeger も OTLP で受ける)
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true
  # メトリクスは Prometheus が読みに来る
  prometheus:
    endpoint: 0.0.0.0:8889
  # ログはこの collector の標準出力へ(docker compose logs otel-collector で見る)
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

立てます。

```sh
docker compose up -d
```

Jaeger の画面は <http://localhost:16686>、Prometheus の画面は <http://localhost:9090> です。

:::tip[トレースだけなら Jaeger 1 つでも]
Jaeger は OTLP を直接受けるので、トレースだけを見るなら `docker run --rm -p 16686:16686 -p 4317:4317 jaegertracing/jaeger:2.23.0` だけでも足ります。メトリクスとログは Jaeger では見られないので、juiz が送れなかった警告を出します(`option.telemetry.metrics: false` にすると送りません)。
:::

## 2. juiz を `--otel` で起動する

`juiz -f`(と `juiz run`)に `--otel` を付けると、OTLP/gRPC で `http://localhost:4317` に送ります。[juiz_examples_python](https://github.com/OpenJUIZ/juiz_examples_python) の画像処理のサンプル(`image_pipeline.conf`、4 つの Process を Pull 接続でつないだもの)で試します。

```sh
cd juiz_examples_python
juiz -f image_pipeline.conf -d --otel
# [... INFO  juiz_core::telemetry::otel] OpenTelemetry traces, metrics sent to the endpoint of OTEL_EXPORTER_OTLP_* or the default by grpc as service.name=image_pipeline.
```

別のターミナルから、接続の末端の `ratio0` を `execute` します。

```sh
curl -X PATCH "http://127.0.0.1:8000/api/process/execute?identifier=http://127.0.0.1:8000/process/ratio0::image_white_ratio_python" -H "Content-Type: application/json" -d "{}"
```

送るのは数秒ごとにまとめてなので、Jaeger の画面に出るまで少し待ちます。

設定ファイルで有効にするときは、`option.telemetry` を書きます。

```yaml
option:
  telemetry:
    enable: true
```

## 3. Jaeger でトレースを見る

Jaeger の画面の Service で `image_pipeline`(System の名前)を選び、Find Traces を押します。`process/execute` のトレースを開くと、HTTP ブローカーが受けた要求(`process/execute`)の下に、`ratio0` の `execute`、上流へ値を取りに行く Pull 接続(`connection.pull binarize0->ratio0.img`)と、上流の Process の `invoke` が入れ子で並びます。どの段で時間を使ったかが一目でわかります。

![Jaeger のトレースの画面。process/execute の下に process.execute ratio0、connection.pull と process.invoke が 4 段の入れ子で並び、全体で 6.2ms](../../../../assets/opentelemetry/jaeger-pipeline.png)

span の名前は次の形です。

| span | 名前の例 |
|---|---|
| Process の呼び出し | `process.call increment0`、`process.execute ratio0`、`process.invoke load0` |
| 接続 | `connection.pull load0->resize0.img`、`connection.push capture0->filter0.image` |
| Topic | `topic.publish chatter`、`topic.receive chatter` |
| ブローカー越しの要求(呼ぶ側・受ける側) | `process/call`、`container_process/execute`、`system/profile` |
| EC の 1 周期 | `ec.cycle ec0` |

span の属性には Process の ID・型の名前・言語などが入ります。引数・戻り値の中身は入れません。

## 4. EC の周期を見る

EC は、周期・処理の時間・遅れ・超過をいつもメトリクスで取ります。周期ごとの span は既定で「処理が周期を超えた回」だけ送ります(`ec_spans: overrun`)。重い回だけを Jaeger で追えます。

ときどき重くなる Python の Process を 10 Hz の TimerEC で回して試します。

`process/work_python.py`:

```python
import random
import time

from juiz import juiz_process


@juiz_process
def work_python(load: float = 0.08) -> float:
    """ときどき重くなる処理。load 秒を中心にばらつく"""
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

Jaeger で `otel_demo` を選ぶと、`ec.cycle ec0` のトレースだけが並び、どれも周期(100ms)を超えた回です。超えなかった回は送られません。

![Jaeger の検索結果。otel_demo の ec.cycle ec0 のトレースが並び、時間はどれも 100ms を超えている(109ms〜157ms)](../../../../assets/opentelemetry/jaeger-ec-overrun.png)

メトリクスは Prometheus で見ます。メトリクスの名前の `.` は Prometheus では `_` になり、単位が後ろに付きます(`juiz.ec.period` → `juiz_ec_period_seconds`)。メトリクスを送る間隔は OTel の既定の 60 秒です。早く見たいときは `OTEL_METRIC_EXPORT_INTERVAL=5000`(ミリ秒)を付けて juiz を起動します。

実際の周期の平均:

```text
rate(juiz_ec_period_seconds_sum[1m]) / rate(juiz_ec_period_seconds_count[1m])
```

![Prometheus のグラフ。TimerEC の実際の周期の平均がおよそ 0.137〜0.139 秒で推移している(設定は 10 Hz = 0.1 秒)](../../../../assets/opentelemetry/prometheus-ec.png)

| メトリクス(OTel の名前) | Prometheus での名前 | 中身 |
|---|---|---|
| `juiz.process.duration` | `juiz_process_duration_seconds` | Process の 1 回の処理の時間(回数は `_count`) |
| `juiz.ec.period` | `juiz_ec_period_seconds` | EC の実際の周期 |
| `juiz.ec.execution.duration` | `juiz_ec_execution_duration_seconds` | EC の 1 回の処理の時間 |
| `juiz.ec.lateness` | `juiz_ec_lateness_seconds` | 予定の開始時刻からの遅れ |
| `juiz.ec.overrun` | `juiz_ec_overrun_total` | 処理が周期を超えた回数 |
| `juiz.ec.rate.target` | `juiz_ec_rate_target_hertz` | 設定した周期 |
| `juiz.broker.request.duration` | `juiz_broker_request_duration_seconds` | ブローカー越しの要求の時間 |
| `juiz.broker.frame.size` | `juiz_broker_frame_size_bytes` | IPC・C ABI のブローカーのフレームの大きさ |
| `juiz.topic.publish` / `juiz.topic.push.failures` | `juiz_topic_publish_total` / `juiz_topic_push_failures_total` | Topic の publish の回数・push の失敗 |

## 5. System をまたぐ

別の System の Process をブローカー越しに呼ぶと、呼ぶ側と受ける側の両方を `--otel` で起動していれば、1 本のトレースにつながります(W3C Trace Context の `traceparent` を運びます)。

- HTTP: ヘッダで運びます。
- IPC・QUIC(`qmp`)・Zenoh・ROS 2 ブローカーの juiz 同士の通り道: juiz のフレームのヘッダで運びます。ブローカーのプラグインを入れ直す必要はありません。
- ROS 2 の topic・service への橋: 運びません(ROS 2 のメッセージに入れ物が無いため)。juiz の側は publish の span で終わり、ROS 2 から届いた値は新しいトレースになります。
- 古い juiz・OTel を入れていない juiz と混ぜても動きます。その先でトレースが切れるだけです。

Jaeger では、Service が System ごとに分かれて、1 つのトレースの中に並びます。

## 6. ログも送る

`logs: true` にすると、juiz のログ(標準エラーに出るもの)を OTel のログにも送ります。span の中で出たログには trace_id・span_id が付くので、Grafana Loki などでトレースからログへたどれます。上の collector の設定では、collector の標準出力に届いた件数が出ます(`docker compose logs otel-collector`)。中身まで出すには `otel-collector.yaml` の `debug` を `verbosity: detailed` にします。

```yaml
option:
  telemetry:
    enable: true
    logs: true
```

送るログの段階は `RUST_LOG` と同じです。Process の中(Python の `print` や言語の SDK のログ)、プラグインの中のログは送りません。

## 7. Python の Process の中の span をつなぐ

juiz 0.10.1 から、Python の Process の中で [opentelemetry-python](https://opentelemetry.io/docs/languages/python/) の API で作った span が、juiz の Process の span(`process.call detect0` など)の子になります。Process の中の「前処理」「推論」のような段ごとの時間を、juiz のトレースの中で見られます。

```text
process.call detect0      (juiz が作って送る)
  ├ detect.preprocess     (Python の中で作る。Python の SDK が送る)
  └ detect.infer
```

juiz は、Python の関数を呼ぶ間だけ、今の span の文脈を opentelemetry-python に渡します。中で作った span を送るのは Python の SDK なので、送り先は Python の側で決めます。

Process を動かす Python に、SDK と OTLP の exporter を入れます(`pip install juiz-cli` で入れたなら同じ venv に)。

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

# Python の中の span の送り先を決める (このファイルが読み込まれるときに 1 度だけ動く)
provider = TracerProvider(resource=Resource.create({"service.name": "otel_python"}))
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(endpoint="http://localhost:4317", insecure=True)))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("detect_python")


@juiz_process
def detect_python(n: int = 3) -> int:
    """前処理と推論に分けて span を作る"""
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

別のターミナルから呼びます。

```sh
juiz process call "http://127.0.0.1:8000/process/detect0::detect_python" '{"n": 3}' -p
```

Jaeger で `otel_python` を選ぶと、`process.call detect0` の下に `detect.preprocess` と `detect.infer` が並びます。juiz と Python の SDK が同じ collector に送るので、1 本のトレースになります。

- Python の SDK の span を送るかどうか(サンプル)は、既定(ParentBased)なら juiz の span に従います。`ec_spans: overrun` の EC の下では、周期を超えた回の span だけが送られます。
- juiz を `--otel` で起動していないとき、Python の中の span は親の無い別のトレースになります(Python の SDK はそのまま送ります)。
- `trace.set_tracer_provider` が効くのは 1 度だけです(2 度目は警告を出して無視されます)。1 つの juiz で Python の Process をいくつも読み込むときは、どれか 1 つのファイル(か共通のモジュール)で作ります。
- `juiz -f` で終わるとき、juiz は大域の TracerProvider の `force_flush` を呼んで、残った span を送ります。大域にせず自分で持つ provider は、自分で flush してください。
- opentelemetry-api が入っていない Python では、最初の 1 回に info のログを出して、あとは何もしません。Process の呼び出しには影響しません。
- Python の Process の中から juiz の別の Process を呼ぶときは、Python の span ではなく、呼んだ Process(`process.call detect0`)の span の子としてつながります。C++・Haskell・Zig・Rust の Process の中の span はまだつながりません。

## 設定

```yaml
option:
  telemetry:
    enable: true                      # 既定 false
    protocol: grpc                    # grpc(既定)か http/protobuf
    endpoint: http://localhost:4317   # 送り先
    service_name: robot0              # 既定は System の名前
    traces: true                      # 既定 true
    metrics: true                     # 既定 true
    logs: false                       # 既定 false
    sample_ratio: 1.0                 # 根の span をサンプルする割合(0.0〜1.0)
    ec_spans: overrun                 # off / overrun(既定) / all
```

| キー | 既定 | 中身 |
|---|---|---|
| `enable` | `false` | 有効にする。`--otel` でも同じ |
| `protocol` | `grpc` | `grpc` か `http/protobuf`。`http/protobuf` は配布の `juiz` には入っていません(下の「自分でビルドするとき」) |
| `endpoint` | gRPC は `http://localhost:4317`、HTTP は `http://localhost:4318` | 送り先。`--otel-endpoint <URL>` でも渡せます |
| `service_name` | System の名前 | Jaeger などで見える名前(`service.name`) |
| `traces` / `metrics` / `logs` | `true` / `true` / `false` | 送るものごとの有効・無効 |
| `sample_ratio` | `1.0` | トレースの根をサンプルする割合。呼び出しが多いときに下げます。親がある span は親に従います |
| `ec_spans` | `overrun` | EC の周期の span。`off` は送らない(EC の下の Process の span も作らない)、`overrun` は周期を超えた回だけ、`all` はすべて(調べるときだけ) |

- 優先の順は、コマンドの引数 > 設定ファイル > OTel の標準の環境変数(`OTEL_EXPORTER_OTLP_ENDPOINT`・`OTEL_EXPORTER_OTLP_PROTOCOL`・`OTEL_SERVICE_NAME` など)> 既定値です。
- 認証のヘッダ・TLS・タイムアウトは設定ファイルに書かず、`OTEL_EXPORTER_OTLP_HEADERS`・`OTEL_EXPORTER_OTLP_CERTIFICATE` などの環境変数で渡します。
- `OTEL_SDK_DISABLED=true` は `enable: true` を打ち消します。
- 値の誤り(`sample_ratio: 2` など)は起動のエラーになります。collector につながらないのはエラーにせず、警告を 1 分に 1 回出して動き続けます。
- 決まった値は `system/profile` の `option.telemetry` で確かめられます。

## 重さ

- 有効にしていなければ、`process call` 1 回の時間は測ってわからない程度しか増えません。
- 有効にすると、サンプルしない呼び出しで約 0.3µs、サンプルして送る呼び出しで約 4µs 増えます(Linux x86_64 で、何もしない Rust の Process を呼んだとき)。1 kHz を超えるような呼び出しでは `sample_ratio` を下げてください。
- EC のメトリクスは周期ごとに送らず、プロセスの中で足し込んで、まとめて送ります。1 kHz の EC でも送る量は変わりません。
- 送るのは別のスレッドで、Process を呼ぶ道筋では送りません。

## 自分でビルドするとき

- `cargo install juiz_app` は既定で feature `otel` を入れます。外すときは `--no-default-features` で、ほかに要る feature を並べます(例: `cargo install juiz_app --no-default-features --features embed-python,swagger-ui,webui,ipc-broker`)。feature の無い `juiz` で `--otel` を付けると、警告を 1 回出して無視します。
- OTLP/HTTP(`protocol: http/protobuf`)で送るには feature `otel-http` を足してビルドします(`cargo install juiz_app --features otel-http`)。collector が HTTP しか受けないときに使います。
