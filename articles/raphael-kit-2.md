---
title: "WSL2からRaspberry Pi にSSH接続する"
emoji: "🔐"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["RaspberryPi", "SSH", "WSL2", "電子工作"]
published: false
---

## 本稿の目的

前回の記事では Raphael Ultimate Kit を使って Raspberry Pi と電子部品を物理的に接続しました。今回は、WSL2 環境の Windows マシンから Raspberry Pi に SSH 接続し、リモートで操作できる状態にします。

## 前提

- Raspberry Pi 5 を所持している

:::message
OS がまだインストールされていない場合は、このまま手順 1 から進めてください。すでにインストール済みの場合は手順 2 から始め、SSH が無効な場合は「接続できないときのチェックポイント」を参照してください。
:::

## 1. OS書き込み時に SSH を有効化する

Raspberry Pi OS の書き込みには **Raspberry Pi Imager** を使います。

書き込み前に「**OS カスタマイズ**」ボタンをクリックして以下を設定します。

### 「一般」タブ

- ホスト名（任意）
- ユーザー名（例: `pi`）とパスワード
- Wi-Fi 設定（無線接続する場合）
- ロケール: Japan

### 「サービス」タブ

- **SSH を有効化** にチェック
- 認証方法: パスワード認証

:::message
この画面を飛ばすと SSH が無効のまま起動してしまい、後から有効化するのに一手間かかります。SD カードを作り直す羽目にならないよう、書き込み前に必ず設定しましょう。
:::

## 2. Raspberry Pi の IP アドレスを確認する

Raspberry Pi を起動したら、IP アドレスを調べます。

モニタを接続している場合は、Raspberry Pi 側で以下を実行します。

```bash
hostname -I
```

:::details モニタなしで確認する場合

ルーターの管理画面を開き、接続端末一覧を確認します。`raspberrypi` という名前で表示されることが多いです。

または、Windows の PowerShell から以下のコマンドで Raspberry Pi のホスト名に ping を送ります。（WSL2ではないことに注意）

```powershell
ping <ホスト名>.local
```

応答が返ってくれば、表示された IP アドレスが Raspberry Pi のものです。

```text
<ホスト名>.local [192.168.x.x]に ping を送信しています
```

:::message
ホスト名は Raspberry Pi Imager の「OS カスタマイズ」で設定した値で、Raspberry Pi 上で `hostname` を実行すると確認できます。WSL2 では mDNS が使えないため、PowerShell で実行してください。
:::

:::

## 3. SSH で接続する（パスワード認証）

WSL2 のターミナルから接続します。`<Raspberry Pi のIPアドレス>` は手順 2 で確認した値に置き換えてください。

```bash
ssh pi@<Raspberry Pi のIPアドレス>
```

初回接続時は以下のメッセージが表示されます。`yes` と入力して進みます。

```text
Are you sure you want to continue connecting (yes/no)?
```

パスワードを入力してプロンプトが表示されれば成功です。

:::details 接続できないときのチェックポイント

### Connection refused

SSH が無効になっています。OS 書き込み時の設定を見直し、SD カードを作り直すのが確実です。

### No route to host / timeout

IP アドレスが間違っているか、同じネットワークにいない可能性があります。

### Permission denied

ユーザー名またはパスワードが間違っています。

:::

## 4. SSH 鍵認証を設定する

毎回パスワードを入力するのは手間なので、鍵認証に切り替えます。

### WSL2 で SSH 鍵を生成する

```bash
ssh-keygen -t ed25519 -C "pi@raspberry-pi" -f ~/.ssh/id_ed25519_raspi
```

- `-t ed25519`: 鍵の種類（ed25519 は現在推奨される方式）
- `-C`: 鍵を識別するコメント（任意）
- `-f`: 鍵ファイルの保存先

### 公開鍵を Raspberry Pi に登録する

