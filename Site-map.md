基本的に [PiZeroWebSerialConsole](https://github.com/chirimen-oh/PiZeroWebSerialConsole) を参考にするが積極的に構成を見直す

### Web Serail 接続前

<img width="675" height="484" alt="screencapture-localhost-4200-terminal-2026-07-18-13_10_28" src="https://github.com/user-attachments/assets/70c38b18-70a5-42dc-8417-e131906a1355" /> 


### Web Serail 接続後

<img width="675" height="484" alt="screencapture-localhost-4200-terminal-2026-07-18-13_12_54" src="https://github.com/user-attachments/assets/d573cfec-c38e-4e48-a0a6-5be776352cd4" />

- `バグ：` オートログイン


#### Action Toolbar
- `※実装済み：` I²C Detect 

#### Breadcrumb
- `※不足：` 左 navi の場所に合わせて、パンくずを生成



#### ピンアサイン表示(右 navi)
- `※実装済み：` パネルの開閉操作
- `※不足：` レスポンシブル、幅の伸縮でピンの画像も伸縮

#### ターミナル表示

- `※不足：` レスポンシブル、幅の伸縮
- `※不足：` clear コマンドでターミナルクリア
- `※不足：` logout で、接続前まで戻す


#### ファイルツリー表示（左 navi）

- `※実装済み：` パネルの開閉操作
- `※不足：` レスポンシブル、幅の伸縮
- `※不足：` コンテキストメニュー
- `バグ：` オートログイン後のファイルツリー表示

### Wifi 表示

<img width="675" height="484" alt="screencapture-localhost-4200-wifi-2026-07-18-13_15_26" src="https://github.com/user-attachments/assets/0cb07135-db6d-4cf4-b33d-7a2fa0f142f7" />

- `※不足：` レイアウト見直し
- `※不足：` SSID / Password 設定ダイアログ
- `※不足：` Wifi 設定後の再起動

### エディタ 表示

<img width="675" height="484" alt="screencapture-localhost-4200-editor" src="https://github.com/user-attachments/assets/8beb20bd-b85d-48b1-913b-dc226c4dc16f" />

> キャプチャは Editor MVP（[#804](https://github.com/gurezo/chirimen-lite-console/issues/804)）時点の参考画像。接続済みの最新 UI は実機接続後に `/editor` で確認してください。

利用手順・Save / Draft・制約・トラブルシュートはリポジトリ内の [`libs/editor/README.md`](https://github.com/gurezo/chirimen-lite-console/blob/main/libs/editor/README.md) を参照（[#816](https://github.com/gurezo/chirimen-lite-console/issues/816) / 親 [#804](https://github.com/gurezo/chirimen-lite-console/issues/804)）。

#### editor Toolbar
- `※実装済み：` Save（デバイスへの安全保存）
- `※実装済み：` Format（Monaco formatDocument）
- `※実装済み：` New File / Discard
- `※実装済み：` ファイル名・パス・言語モード・保存状態表示

#### Editor 本体 / 連携
- `※実装済み：` ファイルツリーからテキストファイルを選択して読込
- `※実装済み：` 未保存状態とローカル Draft（sessionStorage、パス単位）
- `※実装済み：` CHIRIMEN Lite 上の実ファイルへ安全に保存（一時ファイル → 検証 → mv）
- `※実装済み：` ファイル作成・名称変更・削除（ツリー / Toolbar）
- `※実装済み：` 左右パネルのレスポンシブ対応と Monaco layout 追従
- `※実装済み：` 接続状態・空状態・エラー表示
- `※実装済み：` 大容量ファイル警告（256 KiB）・上限（1 MiB）、UTF-8 / 改行コード保持
- `※実装済み：` キーボードショートカット（Save / Format）とアクセシビリティ改善
- `※不足：` ワークスペース E2E（[#815](https://github.com/gurezo/chirimen-lite-console/issues/815)）

### Example 表示

<img width="675" height="645" alt="screencapture-localhost-4200-example-2026-07-18-13_24_56" src="https://github.com/user-attachments/assets/5e5b3e96-05ce-4ef7-9236-0d567b67aac5" />

- `※不足：` 最新情報との同期

### setup 表示

<img width="675" height="484" alt="screencapture-localhost-4200-terminal-2026-07-18-13_21_51" src="https://github.com/user-attachments/assets/0f44f0f6-f61b-4e9f-a3c5-aba0e58ac424" />

- `※不足：` セットアップ実行

### forever 表示

<img width="675" height="484" alt="screencapture-localhost-4200-terminal-2026-07-18-13_20_37" src="https://github.com/user-attachments/assets/f663ae09-0f15-4edf-aca6-5fe5d324dd60" />

- `※不足：` 起動
- `※不足：` 選択を停止
- `※不足：` 全て停止
- `※不足：` 更新




