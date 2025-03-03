## 実行環境
- Python 3.8

## Pythonでのシミュレーション
シミュレーションには、
[Tools/simulation.py](https://github.com/ku-gcl/gcl-pendulum/blob/master/Tools/simulation/simulation.py)
を使用します。


### 必要なライブラリのインストール
シミュレーションには以下のPythonライブラリを使用します。
- control
- numpy
- matplotlib

以下のコマンドを実行し、ライブラリをインストールします。

```bash
cd ~/gcl-pendulum/Tools
pip install -r requirements.txt
```

### プログラムの実行
適宜、以下のQ, Rの部分を修正してシミュレーションを行います。


```simulation.py
# Tools/simulation/simulation.py

Q = np.array([[10, 0, 0, 0], 
              [0, 10, 0 ,0], 
              [0, 0, 1, 0], 
              [0, 0, 0, 1]])
R = 100.0
```

以下のコマンドでシミュレーションを実行します。

```bash
cd ~/gcl-pendulum/Tools/simulation
python3 simulation.py
```

実行すると、以下のグラフが出力されます。
上から、
- 姿勢角 [deg]
- 姿勢角速度 [deg/s]
- 位置 [cm]
- 速度 [cm/s]
- 制御入力（指令電圧） [V]
- 電流 [A]

<img src="https://github.com/user-attachments/assets/100a8df0-a2db-46f0-9900-32a1540d7e3c" width="100%" />


