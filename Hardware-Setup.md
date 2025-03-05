<!--## 参考文献
[トランジスタ技術７月号「倒立振子」の制作記録](https://qiita.com/Kosuke_Matsui/items/85969850da7209a465d2)-->


## 部品リスト・重量
[Googleスプレッドシートを開く](https://docs.google.com/spreadsheets/d/1mPeflYvt_Mth4lBgjtM34yQHZmozr0P-HcYZFw-ntMs/edit?usp=sharing)

#### 部品リスト
<img src="https://github.com/user-attachments/assets/02129e49-d52a-4508-a384-2130af152ec4" width="100%" />

#### 部品重量
<img src="https://github.com/user-attachments/assets/6dd36e72-04a2-4b05-96fb-0289bd15d021" width="100%" />

#### 各部品の仕様書
[Google Driveを開く](https://drive.google.com/drive/folders/1ouM9lsm00lnCOdYLPxmjqf3VJjvTWldT?usp=sharing)

## 機械部品組み立て
[トランジスタ技術７月号「倒立振子」の制作記録](https://qiita.com/Kosuke_Matsui/items/85969850da7209a465d2#%E3%82%AE%E3%82%A2%E3%83%9C%E3%83%83%E3%82%AF%E3%82%B9%E3%81%AE%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6)を参考に組み立てを行います。

### ギアボックスの組み立て
基本的に、商品に付属の説明書通りに組み立てます。
以下の点に注意して、組み立ててください。
- 使用するギア比は、`64.8:1`
- シャフトは2本同梱されているが、両端に穴が空いているシャフトを使用

<img src="https://github.com/user-attachments/assets/81876a8f-c7d5-43e4-973f-fbd6fcedd2d1" width="30%" />
<img src="https://github.com/user-attachments/assets/708c4369-d520-4012-a6ba-5324a64714cf" width="30%" />
<img src="https://github.com/user-attachments/assets/bc78db83-6f22-489d-966b-b5a8f7b8998a" width="30%" />
<img src="https://github.com/user-attachments/assets/dfe345e5-9d74-4f07-b223-9c6b256f865f" width="30%" />

### エンコーダとギアボックスの接続
ギアボックスのシャフトとエンコーダの接続にはカップリングを使用します。
エンコーダの径に対し、シャフトの径が細すぎるため、ギアボックスに付属しているナットを使用し、径を太くしてください。
また、組付けの際、エンコーダとフレームの間には、クッションを敷くといい感じ隙間が埋まります。

<img src="https://github.com/user-attachments/assets/3ae1148f-a1d8-4c43-adcf-362d038612e2" width="30%" />
<img src="https://github.com/user-attachments/assets/2d48db7d-1abc-4357-9901-a30773536496" width="30%" />






## 電子部品組み立て
### モータの配線
以下の写真のようにモータ配線用のケーブルを27 cmの長さで2つ用意します。

<img src="https://github.com/user-attachments/assets/f7a98fb4-90c1-4568-9230-bca2ede224d2" width="30%" />

その後、ケーブルの先端にコンデンサを取り付けます。

<img src="https://github.com/user-attachments/assets/21612e58-d82f-4ebb-b45d-4a08b7d33ba7" width="30%" />

モータに取り付いているもとのケーブルを外し、新たにケーブルを配線します。

<img src="https://github.com/user-attachments/assets/5a8f4d3c-9deb-470a-bbcc-2d8df0de8c94" width="30%" />


### エンコーダの配線
エンコーダのケーブルにコネクタを付けます。

<img src="https://github.com/user-attachments/assets/14d2eb63-5c1f-4fc2-98d7-c2751158a946" width="30%" />
<img src="https://github.com/user-attachments/assets/c5d067e8-6d8a-45a3-a268-7d1575a65ed2" width="30%" />
<img src="https://github.com/user-attachments/assets/505ca8a1-8c9e-4709-ad30-5a52f546c237" width="30%" />




### バッテリボックスの配線
バッテリボックスのケーブルにコネクタピンを取り付けます。
コネクタのメスを取り付けたら完成です。

<img src="https://github.com/user-attachments/assets/c452d49a-204d-4041-9523-ddc233c47009" width="30%" />
<img src="https://github.com/user-attachments/assets/7432a636-696c-443d-a777-d42b810910de" width="30%" />

### 9軸センサのセットアップ
秋月のHPにある公式ドキュメント（[BMX055使用9軸センサーモジュール](https://akizukidenshi.com/catalog/g/g113010/)）より、
- 各センサのアドレスは変更しない：JP1~3はオープンのまま
- I2Cプルアップを設定する：JP4~5はショートさせる
- 電源を3V3に接続する：JP7をショートさせ、JP6とJP8はオープンのまま。

JP4, 5, 7をショートさせる。

> [!IMPORTANT]
> [Rasperry Pi 3で9軸センサ(BMX055)を使う](https://qiita.com/hiro-han/items/ca881a6c76559af9f57a#%E3%82%BB%E3%83%B3%E3%82%B5%E3%81%AE%E3%81%AF%E3%82%93%E3%81%A0%E3%81%A5%E3%81%91)にあるようにRaspberry Piでは内部でプルアップ/プルダウンされているようなので、JP4, 5のショートは必要ないかもしれない。


<img src="https://github.com/user-attachments/assets/e37b8924-0536-474a-907c-963ddcff6fb1" width="30%" />
<img src="https://github.com/user-attachments/assets/e10059ef-ae5b-45b3-a31d-eefb4d1e471b" width="30%" />


### DRokレギュレータのセットアップ
レギュレータとして、DRokを使用する際は、別途セットアップが必要です。

1. 表面のPad Aのはんだを取り外してをショートさせます。
1. 裏面の`IN+, IN-, OUT-, OUT+`の部分にピンヘッダをはんだ付けします。
1. その後、左上の`5V`の部分をはんだ付けし、通電させます。

こうすることで、5Vへの降圧が可能となります。

<img src="https://github.com/user-attachments/assets/9bc7563a-f0b5-4d38-bf19-1a112476def2" width="40%" />
<img src="https://github.com/user-attachments/assets/cef48bfc-c587-4e39-9948-1a4f0a45a23c" width="40%" />

DRokレギュレータの詳細は下記ページを参照してください。
- [Mini Voltage Buck Regulator Board DC 12V to 5V Step Down Converter Reducer 2A Fixed Adjustable Volt Output Transformer](https://www.droking.com/10pcs-dc-buck-converter-5v-voltage-regulator)

<img src="https://github.com/user-attachments/assets/da16b8e2-29f9-4daf-be08-a0b052389181" width="50%" />




## 回路の製作
### 回路図
<!-- <img src="https://github.com/user-attachments/assets/0400de1f-c2e2-44d7-8ab1-ab01819b1af0" width="50%" /> -->
<img src="https://github.com/user-attachments/assets/8f72ac29-df9f-4859-b9b9-bdd06f75b33d" width="50%" />


### 回路のはんだ付け作業
その他の部品は下の画像のようにはんだ付けしていきます。

<img src="https://github.com/user-attachments/assets/e99a01a2-5ad3-40a4-8f0f-6f5a5a194a93" width="30%" />
<img src="https://github.com/user-attachments/assets/1dda4191-ef8e-4069-8a7c-5852218578b4" width="30%" />


- LED（RED, YELLOW, GREEN）
- コンデンサ
- 抵抗
- スイッチ（黒色x1、黄色x1）
- BMX055
- モータ・ドライバ
- エンコーダのコネクタ（XHコネクタ）
- ピンヘッダ（モータ用：2列x2、コンバータ用：4列x1、電源用：2列x1）
- Raspberry PiのGPIO接続用のピンソケット（20x2）


## フレームの製作
フレームは3Dプリンタで作成します。
タミヤの[ユニバーサルプレートL（210×160mm）](https://www.tamiya.com/japan/products/70172/index.html)を使用しても良いのですが、
Raspberry Piの穴位置とユニバーサルプレートの穴位置が合わないため、フレームは自作することとします。

使用したフレームのCADデータは[Download](https://github.com/ku-gcl/gcl-pendulum/wiki/Download)ページに置いています。

<img src="https://github.com/user-attachments/assets/132e4938-7772-4b4b-8a49-e893fdb3227f" width="50%" />

## 全体の組み立て
ここまで終了したら、下の図のように全ての部品を組み上げていきます。

<img src="https://github.com/user-attachments/assets/521c8ad3-0f0c-4835-8464-809bfb7a1a19" width="40%" />
<img src="https://github.com/user-attachments/assets/5a5692bc-7cc5-40c4-9ede-f35d19a058ef" width="40%" />


なお、Raspberry Piとフレームの間には、M3のナットを挟んでいます。
また、拡張基板を搭載できるように、M3（高さ11 mm）のスペーサーを取り付けました。
※Raspberry Piの穴はM3のスペーサーには小さすぎたため、ドリルで穴を広げています。

<img src="https://github.com/user-attachments/assets/1f17b970-33be-4fc2-a8bf-f46340318f05" width="50%" />

Raspberry Piの上に拡張基板を搭載し、ナットで固定します。

<img src="https://github.com/user-attachments/assets/009cbf06-7919-470c-9ea0-967a39ab7416" width="40%" />
<img src="https://github.com/user-attachments/assets/d710cacc-a9ec-4b1b-ad44-b258d4d8454e" width="40%" />

電源、レギュレータ、エンコーダ、モータの配線を完了すれば、作業は完了です。
今回は、左側のモータ（MOT 1）を上側のモータ・ドライバに、右側のモータ（MOT 2）を下側のモータ・ドライバに接続しました。
試運転時にモータが逆方向に回転している場合は、モータ・ドライバの端子に挿す向きを変更し（赤白ケーブルを入れ替える）、調整してください。

また、今回は5Vへの降圧レギュレータとして`Tahmazo SVR3`を使用していますが、その他のレギュレータを使用しても構いません。

<img src="https://github.com/user-attachments/assets/926055a9-3525-4a1a-a88e-f02772516d8e" width="40%" />
<img src="https://github.com/user-attachments/assets/55aed998-957b-4185-9564-ade92c88a72d" width="40%" />




