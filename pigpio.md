## pigpioのセットアップについて

## pigpioのデーモンのオプション
pigpioのデーモン時のオプションについては[こちら](https://abyz.me.uk/rpi/pigpio/pigpiod.html)のページにまとめられています。

<img src="https://github.com/user-attachments/assets/4995b5ed-112c-4a7e-8692-ec9a85aece89" width="30%" />


今回使用するpigpioのserviceファイル[Tools/pigpiod.service](https://github.com/ku-gcl/gcl-pendulum/blob/master/Tools/pigpiod.service)です。
pigpiod.serviceを以下に示します。

```pigpiod.service
[Unit]
Description=Daemon required to control GPIO pins via pigpio
[Service]
ExecStart=/usr/local/bin/pigpiod -s 1 -m #Disable alerts
ExecStop=/bin/systemctl kill pigpiod
Type=forking

[Install]
WantedBy=multi-user.target
```

ここで、注目する部分は

```
ExecStart=/usr/local/bin/pigpiod -s 1 -m #Disable alerts
```

です。オプションとして、`-s`と`-m`を指定しています。

`-s`はsample rateで、デフォルトでは`5 [us]`ですが、`1 [us]`に上げています。
また、`-m`はDisable alerts (sampling)で、未使用時のサンプリングを行わない設定にしている？と思われます。
デフォルトでは、samplingが常にONですが、これをONにしていると、pigpiogaCPUを消費するらしいです。
詳しくは以下の記事を参考にしてください。

> [pigpioがCPUを浪費している](https://qiita.com/girlfellfromsky/items/b577b03fe52d273b328f)
> 
> さて、こちらのpigpiodですがCPU使用率が常時5~7%と高止まりになっており、Google先生にお尋ねしたところ事例によっては15%食うこともあるようです。
  原因について簡単に書かせていただきますと、pigpiodは前述の「GPIOの入力をトリガーにする機能」のため常にGPIOの状態をサンプリングしており、そちらの処理がCPUを消費しているということのようです。（ソフトウェアPWMもこちらのサンプリングに基づいて行われていると思われます。）サンプリングはデフォルトで5μsという結構早いレートで行われており、CPUを食うのも納得なのですが私が使用しているのはhardware_PWM関数のみ、感度ビンビンのサンプリングなんて必要ありません。


そこで、今回は`-m`オプションを指定しています。


## PWMの周波数
PWMの周波数は、[set_PWM_frequency](https://abyz.me.uk/rpi/pigpio/pdif2.html#set_PWM_frequency)で変更することができます。
PWMの周波数を高く設定することで、より高精度にモータ制御が行えます。
pigpioでは、PWMのSample Rateによって設定できるPWM周波数が変わるようです。
以下、[set_PWM_frequency](https://abyz.me.uk/rpi/pigpio/pdif2.html#set_PWM_frequency)から抜粋した表を示します。

| Sample Rate (us) | PWM Frequencies (Hz)                                                                 |
|------------------|--------------------------------------------------------------------------------------|
| **1**           | 40000, 20000, 10000, 8000, 5000, 4000, 2500, 2000, 1600, 1250, 1000, 800, 500, 400, 250, 200, 100, 50 |
| **2**           | 20000, 10000, 5000, 4000, 2500, 2000, 1250, 1000, 800, 625, 500, 400, 250, 200, 125, 100, 50, 25  |
| **4**           | 10000, 5000, 2500, 2000, 1250, 1000, 625, 500, 400, 313, 250, 200, 125, 100, 63, 50, 25, 13  |
| **5**           | 8000, 4000, 2000, 1600, 1000, 800, 500, 400, 320, 250, 200, 160, 100, 80, 50, 40, 20, 10  |
| **8**           | 5000, 2500, 1250, 1000, 625, 500, 313, 250, 200, 156, 125, 100, 63, 50, 31, 25, 13, 6  |
| **10**          | 4000, 2000, 1000, 800, 500, 400, 250, 200, 160, 125, 100, 80, 50, 40, 25, 20, 10, 5  |

上記のように、今回は`-s`オプションでSample rate=1 [us]にしました。
そこで、表より、最大PWM周波数の40000 Hzを使用することにします。

変数は、`src/config.h`の

```src/config.h
const int PWM_FREQ = 40000;
```
の部分で設定しており、これは`src/motor_control.cpp`で使用しています。
なお、PWM周波数の設定には、pigpioの`set_PWM_frequency`関数を使用しています。

```src/motor_control.cpp
void motor_driver_init(int pi) {
    gpio_write(pi, IN1, 0);
    gpio_write(pi, IN2, 0);
    set_PWM_frequency(pi, PWM, PWM_FREQ);
    ...
    ...
}
```


## モータ・ドライバの制御周波数

今回使用するモータ・ドライバTB67H450の
制御ロジック周波数入力範囲は、
[データシート](https://akizukidenshi.com/goodsaffix/TB67H450FNG_datasheet_ja_20190401.pdf)
より、最大400 kHzとのことでした。
なので、今回のPWM周波数`40000 Hz=40 kHz`は問題ないことがわかりました。

<img src="https://github.com/user-attachments/assets/789fe559-19ed-44a6-acc5-ae135fd8971f" width="70%" />

なお、PWM周波数を設定する際に参考になる記事があったので以下に示します。

> [TB67H450FNGを使ってDCモーターを回す – 自作マイクロマウス研修(hayashi)[9]](https://rt-net.jp/mobility/archives/22803)
> 
> モータードライバのデータシートに記載の制御ロジック周波数入力範囲が最大400kHzになっています。データシートのギリギリはあまり使用しないほうが良いので、最大値の8割を使用します。よってPWM信号の動作周波数は320kHzにします。

 

