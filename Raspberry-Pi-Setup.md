## 使用するもの
- Raspberry Pi 4 Model B
- 32GB以上のmicro SD card
    - 例: [SanDisk microSD 32GB](https://www.amazon.co.jp/dp/B0B21BXZ6V)
- Ubuntu 20.04（後々の手順でServer→Desktop版にアップデート）

## Raspberry Piの初期設定
### UbuntuをSDカードにインストール
> [!IMPORTANT]
> できるだけ、ユーザー名は`ubuntu`にしてください。

1. 以下のサイトからRaspberry Pi用のSDカードフォーマッタ`Raspberry Pi Imager`をダウンロードする。
    [Raspberry Pi OS – Raspberry Pi](https://www.raspberrypi.com/software/]
1. ダウンロードが完了したら、Raspberry Pi Imagerを開く。
    <img src="https://github.com/user-attachments/assets/2c11cff6-746b-4030-a952-777482e48478" width="70%"/>
1. `デバイスを選択`から使用するRaspberry Piを選択する。
1. `OSを選択`を押し、上から5番目にある`Other genera-purpose OS`を選択。

    <img src="https://github.com/user-attachments/assets/c6eddedc-c455-4f3f-80e6-7769692a5085" width="70%" />
1. `Ubuntu`を選択。

    <img src="https://github.com/user-attachments/assets/5410587c-d27c-4749-930f-bf65059bdcbe" width="70%" />
1. `Ubuntu Server 20.04.5 LTS (64bit)`を選択。

    <img src="https://github.com/user-attachments/assets/5aa6a033-7559-4cea-934a-97613a04fa3d" width="70%" />
1. PCにSDカードを挿し、`ストレージを選択`から使用するSDカードを選択する。
1. `次へ`行き、`Would you like to apply OS customization settings?`と聞かれるので、`設定を編集する`をクリック

    <img src="https://github.com/user-attachments/assets/42a0e3b4-f1c9-4c39-8645-63972dc17cb6" width=70% />
1. 以下の設定を行う。Wi-FiのSSIDやパスワードが自分が使用するWi-FiのSSIDとパスワードに変更すること。

    <img src="https://github.com/user-attachments/assets/58c2d2cf-9ea6-47ec-a71f-0391087169fc" width="30%" />
    <img src="https://github.com/user-attachments/assets/9004ace3-f0b8-4d37-9bbe-768af5dee79f" width="30%" />
    <img src="https://github.com/user-attachments/assets/0636a714-920f-416e-adfa-236cdd88a3c9" width="30%" />

1. 設定を保存し、インストールを開始する。恐らく5分ほどでSDカードへのインストールが終了する。

### Ubuntu desktopのインストール
SDカードのインストールが終わったら、SDをRaspberry Piに挿入し、起動する。

> [!IMPORTANT]
> ネットワーク接続が必要なので、Raspberry PiにEthernet（有線）を接続しておくこと！

起動したら、以下のコマンドを実行し、Ubuntu desktopをインストールする。

```bash
# Ethernetに接続しておくこと
sudo apt update
sudo apt install -y ubuntu-desktop
```

途中、以下の表示が出てきたら、これは自動更新をしているということ。10分ほど待っておけば、終わるのでおとなしく待っておく。

```bash
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 7627 (unattended-upgr)
```

再起動したら、Ubuntu Desktopが使用できるようになる。

#### 参考
- [Raspberry PiにUbuntu 20.04をインストール](https://zenn.dev/karaage0703/articles/d99d874ff750d8)
- [ubuntu22.04でインストール系のコマンドを実行するとこうなります](https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q13270390473)

***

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
> [Raspberry pi ubuntu ip固定をする](https://qiita.com/saturnus141421356/items/f2984edaed7d6cf4462b)のように、netplanを使用し固定IP化する方法もあります。しかし、複数のWi-Fiで固定IPを設定する場合のnetplanの作成方法が分からなかったため、今回はGUIを使用して固定IPを設定しました。

### SDバックアップイメージの作成方法
TODO

