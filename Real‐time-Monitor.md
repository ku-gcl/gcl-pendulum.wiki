## 実行環境
- MATLAB 2024a

## リアルタイムでのグラフ化（MATLAB）
リアルタイムで振子の様子を描画するMATLABスクリプトを用意しています。

振子はUDP通信と呼ばれる通信方法で、常にデータをネットワーク上に送信しています。
振子と同じWi-Fi環境下であれば、どのデバイスでもデータの受信が可能で、
今回はMATLABでデータを受信し、リアルタイムで描画します。



### 内容
描画には2種類のスクリプトを用意しています。
いずれも`gcl-pendulum/Tools/udp`にあります。

| # | ファイル名 | ファイルの説明 |
| -- | -- | -- |
| 1 | pendulum_udp.m | 受信したデータをプロット |
| 2 | pendulum_udp_with2D.m | 受信したデータをプロット&振子の様子を2次元描画 |


### 実行方法
1. 上の`pendulum_udp.m`か`pendulum_udp_with2D.m`のいずれかをお手持ちのPCにインストールしたMATLABで実行します。
1. 倒立振子の制御を開始します。
1. MATLABで倒立振子のデータを受信し、描画が開始するはずです。

> [!IMPORTANT]
> このとき、振子のRaspberry PiとMATLABを実行するPCは同一のWi-Fiに接続されている必要があります。

`pendulum_udp.m`を実行した場合、以下のグラフが描画されます。

<img src="https://github.com/user-attachments/assets/c9125be6-a33f-42f4-8511-9e6eaa1b3428" width="100%" />

`pendulum_udp_with2D.m`を実行した場合は、上のグラフと同時に以下のグラフも描画されます。

<img src="https://github.com/user-attachments/assets/4b48f13d-957b-4aaa-93d8-2ea09aed19f5" width="100%" />


https://github.com/user-attachments/assets/3c2f40a2-923e-4a1a-a47b-4a87f5031252

