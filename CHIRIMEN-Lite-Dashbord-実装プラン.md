
## CHIRIMEN Lite Dashboard 実装プラン

### 1. ルーティング & サイトマップ設計

- **アプリ構成の前提**
  - メインアプリは `[apps/dashboard](apps/dashboard)`。
  - ルーティングは `AppRoutingModule`（例: `[apps/dashboard/src/app/app-routing.module.ts](apps/dashboard/src/app/app-routing.module.ts)`）で集中管理し、各機能は feature module を lazy load する。
- **トップレベルルート設計**
  - `/` : Web Serial 接続トップ画面（ブラウザ/デバイス判定 + ログイン）。
  - `/console` : プロトタイピングシェル（ターミナル/エディタ/Wi-Fi/example/remote/i2c detect/setup へのハブ）。
  - `/unsupported-browser` : 対応外ブラウザ用案内画面。
  - `/not-found` : 404 画面（`libs/page-not-found` を使用）。
  - `*` : catch-all で `/not-found` へリダイレクト。
- `**/console` 配下の子ルート
  - `/console/terminal` : Web Serial 経由のターミナル画面。
  - `/console/editor` : Monaco ベースのエディタ画面。
  - `/console/wifi` : Wi-Fi リストと設定画面。
  - `/console/examples` : サンプル一覧 & JS ロード画面。
  - `/console/remote` : リモートアプリ実行管理画面。
  - `/console/i2c-detect` : i2c detect 実行結果画面。
  - `/console/setup` : chirimen setup シェル実行画面。
- **ガード・リゾルバ方針**
  - `/console/` には Web Serial 接続 & ログイン済みをチェックする `DashboardGuard`（`libs/shared/guards`）を適用。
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

- **既存 libs の役割整理**
  - `libs/shared/ui` : ボタン、ツールバー、レイアウト、ナビゲーションなど汎用 UI コンポーネント群。
  - `libs/dialogs` : 確認/警告/エラー等の共通ダイアログ。
  - `libs/shared/guards` : Web Serial 接続・ログイン状態を確認するルートガード類。
  - `libs/web-serial` : `@gurezo/web-serial-rxjs` のラッパー + 接続状態管理（RxJS/Signals）+ ブラウザ/デバイス判定ロジック。
  - `libs/unsupported-browser` : 非対応ブラウザ用のスタンドアロン画面コンポーネント。
  - `libs/page-not-found` : 404 画面コンポーネント。
  - `libs/console` : `/console` 全体のレイアウト・ルート構成（ヘッダツールバー、左右ナビなど）。
  - `libs/chirimen-panel` : プロトタイピング中央パネル（ターミナル + エディタ + ピン画像）UI コンテナ。
  - `libs/editor` : Monaco エディタのラップコンポーネント、保存/フォーマット API。
  - `libs/wifi` : Wi-Fi リスト取得・設定・再起動コマンド送信と対応 UI。
  - `libs/i2cdetect` : i2c detect コマンド実行と結果表示 UI。
  - `libs/example` : サンプル一覧データ管理 + JS ロード + 回路図表示 UI。
- **新規追加候補 libs**
  - `libs/file-manager` : フォルダツリー表示、右クリックメニュー、D&D によるファイル操作 API & UI。
  - `libs/chirimen-setup` : chirimen setup シェル用のコマンドシーケンス実行 & 進捗管理 UI。
  - `libs/remote` : リモートアプリ一覧・状態取得と実行/停止制御 UI。
- **依存関係のガイドライン**
  - `apps/dashboard` → feature libs (`console`, `unsupported-browser`, `page-not-found` 等) のみ依存。
  - feature libs (`console`, `wifi`, `example` 等) → infrastructure libs (`web-serial`, `shared/ui`, `dialogs`, `shared/guards`) に依存。
  - 横方向依存は最小限にし、UI 専用 libs（`shared/ui`, `dialogs`）を通じて見た目を共有。

### 反映内容のポイント

**2. Nx ライブラリ構成の整理・役割定義** を、以下の方針で読み替えてください。

- **依存関係の前提を修正**
  - `apps/dashboard` → `libs/console` / `libs/unsupported-browser` / `libs/page-not-found`
  - `libs/console` → `libs/editor`（エディタ画面の直接利用）
  - `libs/editor` → `libs/web-serial`（保存時に Web Serial 経由で Raspbian OS に書き込み）
  - `libs/chirimen-panel`（ある場合） → `libs/editor`, `libs/web-serial`（ターミナル + エディタのレイアウト担当）
- それ以外の feature libs（`wifi`, `i2cdetect`, `example`, `remote`, `chirimen-setup`, `file-manager` など）は、引き続き `libs/console` から利用する形にする。

---

