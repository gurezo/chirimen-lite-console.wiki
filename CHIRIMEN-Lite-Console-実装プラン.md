# CHIRIMEN Lite Console 実装プラン

### 1. ルーティング & サイトマップ設計

- **アプリ構成の前提**
  - メインアプリは `apps/console`。
  - ルーティングは `app.routes.ts`（`apps/console/src/app/app.routes.ts`）で集中管理し、各機能は feature lib を lazy load する（Standalone コンポーネント + `loadComponent`）。
- **トップレベルルート設計**
  - `/` : Web Serial 接続トップ画面（ブラウザ/デバイス判定 + ログイン）。現状は `libs/console-shell/feature` の `ConsoleShellComponent` が未接続時は接続 UI、接続後はシェルレイアウトを表示。
  - `/console` : プロトタイピングシェル（ターミナル/エディタ/Wi-Fi/example/remote/i2c detect/setup へのハブ）。※ 現状は `/` に統合。将来ルート分離する場合はここに移行。
  - `/unsupported-browser` : 対応外ブラウザ用案内画面（`libs/unsupported-browser`）。
  - `/not-found` : 404 画面（`libs/page-not-found` を使用）。
  - `*` : catch-all で 404 用コンポーネントへ（現状は `**` で `page-not-found` を表示）。
- **`/console` 配下の子ルート（将来拡張）**
  - `/console/terminal` : Web Serial 経由のターミナル画面（`libs/terminal`）。
  - `/console/editor` : Monaco ベースのエディタ画面（`libs/editor`）。
  - `/console/wifi` : Wi-Fi リストと設定画面（`libs/wifi`）。
  - `/console/examples` : サンプル一覧 & JS ロード画面（`libs/example`）。
  - `/console/remote` : リモートアプリ実行管理画面（`libs/remote`）。
  - `/console/i2c-detect` : i2c detect 実行結果画面（`libs/i2cdetect`）。
  - `/console/setup` : chirimen setup シェル実行画面（`libs/setup`）。
- **ガード・リゾルバ方針**
  - `/console/` には Web Serial 接続 & ログイン済みをチェックするガード（`libs/shared/guards` の `browserCheckGuard` 等）を適用。現状はルート `''` に `browserCheckGuard` を適用。
  - 必要に応じて、`/console` ルートに接続状態のリゾルバを追加し、接続済み情報を事前取得。

```mermaid
flowchart TD
  root["/ (connect)"] --> console["/console"]
  root --> unsupported["/unsupported-browser"]
  root --> notfound["/not-found"]

  console --> term["/console/terminal"]
  console --> editor["/console/editor"]
  console --> wifi["/console/wifi"]
  console --> examples["/console/examples"]
  console --> remote["/console/remote"]
  console --> i2c["/console/i2c-detect"]
  console --> setup["/console/setup"]
```

---

### 2. Nx ライブラリ構成の整理・役割定義

- **既存 libs の役割整理（現リポジトリに合わせた名称）**
  - `libs/shared/ui` : ボタン、ツールバー、レイアウト、ナビゲーションなど汎用 UI コンポーネント群。
  - `libs/dialogs` : 確認/警告/エラー等の共通ダイアログ。
  - `libs/shared/guards` : ブラウザ判定・Web Serial 接続・ログイン状態を確認するルートガード類。
  - `libs/web-serial` : Web Serial のラッパー + 接続状態管理（NgRx/RxJS）+ ブラウザ/デバイス判定ロジック（data-access, state, util）。
  - `libs/unsupported-browser` : 非対応ブラウザ用のスタンドアロン画面コンポーネント。
  - `libs/page-not-found` : 404 画面コンポーネント。
  - `libs/console-shell` : コンソール全体のレイアウト・ルート構成（ヘッダツールバー、接続状態、左ナビ・右ナビ）。右ナビには `libs/pin-assign-panel` を配置する。feature / ui / util に分割。
  - `libs/pin-assign-panel` : 右ナビに配置するピン割り当て用 UI。ピン画像・割り当て操作を担当。
  - `libs/editor` : Monaco エディタのラップコンポーネント、保存/フォーマット API（ui, feature, data-access, util）。
  - `libs/wifi` : Wi-Fi リスト取得・設定・再起動コマンド送信と対応 UI。
  - `libs/i2cdetect` : i2c detect コマンド実行と結果表示 UI。
  - `libs/example` : サンプル一覧データ管理 + JS ロード + 回路図表示 UI。
  - `libs/connect` : 接続トップ用 UI（ConnectButton, ConnectionStatus）。接続フローを単体ページとして使う場合は feature の ConnectPageComponent を利用。
  - `libs/terminal` : ターミナル表示（xterm 等）用 UI/feature。
  - `libs/setup` : chirimen setup シェル用のコマンドシーケンス実行 & 進捗管理 UI（chirimen-setup に相当）。
  - `libs/remote` : リモートアプリ一覧・状態取得と実行/停止制御 UI。
  - `libs/file-manager` : フォルダツリー表示、右クリックメニュー、D&D によるファイル操作 API & UI。
