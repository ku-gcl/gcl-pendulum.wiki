## ログデータについて
gcl-pendulumで記録されるログデータの中身は以下です。
グラフ描画などの解析は[Analysis](https://github.com/ku-gcl/gcl-pendulum/wiki/Analysis)ページを参考にしてください。

データ種類 | データ内容 | 単位
-- | -- | --
time | 時刻 | Unix Time
elapsed_time | 開始からの時間 | s
theta_p | 姿勢角 | rad
theta_p_dot | 姿勢角速度 | rad/s
theta_w | 車輪回転角度 | rad
theta_w_dot | 車輪回転角速度 | rad/s
theta_p_kf | カルマンフィルタ（KF）での姿勢角推定値 | rad
theta_p_dot_kf | KFでの姿勢角速度推定値 | rad/s
theta_w_kf | KFでの車輪回転角度推定値 | rad
theta_w_dot_kf | KFでの車輪回転角速度推定値 | rad/s
log_motor_value | 制御入力（指令電圧） | V
log_motor_direction | モータの回転方向 | -
log_pwm_duty | デューティー比 | %
