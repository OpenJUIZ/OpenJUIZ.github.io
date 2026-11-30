---
title: ROS 2 ブローカー
description: juiz の Topic を ROS 2 の topic として出し、ROS 2 の topic・service を juiz の Topic・Process として取り込む ROS 2 ブローカーの入れ方(juiz broker install ros2)・設定・型の対応・独自型の使い方を説明します。
sidebar:
  order: 9.7
---

ROS 2 ブローカーは、設定ファイルにブローカーを 1 つ足すだけで、今ある juiz のアプリを ROS 2 とつなぐブローカーです。ブローカーの種類名(ID の先頭)は `ros2` です。アプリのコードは変えません。

- juiz の Topic が ROS 2 の topic になります(`ros2 topic echo` で見えます)。
- 設定ファイルに並べた ROS 2 の topic が juiz の Topic になります。
- ROS 2 の service を juiz の Process として呼べ、juiz の Process を ROS 2 の service として出せます。
- juiz 同士も、DDS の上で呼び出せます(Zenoh ブローカーと同じ使い方で、ROS 2 の道具からは見えません)。

DDS には純 Rust の [rustorb-dds](https://github.com/rustorb/rustorb-dds) を使っています。**juiz の側に ROS 2 を入れる必要はありません。** ROS 2 の側は既定の rmw(Fast DDS・Cyclone DDS)のままでつながります。

:::caution[juiz 0.6.0 から]
ROS 2 ブローカー(juiz_ros2_broker 0.1.0)は、juiz 0.6.0 から使えます。0.5.0 の `juiz` でも `juiz broker install ros2` で入れられますが、Topic の出し入れだけで、画像・独自型の書き出し(`juiz idl export-ros2`)・型記述サービス・service は使えません。

Python の Process の戻り値が `-> str`・`-> int` などの基本型のとき、その Topic に型が付くのは juiz 0.6.1 からです。0.6.0 ではその Topic は型なしになり、ROS 2 に出ません(下の「まず動かす」の Python の talker もそうです)。`pip install "juiz-cli>=0.6.1"` を使ってください。
:::

## 対応する ROS 2

| ディストリ | 扱い |
|---|---|
| Jazzy | 確かめています。Fast DDS(既定)と Cyclone DDS の両方と、両向きを CI で試しています |
| Kilted 以降 | Jazzy と同じ形の間は動く想定です |
| Humble | 動きます(CI では試していません)。取り込むときは `.msg` が要ります([Humble の注意](#humble-の注意)) |

ディストリごとにビルドを分けていないので、どのディストリでも同じブローカーを使います。juiz の側は Linux・macOS・Windows で動きます(ROS 2 との確認は Linux で行っています)。

## 入れ方

ROS 2 ブローカーは `juiz` に組み込まれていません。[ブローカーのプラグイン](/ja/guides/broker-plugin/)として、`juiz broker install` で入れます。

```sh
juiz broker install ros2
# => installed ros2 broker 0.1.0 (juiz_ros2_broker, broker ABI 1) to /home/me/.juiz/brokers/ros2/0.1.0
```

[OpenJUIZ/juiz_ros2_broker](https://github.com/OpenJUIZ/juiz_ros2_broker) の Releases から、その OS・CPU 向けのビルド済みのアーカイブを取ってきます。Rust のツールチェーンも ROS 2 も要りません。入れた後は、設定ファイルに `type_name: ros2` を書くだけで使えます。

## まず動かす

[チュートリアル第 4 章](/ja/tutorial/multi-process/) の talker(1 秒ごとに文字列を Topic `chatter` に publish する)の設定ファイルに、ROS 2 ブローカーを足します。

```yaml title="talker/app/app.conf(足すところ)"
"brokers":
  - "type_name": "ros2"
    "name": "talker:0"
```

talker を起動して、ROS 2 を入れた端末から見ます。

```sh
ros2 node list
# => /juiz_talker
ros2 topic echo /chatter
# => data: Hello, juiz!
#    ---
```

これだけで、talker の Process が publish する **型付きの** Topic が全部、同じ名前の ROS 2 の topic として出ます。文字列の Topic は `std_msgs/msg/String`(値は `data`)なので、ROS 2 の demo の listener(`ros2 run demo_nodes_cpp listener`)でも受け取れます。

- `name` は `<インスタンス名>:<ドメイン ID>` です。ドメイン ID は ROS 2 の `ROS_DOMAIN_ID` と同じもので、省くと 0 です。インスタンス名は英数字・`_`・`-` の 1〜64 字です。
- `name` を省くと、インスタンス名は `juiz_<ホスト名>_<pid>` になります。ほかの juiz から呼ばれる System では `name` を書いてください。
- ブローカーは ROS 2 のノード 1 つ(既定の名前 `juiz_<インスタンス名>`)として見えます。
- 型の無い Topic(戻り値の型を書いていない Process の Topic)は出ません([汎用の型](#汎用の型-juiz_msgsmsgvalue) を使うと出せます)。

発見の範囲は ROS 2 と同じ環境変数で決まります。同じ機械の中だけにするときは、juiz と ROS 2 の両方で `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`(Humble は `ROS_LOCALHOST_ONLY=1`)にしてください。

## Topic を出す・取り込む

ROS 2 とのやりとりは、ブローカーの項目の `ros2:` に書きます。

```yaml title="robot.conf"
brokers:
  - type_name: ros2
    name: robot1:0
    ros2:
      export: typed              # 出す Topic: typed(既定)/ listed / none
      ros_namespace: /           # 出す topic の ROS 名の頭
      topics:
        - juiz: cmd_vel                       # juiz の Topic を…
          direction: to_ros
          ros_name: /turtle1/cmd_vel          # …この名前で出す
        - ros_name: /scan                     # ROS 2 の topic を…
          direction: from_ros
          juiz: scan                          # …juiz の Topic scan にする(省くと ROS 名から / を除いたもの)
          type: sensor_msgs/msg/LaserScan
          qos: { profile: sensor_data }
        - juiz: debug/raw
          direction: none                     # export: typed でも出さない
```

### 出す(juiz → ROS 2)

| `export` | 出す Topic |
|---|---|
| `typed`(既定) | その System の Process が publish する型付きの Topic 全部(`direction: none` を除く) |
| `listed` | `topics` に `to_ros` か `both` で書いたものだけ |
| `none` | 出さない(juiz 同士の通り道としてだけ使う) |

- ROS 名は `ros_name` か、無ければ `ros_namespace` + juiz の Topic の名前です。ROS 2 の名前に使えない字(`-` など)は `_` に直します(`camera-1/image` → `/camera_1/image`。直したときは info のログに出ます)。
- 型は [型の対応](#型の対応) のとおりに決まります。`type` を書くと、その ROS 2 の型で出します(フィールド名で対応させます)。
- 出すのは、**その System の Process が publish した値だけ**です。サブシステムの Process の値を ROS 2 に出したいときは、そのサブシステムの設定ファイルにも ROS 2 ブローカーを書いてください([同じ値を 2 度届けない](#同じ値を-2-度届けない))。

### 取り込む(ROS 2 → juiz)

取り込むのは、`topics` に `from_ros` か `both` で書いた ROS 2 の topic だけです(DDS で見えた topic を勝手に取り込むことはしません)。`ros_name` は必須です。

- 取り込んだ topic は juiz の Topic になり、その型は `juiz idl import-ros2` で取り込んだ型と **同じ指紋** になります。その型を引数に持つ Process を、そのまま `subscribes` でつなげます。型は `juiz type list` や管理画面にも出ます。
- 標準メッセージの多くは juiz_std の型に置き換わります。たとえば `/scan`(`sensor_msgs/msg/LaserScan`)は `juiz_std.sensor.LaserScan` になるので、juiz_std の型を引数にした Process がそのまま受け取れます。届かない距離の `inf` も落とさずに届きます(juiz の値では `"Infinity"`、Python の型付きの引数では `math.inf`)。

```python
import math
from juiz import juiz_process
from juiz_std.sensor import LaserScan

@juiz_process
def nearest(scan: LaserScan) -> float:
    return min((r for r in scan.ranges if math.isfinite(r)), default=0.0)
```

```yaml
processes:
  - type_name: nearest
    name: nearest0
    subscribes:
      scan: scan
```

- `type` を書かないと、書き手のノードに型を聞きます([.msg の無い型を取り込む](#msg-の無い型を取り込む型記述サービス))。
- `direction: both` は、同じ名前の topic を出し、取り込みもします。自分が出した値を受け直すことはありません。

### QoS

既定は ROS 2 の既定(`default`: RELIABLE・VOLATILE・KEEP_LAST 10)です。ブローカー全体の `qos` と、Topic ごとの `topics[].qos`(こちらが先)で変えます。

```yaml
    ros2:
      qos: { profile: default }
      topics:
        - ros_name: /scan
          direction: from_ros
          type: sensor_msgs/msg/LaserScan
          qos: { profile: sensor_data }        # センサの topic は BEST_EFFORT が多い
        - ros_name: /map
          direction: from_ros
          type: nav_msgs/msg/OccupancyGrid
          qos: { durability: transient_local, depth: 1 }   # 後から起動しても最後の地図を受け取る
```

| キー | 値 |
|---|---|
| `profile` | `default` / `sensor_data` / `system_default` など。先に当てて、残りのキーで上書きします |
| `reliability` | `reliable` / `best_effort` |
| `durability` | `volatile` / `transient_local` |
| `history` | `keep_last` / `keep_all` |
| `depth` | KEEP_LAST の数 |

- QoS の合わせ方は DDS の規則のままです(書き手 RELIABLE と読み手 BEST_EFFORT はつながり、逆はつながりません)。つながらないときは warn のログが 1 回出ます。
- `/map` のように後から来た相手にも届けたい topic は `durability: transient_local` にします。ROS 2 の側の書き手も transient_local である必要があります。

## 型の対応

juiz の型と ROS 2 の型は、自動で対応させます。

| juiz の Topic の型 | ROS 2 の型 |
|---|---|
| `boolean`・`int`・`long`・`float`・`double`・`string`・enum | `std_msgs/msg/Bool`・`Int32`・`Int64`・`Float32`・`Float64`・`String`・`String`(値は `data`) |
| juiz_std の型(`juiz_std.geometry.Twist` など、[置き換えの表](/ja/guides/datatype/#標準メッセージは-juiz_std-に置き換わる)) | ROS 2 の標準メッセージ(`geometry_msgs/msg/Twist` など)。両向き |
| 取り込んだ ROS 2 の型(`ros2.<pkg>.msg.<Name>`) | `<pkg>/msg/<Name>` |
| 独自の型(`acme.robot.Status`) | `acme_robot_msgs/msg/Status`([独自型を ROS 2 で使う](#独自型を-ros-2-で使うjuiz--ros-2)) |
| `image` | `sensor_msgs/msg/Image`([画像](#画像)) |
| 型なし・`any`・`map` を含む型 | 出さない(`generic_value: true` なら `juiz_msgs/msg/Value`) |

フィールドの中の型は次のとおりです。

| juiz | ROS 2 |
|---|---|
| `boolean` / `int` / `long` / `float` / `double` / `string` | `bool` / `int32` / `int64` / `float32` / `float64` / `string` |
| `bytes` | `uint8[]` |
| `array<T>` | `T[]`(`@juiz.minItems`・`@juiz.maxItems` で固定長・長さ制限) |
| `T?` | `T[<=1]` |
| レコード | メッセージ(入れ子) |
| enum | `string`(記号は定数になります) |

- 値はフィールド名で対応させます。juiz の値にしか無いフィールドは捨て、ROS 2 の型にしか無いフィールドはゼロの値になります。
- 数の幅が合わない値(`int32` に入らない `long` など)や配列の長さが合わない値は、その標本ごと捨てます(最初の 1 回は warn のログが出ます)。publish はエラーになりません。
- `float`・`double` の NaN・無限大は、juiz では `"NaN"`・`"Infinity"`・`"-Infinity"` です([データ型](/ja/guides/datatype/))。

### .msg の探し先

ROS 2 の型の `.msg`(`.srv`)は、次の順に探します。

1. 設定ファイルの `ros2.msg_paths` のディレクトリ(`<dir>/<パッケージ>/msg/<Name>.msg`)
2. 環境変数 `AMENT_PREFIX_PATH` の `<prefix>/share/<パッケージ>/msg/`(ROS 2 の `setup.bash` を source した環境)
3. ブローカーに同梱した標準メッセージ

同梱しているのは、juiz_std に置き換わる標準メッセージ(`builtin_interfaces`・`std_msgs` の基本型と `Header`・`geometry_msgs` の 8 つ・`sensor_msgs` の `Imu`・`LaserScan`・`Range`)と、`sensor_msgs` の `Image`・`CompressedImage`・`PointCloud2` です。ROS 2 を入れていない機械でもこれらは出せ・取り込めます。それ以外(`nav_msgs/msg/OccupancyGrid`、`example_interfaces/srv/AddTwoInts` など)は、ROS 2 を source した環境で動かすか、`.msg` を `msg_paths` に置いてください。

### 対応表で名前を変える

自動の対応を変えたいときは、対応表の YAML を書いて `ros2.type_maps` に並べます(後のファイルが前のものを上書きします)。

```yaml title="ros2_types.yaml"
format: 1
types:
  # juiz の型と ROS 2 の型を対応させる。フィールド名の付け替えも書ける
  - juiz: robot.geometry.Heading
    ros: acme_msgs/msg/Heading
    fields:
      theta: yaw            # juiz のフィールド名: ROS 2 のフィールド名
  # 既定の juiz_std への置き換えをやめ、ROS 2 の型のまま取り込む
  - ros: geometry_msgs/msg/Twist
    std_map: false
  # 独自型の ROS 2 の名前を変える(既定は acme_robot_msgs/msg/Status)
  - juiz: acme.robot.Status
    ros: acme_msgs/msg/RobotStatus
```

```yaml
    ros2:
      type_maps: [./ros2_types.yaml]    # 設定ファイルからの相対
```

- `fields` は同じ階層のフィールド名の付け替えだけです。入れ子をほどく・単位を変えるといった変換は書けません(次の節のように Process を挟みます)。
- `juiz` と `ros` の両方を書いた ROS 2 の型の `.msg` が見つかれば、その型に対応させます。見つからなければ、juiz の型からその名前で ROS 2 の型を作ります。
- 表が読めないとき・形が合わないときは、ブローカーが起動しません。

### 形の違う型は Process を挟む

形が違う型は、ふつうの Process を間に挟んで変えます。たとえば juiz_std の `Pose2D`(`position.x`・`position.y`・`theta`)を ROS 2 の `geometry_msgs/msg/Pose2D`(`x`・`y`・`theta`)で出すときは、次のようにします。

```text
Topic pose ─> 変換の Process ─> Topic ros/pose ─> ブローカー ─> /pose(geometry_msgs/msg/Pose2D)
```

まず ROS 2 の型を JIDL に取り込み、Python の型にします([ROS 2 の型を取り込む](/ja/guides/datatype/#ros-2-の型を取り込む))。

```sh
source /opt/ros/jazzy/setup.bash
juiz idl import-ros2 -o idl /opt/ros/jazzy/share/geometry_msgs/msg/Pose2D.msg
juiz idl -I idl -g python -o gen idl/ros2/geometry_msgs/msg/Pose2D.jidl
```

変換の Process は、戻り値をその型にします。

```python title="pose_to_ros.py"
from juiz import juiz_process
from juiz_std.geometry import Pose2D
from ros2.geometry_msgs.msg import Pose2D as RosPose2D

@juiz_process
def pose_to_ros(pose: Pose2D) -> RosPose2D:
    return RosPose2D(x=pose.position.x, y=pose.position.y, theta=pose.theta)
```

```yaml
processes:
  - type_name: pose_to_ros
    name: pose_to_ros0
    subscribes:
      pose: pose
    publishes:
      - ros/pose
brokers:
  - type_name: ros2
    name: robot1:0
    ros2:
      export: listed
      topics:
        - juiz: ros/pose
          direction: to_ros
          ros_name: /pose
```

取り込んだ型(名前空間 `ros2.*`)の Topic は、もとの ROS 2 の型(`geometry_msgs/msg/Pose2D`)で出ます。逆向き(ROS 2 → juiz)も同じで、取り込んだ型を引数にした Process で juiz の型に変えます。

### 汎用の型 juiz_msgs/msg/Value

ROS 2 の型にできない Topic(型なし、`map`・`any` を含む型)も、`generic_value: true` にすると汎用の型 `juiz_msgs/msg/Value` で出せます。中身は juiz の値の MessagePack です。

```yaml
    ros2:
      generic_value: true
      topics:
        - juiz: status                       # 型付きの Topic も汎用の型で出すとき
          direction: to_ros
          type: juiz_msgs/msg/Value
```

```text
# juiz_msgs/msg/Value
string type_name      # juiz の型の名前(型なしは空)
string fingerprint    # juiz の型の指紋 sha256:…(型なしは空)
string encoding       # "msgpack"(ブローカーが出すのはこれ)か "json"
uint8[] data
```

ROS 2 の側では、juiz_ros2_broker のリポジトリの [ros2/juiz_msgs](https://github.com/OpenJUIZ/juiz_ros2_broker/tree/main/ros2/juiz_msgs) を colcon のワークスペースに入れてビルドし、付属の読み取りライブラリで中身を開きます(どちらも依存なし)。

```python
import juiz_value
v = juiz_value.decode(msg)          # dict / list / str / int / float / bool / None
schema = juiz_value.get_schema(node, msg.type_name, msg.fingerprint)   # 型の schema。答えが無ければ None
```

```cpp
#include "juiz_msgs/value.hpp"      // C++17、ヘッダだけ
juiz_value::Value v = juiz_value::decode(msg);
double x = v["position"]["x"].as_double();
```

- 型の schema は、ブローカーが出すサービス `/juiz/get_schema`(`juiz_msgs/srv/GetSchema`)で引けます。そのブローカーが知っている型にだけ答えるので、呼ぶときは待ち時間を決めてください(`schema_service: false` で止められます)。
- `type: juiz_msgs/msg/Value` で取り込むこともできます。取り込んだ Topic は型なしになります。
- 型付きで使いたいときは、次の節の独自型にするほうが便利です。

## 独自型を ROS 2 で使う(juiz → ROS 2)

juiz の独自型(`acme.robot.Status` など)の Topic は、そのまま `acme_robot_msgs/msg/Status` として出ます。ROS 2 の側で rclcpp・rclpy の型付きのコードで読み書きするには、`juiz idl export-ros2` でその型を ROS 2 のメッセージのパッケージに書き出し、colcon でビルドします。

```sh
juiz idl export-ros2 idl/robot.jidl -o ~/ros2_ws/src                      # .jidl から
juiz idl export-ros2 acme_robot-0.1.0.juizapp -o ~/ros2_ws/src            # .juizapp の types/ から
juiz -s http://robot1:8000 idl export-ros2 --from-system -o ~/ros2_ws/src # 動いている juiz から
cd ~/ros2_ws && colcon build && source install/setup.bash
ros2 topic echo /status acme_robot_msgs/msg/Status
```

- パッケージごとに `package.xml`・`CMakeLists.txt`・`msg/<Name>.msg` を書きます。ブローカーも同じ文から型を作るので、ビルドした型の型ハッシュ(RIHS01)はブローカーが出すものと同じになります。
- 型の名前は、名前空間の `.` を `_` にして `_msgs` を付けたものがパッケージ、型の名前がメッセージです(`acme.robot.Status` → `acme_robot_msgs/msg/Status`)。ROS 2 の名前の規則に合わない名前は自動で直さず、その Topic は出ません(warn のログが出ます)。対応表で名前を書いてください。
- ROS 2 の標準メッセージに置き換わる juiz_std の型と、取り込んだ ROS 2 の型は書き出さず、`package.xml` の依存にします。
- 対応表を使っているときは、同じ対応を `--map <juiz>=<pkg>/msg/<Name>`(ROS 2 の側にある型を使う)・`--rename <juiz>=<pkg>/msg/<Name>`(名前だけ変える)・`--no-std-map` で書きます。そろえないと型が合いません。
- `-t acme.robot.Status` で型を選べます。`package.xml` の版などは `--pkg-version`・`--maintainer`・`--license` です。

:::caution[juiz の型を変えたら書き出し直す]
juiz では互換な変更(既定値つきのフィールドを足すなど)でも、ROS 2 では別の型になります(型ハッシュが変わります)。juiz の型を変えたら、`juiz idl export-ros2` からやり直して ROS 2 の側をビルドし直してください。
:::

:::tip[配る・売るコンポーネントは型を付けて]
ほかの人に渡すコンポーネントは、Process の引数・戻り値に [JIDL](/ja/guides/datatype/) の型を付けておくことを勧めます。型付きなら ROS 2 の型付きの topic として出せ、使う人は `juiz idl export-ros2 <アプリ>.juizapp` だけで ROS 2 の側のパッケージを作れます。型の無い Topic は ROS 2 には出ず、汎用の型で出しても ROS 2 の側では中身を開いて読む必要があります。
:::

## ROS 2 の独自型を使う(ROS 2 → juiz)

ROS 2 のノードが独自の型(`acme_msgs/msg/Foo` など)で書く topic も取り込めます。

### .msg から取り込む

`.msg` が手元にあれば、`msg_paths` に置く(か、そのパッケージをビルドした ROS 2 の環境を source する)だけです。

```yaml
    ros2:
      msg_paths: [./msg]                 # ./msg/acme_msgs/msg/Foo.msg
      topics:
        - ros_name: /foo
          direction: from_ros
          type: acme_msgs/msg/Foo
```

juiz の Topic `foo` の型は `ros2.acme_msgs.msg.Foo` になります。この型を引数に持つ Process を書くには、同じ `.msg` を `juiz idl import-ros2` で JIDL にして、各言語の型を作ります。

```sh
juiz idl import-ros2 -o idl msg/acme_msgs/msg/Foo.msg
juiz idl -I idl -g python,rust -o gen idl/ros2/acme_msgs/msg/Foo.jidl
```

### .msg の無い型を取り込む(型記述サービス)

`.msg` が無くても、ROS 2 Jazzy 以降の rclcpp・rclpy のノードは、自分の topic の型を型記述サービス(`<ノード>/get_type_description`、REP-2016)で答えます。`type` を省く(か、`.msg` が見つからない)と、ブローカーは書き手のノードに型を聞き、型ハッシュが合うことを確かめてから取り込みます。

```yaml
      topics:
        - ros_name: /foo
          direction: from_ros            # type を書かない
```

- 書き手が見えて型が取れるまで、その Topic は juiz に現れません。取れたところで Topic ができ、型が `juiz type list` に載り、先に `subscribes` に書いていた Process にも値が届き始めます。ROS 2 のノードが juiz より後に起動してもかまいません。
- 取った型は、動いている juiz から .jidl に書き出せます。それを使って Process の型を作ります。

```sh
juiz -s http://robot1:8000 idl import-ros2 --from-system -o idl                       # 取り込んだ ROS 2 の型を全部
juiz -s http://robot1:8000 idl import-ros2 --from-system -t acme_msgs/msg/Foo -o idl
```

- 型記述サービスは `.msg` のコメントと定数を返さないことがあります。そのときは、取り込んだ型に説明と定数が入りません。
- ブローカーのノードも型記述サービスを出し、出している・取り込んでいる topic の型を答えます(`type_description_service: false` で止められます)。ROS 2 の道具や、ほかの juiz が `.msg` なしで juiz の型を読めます。

### Humble の注意

ROS 2 Humble のノードには型記述サービスが無く、書き手は型ハッシュも載せません。Humble の topic を取り込むときは、`type` を書き、その `.msg` を `msg_paths` に置くか、ROS 2 の環境を source してください(標準メッセージなら、ブローカーに同梱したもので足ります)。出すほうは Humble でも変わりません。

## 画像

型 `image` の Topic(画像を返す Process が publish する Topic)は `sensor_msgs/msg/Image` で出ます。`type: sensor_msgs/msg/Image` の取り込みは型 `image` の Topic になり、`image` を引数にした Process にそのまま届きます。画素は値に開かず、生バイトのまま運びます。

```yaml
      topics:
        - juiz: camera/image
          direction: to_ros
          frame_id: camera_optical       # header.frame_id(既定は空)
          qos: { profile: sensor_data }
        - ros_name: /camera/image_raw
          juiz: image_in
          direction: from_ros
          type: sensor_msgs/msg/Image
```

- `bgr8`・`bgra8` などの BGR の画像は RGB に並べ替えて届きます。juiz の画像に無い形式(`32FC1` の深度画像、Bayer、YUV)の標本は捨てます。`16UC1`(mm の深度)は `l16` で届きます。
- 取り込むと `header` は無くなります。`header` も要るとき、juiz に無い形式を受けたいときは、対応表に `- ros: sensor_msgs/msg/Image` と `std_map: false` を書くと、レコード `ros2.sensor_msgs.msg.Image`(`data` は `bytes`)で取り込みます。
- `CompressedImage`・`PointCloud2` はレコード(`data` は `bytes`)で運びます。JPEG を開く・点群を組み立てるのは Process で行います。
- 同じ機械の中での往復の時間は、720p の画像で ROS 2 のノード同士とほぼ同じ、4K で 1.5 倍ほどです。PointCloud2 は値で運ぶので 3〜4 倍かかります。

## ROS 2 の service と Process

`services` に書いた ROS 2 の service は juiz の Process になり、juiz の Process は ROS 2 の service として出せます。

```yaml
    ros2:
      export_services: listed            # 出す Process: listed(既定)/ typed / none
      services:
        - ros_name: /add_two_ints        # ROS 2 の service を…
          direction: from_ros
          type: example_interfaces/srv/AddTwoInts   # 取り込むときは必須
          juiz: add_two_ints             # …この名前の Process にする(省くと ROS 名から / を除いたもの)
          timeout_ms: 2000
        - juiz: math/add                 # juiz の Process を…
          direction: to_ros
          ros_name: /juiz/add            # …この名前の service にする
          type: example_interfaces/srv/AddTwoInts   # 省くと Process の型から作る
```

取り込んだ service は、ふつうの Process と同じように呼べます。引数は Request のフィールド、戻り値は Response のレコードです。

```sh
ros2 run demo_nodes_cpp add_two_ints_server     # ROS 2 の側
juiz process call "http://127.0.0.1:8000/process/add_two_ints::ros2.example_interfaces.srv.AddTwoInts" '{"a": 2, "b": 3}'
# => {"sum": 5}
```

- 相手の service が見えない・応答が来ないときは、呼び出しのエラーになります(`connect_timeout_ms` まで相手を待ち、`timeout_ms` まで応答を待ちます)。
- 出す Process は既定で `services` に `to_ros` で書いたものだけです(service は呼ぶと Process が動くため)。`export_services: typed` にすると、引数と戻り値が全部型付きの Process を全部出します。
- `type` を省いて出すと、Process の型の名前からサービスの型を作ります(`add` → `juiz_srvs/srv/Add`、`acme.robot.move_to` → `acme_robot_msgs/srv/MoveTo`。Request は引数、Response は `result` 1 つ)。ROS 2 の側で呼ぶには `juiz idl export-ros2 --services` で `.srv` も書き出し、colcon でビルドしてください。
- Process の呼び出しが失敗したときは応答を返しません(ROS 2 の service に失敗を返す形が無いため)。呼んだ側は待ち時間切れになります。
- action・parameter は扱いません。

## 同じ値を 2 度届けない

juiz の Topic は、サブシステム・主系の間を juiz の仕組みで届きます。そこへ ROS 2 の topic でも届くと、同じ値が 2 度届いてしまいます。ROS 2 ブローカーは次の 2 つでこれを防ぎます。

1. **ROS 2 に書くのは、値を作った System だけです。** ほかの System から転送されてきた値と、ROS 2 から取り込んだ値は書きません。サブシステムの Process の値を出したいときは、そのサブシステムにも ROS 2 ブローカーを書きます。
2. **juiz が書いた ROS 2 の topic は、既定で取り込みません。** juiz の木でつながっていない別の juiz の Topic を ROS 2 経由で受けたいときは、`from_juiz: true` にします。

ほかの juiz が出した ROS 2 の service は取り込めますが、同じ網の juiz の Process は、次の juiz 同士の通り道で直接呼ぶほうが速く、型もそのままです。

## juiz 同士の通り道

ROS 2 ブローカーは、Zenoh ブローカーと同じく juiz 同士の要求も運びます。ROS 2 の道具からは見えません(`ros2 topic list` に出ません)。

```sh
juiz -s ros2://robot1:0 process list
```

```yaml
subsystems:
  - type_name: ros2
    name: robot1:0          # ros2://robot1:0 の juiz をサブシステムにする
```

- 同じドメインに juiz がいくつあっても、インスタンス名ごとに分かれるので混ざりません。同じドメインに同じインスタンス名の juiz が 2 つあると、警告が出ます。
- 相手が見えるまで `connect_timeout_ms`(既定 5000)待ち、応答を `timeout_ms`(既定 10000)まで待ちます。
- ROS 2 とつなぐためだけに使うなら、juiz 同士はほかのブローカー(同じ機械なら IPC、別の機械なら Zenoh)を併せて使ってもかまいません。

## 設定の項目

`brokers` の項目に書けるものです。`ros2:` の中は、サーバー(`brokers`)の項目でだけ読みます。

| 項目 | 既定 | 意味 |
|---|---|---|
| `name` | `juiz_<ホスト名>_<pid>:0` | `<インスタンス名>:<ドメイン ID>` |
| `timeout_ms` | `10000` | juiz 同士の要求と、取り込んだ service の応答を待つ時間 |
| `connect_timeout_ms` | `5000` | 相手が見えるまで待つ時間 |
| `ros2.export` | `typed` | 出す Topic(`typed` / `listed` / `none`) |
| `ros2.ros_namespace` | `/` | 出す topic・service の ROS 名の頭と、ノードのネームスペース |
| `ros2.node_name` | `juiz_<インスタンス名>` | ROS 2 のノード名 |
| `ros2.topics` | なし | Topic ごとの設定(`juiz`・`ros_name`・`direction`・`type`・`qos`・`frame_id`) |
| `ros2.qos` | `{profile: default}` | 全体の QoS |
| `ros2.msg_paths` | なし | `.msg`・`.srv` を探すディレクトリ(設定ファイルからの相対) |
| `ros2.type_maps` | なし | 対応表のファイル(設定ファイルからの相対) |
| `ros2.generic_value` | `false` | 型の無い Topic を `juiz_msgs/msg/Value` で出す |
| `ros2.schema_service` | `true` | `/juiz/get_schema` を出す |
| `ros2.type_description_service` | `true` | ノードの `~/get_type_description` を出す |
| `ros2.from_juiz` | `false` | ほかの juiz が書いた ROS 2 の topic も取り込む |
| `ros2.export_services` | `listed` | 出す Process(`listed` / `typed` / `none`) |
| `ros2.services` | なし | service ごとの設定(`juiz`・`ros_name`・`direction`・`type`・`timeout_ms`) |

- 1 つの System に ROS 2 ブローカーは 1 つです。2 つのドメインに出したいときは System を分けます。
- `topics`・`services` に同じ名前を 2 度書いたときは、ブローカーが起動しません。知らないキーは warn のログに出して無視します。

## 注意すること

- **暗号化もアクセス制御もしません**(DDS Security は使いません)。信頼できるネットワークの中で使ってください。
- 出した service は `ros2 service list` に出ますが、`ros2 node info` のノードの service には並びません。
- `/tf` と [Transformations](/ja/guides/transformations/) のつなぎ、ROS 2 側を rmw_zenoh にした網との接続は、まだありません。

## サンプル

[OpenJUIZ/juiz_ros2_broker の examples/](https://github.com/OpenJUIZ/juiz_ros2_broker/tree/main/examples) に、pip の `juiz-cli` と Python の Process だけで動くサンプルがあります。

- **talker_listener**: juiz の talker と ROS 2 の demo の listener、ROS 2 の demo の talker と juiz の listener
- **turtlesim**: [teleop_twist](https://github.com/OpenJUIZ/teleop_twist) の画面(キーボード・ゲームパッド)で ROS 2 の turtlesim の亀を動かす。`Twist2D` を Python の Process で `Twist` に変えてから出す
- **custom_types**: juiz の独自型を `juiz idl export-ros2` で作ったパッケージで rclpy から読む、ROS 2 の独自型を `juiz idl import-ros2` で作った型で juiz の Process から読む

どれも CI で ROS 2 Jazzy と動かして確かめています。

## 詳しい仕様

細かな決まりは、juiz のリポジトリの [docs/spec/ros2-broker.md](https://github.com/OpenJUIZ/juiz/blob/main/docs/spec/ros2-broker.md) にあります。ブローカーのビルドと ROS 2 との確かめ方は [OpenJUIZ/juiz_ros2_broker](https://github.com/OpenJUIZ/juiz_ros2_broker) の README を見てください。
