---
title: Conditional dataflow
description: How to run a downstream Process only in the cycles where a condition holds (apply connections, "no value" from a T? return, run_on updated, connection case), with an example that corrects the robot's position every meter it travels and one that routes results by their kind.
sidebar:
  order: 6.5
---

You can make a downstream Process run only in the cycles where a condition holds, while keeping every Process idempotent.
For example: integrate the distance the robot has traveled, and every 1 m correct its position with satellite positioning or a camera.

:::note[Available from juiz 0.6.0]
Apply connections, "no value" and `run_on: updated` are available from juiz 0.6.0, and connection `case` from juiz 0.7.0. Make every System you connect that version or later ([Connecting to older juiz](#connecting-to-older-juiz)).
:::

There is no API for calling another Process from inside a Process. A Process says *what should happen* through its return value, and juiz (the connections) runs the downstream Processes. Four mechanisms work together:

| Mechanism | What it does |
| --- | --- |
| [Apply connection](#apply-connections) | Puts the upstream output into a downstream argument, without running the downstream Process |
| ["No value" (null from a `T?` return)](#no-value-null-from-a-t-return) | When a Process that declares a `T?` return value returns null, nothing is sent downstream |
| [`run_on: updated`](#run_on-updated) | Runs the body in an EC cycle only when a new value has arrived |
| [Connection `case`](#connection-case) | Routes the result of a Process that returns a record union to different destinations by its kind (branch) (from 0.7.0) |

To choose the next child by the kind of result within a single call, use a Composite [match](/guides/composition/#match-choose-a-child-by-the-kind-of-result) (from 0.8.0).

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

## Connection `case`

:::note[Available from juiz 0.7.0]
Record unions and connection `case` are available from juiz 0.7.0.
:::

"No value" is a choice between two: output or no output. When a result has two or more kinds, such as "relocalize", "stop and wait" and "do nothing", make the return value a **record union** ([Data types](/guides/datatype/#record-unions)) and add a `case` to the connections.

```text
record Relocalize { examples.geometry.Pose2D hint; }
record Hold { string reason = ""; }
union Action { null, Relocalize, Hold };   // null means "do nothing" (no value)

patrol0 -> Action?
  --push, case: examples.navigation.Relocalize--> relocalize0, argument hint  (runs only for Relocalize)
  --push, case: examples.navigation.Hold      --> hold0, argument hold        (runs only for Hold)
```

The Process only returns *which kind of result* it has; the connections decide what runs. Several connections with different `case`s from one output work as pattern matching.

### Example: route results by their kind

`navigation_action.conf` in the example repositories ([Rust](https://github.com/OpenJUIZ/juiz_examples_rust), [Python](https://github.com/OpenJUIZ/juiz_examples_python)) is a patrolling robot that returns "what to do next" at 10 Hz. It returns `Relocalize` every 1 m it travels, `Hold` in cycles where a simulated obstacle is in front of it, and null otherwise.

```yaml
connections:
  - connection_type: Push
    source: { name: patrol0, type_name: patrol_step, container_name: robot0 }
    destination: { name: relocalize0, type_name: relocalize_action }
    arg_name: hint
    case: examples.navigation.Relocalize
  - connection_type: Push
    source: { name: patrol0, type_name: patrol_step, container_name: robot0 }
    destination: { name: hold0, type_name: hold_action }
    arg_name: hold
    case: examples.navigation.Hold
```

In Rust, `union Action` in JIDL becomes `enum Action { Relocalize(Relocalize), Hold(Hold) }`. Because it contains null, the return type is `Option<Action>`.

```rust
fn patrol_step(container: &mut ContainerImpl<Patrol>, twist: Twist2D, dt: f64, interval: f64)
    -> JuizResult<Option<Action>> {
    // …
    if blocked {
        return Ok(Some(Action::Hold(Hold { reason: "obstacle ahead".to_owned() })));
    }
    if container.distance < interval {
        return Ok(None);                       // do nothing: sent to neither connection
    }
    Ok(Some(Action::Relocalize(Relocalize { hint: container.pose.clone() })))
}

// The argument behind a case is not the union but the unwrapped record
fn relocalize_action(hint: Relocalize) -> JuizResult<String> { /* … */ }
fn hold_action(hold: Hold) -> JuizResult<String> { /* … */ }
```

In Python, `Action = Relocalize | Hold` is generated. Annotate the return value as `Action | None` and return `Relocalize(...)`, `Hold(...)` or `None`.

```text
patrol: relocalize at (0.98, 0.19)
relocalize_action: hint (0.98, 0.19)
patrol: blocked at step 30
hold_action: obstacle ahead (step 30)
```

### When a branch matches

| Upstream result | On that connection |
| --- | --- |
| The branch named by `case` | The unwrapped content (the record) flows |
| Another branch | No value for that connection |
| null (do nothing), short circuit | No value (as before) |

- No value is handled as in [No value](#no-value-null-from-a-t-return): push sends nothing and does not run the downstream Process, apply sends nothing, and pull short-circuits the downstream Process. If the receiving argument is `U?`, null is delivered.
- Matching is decided per connection. The upstream result itself does not become no value, and still reaches connections with other `case`s.
- Branches are compared by full name (`examples.navigation.Hold`). You cannot write the name without its namespace, or an alias.
- A connection without `case` works as before: it sends the union value wrapped (`{"examples.navigation.Hold": {"reason": "…"}}`). It reaches an argument typed as a record union, `any` or untyped; it cannot connect to a record argument.

### How to write it

| Where | How |
| --- | --- |
| Configuration file | `case: examples.navigation.Hold` in an entry of `connections` |
| CLI | `juiz connection create … --case examples.navigation.Hold` |
| Admin UI | In the connection menu, when the upstream returns a record union, choose which results to send (all, or a branch name). The line is labeled `case: Hold` |

- Creating the connection fails (`ConnectionCaseError`) if the upstream return value is untyped, is not a record union, or has no branch named by `case`.
- The type check uses the record of the `case` branch and the receiving argument.
- You cannot create two connections between the same upstream, downstream and argument that differ only in `case` (`case` is not part of the connection identifier).
- Topic publish/subscribe does not take `case`. Connections on the outside of a Composite do.
- The same branching can also be written inside one Composite ([Composite match](/guides/composition/#match-choose-a-child-by-the-kind-of-result), from 0.8.0). Connection `case` can route each branch to a different Process or System, while a match picks the branch and calls the child within one call.

## Connecting to older juiz

When a System that uses apply, no value or `run_on` connects to another System through a broker, make both **juiz 0.6.0 or later**.

| Combination | Behavior |
| --- | --- |
| Sender 0.6.0 or later, receiver older | Apply works (it calls the receiver's `p_apply`). But an apply loop across Systems can deadlock |
| Sender older | The older sender does not know apply and sends nothing |

Make every System connected to a System that uses `case` **juiz 0.7.0 or later** too. Branches are selected by the sender (push, apply) and by the receiver of a pull, so there is no new broker API. But juiz older than 0.7.0 does not know `case`, ignores it and sends every result (if the receiver takes a record, the wrapped value arrives and causes a type error).

Older versions cannot be fixed, so nothing more is done for them.

## Detailed specification

The details (locking, memo and updated, behavior across brokers) are in [docs/spec/conditional-dataflow.md](https://github.com/OpenJUIZ/juiz/blob/main/docs/spec/conditional-dataflow.md) in the juiz repository.
