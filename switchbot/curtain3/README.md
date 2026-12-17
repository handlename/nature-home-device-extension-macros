# SwitchBot カーテン3

SwitchBot カーテン3 を Nature Remo の機器拡張マクロで操作するマクロです。

## マクロ

| ファイル | 動作 | 1 つ目のコマンド | 2 つ目のコマンド |
| --- | --- | --- | --- |
| [open.xml](open.xml) | 開ける | `570F4501010100` | `570F450105FF00` |
| [close.xml](close.xml) | 閉める | `570F4501010164` | `570F450105FF64` |
| [stop.xml](stop.xml) | 止める | `570F45010001` | `570F450100FF` |

ボタンに入れる URL の例:

```
https://github.com/handlename/nature-home-device-extension-macros/blob/main/switchbot/curtain3/open.xml
```

## しくみ

- サービス `cba20d00-224d-11e6-9fb8-0002a5d5c51b` のキャラクタリスティック `cba20002-224d-11e6-9fb8-0002a5d5c51b` にコマンドを書き込みます (応答ありの書き込み `WRITE_REQUEST`)
- 各マクロは単体用と連結用の 2 つのコマンドを 300ms 間隔で送ります。送り方は [pySwitchbot](https://github.com/sblibs/pySwitchbot/blob/master/switchbot/devices/curtain.py) に合わせています

## 注意

- SwitchBot アプリで機器にパスワードを設定すると暗号化が必要になり、これらのマクロでは動きません
- SwitchBot アプリが機器に BLE 接続していると Remo から接続できないことがあります

## 仕様の出典

- [SwitchBot Curtain 3 BLE API](https://github.com/OpenWonderLabs/SwitchBotAPI-BLE/blob/latest/devicetypes/curtain3.md)
