## System Overview

<img src="https://github.com/user-attachments/assets/8fb145fc-aacd-4949-bcbb-aea68168c71d" width=50% />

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


## 各ファイルの説明

フォルダ名 | ファイル名 | 内容
-- | -- | --
Tools | cleanup.sh | 実行停止
  | pendulum_auto_start_script.py | 自動起動ファイル
src | config.cpp | 変数定義
  | csv_writer.cpp | csvにデータを書き込む処理
  | encoder.cpp | エンコーダーの値取得
  | kalman_filter.cpp | カルマンフィルタの初期化・センサ値の推定・更新
  | main.cpp | メイン関数の定義
  | matrix_operations.cpp | 行列演算の定義
  | motor_control.cpp | モーター制御
  | sensor.cpp | センサの初期化・センサ値取得

## 実行周期

スレッド関数 | 実行周期 | 説明
-- | -- | --
*rotary_encoder()* <br> (encoder.cpp)| 25us (0.025 ms) <br> *encoder_update_rate* | エンコーダによる車輪回転角の測定 | 
*update_theta()* <br> (kalman_filter.cpp) | 2500us (2.5ms) <br> *th1_dura* | カルマンフィルタによる姿勢角の推定 |  
*main()* <br> (main.cpp) | 10ms <br> *feedback_dura* | カルマンフィルタによる全状態量の推定、制御 |

また、それぞれのスレッドは、各ファイルの以下の部分で定義しています。

- `rotary_encoder()`: std::this_thread::sleep_for(std::chrono::microseconds(encoder_update_rate));
- `update_theta()`: std::this_thread::sleep_for(std::chrono::microseconds(th1_dura));
- `main()`: std::this_thread::sleep_for(std::chrono::milliseconds(feedback_dura));
