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

```mermaid
flowchart LR
  apps[apps/console]

  subgraph shared[shared]
    guards[shared/guards]
    sui[shared/ui]
    sutil[shared/util]
    stypes[shared/types]
  end

  subgraph connection[connection]
    connectF[connect/feature]
    connectUI[connect/ui]
    connectU[connect/util]
    wsDA[web-serial/data-access]
    wsState[web-serial/state]
    wsUtil[web-serial/util]
    unsupported[unsupported-browser]
  end

  subgraph shell[shell]
    shellF[console-shell/feature]
    shellUI[console-shell/ui]
    shellU[console-shell/util]
  end

  subgraph features[features]
    terminalF[terminal/feature]
    terminalUI[terminal/ui]
    terminalU[terminal/util]

    editorDA[editor/data-access]
    editorF[editor/feature]
    editorUI[editor/ui]
    editorU[editor/util]

    exampleDA[example/data-access]
    exampleF[example/feature]
    exampleUI[example/ui]
    exampleU[example/util]

    fileDA[file-manager/data-access]
    fileF[file-manager/feature]
    fileUI[file-manager/ui]
    fileU[file-manager/util]

    wifiDA[wifi/data-access]
    wifiF[wifi/feature]
    wifiUI[wifi/ui]
    wifiU[wifi/util]

    setupDA[setup/data-access]
    setupF[setup/feature]
    setupUI[setup/ui]
    setupU[setup/util]

    remoteDA[remote/data-access]
    remoteF[remote/feature]
    remoteUI[remote/ui]
    remoteU[remote/util]

    i2cDA[i2cdetect/data-access]
    i2cUI[i2cdetect/ui]
    i2cU[i2cdetect/util]

    pinF[pin-assign-panel/feature]
    pinUI[pin-assign-panel/ui]
    pinU[pin-assign-panel/util]

    dialogsF[dialogs/feature]
    dialogsUI[dialogs/ui]
    dialogsU[dialogs/util]
  end

  apps --> guards
  apps --> connectF
  apps --> unsupported
  apps --> shellF

  connectF --> connectUI
  connectF --> connectU
  connectF --> wsDA
  connectF --> wsState
  connectF --> wsUtil
  connectF --> dialogsF
  connectF --> sui
  connectF --> sutil
  connectF --> stypes

  shellF --> shellUI
  shellF --> shellU
  shellF --> terminalF
  shellF --> editorF
  shellF --> exampleF
  shellF --> fileF
  shellF --> wifiF
  shellF --> setupF
  shellF --> remoteF
  shellF --> pinF
  shellF --> dialogsF
  shellF --> sui
  shellF --> sutil
  shellF --> stypes

  terminalF --> terminalUI
  terminalF --> terminalU
  terminalF --> wsDA
  terminalF --> wsState

  editorF --> editorUI
  editorF --> editorU
  editorF --> editorDA
  editorF --> wsDA
  editorF --> stypes

  exampleF --> exampleUI
  exampleF --> exampleU
  exampleF --> exampleDA
  exampleF --> editorF
  exampleF --> fileF
  exampleF --> stypes

  fileF --> fileUI
  fileF --> fileU
  fileF --> fileDA
  fileF --> wsDA
  fileF --> stypes

  wifiF --> wifiUI
  wifiF --> wifiU
  wifiF --> wifiDA
  wifiF --> wsDA
  wifiF --> dialogsF

  setupF --> setupUI
  setupF --> setupU
  setupF --> setupDA
  setupF --> wsDA
  setupF --> dialogsF

  remoteF --> remoteUI
  remoteF --> remoteU
  remoteF --> remoteDA
  remoteF --> wsDA
  remoteF --> dialogsF

  i2cUI --> i2cU
  i2cUI --> i2cDA
  i2cDA --> wsDA

  pinF --> pinUI
  pinF --> pinU
  pinF --> stypes

  dialogsF --> dialogsUI
  dialogsF --> dialogsU

  guards --> wsUtil
```