### 差し替え用 mermaid（`2. Nx ライブラリ構成の整理・役割定義`）

プラン内の mermaid を、以下に差し替えてください。

```mermaid
flowchart LR
  appDashboard["apps/dashboard"]

  sharedUi["libs/shared/ui"]
  dialogs["libs/dialogs"]
  guards["libs/shared/guards"]
  webserial["libs/web-serial"]

  consoleLib["libs/console"]
  panel["libs/chirimen-panel"]
  editorLib["libs/editor"]
  wifiLib["libs/wifi"]
  i2cLib["libs/i2cdetect"]
  exampleLib["libs/example"]
  unsupportedLib["libs/unsupported-browser"]
  pnfLib["libs/page-not-found"]
  remoteLib["libs/remote (new)"]
  setupLib["libs/chirimen-setup (new)"]
  fileMgrLib["libs/file-manager (new)"]

  appDashboard --> consoleLib
  appDashboard --> unsupportedLib
  appDashboard --> pnfLib

  consoleLib --> editorLib
  consoleLib --> wifiLib
  consoleLib --> exampleLib
  consoleLib --> remoteLib
  consoleLib --> i2cLib
  consoleLib --> setupLib
  consoleLib --> fileMgrLib
  consoleLib --> panel

  editorLib --> webserial

  panel --> editorLib
  panel --> webserial

  wifiLib --> webserial
  wifiLib --> dialogs

  i2cLib --> webserial

  exampleLib --> editorLib

  consoleLib --> sharedUi
  consoleLib --> guards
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
```

---

### 3. 画面単位の責務分担とコンポーネント設計方針

- **接続トップ (`/`)**
  - `apps/dashboard` 直下のコンテナコンポーネントとして実装し、`libs/web-serial` のサービスを注入してブラウザ・デバイス判定と接続処理を行う。
  - UI 部分は `libs/shared/ui` のボタンやフォームコンポーネントを再利用。
- `**/console` シェル
  - ルートコンポーネントは `libs/console` のコンポーネントに集約し、ヘッダツールバー、左/右ナビのレイアウトとタブ切り替えロジックのみを持つ。
  - 実際の機能（ターミナル/エディタ/Wi-Fi/etc.）は対応する feature libs に分離し、`<router-outlet>` またはタブ切り替えで表示。
- **ターミナル & エディタ**
  - `libs/chirimen-panel` はレイアウトと UI 状態（どのタブがアクティブか、分割方向など）に専念。
  - Web Serial 経由のコマンド送受信は `libs/web-serial` のサービス、エディタ操作は `libs/editor` のサービス/コンポーネントを利用。
- **Wi-Fi / i2c detect / setup / remote / examples**
  - それぞれ専用 lib 内でフォーム・テーブル・実行ボタンなどの UI と、Web Serial 越しのコマンド発行ロジックを完結させる。
  - エラー/確認は `libs/dialogs`、レイアウトは `libs/shared/ui` に寄せ、`apps/dashboard` からはほぼルーティングと依存注入のみで使える形にする。

---

### 4. 実装ステップ（高レベル）

- **ステップ 1: ルーティング構成の確立**
  - `AppRoutingModule` で `/`, `/console`, `/unsupported-browser`, `/not-found` ルートを定義。
  - `/console` を lazy loaded module とし、`libs/console` 内の routing module に `/console/` の子ルートを移管。
  - `libs/shared/guards` のガードを `/console/` に適用。
- **ステップ 2: 既存 libs の役割反映と依存の整理**
  - 各 lib の `public-api.ts` を整理し、用途に応じたモジュール/コンポーネントをエクスポート。
  - 不要な循環依存があれば `web-serial` や `shared/ui` に切り出して解消。
- **ステップ 3: 不足機能用 libs の追加設計**
  - `libs/file-manager`, `libs/chirimen-setup`, `libs/remote` について、最小限の API と主要コンポーネント構成を Nx generator でスキャフォールドし、段階的に実装を追加。
- **ステップ 4: 画面ごとの UX 調整**
  - 接続フロー（ブラウザ判定 → デバイス判定 → ログイン → タイムゾーン/時刻設定）を 1 画面またはウィザード形式で実装し、エラーや進捗表示を `shared/ui`/`dialogs` で統一。
  - `/console` 内のツールバーやナビゲーションの一貫性を保つため、`libs/console` にパンくず・タブ状態管理を集約。
- **ステップ 5: Storybook/テスト整備（任意だが推奨）**
  - UI 中心の libs（`shared/ui`, `dialogs`, `console`, `chirimen-panel` など）に対して Storybook ストーリーを追加し、状態の組み合わせを確認しやすくする。
  - コマンド実行系 libs には、Web Serial 部分をモック化したユニットテストを追加し、リグレッションを防止。
