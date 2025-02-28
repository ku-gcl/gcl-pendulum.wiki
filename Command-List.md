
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




# その他使用するかもしれないコマンド

## C++コードのプロセスを終了

```bash
# 実行
sudo /home/ubuntu/gcl-pendulum/bin/PENDULUM

# 終了
ps aux | grep PENDULUM
sudo killall -9 PENDULUM
sudo /home/ubuntu/gcl-pendulum/bin/PENDULUM_CLEANUP
```

## ボタン動作の内容を記述したファイルを実行

```bash
python3 /home/ubuntu/gcl-pendulum/Tools/pendulum_auto_start_script.py
```

`python`ではなく、`python3`を使用すること。
`python`を使うと、GPIO ピンの ON/OFF が動作しなくなる。

