# 既存ツールの実装状況調査

- 調査日: 2026-12-06（同日に追加調査: §1 の終了用シグナルの追加検証、§6 の pipewisp のファイル記述子の継承）
- 位置づけ: [`interface-spec.md`](interface-spec.md)（共通インターフェース仕様 v1 draft）の根拠資料。これ自体は仕様ではない。
- 対象: pipewisp、khsier、dam、outage、sluice の CLI バイナリ（khsier のライブラリ API `Observe` は対象外）

## 調査方法

### 対象コミット

| ツール | コミット | コミット日 | 参考: 最新タグ |
|---|---|---|---|
| pipewisp | `8682cc8675f131a45093ce305204a0d39ad6a1e0` | 2026-11-01 | v0.7.2 |
| khsier | `19832a0736f8d89cf94287e396fd0733f2833c64` | 2026-10-31 | v0.8.0 |
| dam | `c8224e4850db25689ced791e82f68559ff805646` | 2026-11-03 | v0.5.3 |
| outage | `250164bea8f291864156b352e8e3ec2e54f5566d` | 2026-10-05 | v0.5.2 |
| sluice | `28fa3e9a0e1e4cb5ac0a6eb7b2b1577e8a1c6818` | 2026-10-10 | v0.2.4 |

各リポジトリの `main` ブランチの HEAD を調査した。タグは参考として記載しており、HEAD がタグと一致するとは限らない。

### 確認区分

本文の各項目には、次のいずれかの区分を付ける。

| 区分 | 意味 |
|---|---|
| **[実機]** | この調査で実際に実行して確認した |
| **[ソース]** | ソースコードを読んで判断した。実行はしていない |
| **[文書]** | README または AGENTS.md の記述による |

- 実行環境: Linux amd64、Go 1.24.7
- 実行できたのは **dam** と、検証用に書いた最小の Go プログラム（以下 `gosig`）だけである。pipewisp、khsier、outage、sluice は、調査環境から Go モジュールを取得できずビルドしていない。この4ツールの挙動は [ソース] または [文書] であり、移行時にテストで確認する前提とする。
- macOS では何も実行していない。
- シグナルの検証は Python の `subprocess` から行った。`returncode` が負の値ならシグナルによる終了（Go の `WaitStatus.Signaled()` が true）、0 以上なら通常の終了（`Exited()` が true）である。

## 1. Go ランタイムの挙動（`gosig`、[実機]）

以降の推定の前提になるため、ツールより先に Go ランタイム自体の挙動を確認した。

| `gosig` の設定 | 送ったシグナル | 結果 | `returncode` | シェルの `$?` |
|---|---|---|---|---|
| ハンドラなし | SIGTERM | シグナルによる終了 | -15 | 143 |
| ハンドラなし | SIGINT | シグナルによる終了 | -2 | 130 |
| ハンドラなし | SIGUSR1 | 無視（3秒後も動作を継続） | — | — |
| SIGUSR1 を `Notify` した後に `Stop` | SIGUSR1 | 無視（3秒後も動作を継続） | — | — |
| SIGINT を `Notify` → `os.Exit(130)` | SIGINT | 通常の終了 | 130 | 130 |
| `Notify` → `signal.Reset(sig)` → 自分に `syscall.Kill` | SIGINT | シグナルによる終了 | -2 | 130 |
| 同上 | SIGTERM | シグナルによる終了 | -15 | 143 |
| SIGTERM を `Notify`。標準出力に書き込む goroutine が、読まれないパイプでブロックしている間に SIGTERM を受け、シグナルを受けた goroutine から後始末（ファイル削除）→ re-raise | SIGTERM | シグナルによる終了。後始末のファイルは削除されていた | -15 | 143 |
| ハンドラなし。SIGTERM / SIGINT / SIGHUP を SIG_IGN にした状態で起動 | SIGTERM | シグナルによる終了 | -15 | 143 |
| 同上 | SIGINT | 無視（動作を継続） | — | — |
| 同上 | SIGHUP | 無視（動作を継続） | — | — |

同じく SIG_IGN にした状態で起動したとき、`signal.Ignored` は SIGINT と SIGHUP で true、SIGTERM で false を返した。

