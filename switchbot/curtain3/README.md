# SwitchBot カーテン3

SwitchBot カーテン3 を Nature Remo の機器拡張マクロで操作するマクロです。

## マクロ

| ファイル | 動作 | コマンド |
| --- | --- | --- |
| [open.xml](open.xml) | 開ける | `570F4501010100` |
| [close.xml](close.xml) | 閉める | `570F4501010164` |
| [stop.xml](stop.xml) | 止める | `570F45010001` |

ボタンに入れる URL の例:

```
https://github.com/handlename/nature-home-device-extension-macros/blob/main/switchbot/curtain3/open.xml
```

## しくみ

- サービス `cba20d00-224d-11e6-9fb8-0002a5d5c51b` のキャラクタリスティック `cba20002-224d-11e6-9fb8-0002a5d5c51b` にコマンドを書き込みます (応答ありの書き込み `WRITE_REQUEST`)
- 各マクロは単体用のコマンドを 1 つだけ送ります。コマンドは [pySwitchbot](https://github.com/sblibs/pySwitchbot/blob/master/switchbot/devices/curtain.py) の単体用のものです
- pySwitchbot のように連結用のコマンド (`570F450105FF..`) を続けて送ると、閉めるが動きませんでした。単体で送るとどちらのコマンドでも動きます
- 最後のバイトが位置 (0x00〜0x64 = 0〜100%) です。たとえば `570F4501010132` で 50% の位置に動きます

## 注意

- SwitchBot アプリで機器にパスワードを設定すると暗号化が必要になり、これらのマクロでは動きません
- SwitchBot アプリが機器に BLE 接続していると Remo から接続できないことがあります

## 仕様の出典

- [SwitchBot Curtain 3 BLE API](https://github.com/OpenWonderLabs/SwitchBotAPI-BLE/blob/latest/devicetypes/curtain3.md)
