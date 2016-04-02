*The default settings described here are for the RC8 release. If you have built from master there are significant changes in the wind, as a consequence of BetaFlight 2.6 merging, that will result in existing LUXFloat PIDS being out considerably.*

Since your ESC choice has a big impact on PIDs and setting, we are listing here "defaults" for Kiss, F330 and F39x ESCs.

## OneSHOT PID settings

For the KISS ESC:
```
feature USE_PWM_RATE 
feature -MULTISHOT 
feature ONESHOT125 
set motor_pwm_rate=4000 
set rf_loop_ctrl=H4 
set pid_controller = LUX 
set p_pitchf = 6.500 
set i_pitchf = 1.500 
set d_pitchf = 0.028 
set p_rollf = 5.000 
set i_rollf = 0.950 
set d_rollf = 0.022 
set p_yawf = 9.300 
set i_yawf = 1.750 
set d_yawf = 0.000 
set gyro_lpf_hz = 70 
set dterm_lpf_hz = 70 
set yaw_pterm_cut_hz = 30
```
## MultiSHOT PID settings

Try these defaults if you use MultiShot on F330s (LB20):
```
feature USE_PWM_RATE
feature MULTISHOT
feature -ONESHOT125
set motor_pwm_rate=4000
set rf_loop_ctrl=H8
set pid_controller = LUX
set p_pitchf = 6.500
set i_pitchf = 1.500
set d_pitchf = 0.130
set p_rollf = 5.000
set i_rollf = 0.950
set d_rollf = 0.095
set p_yawf = 9.300
set i_yawf = 1.750
set d_yawf = 0.000
set gyro_lpf_hz = 75
set dterm_lpf_hz = 75
set yaw_pterm_cut_hz = 30
```

Try these defaults if you use MultiShot on F39Xs (LB30):
```
feature USE_PWM_RATE
feature MULTISHOT
feature -ONESHOT125
set motor_pwm_rate=16000
set rf_loop_ctrl=H8
set pid_controller = LUX
set p_pitchf = 6.500
set i_pitchf = 1.500
set d_pitchf = 0.130
set p_rollf = 5.000
set i_rollf = 0.950
set d_rollf = 0.100
set p_yawf = 10.00
set i_yawf = 1.750
set d_yawf = 0.000
set gyro_lpf_hz = 80
set dterm_lpf_hz = 80
set yaw_pterm_cut_hz = 30
```