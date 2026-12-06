# Modding Harness

`PROJECT.md` に書いた製品仕様をもとに、NeoForge Mod の開発を自動で進めるローカル開発ハーネスです。
実装、ビルド、コードレビュー、GameTest、E2E テストを実行し、マイルストーンごとに Git チェックポイントを作成します。

詳細な内部仕様は [docs/harness-impl.md](docs/harness-impl.md) を参照してください。

| 役割 | 既定のツール |
|---|---|
| 実装・修正・コードレビュー | opencode |
| 計画・仕様変更・E2E 画面レビュー | Claude Code CLI |
| ゲームロジックの確認 | NeoForge GameTest |
| 描画の確認（E2E） | NeoForge 専用サーバー + MC Pilot（`mct`）で操作する Minecraft クライアント |

計画・実装・レビューに使用するエージェントは、設定ファイルの `agents.*.type` で Codex CLI、Claude Code CLI、opencode のいずれかに切り替えられます。

## 必要な環境

Linux または macOS 上に以下を用意してください。

- Node.js 20 以上、Git
- 対象の NeoForge に対応する Java と、ワークスペースの Gradle Wrapper（`gradlew`）
- 使用するエージェント CLI（あらかじめログインを済ませておくこと）
  - Codex CLI（`codex login`）
  - Claude Code CLI（`claude auth login`）
  - opencode（利用プロバイダーに対し `opencode auth login`）
- MC Pilot（`mct`）
- NeoForge 専用サーバーと、MC Pilot で作成した Minecraft クライアント

## セットアップ

Harness は Mod ワークスペース内の `.harness` に Git submodule として配置し、ワークスペースのルートで次のように実行します。

```sh
node .harness/dist/cli/main.js <command>
```

### 既存のワークスペースに導入する

```sh
cd my-mod
git submodule add [https://github.com/lau-mods/modding-harness.git](https://github.com/lau-mods/modding-harness.git) .harness
npm --prefix .harness ci
npm --prefix .harness run build
node .harness/dist/cli/main.js init
```

`init` を実行すると次のファイルが生成されます（既存のファイルは上書きしません）。

| ファイル | 内容 |
|---|---|
| `PROJECT.md` | 製品仕様のテンプレート |
| `.harness-config.json` | Harness の設定ファイル |
| `tests/acceptance.json` | 受け入れ条件（AC）と GameTest / E2E の対応表 |
| `tests/e2e/` | E2E シナリオの置き場所 |
| `.gitignore` | `.harness-state/runs/` と `.harness-state/runtime/` の除外設定を追加 |

### 新しいワークスペースを作る

Harness を別の場所にクローンしてビルドし、`create` を実行します。指定したテンプレートリポジトリから独立した Git リポジトリを作り、Harness の導入・ビルド・初期化・初回コミットまで一括で行います。

```sh
git clone [https://github.com/lau-mods/modding-harness.git](https://github.com/lau-mods/modding-harness.git)
npm --prefix modding-harness ci && npm --prefix modding-harness run build
node modding-harness/dist/cli/main.js create ./my-mod \
  --template-repo [https://github.com/NeoForgeMDKs/MDK-1.21.1-ModDevGradle.git](https://github.com/NeoForgeMDKs/MDK-1.21.1-ModDevGradle.git)
```

テンプレートの特定リビジョンを使う場合は `--template-ref <ref>` を指定してください。

## 設定（`.harness-config.json`）

```json
{
  "parallel": 3,
  "gradle": {
    "compile": "classes",
    "build": "build",
    "gameTest": "runGameTestServer"
  },
  "agents": {
    "plan": { "type": "claude", "command": "claude", "model": "claude-opus-5-5", "effort": "high" },
    "implementation": {
      "type": "opencode",
      "command": "opencode",
      "model": "openai/gpt-5.6-sol",
      "effort": "high"
    },
    "codeReview": {
      "type": "opencode",
      "command": "opencode",
      "initial": { "model": "opencode-go/deepseek-v4.1-flash", "effort": "high" },
      "retry": { "model": "opencode-go/deepseek-v4.1-flash", "effort": "high" }
    },
    "e2eReview": {
      "type": "claude",
      "command": "claude",
      "initial": { "model": "claude-opus-5-5", "effort": "medium" },
      "retry": { "model": "claude-sonnet-5-5", "effort": "medium" }
    }
  },
  "runtime": {
    "command": "mct",
    "server": {
      "directory": ".harness-state/runtime/server",
      "command": ["./run.sh", "--nogui"],
      "address": "127.0.0.1:25565",
      "world": "harness-world"
    },
    "clients": ["harness-a"],
    "deploy": [],
    "logs": []
  }
}
```

