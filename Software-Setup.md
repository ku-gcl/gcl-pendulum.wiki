## Raspberry Piの初期設定
### Ubuntuのインストール

### 固定IP化
GCLの研究室のWi-Fiを使用する場合は、以下の設定で固定IP化することができる。

- Raspberry Piを起動し、Ubuntu立ち上げる。
- GUIから、手動でWi-Fiにつなげる。
- Wi-Fiに接続されたら、UbuntuのSettingsを開き、Wi-Fiページを開く。
- 接続中のWi-Fiの右側にある歯車マークを押す。
- IPv4を開き、以下の設定を書き込む

> [!IMPORTANT]
> 使用するWi-Fi環境によって、設定できるIPアドレスの範囲や、Gateway、DNSは変わります。お手持ちのPCで確かめて設定してください。

```
Address: 192.168.1.201 （所望のip）
Netmask: 255.255.255.0
Gateway: 192.168.1.1
DNS: 192.168.1.1
```

<img src="https://github.com/user-attachments/assets/71f3afc0-3f9f-47af-bd34-34b4aa6a25de" width="50%" />

- その後、再起動し、IPアドレスが設定したアドレスになっているか確認。

> [!NOTE]
> [Raspberry pi ubuntu ip固定をする](https://qiita.com/saturnus141421356/items/f2984edaed7d6cf4462b)のように、netplanを使用し固定IP化する方法もあります。しかし、複数のWi-Fiを使用する場合、Wi-Fiごとに固定IPを設定したのですが、その方法が分からなかったため、今回はGUIを使用して固定IPを設定しました。

### SDバックアップイメージの作成方法

### SSH


## 開発環境のセットアップ
### VSCodeでのSSH


## プログラムのセットアップ
### プログラムのclone
### ライブラリのインストール
### shを実行して自動起動スクリプト設定
    - pigpiod
    - auto-start-pendulum
    - （固定IPもいずれは自動で行いたい）
### プログラムのコンパイル





