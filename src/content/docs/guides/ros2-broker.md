---
title: ROS 2 broker
description: How to install (juiz broker install ros2) and configure the ROS 2 broker, which publishes juiz Topics as ROS 2 topics and brings ROS 2 topics and services into juiz as Topics and Processes, how types are mapped, and how to use your own types.
sidebar:
  order: 9.7
---

The ROS 2 broker connects an existing juiz app to ROS 2 by adding one broker to the configuration file. Its type name (the ID prefix) is `ros2`. You do not change the app's code.

- juiz Topics become ROS 2 topics (you can see them with `ros2 topic echo`).
- ROS 2 topics listed in the configuration file become juiz Topics.
- ROS 2 services can be called as juiz Processes, and juiz Processes can be offered as ROS 2 services.
- juiz instances can also call each other over DDS (used like the Zenoh broker; invisible to ROS 2 tools).

DDS is provided by [rustorb-dds](https://github.com/rustorb/rustorb-dds), written in pure Rust. **You do not need ROS 2 installed on the juiz side.** The ROS 2 side keeps its default rmw (Fast DDS or Cyclone DDS).

:::caution[From juiz 0.6.0]
The ROS 2 broker (juiz_ros2_broker 0.1.0) is available from juiz 0.6.0. You can install it with `juiz broker install ros2` on juiz 0.5.0, but only Topics work there; images, exporting your own types (`juiz idl export-ros2`), the type description service, and services do not.

When a Python Process returns a basic type such as `-> str` or `-> int`, its Topic gets a type from juiz 0.6.1. On 0.6.0 that Topic is untyped and is not published to ROS 2 (this includes the Python talker in "A first try" below). Use `pip install "juiz-cli>=0.6.1"`.
:::

## Supported ROS 2 distributions

| Distribution | Status |
|---|---|
| Jazzy | Tested. CI checks both directions against both Fast DDS (the default) and Cyclone DDS |
| Kilted and later | Expected to work as long as they keep Jazzy's formats |
| Humble | Works (not tested in CI). Importing needs the `.msg` files ([Humble notes](#humble-notes)) |

There is no separate build per distribution; the same broker works with all of them. The juiz side runs on Linux, macOS, and Windows (interoperation with ROS 2 is tested on Linux).

## Installing

The ROS 2 broker is not built into `juiz`. Install it as a [broker plugin](/guides/broker-plugin/) with `juiz broker install`.

```sh
juiz broker install ros2
# => installed ros2 broker 0.1.0 (juiz_ros2_broker, broker ABI 1) to /home/me/.juiz/brokers/ros2/0.1.0
```

This downloads a prebuilt archive for your OS and CPU from the Releases of [OpenJUIZ/juiz_ros2_broker](https://github.com/OpenJUIZ/juiz_ros2_broker). You need neither a Rust toolchain nor ROS 2. Once installed, just write `type_name: ros2` in the configuration file.

## A first try

Add the ROS 2 broker to the configuration file of the talker from [tutorial chapter 4](/tutorial/multi-process/) (it publishes a string to the Topic `chatter` every second).

```yaml title="talker/app/app.conf (the part to add)"
"brokers":
  - "type_name": "ros2"
    "name": "talker:0"
```

Start the talker and look from a terminal with ROS 2.

```sh
ros2 node list
# => /juiz_talker
ros2 topic echo /chatter
# => data: Hello, juiz!
#    ---
```

That is all it takes: every **typed** Topic that the talker's Processes publish appears as a ROS 2 topic with the same name. A string Topic is a `std_msgs/msg/String` (the value goes in `data`), so the ROS 2 demo listener (`ros2 run demo_nodes_cpp listener`) receives it too.

- `name` is `<instance>:<domain id>`. The domain id is the same as ROS 2's `ROS_DOMAIN_ID` and defaults to 0. The instance name is 1–64 letters, digits, `_`, or `-`.
- Without `name`, the instance name is `juiz_<host name>_<pid>`. Write `name` for Systems that other juiz instances call.
- The broker shows up as one ROS 2 node (default name `juiz_<instance>`).
- Untyped Topics (Topics of Processes that do not declare a return type) are not published (they can be with the [generic type](#the-generic-type-juiz_msgsmsgvalue)).

Discovery follows the same environment variables as ROS 2. To stay on one machine, set `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST` (`ROS_LOCALHOST_ONLY=1` on Humble) on both the juiz and the ROS 2 side.

## Publishing and importing Topics

Everything about ROS 2 goes under `ros2:` in the broker entry.

```yaml title="robot.conf"
brokers:
  - type_name: ros2
    name: robot1:0
    ros2:
      export: typed              # Topics to publish: typed (default) / listed / none
      ros_namespace: /           # prefix of the ROS names of published topics
      topics:
        - juiz: cmd_vel                       # publish this juiz Topic…
          direction: to_ros
          ros_name: /turtle1/cmd_vel          # …under this name
        - ros_name: /scan                     # import this ROS 2 topic…
          direction: from_ros
          juiz: scan                          # …as the juiz Topic scan (default: the ROS name without the leading /)
          type: sensor_msgs/msg/LaserScan
          qos: { profile: sensor_data }
        - juiz: debug/raw
          direction: none                     # not published even with export: typed
```

### Publishing (juiz → ROS 2)

| `export` | Topics published |
|---|---|
| `typed` (default) | Every typed Topic that a Process of this System publishes (except `direction: none`) |
| `listed` | Only those listed in `topics` with `to_ros` or `both` |
| `none` | None (the broker is only used between juiz instances) |

- The ROS name is `ros_name`, or else `ros_namespace` + the juiz Topic name. Characters that ROS 2 names do not allow (such as `-`) become `_` (`camera-1/image` → `/camera_1/image`, logged at info level).
- The type is chosen as in [Type mapping](#type-mapping). With `type`, the Topic is published as that ROS 2 type (fields are matched by name).
- Only **values published by Processes of this System** are written. To publish values of a subsystem's Processes, add a ROS 2 broker to that subsystem's configuration file too ([No double delivery](#no-double-delivery)).

### Importing (ROS 2 → juiz)

Only ROS 2 topics listed in `topics` with `from_ros` or `both` are imported (topics seen through DDS discovery are never imported on their own). `ros_name` is required.

- An imported topic becomes a juiz Topic whose type has **the same fingerprint** as the type `juiz idl import-ros2` produces. A Process that takes that type can be connected directly with `subscribes`. The type also appears in `juiz type list` and the Web UI.
- Many standard messages map to juiz_std types. For example, `/scan` (`sensor_msgs/msg/LaserScan`) becomes `juiz_std.sensor.LaserScan`, so a Process that takes the juiz_std type receives it as is. Out-of-range `inf` readings arrive intact (`"Infinity"` in juiz values, `math.inf` in typed Python arguments).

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

- Without `type`, the broker asks the writer's node for the type ([Importing types without a .msg](#importing-types-without-a-msg-type-description-service)).
- `direction: both` publishes and imports a topic with the same name. The broker never receives its own values back.

### QoS

The default is ROS 2's default (`default`: RELIABLE, VOLATILE, KEEP_LAST 10). Change it with `qos` for the whole broker and `topics[].qos` per Topic (which wins).

```yaml
    ros2:
      qos: { profile: default }
      topics:
        - ros_name: /scan
          direction: from_ros
          type: sensor_msgs/msg/LaserScan
          qos: { profile: sensor_data }        # sensor topics are often BEST_EFFORT
        - ros_name: /map
          direction: from_ros
          type: nav_msgs/msg/OccupancyGrid
          qos: { durability: transient_local, depth: 1 }   # get the last map even when started later
```

| Key | Values |
|---|---|
| `profile` | `default` / `sensor_data` / `system_default`, etc. Applied first, then overridden by the other keys |
| `reliability` | `reliable` / `best_effort` |
| `durability` | `volatile` / `transient_local` |
| `history` | `keep_last` / `keep_all` |
| `depth` | the KEEP_LAST depth |

- QoS matching follows the DDS rules (a RELIABLE writer matches a BEST_EFFORT reader, not the other way round). When they do not match, a warning is logged once.
- For topics like `/map` that late joiners must receive, use `durability: transient_local`. The ROS 2 writer must be transient_local as well.

## Type mapping

juiz types and ROS 2 types are mapped automatically.

| Type of the juiz Topic | ROS 2 type |
|---|---|
| `boolean`, `int`, `long`, `float`, `double`, `string`, enum | `std_msgs/msg/Bool`, `Int32`, `Int64`, `Float32`, `Float64`, `String`, `String` (value in `data`) |
| juiz_std types (`juiz_std.geometry.Twist`, etc., see [the mapping table](/guides/datatype/#standard-messages-are-replaced-with-juiz_std)) | ROS 2 standard messages (`geometry_msgs/msg/Twist`, etc.), both ways |
| Imported ROS 2 types (`ros2.<pkg>.msg.<Name>`) | `<pkg>/msg/<Name>` |
| Your own types (`acme.robot.Status`) | `acme_robot_msgs/msg/Status` ([Using your types in ROS 2](#using-your-types-in-ros-2-juiz--ros-2)) |
| `image` | `sensor_msgs/msg/Image` ([Images](#images)) |
| Untyped, `any`, types containing `map` | Not published (`juiz_msgs/msg/Value` with `generic_value: true`) |

Field types map like this.

| juiz | ROS 2 |
|---|---|
| `boolean` / `int` / `long` / `float` / `double` / `string` | `bool` / `int32` / `int64` / `float32` / `float64` / `string` |
| `bytes` | `uint8[]` |
| `array<T>` | `T[]` (fixed or bounded with `@juiz.minItems` and `@juiz.maxItems`) |
| `T?` | `T[<=1]` |
| record | message (nested) |
| enum | `string` (symbols become constants) |

- Values are matched by field name. Fields only in the juiz value are dropped; fields only in the ROS 2 type get zero values.
- A value whose number does not fit (a `long` that does not fit in `int32`, etc.) or whose array length does not match drops the whole sample (with a warning the first time). Publishing does not fail.
- NaN and infinity in `float` and `double` are `"NaN"`, `"Infinity"`, and `"-Infinity"` in juiz ([Data types](/guides/datatype/)).

### Where .msg files are found

`.msg` (and `.srv`) files of ROS 2 types are searched in this order:

1. The directories in `ros2.msg_paths` in the configuration file (`<dir>/<package>/msg/<Name>.msg`)
2. `<prefix>/share/<package>/msg/` for each prefix in `AMENT_PREFIX_PATH` (an environment where ROS 2's `setup.bash` was sourced)
3. The standard messages bundled with the broker

The bundled ones are the standard messages that map to juiz_std (`builtin_interfaces`, the basic `std_msgs` types and `Header`, eight `geometry_msgs`, and `sensor_msgs` `Imu`, `LaserScan`, `Range`), plus `sensor_msgs` `Image`, `CompressedImage`, and `PointCloud2`. These work on machines without ROS 2. For anything else (`nav_msgs/msg/OccupancyGrid`, `example_interfaces/srv/AddTwoInts`, etc.), run in a sourced ROS 2 environment or put the `.msg` files in `msg_paths`.

### Renaming with a mapping table

To change the automatic mapping, write a mapping table in YAML and list it in `ros2.type_maps` (later files override earlier ones).

```yaml title="ros2_types.yaml"
format: 1
types:
  # Map a juiz type to a ROS 2 type, optionally renaming fields
  - juiz: robot.geometry.Heading
    ros: acme_msgs/msg/Heading
    fields:
      theta: yaw            # juiz field name: ROS 2 field name
  # Stop the default juiz_std mapping and import the ROS 2 type as is
  - ros: geometry_msgs/msg/Twist
    std_map: false
  # Rename your own type in ROS 2 (default: acme_robot_msgs/msg/Status)
  - juiz: acme.robot.Status
    ros: acme_msgs/msg/RobotStatus
```

```yaml
    ros2:
      type_maps: [./ros2_types.yaml]    # relative to the configuration file
```

- `fields` only renames fields at the same level. It cannot flatten nesting or convert units (put a Process in between, as in the next section).
- When both `juiz` and `ros` are given and the ROS 2 type's `.msg` is found, the juiz type is mapped to it. Otherwise a ROS 2 type with that name is built from the juiz type.
- If a table cannot be read or has the wrong shape, the broker does not start.

### Put a Process in between for different shapes

Convert types of different shapes with an ordinary Process in between. For example, to publish juiz_std's `Pose2D` (`position.x`, `position.y`, `theta`) as ROS 2's `geometry_msgs/msg/Pose2D` (`x`, `y`, `theta`):

```text
Topic pose ─> converting Process ─> Topic ros/pose ─> broker ─> /pose (geometry_msgs/msg/Pose2D)
```

First import the ROS 2 type into JIDL and generate the Python type ([Importing ROS 2 types](/guides/datatype/#importing-ros-2-types)).

```sh
source /opt/ros/jazzy/setup.bash
juiz idl import-ros2 -o idl /opt/ros/jazzy/share/geometry_msgs/msg/Pose2D.msg
juiz idl -I idl -g python -o gen idl/ros2/geometry_msgs/msg/Pose2D.jidl
```

The converting Process returns that type.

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

A Topic of an imported type (namespace `ros2.*`) is published as the original ROS 2 type (`geometry_msgs/msg/Pose2D`). The other direction (ROS 2 → juiz) works the same way: a Process taking the imported type converts it to your juiz type.

### The generic type juiz_msgs/msg/Value

Topics that cannot become a ROS 2 type (untyped, or types containing `map` or `any`) can still be published as the generic type `juiz_msgs/msg/Value` with `generic_value: true`. It carries the juiz value as MessagePack.

```yaml
    ros2:
      generic_value: true
      topics:
        - juiz: status                       # publish a typed Topic as the generic type too
          direction: to_ros
          type: juiz_msgs/msg/Value
```

```text
# juiz_msgs/msg/Value
string type_name      # juiz type name (empty if untyped)
string fingerprint    # juiz type fingerprint sha256:… (empty if untyped)
string encoding       # "msgpack" (what the broker writes) or "json"
uint8[] data
```

On the ROS 2 side, put [ros2/juiz_msgs](https://github.com/OpenJUIZ/juiz_ros2_broker/tree/main/ros2/juiz_msgs) from the juiz_ros2_broker repository in your colcon workspace, build it, and open the contents with the bundled readers (no dependencies).

```python
import juiz_value
v = juiz_value.decode(msg)          # dict / list / str / int / float / bool / None
schema = juiz_value.get_schema(node, msg.type_name, msg.fingerprint)   # the type's schema, or None
```

```cpp
#include "juiz_msgs/value.hpp"      // C++17, header only
juiz_value::Value v = juiz_value::decode(msg);
double x = v["position"]["x"].as_double();
```

- The schema of a type can be looked up with the service `/juiz/get_schema` (`juiz_msgs/srv/GetSchema`) that the broker offers. A broker answers only for types it knows, so use a timeout when calling it (turn it off with `schema_service: false`).
- You can also import with `type: juiz_msgs/msg/Value`. The imported Topic is untyped.
- If you want typed access, making it your own type (next section) is more convenient.

## Using your types in ROS 2 (juiz → ROS 2)

A Topic of your own juiz type (such as `acme.robot.Status`) is published as `acme_robot_msgs/msg/Status` as is. To read and write it from typed rclcpp or rclpy code, export the type into a ROS 2 message package with `juiz idl export-ros2` and build it with colcon.

```sh
juiz idl export-ros2 idl/robot.jidl -o ~/ros2_ws/src                      # from .jidl
juiz idl export-ros2 acme_robot-0.1.0.juizapp -o ~/ros2_ws/src            # from types/ in a .juizapp
juiz -s http://robot1:8000 idl export-ros2 --from-system -o ~/ros2_ws/src # from a running juiz
cd ~/ros2_ws && colcon build && source install/setup.bash
ros2 topic echo /status acme_robot_msgs/msg/Status
```

- Each package gets `package.xml`, `CMakeLists.txt`, and `msg/<Name>.msg`. The broker builds its types from the same text, so the type hash (RIHS01) of the built type equals the one the broker publishes.
- The package name is the namespace with `.` replaced by `_` plus `_msgs`, and the message name is the type name (`acme.robot.Status` → `acme_robot_msgs/msg/Status`). Names that break ROS 2's naming rules are not fixed automatically; such Topics are not published (with a warning). Give the name in a mapping table.
- juiz_std types that map to ROS 2 standard messages and imported ROS 2 types are not written; they become dependencies in `package.xml`.
- If you use a mapping table, give the same mapping with `--map <juiz>=<pkg>/msg/<Name>` (use a type that exists in ROS 2), `--rename <juiz>=<pkg>/msg/<Name>` (only rename), and `--no-std-map`. Otherwise the types will not match.
- Pick types with `-t acme.robot.Status`. Set the package version and so on with `--pkg-version`, `--maintainer`, and `--license`.

:::caution[Export again when you change a juiz type]
A change that is compatible in juiz (such as adding a field with a default) still makes a different type in ROS 2 (the type hash changes). When you change a juiz type, run `juiz idl export-ros2` again and rebuild the ROS 2 side.
:::

:::tip[Give types to components you distribute or sell]
For components you hand to others, we recommend giving the Process arguments and return values [JIDL](/guides/datatype/) types. Typed Topics are published as typed ROS 2 topics, and users can make the ROS 2 package with just `juiz idl export-ros2 <app>.juizapp`. Untyped Topics do not reach ROS 2, and with the generic type the ROS 2 side has to decode the contents.
:::

## Using ROS 2 types of your own (ROS 2 → juiz)

Topics that ROS 2 nodes write with their own types (such as `acme_msgs/msg/Foo`) can be imported too.

### Importing from .msg

If you have the `.msg`, put it in `msg_paths` (or source the ROS 2 environment where that package is built).

```yaml
    ros2:
      msg_paths: [./msg]                 # ./msg/acme_msgs/msg/Foo.msg
      topics:
        - ros_name: /foo
          direction: from_ros
          type: acme_msgs/msg/Foo
```

The juiz Topic `foo` has the type `ros2.acme_msgs.msg.Foo`. To write a Process that takes this type, turn the same `.msg` into JIDL with `juiz idl import-ros2` and generate the language types.

```sh
juiz idl import-ros2 -o idl msg/acme_msgs/msg/Foo.msg
juiz idl -I idl -g python,rust -o gen idl/ros2/acme_msgs/msg/Foo.jidl
```

### Importing types without a .msg (type description service)

Even without the `.msg`, rclcpp and rclpy nodes on ROS 2 Jazzy and later answer the types of their topics through the type description service (`<node>/get_type_description`, REP-2016). If you leave out `type` (or the `.msg` is not found), the broker asks the writer's node for the type, checks that the type hash matches, and then imports it.

```yaml
      topics:
        - ros_name: /foo
          direction: from_ros            # no type
```

- The Topic does not appear in juiz until the writer is seen and the type is obtained. Then the Topic is created, the type is listed in `juiz type list`, and Processes already listed in `subscribes` start receiving values. The ROS 2 node may start after juiz.
- You can write the obtained types to .jidl from the running juiz and generate Process types from them.

```sh
juiz -s http://robot1:8000 idl import-ros2 --from-system -o idl                       # all imported ROS 2 types
juiz -s http://robot1:8000 idl import-ros2 --from-system -t acme_msgs/msg/Foo -o idl
```

- The type description service may not return the comments and constants of the `.msg`. In that case the imported type has no descriptions or constants.
- The broker's node offers a type description service as well and answers the types of the topics it publishes and imports (turn it off with `type_description_service: false`). ROS 2 tools and other juiz instances can read juiz types without `.msg` files.

### Humble notes

ROS 2 Humble nodes have no type description service, and their writers do not announce type hashes. To import Humble topics, write `type` and put the `.msg` in `msg_paths` or source the ROS 2 environment (the bundled files are enough for standard messages). Publishing works the same on Humble.

## Images

Topics of type `image` (Topics published by Processes that return images) are published as `sensor_msgs/msg/Image`. Importing `type: sensor_msgs/msg/Image` makes a Topic of type `image` that reaches Processes taking `image` directly. Pixels are carried as raw bytes, not decoded into values.

```yaml
      topics:
        - juiz: camera/image
          direction: to_ros
          frame_id: camera_optical       # header.frame_id (default empty)
          qos: { profile: sensor_data }
        - ros_name: /camera/image_raw
          juiz: image_in
          direction: from_ros
          type: sensor_msgs/msg/Image
```

- BGR images such as `bgr8` and `bgra8` arrive reordered to RGB. Samples in formats juiz images do not have (`32FC1` depth, Bayer, YUV) are dropped. `16UC1` (depth in mm) arrives as `l16`.
- Importing drops the `header`. If you need it, or need formats juiz does not have, add `- ros: sensor_msgs/msg/Image` with `std_map: false` to a mapping table to import as the record `ros2.sensor_msgs.msg.Image` (`data` is `bytes`).
- `CompressedImage` and `PointCloud2` are carried as records (`data` is `bytes`). Decode JPEGs and assemble point clouds in a Process.
- Round trips on one machine take about as long as between ROS 2 nodes for 720p images and about 1.5 times as long for 4K. PointCloud2 is carried as values and takes 3–4 times as long.

## ROS 2 services and Processes

ROS 2 services listed in `services` become juiz Processes, and juiz Processes can be offered as ROS 2 services.

```yaml
    ros2:
      export_services: listed            # Processes to offer: listed (default) / typed / none
      services:
        - ros_name: /add_two_ints        # this ROS 2 service…
          direction: from_ros
          type: example_interfaces/srv/AddTwoInts   # required when importing
          juiz: add_two_ints             # …becomes a Process with this name (default: the ROS name without the leading /)
          timeout_ms: 2000
        - juiz: math/add                 # this juiz Process…
          direction: to_ros
          ros_name: /juiz/add            # …becomes a service with this name
          type: example_interfaces/srv/AddTwoInts   # if omitted, built from the Process type
```

An imported service is called like any Process. The arguments are the Request fields and the return value is the Response record.

```sh
ros2 run demo_nodes_cpp add_two_ints_server     # on the ROS 2 side
juiz process call "http://127.0.0.1:8000/process/add_two_ints::ros2.example_interfaces.srv.AddTwoInts" '{"a": 2, "b": 3}'
# => {"sum": 5}
```

- If the service is not seen or no response comes, the call fails (the broker waits up to `connect_timeout_ms` for the server and up to `timeout_ms` for the response).
- By default only Processes listed in `services` with `to_ros` are offered (calling a service runs a Process). With `export_services: typed`, every Process whose arguments and return value are all typed is offered.
- Without `type`, the service type is built from the Process type name (`add` → `juiz_srvs/srv/Add`, `acme.robot.move_to` → `acme_robot_msgs/srv/MoveTo`; the Request is the arguments and the Response is a single `result`). To call it from ROS 2, also export the `.srv` with `juiz idl export-ros2 --services` and build it with colcon.
- When the Process call fails, no response is sent (ROS 2 services have no way to return a failure). The caller times out.
- Actions and parameters are not supported.

## No double delivery

juiz Topics travel between subsystems and the master system through juiz itself. If they also arrived through ROS 2 topics, the same value would be delivered twice. The ROS 2 broker prevents this in two ways.

1. **Only the System that produced a value writes it to ROS 2.** Values forwarded from other Systems and values imported from ROS 2 are not written. To publish values of a subsystem's Processes, add a ROS 2 broker to that subsystem as well.
2. **ROS 2 topics written by juiz are not imported by default.** To receive Topics of another juiz that is not connected in your juiz tree through ROS 2, set `from_juiz: true`.

You can import ROS 2 services offered by another juiz, but Processes of a juiz on the same network are faster to call directly through the juiz-to-juiz path below, and keep their types.

## Between juiz instances

Like the Zenoh broker, the ROS 2 broker also carries requests between juiz instances. These are invisible to ROS 2 tools (they do not appear in `ros2 topic list`).

```sh
juiz -s ros2://robot1:0 process list
```

```yaml
subsystems:
  - type_name: ros2
    name: robot1:0          # make the juiz at ros2://robot1:0 a subsystem
```

- Requests are separated by instance name, so several juiz instances in one domain do not mix. If two juiz instances with the same instance name are in one domain, a warning is logged.
- The client waits up to `connect_timeout_ms` (default 5000) for the peer to be seen, and up to `timeout_ms` (default 10000) for the response.
- If you only need the broker for ROS 2, you can still connect juiz instances with other brokers (IPC on one machine, Zenoh across machines).

## Configuration

Keys of a `brokers` entry. `ros2:` is only read in server (`brokers`) entries.

| Key | Default | Meaning |
|---|---|---|
| `name` | `juiz_<host name>_<pid>:0` | `<instance>:<domain id>` |
| `timeout_ms` | `10000` | How long to wait for responses between juiz instances and from imported services |
| `connect_timeout_ms` | `5000` | How long to wait for the peer to be seen |
| `ros2.export` | `typed` | Topics to publish (`typed` / `listed` / `none`) |
| `ros2.ros_namespace` | `/` | Prefix of ROS names of published topics and services, and the node namespace |
| `ros2.node_name` | `juiz_<instance>` | ROS 2 node name |
| `ros2.topics` | none | Per-Topic settings (`juiz`, `ros_name`, `direction`, `type`, `qos`, `frame_id`) |
| `ros2.qos` | `{profile: default}` | QoS for all Topics |
| `ros2.msg_paths` | none | Directories to search for `.msg` and `.srv` (relative to the configuration file) |
| `ros2.type_maps` | none | Mapping table files (relative to the configuration file) |
| `ros2.generic_value` | `false` | Publish untyped Topics as `juiz_msgs/msg/Value` |
| `ros2.schema_service` | `true` | Offer `/juiz/get_schema` |
| `ros2.type_description_service` | `true` | Offer the node's `~/get_type_description` |
| `ros2.from_juiz` | `false` | Also import ROS 2 topics written by other juiz instances |
| `ros2.export_services` | `listed` | Processes to offer (`listed` / `typed` / `none`) |
| `ros2.services` | none | Per-service settings (`juiz`, `ros_name`, `direction`, `type`, `timeout_ms`) |

- A System has at most one ROS 2 broker. To publish to two domains, use two Systems.
- If `topics` or `services` lists the same name twice, the broker does not start. Unknown keys are logged as warnings and ignored.

## Things to note

- **There is no encryption or access control** (DDS Security is not used). Use it inside a trusted network.
- Offered services appear in `ros2 service list` but not among the node's services in `ros2 node info`.
- Linking `/tf` with [Transformations](/guides/transformations/), and networks where ROS 2 uses rmw_zenoh, are not supported yet.

## Examples

[examples/ in OpenJUIZ/juiz_ros2_broker](https://github.com/OpenJUIZ/juiz_ros2_broker/tree/main/examples) has examples that run with only the pip `juiz-cli` and Python Processes.

- **talker_listener**: a juiz talker with the ROS 2 demo listener, and the ROS 2 demo talker with a juiz listener
- **turtlesim**: drive the ROS 2 turtlesim turtle from the [teleop_twist](https://github.com/OpenJUIZ/teleop_twist) page (keyboard or gamepad). A Python Process turns `Twist2D` into `Twist` before it is published
- **custom_types**: read a juiz type of your own from rclpy with the package made by `juiz idl export-ros2`, and read a ROS 2 type of your own from a juiz Process with the type made by `juiz idl import-ros2`

CI runs all of them against ROS 2 Jazzy.

## Detailed specification

The detailed rules are in [docs/spec/ros2-broker.md](https://github.com/OpenJUIZ/juiz/blob/main/docs/spec/ros2-broker.md) in the juiz repository. For building the broker and testing it against ROS 2, see the README of [OpenJUIZ/juiz_ros2_broker](https://github.com/OpenJUIZ/juiz_ros2_broker).
