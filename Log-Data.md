## ログデータについて

### ヘッダーの説明

CSVファイルの上部7行には、以下の情報が含まれています。

```csv
type,LQR
Q,10000,1000,10,1
R,10
Eigenvalue (Continuous system),-59.5238+0j,-2.27743+1.69635j,-2.27743+-1.69635j,-3.08995+0j
Gain (Continuous system),97.2146,17.7791,1,1.06077
Eigenvalue (Discrete system),0.555897+0j,0.977345+0.0165829j,0.977345+-0.0165829j,0.969578+0j
Gain (Discrete system),74.9723,13.5646,0.739407,0.829123
```

それぞれの中身は、以下になります。

データ種類 | データ内容 | レポートで使用
-- | -- | --
type | pole（極配置法） or LQR | ✓
Q | 状態量の重み（LQRの場合のみ記入されている） | ✓
R | 制御入力の重み（LQRの場合のみ記入されている） | ✓
Eigenvalue (Continuous system) | 連続時間系での極 | ✓
Gain (Continuous system) | 連続時間系でのゲイン | ✓
Eigenvalue (Discrete system) | 離散時間系での極 | x
Gain (Discrete system) | 離散時間系でのゲイン | x



### ログデータの中身
gcl-pendulumで記録されるログデータの中身は以下です。
グラフ描画などの解析は[Analysis](https://github.com/ku-gcl/gcl-pendulum/wiki/Analysis)ページを参考にしてください。

データ種類 | データ内容 | 単位 | レポートで使用
-- | -- | -- | --
time | 時刻 | Unix Time | ✓
elapsed_time | 開始からの時間 | s | ✓
theta_p | 姿勢角（測定値） | rad | x
theta_p_dot | 姿勢角速度（測定値） | rad/s | x
theta_w | 車輪回転角度（測定値） | rad | x
theta_w_dot | 車輪回転角速度（測定値） | rad/s | x
theta_p_kf | カルマンフィルタ（KF）での姿勢角推定値 | rad | ✓
theta_p_dot_kf | KFでの姿勢角速度推定値 | rad/s | ✓
theta_w_kf | KFでの車輪回転角度推定値 | rad | ✓
theta_w_dot_kf | KFでの車輪回転角速度推定値 | rad/s | ✓
log_motor_value | 制御入力（指令電圧） | V | ✓
log_motor_direction | モータの回転方向 | - | ✓
log_pwm_duty | デューティー比 | % | x


## レポート
レポートでは、ExcelやMATLAB、Pythonなどでデータをプロットして、結果を考察してください。


<img src="https://github.com/user-attachments/assets/62ab0fa2-5404-43c6-b926-13c8e7a7dc9c" width="40%" />
<img src="https://github.com/user-attachments/assets/d665483b-abc4-439e-a193-30d43b77337d" width="40%" />
<img src="https://github.com/user-attachments/assets/2e8b53eb-41e3-426e-9a36-49961dbf6dd4" width="40%" />
<img src="https://github.com/user-attachments/assets/58f049c2-f2c5-41f3-a4db-74c9f627361b" width="40%" />
<img src="https://github.com/user-attachments/assets/820b6c55-9813-4b80-a641-980790dc152d" width="40%" />
