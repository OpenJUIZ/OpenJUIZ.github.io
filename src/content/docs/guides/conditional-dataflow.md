---
title: Conditional dataflow
description: How to run a downstream Process only in the cycles where a condition holds (apply connections, "no value" from a T? return, run_on updated), with an example that corrects the robot's position every meter it travels.
sidebar:
  order: 6.5
---

You can make a downstream Process run only in the cycles where a condition holds, while keeping every Process idempotent.
For example: integrate the distance the robot has traveled, and every 1 m correct its position with satellite positioning or a camera.

:::note[Available from juiz 0.6.0]
Apply connections, "no value" and `run_on: updated` are available from juiz 0.6.0. Make every System you connect 0.6.0 or later ([Connecting to older juiz](#connecting-to-older-juiz)).
:::

There is no API for calling another Process from inside a Process. A Process says *what should happen* through its return value, and juiz (the connections) runs the downstream Processes. Three mechanisms work together:

| Mechanism | What it does |
| --- | --- |
| [Apply connection](#apply-connections) | Puts the upstream output into a downstream argument, without running the downstream Process |
| ["No value" (null from a `T?` return)](#no-value-null-from-a-t-return) | When a Process that declares a `T?` return value returns null, nothing is sent downstream |
| [`run_on: updated`](#run_on-updated) | Runs the body in an EC cycle only when a new value has arrived |

If you use none of them, your existing configuration files and Processes behave exactly as before.

## Example: correct the position every meter

`relocalization.conf` in the sample repositories ([Rust](https://github.com/OpenJUIZ/juiz_examples_rust), [Python](https://github.com/OpenJUIZ/juiz_examples_python)) has this shape:

```text
integrate0 (odometry ContainerProcess, 10 Hz) -> Pose2D?
    returns the current estimate (hint) only in the cycle where it has traveled 1 m; no value otherwise
  --apply--> argument hint of relocalize0
relocalize0 (2 Hz, run_on: updated) -> Pose2D
    runs only in the cycles where a hint has arrived, and returns the true position (stands in for GNSS or a camera)
  --apply--> argument correction of integrate0 (corrects the estimate in the next cycle)
```

```yaml
containers:
  - type_name: odometry
    name: odometry0
    processes:
      - type_name: odometry_integrate
        name: integrate0
processes:
  - type_name: relocalize
    name: relocalize0
    run_on: updated            # runs only in the cycles where a hint has arrived
connections:
  - connection_type: Apply
    source: { name: integrate0, type_name: odometry_integrate, container_name: odometry0 }
    destination: { name: relocalize0, type_name: relocalize }
    arg_name: hint
  - connection_type: Apply
    source: { name: relocalize0, type_name: relocalize }
    destination: { name: integrate0, type_name: odometry_integrate, container_name: odometry0 }
    arg_name: correction
ecs:
  - { name: odom_ec, type_name: TimerEC, rate: 10.0, auto_start: true,
      bind: [ { name: integrate0, type_name: odometry_integrate, container_name: odometry0 } ] }
  - { name: reloc_ec, type_name: TimerEC, rate: 2.0, auto_start: true,
      bind: [ { name: relocalize0, type_name: relocalize } ] }
```

- When a connection's end is a ContainerProcess, also write `container_name` (the Container's name), as in an EC's `bind`.
- The example uses `TimerEC` because it needs two ECs with different rates. From 0.6.0, `TimerEC` is built into juiz, so you do not need to list it in `ec_factories` under `plugins`.

The Rust `odometry_integrate` returns `Option<Pose2D>`, and returns `None` in the cycles before it reaches 1 m.

```rust
#[juiz_component_container_process(container_type = "odometry" /* … */)]
fn odometry_integrate(
    container: &mut ContainerImpl<Odometry>,
    twist: Twist2D,
    dt: f64,
    interval: f64,
    correction: Option<Pose2D>,   // correction from relocalize; null until one arrives
) -> JuizResult<Option<Pose2D>> {
    // … integrate the estimate …
    if container.distance < interval {
        return Ok(None);          // no value: nothing is sent to relocalize0
    }
    container.distance = 0.0;
    Ok(Some(container.pose.clone()))
}
```

When you run it, you get output like this every meter:

```text
odometry: hint (0.96, 0.23)
relocalize: hint (0.96, 0.23) -> (1.02, 0.21)
odometry: corrected (1.01, 0.26) -> (1.02, 0.21)
```

- integrate0 returns no value in most cycles, and then nothing is sent to relocalize0.
- Only in the cycle that reaches 1 m does the hint go into relocalize0's argument. The EC of integrate0 does not wait for relocalize0's heavy work.
- Out of its 2 Hz cycles, relocalize0 runs only in those where a hint has arrived. Its result goes into integrate0's `correction`, and integrate0 corrects its estimate in the next cycle.
- A value put in by apply stays in the argument until the next value arrives. The sample remembers the last correction it used so that it does not apply the same correction twice.
- integrate0 and relocalize0 form an apply loop, but it does not deadlock (apply takes only a read lock on the destination).

## Apply connections

A `connection_type: Apply` connection, when the upstream Process runs (in its EC cycle, or when a push runs it), just puts the output into the downstream argument. **It does not run the downstream Process.** The downstream Process uses that value when it runs in its own EC cycle or when it is pulled. It is the connection version of [`p_apply`](/guides/config/#initial-argument-values-p_apply) in the configuration file.

| Connection | When the upstream Process runs |
| --- | --- |
| push | Puts the value into the downstream argument and runs the downstream Process right away (in the upstream EC) |
| pull | Nothing. The downstream Process fetches the value from upstream when it runs |
| apply | Only puts the value into the downstream argument. The downstream Process does not run |

- There is one slot per argument. If the upstream applies twice before the downstream runs, only the later value remains (it is not a queue).
- Apply is not sent when the upstream is pulled (`invoke`) or called (for example `juiz process call`). Like push, it is sent only after an execution.
- If the same argument has both apply and pull, the pulled value overwrites. Do not mix them.

You create it like push and pull:

| Where | How |
| --- | --- |
| Configuration file | `connection_type: Apply` (or `apply`) in an entry of `connections` |
| CLI | `juiz connection create … --type apply` |
| Web UI | Choose 「拘束」 (apply) as the kind in the connection menu. It is drawn as a dotted line labeled 「拘束」 |

From 0.6.0, an unknown connection type (such as a typo in `connection_type`) is an error when the connection is created. Before, a connection that sends nothing was created silently.

## No value (null from a `T?` return)

When a Process that declares its return value as `T?` (null or `T`) returns null, juiz treats it as "no output this time" (no value).

| Connection | When the upstream returns no value |
| --- | --- |
| push | Nothing is sent. The downstream Process does not run |
| apply | Nothing is sent. The downstream argument keeps its previous value |
| pull | The downstream Process does not call its body and returns no value itself (short circuit). This propagates further by the same rules |

- If the receiving argument is `U?` (it declares that it accepts null), no value arrives as the value null. Push sends null and runs, apply puts null, and pull calls the body with null.
- Null from a Process whose return value is `void`, or whose return type is not declared, still flows as an ordinary value (so that configurations triggered by void Processes keep working).
- Returning no value does not clear the previous output (memo). The Web UI draws the output line as a faint dashed line labeled "no value" and shows in the Process properties that the last execution had no value (the shown value is the previous one). `juiz process profile` shows `last_output_none: true`.
- Calls such as `juiz process call` return null as it is.
- An upstream that returns `T?` can be connected to a downstream argument of type `U` (not optional) if `T` and `U` match, because no value is never sent. Topic publish/subscribe and the inside of a Composite still treat them as not matching.

Declare and return it in each language as follows:

| Language | Return type | Return no value |
| --- | --- | --- |
| Rust | `JuizResult<Option<T>>` | `Ok(None)` |
| Python | `-> T \| None` (`Optional[T]`) | `None` |
| C++ | `.returns<std::optional<T>>()` and a function returning `std::optional<T>` | `std::nullopt` |
| Haskell | Make the function's result `Maybe T` | `Nothing` |
| Zig | Make the function's return type `?T` | `null` |

- `T` is a typed type (such as a type generated by juiz-idl; see [Data types](/guides/datatype/)). Rust and Python also accept basic types such as `int`.
- In C++, `std::nullopt` means no value only when you write `.returns<std::optional<T>>()`. Otherwise `std::nullopt` is an error, as before.
- In Python, `T` is a type generated by juiz-idl, or `int`, `float`, `bool` or `str`. A return value without an annotation stays untyped.

## `run_on: updated`

When you write `run_on: updated` on a Process, it runs its body only in the EC cycles where **it has a new input**.

```yaml
processes:
  - type_name: relocalize
    name: relocalize0
    run_on: updated
```

- A Process has a new input when a value has been put in by apply or `p_apply` and not used yet, or when an upstream connected by pull has been updated.
- In a cycle with no new input it does nothing: it does not call the body and does not send anything downstream (it does not resend the previous output).
- A Process that has never received a value does not run with its default values.
- When it is run by a push, pulled, or called with `juiz process call`, it runs as before, regardless of `run_on`.
- The default is `run_on: always` (runs every cycle, as before). Values other than `always` and `updated` are an error at startup.
- The Web UI shows in the properties that it runs only when there is a new input.

`run_on` is written on the Process, not on the EC's bind, because one EC can run several Processes and "only meaningful when a value has arrived" is a property of the Process.

## Connecting to older juiz

When a System that uses apply, no value or `run_on` connects to another System through a broker, make both **juiz 0.6.0 or later**.

| Combination | Behavior |
| --- | --- |
| Sender 0.6.0 or later, receiver older | Apply works (it calls the receiver's `p_apply`). But an apply loop across Systems can deadlock |
| Sender older | The older sender does not know apply and sends nothing |

Older versions cannot be fixed, so nothing more is done for them.

## Detailed specification

The details (locking, memo and updated, behavior across brokers) are in [docs/spec/conditional-dataflow.md](https://github.com/OpenJUIZ/juiz/blob/main/docs/spec/conditional-dataflow.md) in the juiz repository.
