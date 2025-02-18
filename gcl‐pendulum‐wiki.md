# gcl-pendulum

GCLで作成した倒立振子のWiki

## 要件
- Ubuntu 20.04 running on Raspberry Pi 4B
- with 32GB SD card

## 使用ライブラリ
- g++
- pigpio


# Setup

## クローン

```bash
cd ~/
git clone https://github.com/ku-gcl/gcl-pendulum.git
```

## TODO: 必要なライブラリのインストール
- pigpiod
- g++


## 自動起動スクリプトの設定

```bash
cd ~/gcl-pendulum
sudo cp Tools/pendulum.service /etc/systemd/system/
sudo systemctl daemon-reload

# 自動起動の有効化
sudo systemctl enable pendulum.service

# 自動起動の確認
sudo systemctl status pendulum.service

# 開始/停止
sudo systemctl start pendulum.service
sudo systemctl stop pendulum.service
```


## pigpiod.service を編集

[pigpio Daemon の Option](https://abyz.me.uk/rpi/pigpio/pigpiod.html)

```bash
cd ~/gcl-pendulum
sudo cp Tools/pigpiod.service /etc/systemd/system/pigpiod.service
sudo systemctl daemon-reload
sudo systemctl enable pigpiod.service
```





## コンパイルコマンド

コードを編集したらコードをコンパイルする。

### src
ソースコード内では、csv出力するフォルダがあるか確認するためにfilesystemを使用している。
filesystemはC++17からサポートだが、デフォルトのコンパイラはC++14なので、c++のバージョンをc++17に指定してコンパイルする。

```bash
# コンパイル
g++ -std=c++17 -o /home/ubuntu/gcl-pendulum/bin/PENDULUM /home/ubuntu/gcl-pendulum/src/*.cpp -lpigpiod_if2 -lrt -pthread

# 実行
/home/ubuntu/gcl-pendulum/bin/PENDULUM

/home/ubuntu/gcl-pendulum/bin/PENDULUM_CLEANUP
```


## 電源ライトを点滅させるように変更

```bash
sudo nano /boot/firmware/config.txt
```

config.txt を編集

```config.txt

...

# turn power LED into heartbeat
dtparam=pwr_led_trigger=heartbeat

```

再起動

```bash
sudo reboot
```


# その他使用するかもしれないコマンド

## C++コードのプロセスを終了

```bash
# 実行
sudo /home/ubuntu/PENDULUM

# 終了
ps aux | grep PENDULUM
sudo killall -9 PENDULUM
sudo /home/ubuntu/PENDULUM_CLEANUP
```

## ボタン動作の内容を記述したファイルを実行

```bash
python3 /home/ubuntu/pendulum_pj/pendulum_test/Tools/pendulum_auto_start_script.py
```

`python`ではなく、`python3`を使用すること。
`python`を使うと、GPIO ピンの ON/OFF が動作しなくなる。



# 使用方法

## スイッチ動作
* 黒ボタン（左）： GPIO9、SW1
* 黄色ボタン（右）：GPIO10、SW2

<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/d95460ff-b924-406c-ba38-786232969b6f/f0939f25-5bd5-4be0-8e7e-8a49a0e5cd5f/IMG_4214.jpeg" alt="IMG_4214.jpeg"></p>

内容 | 動作
-- | --
黄色ボタンを2秒押す | 制御スタート
振子動作中に黄色ボタンを押す | 振子プログラムを終了し、クリーンアップスクリプトを実行
黄色ボタン＆黒ボタンの両方を2秒押す | システムのシャットダウン