WSL2 で実行します。

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_raspi pi@<Raspberry Pi のIPアドレス>
```

:::details ssh-copy-id が使えない場合

WSL2 で実行します。

```bash
cat ~/.ssh/id_ed25519_raspi.pub | ssh pi@<Raspberry Pi のIPアドレス> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

:::

### 鍵認証で接続できるか確認する

WSL2 で実行します。

```bash
ssh -i ~/.ssh/id_ed25519_raspi pi@<Raspberry Pi のIPアドレス>
```

パスワードなしでログインできれば成功です。

### SSH config を設定する（省略形で接続できるようにする）

毎回 `-i` オプションや IP アドレスを入力するのは手間なので、WSL2 の `~/.ssh/config` に設定を書いておきます。

```text
Host raspi
  HostName <Raspberry Pi のIPアドレス>
  User pi
  IdentityFile ~/.ssh/id_ed25519_raspi
```

設定後は WSL2 から以下のコマンドだけで接続できます。

```bash
ssh raspi
```

## 5. Raspberry Pi の IP アドレスを固定する

DHCP では起動のたびに IP アドレスが変わる可能性があるため、固定しておきます。

マンション備え付けのルーターを使っている場合など、ルーターの管理画面にアクセスできないケースがあります。そのような場合は、Raspberry Pi 側の **NetworkManager** で固定する方法が使えます。SSID 単位で設定が保存されるため、別のネットワークに繋いだときは自動的に DHCP で動作する点も利点です。

SSH で Raspberry Pi に接続し、Raspberry Pi 上でまず接続名を確認します。

```bash
nmcli connection show
# NAME 列に表示される文字列が接続名（例: "MyHomeWifi"）
```

続けて以下のコマンドを Raspberry Pi 上で順番に実行します。`"接続名"` は上で確認した値に置き換えてください。

```bash
sudo nmcli connection modify "接続名" ipv4.addresses 192.168.100.150/24
sudo nmcli connection modify "接続名" ipv4.gateway 192.168.100.1
sudo nmcli connection modify "接続名" ipv4.dns 192.168.100.1
sudo nmcli connection modify "接続名" ipv4.method manual
sudo nmcli connection down "接続名" && sudo nmcli connection up "接続名"
```

:::message
`connection down` を実行すると Wi-Fi が一時的に切断されるため、SSH 接続も同時に切れます。`&&` でつなぐことで、再接続が完了したタイミングで `connection up` が実行されます。SSH が切れても問題ありません。
:::

Raspberry Pi 上で IP アドレスが固定されたか確認します。Wi-Fi 接続の場合は `wlan0`、有線接続の場合は `eth0` を指定してください。

```bash
ip a show wlan0
# inet 192.168.100.150/24 と表示されれば成功
```

:::message
固定する IP アドレスは、DHCP の自動割り当て範囲と被らない番号にしましょう。`192.168.100.150` のように末尾が大きい番号を選ぶと競合しにくいです。
:::

## 6. 固定 IP で接続する

IP アドレスが固定されたので、WSL2 の `~/.ssh/config` の `HostName` を固定 IP に更新します。

```text
Host raspi
  HostName <固定IPアドレス>
  User pi
  IdentityFile ~/.ssh/id_ed25519_raspi
```

以降は WSL2 からこのコマンドだけで接続できます。

```bash
ssh raspi
```

## 7. Raspberry Pi をシャットダウンする

Raspberry Pi を終了するときは、電源を直接抜かず SSH 接続したまま以下を実行します。

```bash
sudo shutdown -h now
```

シャットダウンが完了すると SSH 接続が切れます。ACT LED の点滅が止まったことを確認してから電源を抜いてください。

## あとがき

これで WSL2 から Raspberry Pi にいつでも SSH 接続できる状態になりました。次回の記事では、実際に LED を点灯させていきます。

## 参考

- [SunFounder Raphael Kit 公式ドキュメント](https://docs.sunfounder.com/projects/raphael-kit/ja/latest/)
- [Raspberry Pi - Remote Access（公式）](https://www.raspberrypi.com/documentation/computers/remote-access.html)
