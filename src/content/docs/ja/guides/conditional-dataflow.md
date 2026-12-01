---
title: 条件付きデータフロー
description: 条件が成り立った周期だけ下流の Process を動かす仕組み(apply 接続・戻り値 T? の値なし・run_on updated・接続の case)と、走った距離ごとに自己位置を直す例、結果の種類で流し先を分ける例を説明します。
sidebar:
  order: 6.5
---

「条件が成り立った周期だけ、下流の Process を動かす」ことを、Process を冪等に保ったまま書けます。
たとえば、走った距離を積算して、1 m 走るたびに衛星測位やカメラで自己位置を直す、という構成です。

:::note[juiz 0.6.0 から使えます]
apply 接続・値なし・`run_on: updated` は juiz 0.6.0 から、接続の `case` は juiz 0.7.0 から使えます。つなぐ System はすべてその版以降にしてください([古い juiz とつなぐとき](#古い-juiz-とつなぐとき))。
:::

Process の中から別の Process を呼ぶ口は作りません。Process は「何をすべきか」を戻り値で表し、下流を動かすのは juiz の側(接続)です。使う仕組みは 4 つです。

| 仕組み | 内容 |
| --- | --- |
| [apply 接続](#apply-接続) | 上流の出力を下流の引数に入れるだけで、下流は実行しない |
| [値なし(戻り値 `T?` の null)](#値なし戻り値-t-の-null) | 戻り値を `T?` と宣言した Process が null を返すと、下流へ送らない |
| [`run_on: updated`](#run_on-updated) | 新しい値が届いた周期だけ、EC の周期で本体を動かす |
| [接続の `case`](#接続の-case) | 戻り値がレコードの union の Process から、結果の種類(枝)ごとに流し先を分ける(0.7.0 から) |

1 回の call の中で、結果の種類ごとに次に呼ぶ子を選びたいときは、Composite の [match](/ja/guides/composition/#match-結果の種類ごとに子を選ぶ)(0.8.0 から)を使います。

どれも使わなければ、今までの設定ファイルと Process はそのまま同じに動きます。

## 例: 走った距離ごとに自己位置を直す

サンプルリポジトリの `relocalization.conf`([Rust](https://github.com/OpenJUIZ/juiz_examples_rust)・[Python](https://github.com/OpenJUIZ/juiz_examples_python))は、次の形をしています。

```text
integrate0 (オドメトリの ContainerProcess、10 Hz) -> Pose2D?
    1 m 走った周期だけ、今の推定位置 (hint) を返す。ほかの周期は値なし
  --apply--> relocalize0 の引数 hint
relocalize0 (2 Hz、run_on: updated) -> Pose2D
    hint が届いた周期だけ動き、本当の位置を返す (衛星測位やカメラの代わり)
  --apply--> integrate0 の引数 correction (次の周期で推定位置を直す)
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
    run_on: updated            # hint が届いた周期だけ動く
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

- ContainerProcess を接続の両端に書くときは、ecs の `bind` と同じく `container_name`(Container の名前)も書きます。
- 周期の違う EC を 2 つ使うので、`TimerEC` を使います。`TimerEC` は 0.6.0 から juiz に組み込まれていて、`plugins` の `ec_factories` に書かなくても使えます。

Rust の `odometry_integrate` は、戻り値を `Option<Pose2D>` にして、1 m に届かない周期は `None` を返します。

```rust
#[juiz_component_container_process(container_type = "odometry" /* … */)]
fn odometry_integrate(
    container: &mut ContainerImpl<Odometry>,
    twist: Twist2D,
    dt: f64,
    interval: f64,
    correction: Option<Pose2D>,   // relocalize からの補正。届くまでは null
) -> JuizResult<Option<Pose2D>> {
    // … 推定位置を積算する …
    if container.distance < interval {
        return Ok(None);          // 値なし: relocalize0 には何も送られない
    }
    container.distance = 0.0;
    Ok(Some(container.pose.clone()))
}
```

動かすと、1 m ごとに次のような出力が出ます。

```text
odometry: hint (0.96, 0.23)
relocalize: hint (0.96, 0.23) -> (1.02, 0.21)
odometry: corrected (1.01, 0.26) -> (1.02, 0.21)
```

- integrate0 はほとんどの周期で値なしを返し、そのとき relocalize0 には何も送られません。
- 1 m に届いた周期だけ、hint が relocalize0 の引数に入ります。integrate0 の EC は relocalize0 の重い処理を待ちません。
- relocalize0 は 2 Hz の周期のうち、hint が届いた周期だけ動きます。結果は integrate0 の `correction` に入り、integrate0 は次の周期で推定位置を直します。
- apply で入れた値は、次の値が来るまで引数に残ります。サンプルは前に使った補正を覚えておき、同じ補正を 2 度使わないようにしています。
- integrate0 と relocalize0 は apply の輪になりますが、止まりません(apply は送り先を読み出しロックで扱います)。

## apply 接続

`connection_type: Apply` の接続は、上流が実行されたとき(EC の周期でも、push で動かされたときでも)、その出力を下流の引数に入れるだけです。**下流は実行しません。** 下流は自分の EC の周期か、pull されたときに、入った値を使って動きます。設定ファイルの [`p_apply`](/ja/guides/config/#引数の初期値-p_apply) を接続にしたものです。

| 接続 | 上流が実行されたとき |
| --- | --- |
| push | 下流の引数に入れて、すぐ下流を実行する(上流の EC で) |
| pull | 何もしない。下流が実行されるときに上流から値を取りに行く |
| apply | 下流の引数に入れるだけ。下流は実行しない |

- 値を入れる場所は 1 つです。下流が動く前に上流が 2 回 apply したら、後の値だけが残ります(キューにはしません)。
- 上流が pull された(`invoke`)ときと、`juiz process call` のような呼び出しでは apply しません。push と同じく、実行の後だけ送ります。
- 同じ引数に apply と pull を混ぜると、pull の値が上書きします。混ぜないでください。

作り方は push・pull と同じです。

| 場所 | 書き方 |
| --- | --- |
| 設定ファイル | `connections` の 1 件に `connection_type: Apply`(`apply` でもよい) |
| CLI | `juiz connection create … --type apply` |
| 管理画面 | 接続のメニューで種類に「拘束」を選ぶ。図では点線で表示され、ラベルは「拘束」 |

知らない接続の種類(`connection_type` の書き間違いなど)は、0.6.0 から接続を作るときのエラーになります。前は何も送らない接続が黙って作られていました。

## 値なし(戻り値 `T?` の null)

戻り値を `T?`(null か `T`)と宣言した Process が null を返すと、juiz はそれを「今回は出力がない」(値なし)として扱います。

| 接続 | 上流が値なしのとき |
| --- | --- |
| push | 送らない。下流を実行しない |
| apply | 送らない。下流の引数は前の値のまま |
| pull | 下流は本体を呼ばず、自分の結果も値なしにする(短絡)。短絡はその先にも同じ規則で伝わる |

- 受け取る引数が `U?`(null を受け取ると宣言した引数)なら、値なしは「null という値」として届きます。push は null を送って実行し、apply は null を入れ、pull は null を渡して本体を呼びます。
- 戻り値 `void` の Process と、戻り値の型を宣言していない Process の null は、今までどおり普通の値として流れます(void の Process を引き金にした構成を壊さないため)。
- 値なしを返したとき、前の出力(memo)は消えません。管理画面は出力の線を薄い破線にして「値なし」と添え、Process のプロパティに「前回の実行は値なし(表示は前の値)」と出します。`juiz process profile` には `last_output_none: true` が出ます。
- `juiz process call` などの呼び出しは、null をそのまま返します。
- 戻り値が `T?` の上流は、引数が `U`(省略できない)の下流にもつなげます(`T` と `U` が合えば)。値なしの周期は送られないためです。Topic の publish・subscribe と Composite の中は、今までどおり合いません。

各言語では、次のように宣言して返します。

| 言語 | 戻り値の宣言 | 値なしを返す |
| --- | --- | --- |
| Rust | `JuizResult<Option<T>>` | `Ok(None)` |
| Python | `-> T \| None`(`Optional[T]`) | `None` |
| C++ | `.returns<std::optional<T>>()` と、関数の戻り値 `std::optional<T>` | `std::nullopt` |
| Haskell | 関数の結果を `Maybe T` にする | `Nothing` |
| Zig | 関数の戻り値を `?T` にする | `null` |

- `T` は型付きの型(juiz-idl が作った型など。[データ型](/ja/guides/datatype/))です。Rust・Python は `int` などの基本型も使えます。
- C++ は、`.returns<std::optional<T>>()` と書いたときだけ `std::nullopt` が値なしになります。書かないときの `std::nullopt` は、今までどおりエラーです。
- Python の `T` は juiz-idl が作った型か、`int`・`float`・`bool`・`str` です。注釈の無い戻り値は型なしのままです。

## `run_on: updated`

Process に `run_on: updated` と書くと、EC の周期のうち、**新しい入力がある**周期だけ本体を動かします。

```yaml
processes:
  - type_name: relocalize
    name: relocalize0
    run_on: updated
```

- 新しい入力があるのは、apply や `p_apply` で値が入り、まだ使っていないとき、または pull でつないだ上流が更新されたときです。
- 新しい入力がない周期は、何もしません。本体を呼ばず、下流へも送りません(前の出力を送り直しません)。
- 一度も値が届いていない Process は、既定値で動かしません。
- push で動かされたとき、pull されたとき、`juiz process call` で呼ばれたときは、`run_on` に関係なく今までどおり動きます。
- 既定は `run_on: always`(今までどおり毎周期動く)です。`always`・`updated` 以外の値は、起動時のエラーになります。
- 管理画面のプロパティには「実行するとき: 新しい入力があるときだけ」と出ます。

`run_on` は EC の bind ではなく Process に書きます。1 つの EC に複数の Process が載るうえ、「値が来たときだけ意味がある」のは Process の性質だからです。

## 接続の `case`

:::note[juiz 0.7.0 から使えます]
レコードの union と接続の `case` は juiz 0.7.0 から使えます。
:::

値なしは「出すか出さないか」の 2 択です。「自己位置を直す」「止まって待つ」「何もしない」のように、結果を 2 つ以上の種類に分けたいときは、戻り値を**レコードの union**([データ型](/ja/guides/datatype/#レコードの-union))にして、接続に `case` を付けます。

```text
record Relocalize { examples.geometry.Pose2D hint; }
record Hold { string reason = ""; }
union Action { null, Relocalize, Hold };   // null は「何もしない」(値なし)

patrol0 -> Action?
  --push, case: examples.navigation.Relocalize--> relocalize0 の引数 hint  (Relocalize のときだけ動く)
  --push, case: examples.navigation.Hold      --> hold0 の引数 hold        (Hold のときだけ動く)
```

Process は**どの種類の結果か**を値で返すだけで、どこを動かすかは接続が決めます。1 つの出口から `case` の違う接続を並べると、パターンマッチになります。

### 例: 結果の種類で流し先を分ける

サンプルリポジトリの `navigation_action.conf`([Rust](https://github.com/OpenJUIZ/juiz_examples_rust)・[Python](https://github.com/OpenJUIZ/juiz_examples_python))は、巡回するロボットが 10 Hz で「次にすること」を返す例です。1 m 走るごとに `Relocalize`、模擬的な障害物が前にいる周期は `Hold`、ほかの周期は null を返します。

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

Rust では、JIDL の `union Action` から `enum Action { Relocalize(Relocalize), Hold(Hold) }` が作られます。null を含むので、戻り値は `Option<Action>` です。

```rust
fn patrol_step(container: &mut ContainerImpl<Patrol>, twist: Twist2D, dt: f64, interval: f64)
    -> JuizResult<Option<Action>> {
    // …
    if blocked {
        return Ok(Some(Action::Hold(Hold { reason: "obstacle ahead".to_owned() })));
    }
    if container.distance < interval {
        return Ok(None);                       // 何もしない: どちらの接続にも送られない
    }
    Ok(Some(Action::Relocalize(Relocalize { hint: container.pose.clone() })))
}

// case の先の引数は union ではなく、包みを外した中身のレコード
fn relocalize_action(hint: Relocalize) -> JuizResult<String> { /* … */ }
fn hold_action(hold: Hold) -> JuizResult<String> { /* … */ }
```

Python では `Action = Relocalize | Hold` が作られ、戻り値を `Action | None` と注釈して `Relocalize(...)`・`Hold(...)`・`None` を返します。

```text
patrol: relocalize at (0.98, 0.19)
relocalize_action: hint (0.98, 0.19)
patrol: blocked at step 30
hold_action: obstacle ahead (step 30)
```

### 枝が合うかどうか

| 上流の結果 | その接続での扱い |
| --- | --- |
| `case` と同じ枝 | 包みを外した中身(レコード)を流す |
| ほかの枝 | その接続にとって値なし |
| null(何もしない)、短絡 | 値なし(今までどおり) |

- 値なしの扱いは[値なし](#値なし戻り値-t-の-null)と同じです。push は送らず下流を実行しない、apply は送らない、pull は下流を短絡します。受け手の引数が `U?` なら null が届きます。
- 合わないかどうかは接続ごとの判定です。上流の結果そのものは値なしにならず、ほかの `case` の接続には届きます。
- 枝は完全名(`examples.navigation.Hold`)で比べます。名前空間を除いた名前や別名では書けません。
- `case` のない接続は今までどおり、union の値を包んだまま(`{"examples.navigation.Hold": {"reason": "…"}}`)送ります。受け手の引数がレコードの union・`any`・型なしなら届き、レコードならつなげません。

### 書き方

| 場所 | 書き方 |
| --- | --- |
| 設定ファイル | `connections` の 1 件に `case: examples.navigation.Hold` |
| CLI | `juiz connection create … --case examples.navigation.Hold` |
| 管理画面 | 接続のメニューで、上流の戻り値がレコードの union なら送る結果の種類(「すべて」か枝の名前)を選ぶ。線のラベルに `case: Hold` と出る |

- 接続を作るとき、上流の戻り値が型なし・レコードの union でない・`case` の枝がない、のどれかならエラー(`ConnectionCaseError`)になります。
- 型の検査は、`case` の枝のレコードと受け手の引数で行います。
- 同じ上流・下流・引数の組に、`case` だけ違う接続を 2 本は作れません(接続の識別子に `case` は入りません)。
- Topic の publish・subscribe には `case` を付けません。Composite の外側の接続には付けられます。
- 同じ分岐を 1 つの Composite の中で書くこともできます([Composite の match](/ja/guides/composition/#match-結果の種類ごとに子を選ぶ)、0.8.0 から)。接続の `case` は枝ごとに別の Process・別の System へ流せ、match は枝を選んで子を呼ぶところまでを 1 回の call で済ませます。

## 古い juiz とつなぐとき

apply・値なし・`run_on` を使う System と、別の System をブローカー越しにつなぐときは、どちらも **juiz 0.6.0 以降**にしてください。

| 組み合わせ | 動き |
| --- | --- |
| 送り手が 0.6.0 以降、受け手が古い | apply は動きます(受け手の `p_apply` を呼びます)。ただし System をまたいで apply の輪を作ると止まることがあります |
| 送り手が古い | 古い送り手は apply を知らず、何も送りません |

`case` を使う System は、つなぐ System も **juiz 0.7.0 以降**にしてください。枝を選ぶのは送り手(push・apply)と pull の受け手なので、新しいブローカー API はありません。ただし 0.7.0 より古い juiz は `case` を知らずに読み飛ばし、枝を選ばずに全部送ります(受け手がレコードなら、包んだ値が届いて型のエラーになります)。

古い版は直せないので、これ以上の手当てはしません。

## 詳しい仕様

規則の細かいところ(ロック、memo と updated、ブローカー越しの扱い)は、juiz のリポジトリの [docs/spec/conditional-dataflow.md](https://github.com/OpenJUIZ/juiz/blob/main/docs/spec/conditional-dataflow.md) にあります。
