### レイヤー構成イメージ

```mermaid
flowchart TB
  A[shared/guards<br>入口制御]
  B[connect/*<br>接続前画面・接続初期化]
  C[console-shell/*<br>接続後 shell]
  D[feature libs<br>terminal / editor / example / wifi / setup / remote / i2cdetect / file-manager / pin-assign-panel]
  E[web-serial/*<br>シリアル通信基盤]
  F[shared/ui・shared/util・shared/types<br>共通部品 / helper / model]

  A --> B
  B --> C
  C --> D
  B --> E
  D --> E
  B --> F
  C --> F
  D --> F
```

### Nx libs 依存関係イメージ
<img width="1175" height="526" alt="graph" src="https://github.com/user-attachments/assets/c8ca4f55-1fe9-4458-b564-1085405efc70" />

