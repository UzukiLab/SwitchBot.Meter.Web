# SwitchBot.Meter.Web

SwitchBot 温湿度計の本体に残っている履歴を、スマホのブラウザから Bluetooth（Web Bluetooth）で直接読み出し、温度・湿度のチャートと積算温度を表示する静的ページです。サーバーは使いません。読み出したデータはブラウザの中だけで扱います。

Uzuki Lab の個人プロジェクトです（試作版）。SwitchBot 社の公式製品ではなく、同社のサポート対象外です。

- ページ: https://uzukilab.github.io/SwitchBot.Meter.Web/

## 使い方

1. Web Bluetooth に対応したブラウザでページを開く
   - Android: Chrome
   - iPhone: Safari と Chrome は非対応。Bluefy など Web Bluetooth に対応したブラウザを使う
2. 読み出す期間を選び、「温湿度計に接続して読み出す」を押して、温湿度計を選ぶ
3. 温湿度計の近くで操作する（電波が弱いと接続できません）

## 確認済みの機種

| 機種 | 記録間隔 | 確認 |
|---|---|---|
| SwitchBot 温湿度計（Meter、'T'） | 2分 | 履歴の読み出しを確認（ESP32 経由） |
| SwitchBot 防水温湿度計（Indoor/Outdoor、'w'） | 1分 | 履歴の読み出しを確認（ESP32 経由） |

ブラウザからの読み出しは、まだ実機で確認していません。

## 仕組みと注意

履歴の読み出しコマンドは公式には公開されていません。このページは、[OpenWonderLabs/python-host の issue #41](https://github.com/OpenWonderLabs/python-host/issues/41) で公開された Meter Plus の解析結果をもとに、手元の機種で動作を確かめて作っています。ファームウェアの更新などで使えなくなる可能性があります。

このページが温湿度計に送るのは読み出し用のコマンドだけで、設定や時計は変更しません。

## ライセンス

MIT License