- **依存関係のガイドライン（現リポジトリ方針）**
  - `apps/console` → feature libs（`libs/console-shell`（feature）, `libs/unsupported-browser`, `libs/page-not-found` 等）のみ依存。ルーティングで lazy load。
  - `libs/console-shell` → `libs/editor`（エディタ画面の直接利用）、`libs/pin-assign-panel`（右ナビに配置）、`libs/connect`（接続ボタン・状態表示）、`libs/web-serial` に依存。
  - `libs/editor` → `libs/web-serial`（保存時に Web Serial 経由で Raspbian OS に書き込み）。
  - `libs/pin-assign-panel` → 必要に応じて `libs/web-serial` または `libs/shared/ui`。右ナビ専用のため、ターミナル・エディタのレイアウトは `libs/console-shell` が担当する。
  - その他の feature libs（`wifi`, `i2cdetect`, `example`, `remote`, `setup`, `file-manager`）は、`libs/console-shell` または `apps/console` のルーティングから利用する形にする。
  - 横方向依存は最小限にし、UI 専用 libs（`shared/ui`, `dialogs`）を通じて見た目を共有。

```mermaid
graph LR
  appConsole[apps/console]

  sharedUi[libs/shared/ui]
  dialogs[libs/dialogs]
  guards[libs/shared/guards]
  webserial[libs/web-serial]

  consoleShell[libs/console-shell]
  panel[libs/pin-assign-panel]
  editorLib[libs/editor]
  wifiLib[libs/wifi]
  i2cLib[libs/i2cdetect]
  exampleLib[libs/example]
  unsupportedLib[libs/unsupported-browser]
  pnfLib[libs/page-not-found]
  remoteLib[libs/remote]
  setupLib[libs/setup]
  fileMgrLib[libs/file-manager]
  connectLib[libs/connect]

  appConsole --> consoleShell
  appConsole --> unsupportedLib
  appConsole --> pnfLib

  consoleShell --> editorLib
  consoleShell --> wifiLib
  consoleShell --> exampleLib
  consoleShell --> remoteLib
  consoleShell --> i2cLib
  consoleShell --> setupLib
  consoleShell --> fileMgrLib
  consoleShell --> panel
  consoleShell --> connectLib

  editorLib --> webserial
  i2cLib --> webserial
  exampleLib --> webserial
  remoteLib --> webserial
  setupLib --> webserial
  fileMgrLib --> webserial

  wifiLib --> dialogs
  dialogs --> webserial

  consoleShell --> sharedUi
  consoleShell --> guards
  panel --> sharedUi
  editorLib --> sharedUi
  wifiLib --> sharedUi
  i2cLib --> sharedUi
  exampleLib --> sharedUi
  unsupportedLib --> sharedUi
  pnfLib --> sharedUi
  remoteLib --> sharedUi
  setupLib --> sharedUi
  fileMgrLib --> sharedUi
  connectLib --> sharedUi
```

---

### 3. 画面単位の責務分担とコンポーネント設計方針

