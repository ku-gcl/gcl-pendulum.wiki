## Overview

GCLで作成した倒立振子のWikiです。

<img src="https://github.com/ku-gcl/gcl-pendulum/blob/master/document/figure/pendulum.jpg" width="70%" />

<!-- glc-pendulumの使用方法については、[Overview](https://github.com/ku-gcl/gcl-pendulum/wiki/Overview)を参照してください。-->

## 要件
- Ubuntu 20.04 running on Raspberry Pi 4B
- with 32GB SD card

## Setup
セットアップの詳細は、下記のページを参考にしてください。
1. [Hardware-Setup](https://github.com/ku-gcl/gcl-pendulum/wiki/Hardware-Setup)
1. [Raspberry-Pi-Setup](https://github.com/ku-gcl/gcl-pendulum/wiki/Raspberry-Pi-Setup)
1. [Software-Setup](https://github.com/ku-gcl/gcl-pendulum/wiki/Software-Setup)

### クローン

```bash
cd ~/
git clone https://github.com/ku-gcl/gcl-pendulum.git
```

[こちら](https://github.com/ku-gcl/gcl-pendulum/wiki/Software-Setup#%E3%83%9B%E3%83%BC%E3%83%A0%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E4%BF%AE%E6%AD%A3)
のページを参考にホームディレクトリの編集してください。
その後、以下のセットアップスクリプトを実行。

```bash
source ~/gcl-pendulum/Tools/setup.sh
```

## 実験手順
実験手順は
[Experiment](https://github.com/ku-gcl/gcl-pendulum/wiki/Experiment)
を参考にしてください。

## 参考文献
本プロジェクトでは、以下の文献を参考にさせていただきました。
- 別府 伸耕. 「[月着陸船アポロに学ぶ確率統計コンピュータ（第1章〜第6章）](https://toragi.cqpub.co.jp/tabid/892/Default.html)」 トランジスタ技術, CQ出版株式会社, 2019年7月号.