| キー | 内容 |
|---|---|
| `parallel` | 同時に進めるマイルストーンの上限（省略時は `3`）。各マイルストーンが個別に Gradle と GameTest サーバーを動かすため、マシンのメモリに合わせて調整してください |
| `gradle.compile` / `build` / `gameTest` | 各工程で実行する Gradle タスク。`gameTest` は JUnit XML レポートを出力するよう設定しておく必要があります |
| `agents.plan` / `implementation` / `codeReview` / `e2eReview` | 計画・実装・コードレビュー・E2E 画面レビューの各エージェント設定 |
| `agents.*.type` | 使う CLI の種類（`codex` / `claude` / `opencode`） |
| `agents.*.command` | 各 CLI の実行コマンド |
| `model` | 使用するモデル名。opencode では `provider/model` 形式で指定します。`null` の場合は各 CLI の既定設定に従います |
| `effort` | 推論の深さ（`low` / `medium` / `high` など）。`null` の場合は各 CLI の既定設定に従います |
| `initial` / `retry` | レビューエージェント（`codeReview` / `e2eReview`）における初回レビュー時と再レビュー時の `model` / `effort` |
| `agents.*.fast` | `type` が `codex` の場合のみ有効。`true` にすると Fast（priority）tier で実行します |
| `runtime.command` | MC Pilot CLI のコマンド |
| `runtime.server` | NeoForge サーバーのディレクトリ（ワークスペースルートからの相対パス）、起動コマンド、接続先（`host:port`）、検証用ワールド名 |
| `runtime.clients` | E2E で使う MC Pilot クライアントのインスタンス名一覧 |
| `runtime.deploy` | サーバーとクライアント以外に Mod jar を配置するディレクトリ一覧 |
| `runtime.logs` | E2E 実行後に追加で収集するログファイル一覧 |

`init` が書き出す初期設定では `runtime.server` が `null`、`runtime.clients` が空になっています。開発を始める前に次の手順でランタイムを用意してください。

### Minecraft ランタイムを用意する

1. NeoForge 専用サーバーを `runtime.server.directory` にインストールし、`eula.txt` に `eula=true` と書きます。Git 管理外である `.harness-state/runtime/` 配下に置くのがおすすめです。
2. `runtime.clients` と同じ名前で MC Pilot クライアントを作成します。MC Pilot のホームディレクトリは `.harness-state/runtime/` 配下に置きます。

   ```sh
   export MCT_HOME=$PWD/.harness-state/runtime/mct-home MCT_CACHE_DIR=$PWD/.harness-state/runtime/mct-cache
   mct client create harness-a --loader neoforge --version 1.21.1
   ```

3. 依存 Mod がある場合は、サーバーの `mods/` と各クライアントの `$MCT_HOME/clients/<name>/minecraft/mods/` に配置します。
4. `node .harness/dist/cli/main.js doctor` を実行し、すべての項目が `ok` になることを確認します。

E2E の実行時、Harness はサーバーの `server.properties` の一部（ワールド名、ポート、`online-mode=false`、superflat、モンスター無効など）および `ops.json` を上書きし、検証用ワールドを毎回作り直します。また、ビルドした開発中の Mod jar はサーバーと全クライアントの `mods/` へ自動で配置されます。

## 製品仕様（`PROJECT.md`）

`PROJECT.md` を製品仕様の正本とし、Feature と受け入れ条件（AC）を次の形式で書きます。

```markdown
### F-001: Copper Press

#### Description

銅インゴットを銅板に加工する機械を追加する。

#### Acceptance Criteria

##### AC-F001-001: 銅板の加工

Preconditions:
加工機に銅インゴットが1個投入されている。
出力スロットは空である。

Action:
加工処理を開始し、完了まで待機する。

Expected Result:
銅インゴットが1個消費され、
出力スロットに銅板が1個生成される。
```

- Feature ID（`F-001`）と AC ID（`AC-F001-001`）は一度付けたら変更しないでください。
- 1つの機能に含まれるゲームロジック、GUI、モデル、テクスチャの AC は同じ Feature にまとめます。
- ゲーム状態や処理結果に関する AC は GameTest で、描画結果に関する AC は E2E で確認します。
- 複数の Feature に共通する要件（データ保存、同期、描画規則など）は `## Global Requirements` に書きます。

次の条件をすべて満たしたら、`Status: draft` を `Status: active` に変更します。書式と条件は `node .harness/dist/cli/main.js validate` で確認できます。

- Project ID と Mod ID が決まっている
- Minecraft、NeoForge、Java のバージョンが確定している
- Feature が 1 つ以上あり、すべての Feature に AC がある
- `## Open Questions` が `None.` になっている

## 使い方

### 1. 計画を作る

```sh
git add -A && git commit -m "Define the product"
node .harness/dist/cli/main.js plan
```