分かったこと:

- 終了用シグナルを購読しない Go プログラムは、シグナルによる終了として親から観測される。
- `exit(128+n)` とシグナルによる終了は、シェルの `$?` では区別できないが、`returncode`（Python）や `WaitStatus`（Go）では区別できる。
- `signal.Reset` してから自分にシグナルを送り直す方法（以下 re-raise）で、シグナルによる終了を再現できる（Linux で確認。macOS は未確認）。
- 購読していない SIGUSR1 は、`Stop` の後も含めて無視される。
- 主処理の I/O がブロックしていても、シグナルを受けた goroutine から後始末と re-raise ができる。
- 起動時に無視されていた SIGINT と SIGHUP は、Go のランタイムも無視したままにする。SIGTERM は無視されていても既定の処理に戻され、SIGTERM で終了する。

## 2. 終了用シグナル（SIGTERM / SIGINT / SIGHUP）

| ツール | 扱い | 親から見た終了 | 区分 |
|---|---|---|---|
| pipewisp | `signal.Notify(INT, TERM, HUP)` の後、`exit(128+n)`（130 / 143 / 129） | 通常の終了 | [ソース] [文書] |
| khsier | 購読しない | シグナルによる終了（Go の既定動作） | [ソース]、§1 から推定 |
| dam | 購読しない | シグナルによる終了。SIGTERM で `returncode` -15 | **[実機]** |
| outage | 購読しない | シグナルによる終了（Go の既定動作） | [ソース]、§1 から推定 |
| sluice | 購読しない | シグナルによる終了（Go の既定動作） | [ソース]、§1 から推定 |

- 現状でシグナル終了時に `exit(128+n)` しているのは pipewisp だけである。
- Windows では、pipewisp が `os.Interrupt` を受けて 130 で終了する [ソース]。

## 3. 制御シグナル（SIGUSR1 / SIGUSR2）

| ツール | 扱い | 区分 |
|---|---|---|
| dam | 設定されたシグナルを起動直後から終了まで購読し、解放後も捕捉して無視する。設定していない USR1/USR2 は購読しない | [ソース] [文書] |
| dam | `file:` 条件のみで起動して SIGUSR1 を送ると、無視して動作を継続した | **[実機]** |
| dam | `signal:USR1` で起動して SIGUSR2 を送ると、無視して動作を継続した | **[実機]** |
| outage | 条件ごとに `Notify` し、一度だけ成立させるモードでは成立後に `Stop` する | [ソース] |
| sluice | 起動時に `signal.Ignore(USR1, USR2)` を呼び、現在の状態から抜けるためのシグナルだけを `Notify` する | [ソース] |
| pipewisp、khsier | 購読しない。Go の既定動作で無視されると推定 | [ソース]、§1 から推定 |

補足:

- dam の AGENTS.md には、「未設定の USR1/USR2 は通常の Go ランタイムでは何もしないが、プロセスの環境によって扱いが変わるため、終了しないことは保証しない」とある [文書]。
- `signal.Ignore` が設定する SIG_IGN は、exec した子プロセスに引き継がれる。sluice は子プロセスを起動しないので、現状では影響はない。

## 4. SIGPIPE と下流切断（標準出力の読み手が閉じたとき）

| ツール | SIGPIPE の扱い | 下流が閉じたときの終了 | 区分 |
|---|---|---|---|
| pipewisp | `signal.Notify(SIGPIPE)`。フックの子プロセスでは SIGPIPE が既定動作に戻ることを意図している（コメントに記載あり） | exit 0 | [ソース] [文書] |
| khsier | 標準出力に書き込む間だけ `signal.Notify(SIGPIPE)` | exit 0 | [ソース] [文書] |
| outage | `signal.Ignore(SIGPIPE)`。EPIPE を書き込みエラーとして扱う | exit 1 | [ソース] |
| dam | 処理しない | **SIGPIPE によるシグナル終了（$? 141）** | **[実機]** |
| sluice | 処理しない | SIGPIPE によるシグナル終了と推定 | [ソース] |

dam の確認コマンド:

