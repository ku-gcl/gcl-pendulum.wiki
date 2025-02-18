# gcl-pendulum

GCLで作成した倒立振子のWiki

## 要件
- Ubuntu 20.04 running on Raspberry Pi 4B
- with 32GB SD card

## 使用ライブラリ
- g++
- pigpio


# 初期設定

## クローン

```bash
cd ~/
git clone https://github.com/ku-gcl/gcl-pendulum.git
```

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


## pigpiod.service を編集

[pigpio Daemon の Option](https://abyz.me.uk/rpi/pigpio/pigpiod.html)

```bash
sudo touch /etc/systemd/system/pigpiod.service
sudo nano /etc/systemd/system/pigpiod.service
```

```
[Unit]
Description=Daemon required to control GPIO pins via pigpio
[Service]
#ExecStart=/usr/local/bin/pigpiod -l -m #Disable alerts
ExecStart=/usr/local/bin/pigpiod -s 1 -m #Disable alerts
ExecStop=/bin/systemctl kill pigpiod
Type=forking

[Install]
WantedBy=multi-user.target
```

```
[Unit]
Description=Execution pendulum auto start script
# After=network.target <-- 不要

[Service]
ExecStart=/usr/bin/python3 pendulum_auto_start_script.py
WorkingDirectory=/home/ubuntu/pendulum_pj/pendulum_test

[Install]
WantedBy=multi-user.target
```

```bash
sudo killall pigpiod
sudo systemctl status pigpiod
```