計画エージェントが Feature をマイルストーンに割り当てた計画を作成し、検証後に `.harness-state/plan.json` と `.harness-state/progress.json` をコミットします。

### 2. 自動開発を実行する

```sh
node .harness/dist/cli/main.js develop
```

開始前に仕様の整合性、Git の状態、`doctor` の診断結果を自動でチェックし、すべてのマイルストーンが完了するか致命的エラーが発生するまで処理を進めます。実行中は Harness 本体、`PROJECT.md`、`plan.json` を変更しないでください（変更を検出すると停止します）。

進行状況は別の端末から `node .harness/dist/cli/main.js status` で確認できます。

### 3. 仕様を変更する

```sh
node .harness/dist/cli/main.js chat "銅棒をかまどの燃料にできるようにする"
```

計画エージェントが `PROJECT.md` を更新してコミットし、仕様が `active` であれば計画も更新します（`PROJECT.md` を手動で編集して `plan` を実行しても同じです）。仕様の変更と計画の作成は、`develop` を始める前か完了した後に行ってください。

完了済みのマイルストーンがある場合は既存の計画と完了記録を残し、新しく追加された Feature だけを後続のマイルストーンとして追加します。完了済みのマイルストーンがない場合は全体を再計画します。

## 開発の流れ

各マイルストーンは次の工程で進みます。

```text
実装 → コンパイル・ビルド → コードレビュー → GameTest → E2E（画面レビュー含む） → Git チェックポイント
```

1. **実装**：実装エージェントが対象マイルストーンのコード、リソース、GameTest、E2E シナリオ、`tests/acceptance.json` を作成・更新します。
2. **コンパイル・ビルド**：Gradle のコンパイルとビルドを実行します。
3. **コードレビュー**：レビューエージェントが実装を確認し、すべての指摘が解消または合意されるまで修正と再レビューを繰り返します。
4. **GameTest**：Gradle の GameTest を実行し、AC との対応を確認します。
5. **E2E**：描画に関する AC がある場合、サーバーとクライアントを起動してシナリオを実行し、撮影したスクリーンショットをレビューエージェントが確認します。
6. **チェックポイント**：すべての確認を通過した時点で、実装と進捗状態をコミットします。

依存関係が解消されたマイルストーンは、専用の Git worktree 上で最大 `parallel` 件まで並列に実行されます（E2E のみ順番に実行します）。ビルドやテストが失敗した場合は自動修正を最大 3 回試行し、それでも直らない場合は直前のチェックポイントからマイルストーンをやり直します。CLI の実行エラーや設定不備などの致命的エラーが発生した場合は停止します。

## 状態ファイル

| パス | Git 管理 | 内容 |
|---|---|---|
| `.harness-state/plan.json` | 対象 | 確定したマイルストーン計画 |
| `.harness-state/progress.json` | 対象 | マイルストーンの進行状況と完了記録 |
| `.harness-state/runs/` | 対象外 | 実行ごとのビルドログ、テストレポート、スクリーンショット、エージェントの入出力 |
| `.harness-state/runtime/` | 対象外 | MC Pilot 環境、サーバー実行データ、並列実行用 worktree |

## 中断・致命的エラーからの再開

`develop` が致命的エラーや手動中断（Ctrl-C など）で止まった場合は、`node .harness/dist/cli/main.js status` で原因と発生箇所を確認します。原因を取り除いたうえで再実行すると、作業途中の変更と状態を引き継いで再開します。

```sh
node .harness/dist/cli/main.js develop
```

作業途中の変更を破棄して直前のチェックポイントからやり直す場合は、ワークスペースをリセットしてから実行してください（完了済みのマイルストーンと `.harness-state/runs/`・`runtime/` はそのまま残ります）。

```sh
git reset --hard && git clean -fd
node .harness/dist/cli/main.js develop
```

## コマンド一覧

ワークスペースのルートで `node .harness/dist/cli/main.js <command>` を実行します（`create` のみ外部にクローンした Harness から実行します）。すべてのコマンドで `--project <dir>` を指定すると、カレントディレクトリ以外のワークスペースを対象にできます。

| コマンド | 機能 |
|---|---|
| `create <dir> --template-repo <repo> [--template-ref <ref>]` | 新しい NeoForge ワークスペースを作成する |
| `init` | 既存のワークスペースを初期化する |
| `doctor` | 開発環境を診断する |
| `validate` | 仕様、設定、計画、AC 対応表、進捗状態を検査する |
| `status` | 開発状況を表示する（`develop` 実行中も利用可） |
| `chat "<要求>"` | 製品仕様を変更し、計画を更新する |
| `plan` | マイルストーン計画を作成・確定する |
| `develop` | 自動開発を実行する |