- **接続トップ (`/`)**
  - 現状は `apps/console` のルート `''` で `ConsoleShellComponent`（`libs/console-shell/feature`）を読み込み、未接続時は同一コンポーネント内で接続 UI（`libs/connect` の ConnectButton / ConnectionStatus）を表示。`libs/web-serial` の Store でブラウザ・デバイス判定と接続処理を行う。
  - 接続専用ページとして分離する場合は `libs/connect/feature` の `ConnectPageComponent` をルートに割り当て、UI は `libs/shared/ui` のボタンやフォームを再利用。
- **コンソールシェル（`/` 接続後 または 将来の `/console`）**
  - ルートコンポーネントは `libs/console-shell` のコンポーネントに集約し、ヘッダツールバー、左ナビ・**右ナビ**のレイアウトとタブ切り替えロジックを持つ。**右ナビには `libs/pin-assign-panel` のピン割り当てコンポーネントを配置する。** 実際の機能（ターミナル/エディタ/Wi-Fi 等）は対応する feature libs に分離し、左ナビまたは中央エリアで `<router-outlet>` またはタブ切り替えで表示。
- **ターミナル & エディタ**
  - レイアウトと UI 状態（どのタブがアクティブか、分割方向など）は `libs/console-shell` に集約。Web Serial 経由のコマンド送受信は `libs/web-serial`、エディタ操作は `libs/editor` のサービス/コンポーネントを利用。
- **Wi-Fi / i2c detect / setup / remote / examples**
  - それぞれ専用 lib 内でフォーム・テーブル・実行ボタンなどの UI と、Web Serial 越しのコマンド発行ロジックを完結させる。エラー/確認は `libs/dialogs`、レイアウトは `libs/shared/ui` に寄せ、`apps/console` からはほぼルーティングと依存注入のみで使える形にする。

---

### 4. 実装ステップ（高レベル）

- **ステップ 1: ルーティング構成の確立**
  - `app.routes.ts` で `/`, `/unsupported-browser`, `/not-found`（または `**`）ルートを定義。現状は実装済み。将来 `/console` を親ルートにし、子ルート（terminal, editor, wifi, examples, remote, i2c-detect, setup）を lazy loaded な route に移管する。
  - `/console` を lazy loaded とする場合は、`libs/console-shell` 内に子ルート用の routing 定義を用意し、`apps/console` から `loadChildren` 相当（Standalone の場合は `loadComponent` を親子で組み合わせ）で読み込む。
  - `libs/shared/guards` のガードを `/console/` に適用（現状は `''` に `browserCheckGuard` 適用済み）。
- **ステップ 2: 既存 libs の役割反映と依存の整理**
  - 各 lib の `public-api`（`src/index.ts`）を整理し、用途に応じたモジュール/コンポーネントをエクスポート。
  - 不要な循環依存があれば `web-serial` や `shared/ui` に切り出して解消。
- **ステップ 3: 不足機能の追加・既存 libs の拡張**
  - `libs/file-manager`, `libs/setup`, `libs/remote` は既に存在。最小限の API と主要コンポーネント構成を確認し、段階的に実装を追加。
  - ターミナル・エディタをコンソールシェルに組み込む場合は、`libs/console-shell` のレイアウトを拡張する。右ナビには `libs/pin-assign-panel` を配置する想定でレイアウトを組む。
- **ステップ 4: 画面ごとの UX 調整**
  - 接続フロー（ブラウザ判定 → デバイス判定 → ログイン → タイムゾーン/時刻設定）を 1 画面またはウィザード形式で整え、エラーや進捗表示を `shared/ui` / `dialogs` で統一。
  - コンソール内のツールバーやナビゲーションの一貫性を保つため、`libs/console-shell` にパンくず・タブ状態管理を集約。
- **ステップ 5: Storybook/テスト整備（任意だが推奨）**
  - UI 中心の libs（`shared/ui`, `dialogs`, `console-shell`, `pin-assign-panel`（右ナビ用）など）に対して Storybook ストーリーを追加し、状態の組み合わせを確認しやすくする。
  - コマンド実行系 libs には、Web Serial 部分をモック化したユニットテストを追加し、リグレッションを防止。
