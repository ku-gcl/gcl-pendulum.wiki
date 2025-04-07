
## 開発環境のセットアップ
### VSCodeでのSSH
自分のPCにVisual Studio Codeをインストールし、`Remote SSH`を使用できるようにする。

- [SSH Setup](https://github.com/ku-gcl/gcl-pendulum/wiki/SSH-Setup)
- [Visual Studio Code で Remote SSH する。](https://qiita.com/nlog2n2/items/1d1358f6913249f3e186)


## プログラムのセットアップ
### Raspberry Piのセットアップ
[Raspberry Pi Setup](https://github.com/ku-gcl/gcl-pendulum/wiki/Raspberry-Pi-Setup)を参考に、Raspberry Piのセットアップを行う。

### Raspberry Piへの接続
Raspberry Piをモニターに接続し、起動します。

### パッケージの更新
起動したら、ターミナルを開き、以下のコマンドを実行していきます。

まずパッケージを更新します。
以下のコマンドを実行し、パッケージを更新してください。
更新が多いと、10~20分ほど時間がかかるかもしれません。
大人しく待ちましょう。

> [!IMPORTANT]
> これをやらないと、以下の手順が正常に実行できない恐れがあります。必ず実行してください。
> 実行にはインターネットに接続しておく必要があります。

```bash
sudo apt update
sudo apt upgrade -y
```

### gitのインストール

```bash
sudo apt install git
```
インストール後、以下のコマンドを実行します。
ただし、YOUR_GIT_USERNAME, YOU_EMAILには自分の情報を入れてください。

```bash
git config --global user.name "YOUR_GIT_USERNAME"
git config --global user.email "YOUR_EMAIL"
```

例

```bash
git config --global user.name "hoge"
git config --global user.email "hoge@gmail.com"
```


### プログラムのclone
下記コマンドを実行し、プログラムをクローンします。

```bash
cd ~/
git clone https://github.com/ku-gcl/gcl-pendulum.git
```

### ホームディレクトリの修正

下記コマンドでホームディレクトリを確認してください。

```bash
cd && pwd
# /home/ubuntu    ←これを使用
```

このとき、ホームディレクトリが`/home/ubuntu`の場合は、この後の修正を行う必要はありません。
もし、ホームディレクトリが`/home/ubuntu`でない場合は、以下の手順でプログラムの修正を行ってください。

<details>
<summary>ホームディレクトリの修正箇所</summary>

#### src/config.cppの修正
src/config.cppの19行目あたりの`BASE_DIR`を修正してください。

```src/config.cpp
// フォルダ名は最後に"/"を付けること
const std::string BASE_DIR = "/home/ubuntu/gcl-pendulum";   // ←この/home/ubuntuの部分を自分のホームディレクトリに変更
const std::string LOG_DATA_DIR = BASE_DIR + "/data/";
const std::string PARAM_DATA_DIR = BASE_DIR + "/param/gain.txt";

```

<!-- #### 1. Tools/pendulum.serviceの修正
pendulum.serviceの下記の部分を変更してください。

```pendulum.service
[Unit]
Description=Execution pendulum auto start script
# After=network.target

[Service]
ExecStart=/usr/bin/python3 pendulum_auto_start_script.py
# 下↓の「/home/ubuntu」の部分を自分のホームディレクトリに変更すること
WorkingDirectory=/home/ubuntu/gcl-pendulum/Tools

[Install]
WantedBy=multi-user.target
```

#### 2. Tools/pendulum_auto_start_script.pyの修正

Tools/pendulum_auto_start_script.pyの9行目あたりの`BASE_DIR`変数を修正してください。

```Tools/pendulum_auto_start_script.py
import time
import RPi.GPIO as GPIO
import os
import subprocess
import signal

# you should set the location of the bin folder
# Since the auto-start script is not executed with User=ubuntu, hardcode BASE_DIR as "/home/ubuntu".
# 下↓の`/home/ubuntu`の部分を自分のホームディレクトリに変更すること。
BASE_DIR = "/home/ubuntu/gcl-pendulum/bin/"
```
-->


</details>


***


### `setup.sh`の実行
`setup.sh`を実行し、必要なライブラリをインストールするとともに、自動起動スクリプトを設定します。
以下のコマンドで`setup.sh`を実行します。

```bash
cd ~/gcl-pendulum
source Tools/setup.sh
```

`setup.sh`では、以下の操作を実行しています。
- 必要なライブラリのインストール
    - ssh
    - net-tools
    - g++ make
    - pigpiod
- 自動起動スクリプトの設定
    - pigpiod.service
    - pendulum.service（ボタン動作を監視するスクリプト）
- C++コードのコンパイル

### Pythonパッケージのインストール
次に、以下のコマンドで、シミュレーションに必要なPythonパッケージ（numpy, matplotlib, pandas, control）をインストールします。
Raspberry Piの場合は、以下のコマンドでインストールしてください。
Raspberry Piの場合、`pip`で`pandas`をインストールすると、非常に時間がかかったため、`apt-get`を使用してインストールします。

#### Raspberry Piの場合

```bash
cd ~/gcl-pendulum
source Tools/requirements.sh
```

<details>
<summary><h4>PCの場合（ここを押すとコマンドが開きます）</h4></summary>
その他、デスクトップPCでは以下のコマンドでインストールしてください。

```bash
# その他、デスクトップPCの場合

sudo apt-get update
sudo apt install -y python3-pip

cd ~/gcl-pendulum/Tools
pip3 install -r requirements.txt
```
</details>


インストールが終了したら、以下のコマンドで再起動してください。

```bash
sudo reboot
```

## 電源ライトを点滅させるように変更

Raspberry Piのデフォルトでは、赤の電源ライトは起動時もシャットダウン後も常時点灯しています。
モニタなしでRaspberry Piを使用している場合、起動しているのかシャットダウンしているのかわからないことが多々あるため、
電源ライト（赤）を点滅させたい場合は、以下の手順にしたがって変更してください。

```bash
sudo nano /boot/firmware/config.txt
```

config.txt を編集

```config.txt

...

[all]
# Enable the audio output, I2C and SPI interfaces on the GPIO header. As these
# parameters related to the base device-tree they must appear *before* any
# other dtoverlay= specification
dtparam=audio=on
dtparam=i2c_arm=on
dtparam=spi=on

######### これを追加 ##############
# turn power LED into heartbeat
dtparam=pwr_led_trigger=heartbeat
#################################

```

再起動

```bash
sudo reboot
```

## プログラムを変更したら

C++プログラムを変更したら、コンパイルし直さないといけません。
変更後は以下のコマンドを実行し、再度コンパイルし直してください。

```bash
sudo mkdir -p /usr/local/bin/gcl-pendulum
sudo g++ -std=c++17 -o /usr/local/bin/gcl-pendulum/PENDULUM ~/gcl-pendulum/src/*.cpp -lpigpiod_if2 -lrt -pthread
sudo g++ -o /usr/local/bin/gcl-pendulum/PENDULUM_CLEANUP ~/gcl-pendulum/Tools/cleanup.cpp -lpigpiod_if2 -lrt
```


使用しているGCCのバージョンは、9.4.0で、GCCが7.1以上だと、`nlohmann`のWarningがたくさん出るので、コンパイル時に`-Wno-psabi`をつけるとWarningを非表示にしてくれる。

```bash
sudo g++ -std=c++17 -o /usr/local/bin/gcl-pendulum/PENDULUM ~/gcl-pendulum/src/*.cpp -lpigpiod_if2 -lrt -pthread -Wno-psabi
```

参考: [C++でjsonデータを取り扱う](https://elsammit-beginnerblg.hatenablog.com/entry/2021/07/17/205235)


## gitの操作
### プログラムを修正した場合

プログラムを修正したら、GitHubに変更を反映します。

```bash
cd ~/gcl-pendulum
git add .
git commit -m "COMMIT_MESSAGE"    # COMMIT_MESSAGEには、修正内容を書いて下さい
git push origin master
```

### プログラムの修正を反映する場合

他の人がGitHubに修正を投げた際、他の機器では、その修正をGitHubを通して反映することができます。
以下のコマンドを実行して修正を反映します。

```bash
cd ~/gcl-pendulum
git pull origin master
```