```sh
set -o pipefail
yes | dam duration:0s | head -c 10 >/dev/null
echo "${PIPESTATUS[*]}"   # => 141 141 0
```

## 5. 終了コード

| 状況 | pipewisp | khsier | dam | outage | sluice |
|---|---|---|---|---|---|
| 引数エラー | 1 [ソース] | 1 [ソース] | 1 **[実機]** | 2 [ソース] | 2 [ソース] [文書] |
| `--events-fd` が 3 未満 | 1 [ソース] | 1 [ソース] | 1 **[実機]** | 2 [ソース] | 2 [文書] |
| `--events-fd` の記述子が不適切 | 2 [ソース] [文書] | 1 [ソース] | 2 **[実機]** | 2 [ソース] [文書] | 2 [文書] |
| 標準入出力の I/O エラー | 1 [文書] | 1 [文書] | 0 以外 [文書] | 1 [ソース] [文書] | 1 [文書] |
| イベントの書き込み失敗 | 出力を止めて継続 [文書] | **exit 1** [ソース] [文書] | 出力を止めて継続 [文書] | 出力を止めて継続 [文書] | 出力を止めて継続 [文書] |

- dam は、`--events-fd` の値が 3 未満なら引数エラー（1）、記述子の検証に失敗したら設定エラー（2）と、同じオプションでも終了コードが分かれる [実機]。
  - 3 未満: `--events-fd 1` → 1
  - 通常のファイル: `3>/tmp/x` → 2（`event fd must be a pipe, FIFO, or socket`）
  - ブロックする FIFO: `3>/tmp/fifo` → 2（`event fd must already be nonblocking`）

## 6. `--events-fd`

| 項目 | pipewisp | khsier | dam | outage | sluice |
|---|---|---|---|---|---|
| 受け付ける種類 | FIFO、ソケット | 書き込み可能でディレクトリ以外なら何でも（通常のファイルも可） | FIFO、ソケット | FIFO、ソケット | FIFO、ソケット |
| O_NONBLOCK | 必須 | 不要（ブロックする記述子も受け付ける） | 必須 | 必須 | 必須 |
| 書き込みごとの O_NONBLOCK 再確認 | あり | なし | あり | あり | あり |
| 複製（`dup`）と CLOEXEC | あり | あり | あり | あり | あり |
| CLOEXEC 設定まで `ForkLock` を保持 | あり | なし | なし | あり | なし |
| 書き込み失敗時 | イベント出力を止めて継続 | ツール全体を exit 1 | イベント出力を止めて継続 | イベント出力を止めて継続 | イベント出力を止めて継続 |
| 区分 | [ソース] | [ソース] | [ソース]、一部 **[実機]**（§5） | [ソース] | [ソース] |

- 5ツールとも、呼び出し元の記述子を複製して使い、呼び出し元の記述子のファイル状態フラグは変更しない [ソース]。khsier と dam は、ソースのコメントでこの方針を明示している。
- `ForkLock` を保持しない khsier、dam、sluice は子プロセスを起動しないので、現状では fd が漏れる経路はない [ソース]。
- **pipewisp は、複製したファイル記述子にだけ CLOEXEC を設定し、元の番号のファイル記述子はそのままにしている** [ソース]。シェルから渡された元のファイル記述子には CLOEXEC が付いていないので、フックの子プロセス（`/bin/sh -c`）に引き継がれると考えられる。
  - 仕組みは最小のプログラムで確認した **[実機]**。pipewisp と同じく `Dup` した側だけに CLOEXEC を付けて `os/exec` で子プロセスを起動すると、子プロセスの `/proc/self/fd` に元の fd 3 が見えた。元の fd 3 にも CLOEXEC を付けると見えなくなった。Go の `os/exec` は、明示していないファイル記述子を自動では閉じない。
  - 影響: フック（とそこから起動したバックグラウンドのプロセス）が動いている間、イベントの読み手に EOF が届かない。
  - pipewisp の Windows 向けテスト `TestEventEmitterDoesNotPassOwnedHandleToHooks` は、複製したハンドルが継承されないことに加えて、**借りた元のハンドルの継承フラグが変更されていないこと**を検査している [ソース]。元の記述子に手を付けないのは意図的な設計と読める。
  - outage も同じ方式だが、子プロセスを起動しないので影響はない [ソース]。
