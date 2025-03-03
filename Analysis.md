## 実行環境
- Python 3.8

## Pythonでのログデータの解析

[Tools/analysis.py](https://github.com/ku-gcl/gcl-pendulum/blob/master/Tools/analysis/analysis.py)を使用します。


### 必要なライブラリのインストール
解析には以下のPythonライブラリを使用します。
- pandas
- numpy
- matplotlib

まず、以下のコマンドを実行し、必要なライブラリをインストールします。

```bash
cd ~/gcl-pendulum/Tools
pip install -r requirements.txt
```


### パスの修正

次に、analysis.py内のCSVデータのパスを変更してください。

```analysis.py
# 適宜、CSVファイルのパスを変更する
csv_file = "../../data/log_2025-02-28_23-47-56_Gain_94.1_15.2_0.8_1.2_MaxV3.3.csv"
```

### プログラムの実行
以下のコマンドを実行し、analysis.pyを実行します。
なお、`cd ~/xxxx/xxxx/`の部分は、適宜変更してください。

```
cd ~/xxxx/xxxx/    # analysis.pyがあるディレクトリに移動します
python3 analysis.py
```

実行すると、analysisディレクトリに`figure`フォルダが作成され、そこに以下のグラフが出力されます。
| #  | ファイル名                 | グラフの説明 |
|----|-----------------------------|------------------------------|
| 1  | `theta_p_vs_kf.pdf`        | 姿勢角 $\theta_p$ とカルマンフィルタ（KF）による推定値の時間履歴 |
| 2  | `theta_p_dot_vs_kf.pdf`    | 姿勢角速度 $\dot \theta_p$ とKFによる推定値の時間履歴 |
| 3  | `theta_w_vs_kf.pdf`        | 車輪角度 $\theta_w$ とKFによる推定値の時間履歴 |
| 4  | `theta_w_dot_vs_kf.pdf`    | 車輪角速度 $\dot \theta_w$ とKFによる推定値の時間履歴 |
| 5  | `log_motor_value.pdf`      | 制御入力（モータへの指令電圧）の時間履歴 |


<img src="https://github.com/user-attachments/assets/62ab0fa2-5404-43c6-b926-13c8e7a7dc9c" width="40%" />
<img src="https://github.com/user-attachments/assets/d665483b-abc4-439e-a193-30d43b77337d" width="40%" />
<img src="https://github.com/user-attachments/assets/2e8b53eb-41e3-426e-9a36-49961dbf6dd4" width="40%" />
<img src="https://github.com/user-attachments/assets/58f049c2-f2c5-41f3-a4db-74c9f627361b" width="40%" />
<img src="https://github.com/user-attachments/assets/820b6c55-9813-4b80-a641-980790dc152d" width="40%" />


