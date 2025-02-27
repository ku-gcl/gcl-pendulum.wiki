## System Overview
- システムの全体像を図で示す。


## 動作のフローチャート
この倒立振子システムの制御のフローチャートを以下の図に示します。
まず、Raspberry Piを起動すると、自動起動スクリプトが実行され、ボタン動作が有効化されます。
なお、自動起動スクリプトは、`gcl-pendulum/Tools`内の
[pendulum_auto_start_script.py](https://github.com/ku-gcl/gcl-pendulum/blob/master/Tools/pendulum_auto_start_script.py)
です。

Raspberry Piは、ボタン動作を0.1秒おきに監視しており、もし黄色ボタンが2秒以上押された場合、センサキャリブレーションおよび制御ループを開始します。
その後、黄色ボタンを再度押すと制御が停止します。
制御停止後は、再度黄色ボタンを2秒以上押すことで、制御を開始することができます。

実験が終了し、Raspberry Piをシャットダウンさせたい場合は、黒と黄色のボタン両方を2秒以上押下することでシャットダウンすることができます。

<img src="https://github.com/user-attachments/assets/030cad73-8982-4338-a1c2-3b88bbc60963" width="70%" />

内容 | 動作
-- | --
黄色ボタンを2秒押す | 制御スタート
振子動作中に黄色ボタンを押す | 振子プログラムを終了し、クリーンアップスクリプトを実行
黄色ボタン＆黒ボタンの両方を2秒押す | システムのシャットダウン

* 黒ボタン（左）： GPIO9、SW1
* 黄色ボタン（右）：GPIO10、SW2

<img src="https://github.com/user-attachments/assets/da937580-934d-4b9f-90a6-50280058c694" width="70%" />



### 制御ループ
制御のブロック線図を以下の図に示します。

<img src="https://github.com/user-attachments/assets/67f11278-5fc0-43e3-8b31-e7bbd3a34900" width="100%" />



### Kalman Filter
- EKF


### Control
- LQR or 極配置

### 運動方程式など
- オイラーラグランジュ方程式
- 数式導出は、Overleafへのリンク or PDFを貼っておく