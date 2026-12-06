---
title: "Raspberry Pi 5でLチカをする"
emoji: "💡"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["RaspberryPi", "電子工作", "初心者向け"]
published: false
---

## 本稿の目的

[前回の記事](https://zenn.dev/rinpe/articles/rapael-kit-1)では、Raphael Ultimate Kit を使ってブレッドボードと GPIO拡張ボードのセットアップを行いました。

今回はいよいよ **Lチカ**（LEDの点滅）を実際にやってみます。回路の組み方から Python コードの実行まで解説します。

## 前提

- Raspberry Pi 5 を所持している
- Raspberry Pi へ SSH 接続ができる状態である
- 前回の記事の手順が完了している（GPIO拡張ボードがブレッドボードに刺さり、Raspberry Pi と接続済み）

## 1. 今回必要な部品

今回は以下の 3 種類の部品をキットから取り出します。

### ジャンパーワイヤー（オス-オス）

GPIO拡張ボードのピンとブレッドボードを繋ぐためのワイヤーです。

![ジャンパーワイヤー](/images/raphael-kit-2/jumper_wires.jpg)
*キットには M/M（オス-オス）、M/F（オス-メス）、F/F（メス-メス）の 3 種類が入っている。今回は M/M（Jump Wire M/M）を使う。*

### 抵抗（220Ω）

LEDに流れる電流を制限し、LEDが壊れないようにするための部品です。Raspberry Pi の GPIO ピンから 3.3V が出力されるため、LED を直接繋ぐと過電流で壊れてしまいます。

![抵抗器](/images/raphael-kit-2/resistors.jpg)
*今回使うのは 220Ω の抵抗。パッキングリストに「Resistor(220Ω) 30pcs」と書いてある袋の中に入っている。*

抵抗の値はカラーコードで識別できます。220Ω の場合は「赤・赤・茶・金」の 4 本線です。

### LED（5mm）

今回点滅させる発光部品です。足の長さで極性（プラス・マイナス）が決まっており、**長い足が陽極（アノード、+）、短い足が陰極（カソード、−）**です。

## 2. 回路を組む

### 回路図を確認する

以下の回路図を参考に回路を組みます。

![Lチカの回路図](/images/raphael-kit-2/blinking_led_circuit.jpg)
*出典: [1.1.1 Lチカ — SunFounder Raphael Kit](https://docs.sunfounder.com/projects/raphael-kit/ja/latest/python_pi5/pi5_1.1.1_blinking_led_python.html)*

接続の流れは以下です。

```text
GPIO17 → LED（陽極）→ LED（陰極）→ 抵抗（220Ω）→ GND
```

### 回路を接続する

1. **GPIO17 と LED の陽極（長い足）を繋ぐ**
   - ジャンパーワイヤーで GPIO拡張ボードの `GPIO17` ピンとブレッドボードの任意の列を繋ぐ
   - LED の陽極（長い足）をその列に挿す

2. **LED の陰極（短い足）と抵抗を繋ぐ**
   - LED の陰極（短い足）をブレッドボードの別の列に挿す
   - 抵抗の一方をその列に挿す（同じ行の穴なら内部でつながる）

3. **抵抗と GND を繋ぐ**
   - 抵抗のもう一方をブレッドボードの別の列に挿す
   - ジャンパーワイヤーで GPIO拡張ボードの `GND` ピンとその列を繋ぐ

完成するとこのような状態になります。

![回路の完成状態](/images/raphael-kit-2/complete.jpg)
*GPIO17（青線）と GND（黒線）にジャンパーワイヤーを繋ぎ、LED と抵抗をブレッドボードに挿した状態。*

:::message
**LEDの向きに注意**

LEDの陽極（長い足）と陰極（短い足）を逆に挿すと光りません。向きが合っているか確認してから進みましょう。
:::

## 3. コードをダウンロードする

SunFounder の公式リポジトリに各プロジェクトのサンプルコードが用意されています。Raspberry Pi に SSH 接続し、以下のコマンドでダウンロードします。

```bash
cd ~/
git clone https://github.com/sunfounder/raphael-kit.git --depth 1
```

Lチカのコードは `python-pi5/` ディレクトリに入っています。

```bash
cat ~/raphael-kit/python-pi5/1.1.1_BlinkingLed_zero.py
```

```python
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    while True:
        led.on()
        print('...LED ON')
        sleep(0.5)
        led.off()
        print('LED OFF...')
        sleep(0.5)
except KeyboardInterrupt:
    pass
```

### コードの解説

| コード | 説明 |
| --- | --- |
| `from gpiozero import LED` | GPIO を操作するライブラリをインポート。Raspberry Pi OS に標準搭載。 |
| `led = LED(17)` | GPIO17 に接続された LED オブジェクトを作成 |
| `led.on()` | GPIO17 を HIGH（3.3V）にして LED を点灯 |
| `led.off()` | GPIO17 を LOW（0V）にして LED を消灯 |
| `sleep(0.5)` | 0.5 秒待機 |
| `except KeyboardInterrupt` | Ctrl+C で安全に終了できるようにする |

## 4. 実行する

```bash
cd ~/raphael-kit/python-pi5
python3 1.1.1_BlinkingLed_zero.py
```

実行すると、ターミナルに以下のようなログが流れ、LED が 0.5 秒ごとに点滅します。

```text
...LED ON
LED OFF...
...LED ON
LED OFF...
```

**停止するには `Ctrl+C`** を押します。

![LEDが点灯している様子](/images/raphael-kit-2/led_on.jpg)
*実際に LED が点灯している状態。Lチカ成功！*

## あとがき

これで Raspberry Pi 5 と Raphael Kit を使った Lチカが完成しました。

LED、抵抗、ジャンパーワイヤーの 3 つを組み合わせるだけで、GPIO ピンの操作と電子回路の基礎を体験できます。次回は LED 以外のセンサーやモジュールを使った工作に挑戦してみます。

## 参考

- [1.1.1 Lチカ — SunFounder Raphael Kit](https://docs.sunfounder.com/projects/raphael-kit/ja/latest/python_pi5/pi5_1.1.1_blinking_led_python.html)
- [コードのダウンロード — SunFounder Raphael Kit](https://docs.sunfounder.com/projects/raphael-kit/ja/latest/download_the_code.html)
