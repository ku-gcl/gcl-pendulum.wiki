## SSHの接続
振子との通信はSSH接続を使用します。
SSH接続には、VSCodeというエディタを使用します。

接続方法は、[SSH Setup](https://github.com/ku-gcl/gcl-pendulum/wiki/SSH-Setup)で説明していますので、こちらを参考に接続してください。


## ゲインの算出
gcl-pendulumのメインコードでは、ゲインを`gcl-pendulum/param/gain.json`から読み込みます。
`gain.json`の出力は下の操作で行います。

### 1. 極配置法の場合
まず、`gcl-pendulum/Tools/simulation/calc_pole_gain.py`を開きます。
そして、以下の部分に極を入力します。

```calc_pole_gain.py
# calc_pole_gain.py
from InvertedPendulum import InvertedPendulum
import numpy as np

# 極を入力
pole = np.array([0.994, 
                 0.916, 
                 0.94+0.0059496j,
                 0.94-0.0059496j])
```

以下のコマンドでプログラムを実行すると、`param/gain.json`が出力されます。

```bash
cd ~/gcl-pendulum/Tools/simulation
python3 calc_pole_gain.py
```

<details>
<summary>出力されるgain.json</summary>

```gain.json
{
    "type": "Pole",
    "Eigenvalue": [
        [
            0.994,
            0.0
        ],
        [
            0.916,
            0.0
        ],
        [
            0.94,
            0.0059496
        ],
        [
            0.94,
            -0.0059496
        ]
    ],
    "Gain": [
        34.490387823900065,
        5.46495098813985,
        0.12721639000343235,
        0.4227701033329479
    ]
}
```

</details>


### 2. LQRの場合

まず、`gcl-pendulum/Tools/simulation/calc_lqr_gain.py`を開きます。
そして、以下の部分に状態量に関する重み $Q$ と制御入力に関する重み $R$ を入力します。
ここで、状態量 $x$ は以下のベクトルで定義します。

```math
x=\begin{bmatrix}\theta_p & \dot \theta_p & \theta_w & \dot \theta_w\end{bmatrix}
```

ただし、
$\theta_p$ は振子本体の姿勢角、
$\dot \theta_p$ は振子本体の姿勢角速度、
$\theta_w$ は車輪回転角度、
$\dot \theta_w$ は車輪回転角速度
です。

したがって、 $Q$ は、 $x$ のそれぞれの要素に対応するように設定します。


```calc_lqr_gain.py
# calc_lqr_gain.py
from InvertedPendulum import InvertedPendulum
import numpy as np

# LQR のパラメータ
Q = np.diag([10, 10, 1, 1])    # theta_p, dtheta_p, theta_w, dtheta_wの順番
R = 1.0
```

以下のコマンドでプログラムを実行すると、`param/gain.json`が出力されます。

```bash
cd ~/gcl-pendulum/Tools/simulation
python3 calc_lqr_gain.py
```

<details>
<summary>出力されるgain.json</summary>

```gain.json
{
    "type": "LQR",
    "Q": [
        10,
        10,
        1,
        1
    ],
    "R": 1.0,
    "Eigenvalue": [
        [
            0.6515003045327351,
            0.0
        ],
        [
            0.9901635869481277,
            0.0
        ],
        [
            0.9439993837159053,
            0.012100305707146384
        ],
        [
            0.9439993837159053,
            -0.012100305707146384
        ]
    ],
    "Gain": [
        94.05211882668395,
        15.24690599379311,
        0.7812727861745165,
        1.2270230267847384
    ]
}
```

</details>

***

## 実験
倒立振子の動作手順については、
[動作確認](https://github.com/ku-gcl/gcl-pendulum/wiki/System-Check)で説明しています。詳細はこちらのページをご覧ください。

以下に手順を簡単に示します。
### 制御開始
1. 各ケーブルが接続されているか確認します。
    Motor1（左）のケーブルは、上側に、Motor2（右）のケーブルは下側に接続します。

    <img src="https://github.com/user-attachments/assets/6b0e1ff5-8971-4bec-a669-f1b7534b1ed8" width=30%/>
1. バッテリを入れ動作できるように準備します。
1. Motorのスイッチ（左側）をONにします。
1. RPiのスイッチ（右側）をONにします。    
1. 1分ほど待ったら、黄色のLEDが点灯します。点灯したら準備完了です。
1. 倒立振子を手で支えて立てます。このとき、装置がついている側に若干倒し気味で支えます。
1. 黄色ボタンを2秒間押すと、全てのLEDが点灯します。
1. その後、センサのキャリブレーションが始まるので、振子をできる限り動かさずに手で支えて立てます。
1. 数秒後、モータが動き始めたら手を離してください。うまくいけば、支えなしに倒立します。

> [!IMPORTANT]
> 制御終了するには、黄色ボタンを1回押してください。すぐ停止します。

### 制御終了
1. 黄色ボタンを押すと制御が終了します。
1. Raspberry Piをシャットダウンする場合は、黄色ボタンと黒色ボタンを同時に2秒間押し続けます。
1. 黄色LEDが点滅したらボタンから手を離してください。シャットダウンします。
1. Raspberry Piの赤色LEDの点滅が常時点灯に変わったら、完全にシャットダウンした合図です。
1. RPiとMotorスイッチをOFFにして全て終了です。

***


## ログデータのダウンロード
- データはCSV形式で出力されます。
- VSCodeのSSHでRaspberry Piにアクセスし、CSVデータを取得します。


## ログデータの内容
ログデータの内容は[Log Data](https://github.com/ku-gcl/gcl-pendulum/wiki/Log-Data)を参照してください。

## トラブルシューティング
<details><summary><h3>SSHが接続できない</h3></summary>
自分のPCのターミナルを開いて、以下のコマンドを実行してください。
そもそも通信できているのか確認するコマンドです。

```bash
ping 192.168.1.201 # or ping 192.168.1.202
```

以下のような応答があれば通信できています。

```bash
64 bytes from 192.168.1.32: icmp_seq=0 ttl=64 time=0.253 ms
64 bytes from 192.168.1.32: icmp_seq=1 ttl=64 time=0.163 ms
```

以下のような応答の場合は、接続できていません。

```bash
Request timeout for icmp_seq 0
Request timeout for icmp_seq 1
```

<h4>解決策</h4>

まず、あなたのPCはgcl-pendulumと同じネットワーク（703のWi-Fi）に接続されていますか？

その上で、そもそも返答がない場合は、Wi-Fiに接続されていない可能性が高いです。以下の方法で解決を試みて下さい。

- Raspberry Piをディスプレイに接続し、Wi-Fiに接続してください。
- また、gcl-pendulumのipアドレス（192.168.1.201, 202）が他の機器に使用されている場合も正常にWi-Fi接続できないため、Wi-Fiを再起動するなどしてください。

次に、以下のコマンドで、SSHの接続情報を更新してみてください。

```bash
ssh-keygen -R 192.168.1.201
# or
ssh-keygen -R 192.168.1.202
```

これで、再度VSCodeでSSH接続してみてください。
</details>

<!-- ## ログデータの解析
解析に使用するPythonスクリプトの使用方法を
[Analysis](https://github.com/ku-gcl/gcl-pendulum/wiki/Analysis)
ページにまとめています。
参考にしてください。 -->