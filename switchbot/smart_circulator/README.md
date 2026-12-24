# SwitchBot スマートサーキュレーター

[SwitchBot スマートサーキュレーター](https://www.switchbot.jp/products/switchbot-smart-circulator-fan) を Nature Remo の機器拡張マクロで操作するマクロです。

実機での動作は未確認です。

## 対象機種

| 機種 | 対象 |
| --- | --- |
| スマートサーキュレーター (コードレスモデル W3800510 / 電源コード式モデル W3800511) | ○ |
| スマートサーキュレーター 2 Pro | × (通信の暗号化が必要なため、マクロでは操作できない) |
| スマートサーキュレーター (スタンド型) | 対象外 (コマンドの多くは共通だが、このマクロでは想定していない) |

## マクロ

| ファイル | 動作 | コマンド |
| --- | --- | --- |
| [on.xml](on.xml) | 電源を入れる | `570F410101` |
| [off.xml](off.xml) | 電源を切る | `570F410102` |
| [speed_25.xml](speed_25.xml) | 風量 25% | `570F41030219` |
| [speed_50.xml](speed_50.xml) | 風量 50% | `570F41030232` |
| [speed_75.xml](speed_75.xml) | 風量 75% | `570F4103024B` |
| [speed_100.xml](speed_100.xml) | 風量 100% | `570F41030264` |
| [mode_normal.xml](mode_normal.xml) | 通常モード | `570F41030101FF` |
| [mode_natural.xml](mode_natural.xml) | 自然風モード | `570F41030102FF` |
| [mode_sleep.xml](mode_sleep.xml) | おやすみモード | `570F41030103` |
| [mode_baby.xml](mode_baby.xml) | 赤ちゃんモード (超静音) | `570F41030104` |
| [swing_horizontal_on.xml](swing_horizontal_on.xml) | 左右の首振りを始める | `570F41020101FF` |
| [swing_horizontal_off.xml](swing_horizontal_off.xml) | 左右の首振りを止める | `570F41020102FF` |
| [swing_vertical_on.xml](swing_vertical_on.xml) | 上下の首振りを始める | `570F410201FF01` |
| [swing_vertical_off.xml](swing_vertical_off.xml) | 上下の首振りを止める | `570F410201FF02` |

ボタンに入れる URL の例:

```
https://github.com/handlename/nature-home-device-extension-macros/blob/main/switchbot/smart_circulator/on.xml
```

## しくみ

- サービス `cba20d00-224d-11e6-9fb8-0002a5d5c51b` のキャラクタリスティック `cba20002-224d-11e6-9fb8-0002a5d5c51b` にコマンドを書き込みます (応答ありの書き込み `WRITE_REQUEST`)
- 風量コマンドの最後のバイトが風量 (0x01〜0x64 = 1〜100%) です。たとえば `570F4103021E` で 30% になります

## 注意

- SwitchBot アプリで機器にパスワードを設定すると、これらのマクロでは動きません
- SwitchBot アプリが機器に BLE 接続していると Remo から接続できないことがあります
- 左右の首振りの開始は、同じコマンドを使う Home Assistant で「停止はできるが開始できない」という[報告](https://github.com/home-assistant/core/issues/148701)があります
- ナイトライトとオフタイマーは、この機種で使える BLE コマンドを確認できていないため、マクロを用意していません

## 仕様の出典

SwitchBot 公式の BLE API ドキュメントにはサーキュレーターのコマンドが載っていないため、次の実装を参照しています。

- [pySwitchbot の fan.py (`SwitchbotFan`)](https://github.com/sblibs/pySwitchbot/blob/master/switchbot/devices/fan.py)
