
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

[こちら](https://github.com/ku-gcl/gcl-pendulum/wiki/Software-Setup#%E3%83%9B%E3%83%BC%E3%83%A0%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E4%BF%AE%E6%AD%A3)
のページを参考に`setup.sh`内のホームディレクトリの編集してください。
その後、以下のセットアップスクリプトを実行。

```bash
source ~/gcl-pendulum/Tools/setup.sh
```


## TODO: 必要なライブラリのインストール
- pigpiod
- g++


# 参考文献
本プロジェクトでは、以下の文献を参考にさせていただきました。

- [トランジスタ技術2019年7月号](https://toragi.cqpub.co.jp/tabid/892/Default.html)