- khsier は、`--events-fd` を指定しなければイベントを標準エラー出力に書く。標準エラー出力には起動時の診断も混ざりうるので、純粋な JSONL であることは保証されない [文書]。
- dam の `--describe` には、イベント FD のインターフェースは記述されていない [文書]。
- シェルで `3>&1` のように作ったパイプはブロックするので、受け付けるのは khsier だけである（dam が拒否することは [実機] で確認。他の3ツールは [ソース]）。

## 7. イベント形式

- 5ツールとも、1行に1つの JSON オブジェクトを書き、`event`（文字列）と `timestamp` の2フィールドを持つ [ソース]。
- `timestamp` は5ツールとも `time.Now().UTC().Format(time.RFC3339Nano)` で生成している [ソース]。RFC3339Nano は小数秒の末尾のゼロを省くので、文字列の長さは一定しない。

| ツール | `event` の値 | 追加フィールド | 区分 |
|---|---|---|---|
| pipewisp | `ready`、`first-data`、`idle`、`resume`、`shutdown`、`side-effect` | `side-effect` のレコードだけ `type`、`trigger`、`command`、`executed`、`reason`（省略可） | [ソース] [文書] |
| khsier | `bos`、`idle`、`resume`、`eos` | なし | [ソース] [文書] |
| dam | `release-selected`、`stream-open` | なし | [ソース] [文書] |
| outage | `condition-triggered`、`stream-cutoff` | なし | [ソース] [文書] |
| sluice | `stream-open`、`stream-closed` | なし | [文書] |

- khsier の `idle` は、無入力の期間ごとに一度だけ出力される [文書]。

## 8. `--describe` のトップレベル

| ツール | トップレベルのキー | 区分 |
|---|---|---|
| pipewisp | `schema_version`、`name`、`version`、… | [ソース] |
| khsier | `schema_version`、**`tool: {name, version}`**、… | [ソース] |
| dam | `schema_version`、`name`、`version`、`cli_schema`、`stream_semantics`、`state_machine`、`side_effects` | **[実機]** |
| outage | `schema_version`、`name`、`version`、… | [ソース] |
| sluice | `schema_version`、`name`、`version`、… | [ソース] |

- `schema_version` は5ツールとも 1 である。
- ツール名とバージョンを入れ子にしているのは khsier だけである。

## 9. その他

- 5ツールとも `main` は `os.Exit(run(...))` の形で、`defer` は `run` の中にある [ソース]。dam は終了直前に診断の警告を出す処理を1段挟む。
- dam、outage、sluice では、`-h` / `--help` は引数のどこにあっても優先され、標準入力を読まずに標準出力へ出力して 0 で終了する [文書]。pipewisp と khsier の優先順位は確認していない。
- 5ツールとも AGENTS.md を持つ（日本語） [ソース]。
- dam、outage、sluice はシグナル条件を Unix でのみサポートする。Windows では、シグナル条件を指定すると引数エラーになる [文書]。

## 10. 未検証事項と、移行時に追加するテスト

| 未検証の事項 | 確認方法の案 |
|---|---|
| khsier、outage、sluice がシグナルによる終了をする（§2） | サブプロセスとして起動し、SIGTERM / SIGINT / SIGHUP を送って `WaitStatus.Signaled()` と `Signal()` を検査する |
| sluice が下流切断で SIGPIPE によって終了する（§4） | 標準出力のパイプの読み手を閉じ、`WaitStatus` を検査する |
| outage が下流切断で exit 1 になる（§4） | 同上 |
| pipewisp と khsier が下流切断で exit 0 になる（§4） | 同上 |
| §5 の [ソース] の終了コード | 各ツールの CLI テストに追加する |
| macOS での re-raise と SIGPIPE の挙動（§1、§4） | macOS の CI で `gosig` 相当のテストを実行する |
| pipewisp のフックに元の events-fd が引き継がれる（§6） | `--events-fd 3` と、`ls /proc/self/fd`（macOS では `lsof -p $$`）を実行するフックを指定して起動し、フックから fd 3 が見えるかを検査する |
