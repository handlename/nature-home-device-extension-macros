# nature-home-device-extension-macros

Nature Home アプリ (Nature Remo) の「機器拡張マクロ」で使うマクロ集です。
Remo から Bluetooth Low Energy (BLE) 機器を操作するための XML を置いています。

機器拡張マクロについては Nature のエンジニアブログを参照してください。

- [Nature Remo の機器拡張マクロの紹介](https://engineering.nature.global/entry/introduce-device-extension-macro)
- [マクロ XML の書き方 (nRF Connect のマクロ形式)](https://engineering.nature.global/entry/nrf-connect-macro)

## 使い方

1. Nature Home アプリで家電を追加し、「機器拡張マクロ」から対象機器をスキャンして登録する
2. 登録した家電にボタンを追加し、使いたいマクロの GitHub 上の URL を入力する

URL は次の形式で入力します (`raw.githubusercontent.com` ではなく `github.com` の `blob` URL)。

```
https://github.com/handlename/nature-home-device-extension-macros/blob/main/<path>.xml
```

アプリは公開リポジトリのファイルしか読めません。また、マクロのサイズ上限は 40KB です。

対応する Remo: Remo 3 / Remo mini 2 / Remo mini 2 Premium (ファームウェア 1.14.6 以上)、Remo Lapis (1.0.3 以上)。

## マクロ一覧

| 機器 | ファイル | 動作 |
| --- | --- | --- |
| SwitchBot カーテン3 | [switchbot/curtain3/open.xml](switchbot/curtain3/open.xml) | 開ける |
| SwitchBot カーテン3 | [switchbot/curtain3/close.xml](switchbot/curtain3/close.xml) | 閉める |
| SwitchBot カーテン3 | [switchbot/curtain3/stop.xml](switchbot/curtain3/stop.xml) | 止める |

### SwitchBot カーテン3

- サービス `cba20d00-224d-11e6-9fb8-0002a5d5c51b` のキャラクタリスティック `cba20002-224d-11e6-9fb8-0002a5d5c51b` にコマンドを書き込みます (応答ありの書き込み `WRITE_REQUEST`)
- 各マクロは単体用と連結用の 2 つのコマンドを 300ms 間隔で送ります。送り方は [pySwitchbot](https://github.com/sblibs/pySwitchbot/blob/master/switchbot/devices/curtain.py) に合わせています

| 動作 | 1 つ目 | 2 つ目 |
| --- | --- | --- |
| 開ける | `570F4501010100` | `570F450105FF00` |
| 閉める | `570F4501010164` | `570F450105FF64` |
| 止める | `570F45010001` | `570F450100FF` |

注意:

- SwitchBot アプリで機器にパスワードを設定すると暗号化が必要になり、これらのマクロでは動きません
- SwitchBot アプリが機器に BLE 接続していると Remo から接続できないことがあります

仕様の出典: [SwitchBot Curtain 3 BLE API](https://github.com/OpenWonderLabs/SwitchBotAPI-BLE/blob/latest/devicetypes/curtain3.md)

## マクロを追加するとき

- `<メーカー>/<機種>/<動作>.xml` に置く
- 上の「マクロ一覧」に行を足す
