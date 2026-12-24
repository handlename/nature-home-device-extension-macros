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

| 機器 | ディレクトリ | 動作 |
| --- | --- | --- |
| SwitchBot カーテン3 | [switchbot/curtain3/](switchbot/curtain3/) | 開ける / 閉める / 止める |
| SwitchBot スマートサーキュレーター | [switchbot/smart_circulator/](switchbot/smart_circulator/) | 電源 / 風量 / モード / 首振り |

各機器のコマンドや注意点は、機器別ディレクトリの README.md を参照してください。

## マクロを追加するとき

- `<メーカー>/<機種>/<動作>.xml` に置く
- 機器固有の説明 (コマンド、注意点、仕様の出典) は `<メーカー>/<機種>/README.md` に書く
- 上の「マクロ一覧」に行を足す
