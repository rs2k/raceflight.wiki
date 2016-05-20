
![RaceFlight](https://raw.githubusercontent.com/rs2k/raceflight/raceflight/docs/assets/raceflight/raceflight-logo.png)

## Goals of the RaceFlight ecosystem

Raceflight + Multishot: use increased control loop frequency, decreased control loop latency, and improved control algorithms to make your aircraft fly more precisely with less tuning.

## Things you need to know

### Installing RaceFlight

[Installation](./Installing-RaceFlight) - installing the RaceFlight firmware.

[Default PID Settings](./Default-PID-settings) - getting started with the basic settings.

### Downloads:

(As of 2016-01-23)
* [RaceFlight Firmware](https://www.dropbox.com/sh/b6owf9b3z45ytpt/AAA4MXZ96YPXCLagoujpq7mja?dl=0)
* [Multishot](https://www.dropbox.com/sh/e2ixmcim29grk42/AAALTM4hNB0lIq7ktDD5J_E1a?dl=0) for BLHeli
* [RaceFlight Configurator](https://chrome.google.com/webstore/detail/raceflight-configurator/ffkgelfmnmeofidahjaefimpdgekflha/) Chrome App
* [Zadig](http://zadig.akeo.ie/) Windows Driver (for DFU)
* STM32 [VCP driver](http://www.st.com/web/en/catalog/tools/PF257938)

### Differences from Betaflight

* Multishot PWM on motor outputs provides lower motor control latency and the possibility of more frequent motor throttle commands (up to 32khz).
* 4khz loop times and beyond
* The latest iteration of RS2k's Acro+ mode
* Flight controllers with F4 CPUs use a different PID scale
* Low pass filters work differently
* Latest Air Mode changes from Betaflight 2.3.3 are not yet merged into Raceflight (as of 2016-01-23)

## New and modified CLI options, what they do, and the default settings

### gyro_lpf (this should be rf_loop_ctrl. EDIT --Oz--) 

(As of 2016-01-23)

Options are:
```L1, M1, M2, M4, M8, H1, H2, H4, and H8.```

Default on Revolution is H4, M4 is recommended for all targets.

For F1s and most F3s
```
L1 is 1KHz gyro with 1KHz motor write
M1, M2, M4, M8, H1, H2, H4, H8 is 2KHz gyro using bypassed DLPF config with 2KHz motor write and looptime (No aliasing)
```
For some F3s and Revo:
```
L1 is 1KHz gyro with 1KHz motor write
M1 is 1KHz gyro using medium DLPF config with 1KHz motor write and looptime (No aliasing)
M2 is 2KHz gyro using medium DLPF config with 2KHz motor write and looptime (No aliasing)
M4 is 4KHz gyro using medium DLPF config with 4KHz motor write and looptime (No aliasing)
M8 is 8KHz gyro using medium DLPF config with 8KHz motor write and looptime (No aliasing) (Not yet recommended)
H1 is 1KHz gyro using bypassed DLPF config with 1KHz motor write and looptime (No aliasing)
H2 is 2KHz gyro using bypassed DLPF config with 2KHz motor write and looptime (No aliasing)
H4 is 4KHz gyro using bypassed DLPF config with 4KHz motor write and looptime (No aliasing)
H8 is 8KHz gyro using bypassed DLPF config with 8KHz motor write and looptime (No aliasing) (Not yet recommended)
```
For some F3s and non revo F4s
```
L1 is 1KHz gyro with 1KHz motor write
M1, M2, M4, M8 is 8KHz gyro and looptime using medium DLPF config with 4KHz motor write (No aliasing)
H1, H2, H4, H8 is 8KHz gyro and looptime using high DLPF config with 4KHz motor write (No aliasing)
```
### PID Controllers

Default PID controller is LUXFLOAT and is recommended. Default PIDs are:

(In Revolution build, as of 2016-01-23)
(These are the values as set in the CLI. Values in the configurator UI are multiplied by 1/.1/1000)
Pitch: 6.121/1.4/.025
Roll: 5.012/1.021/.020
Yaw: 8.420/1.725/.020

### gyro_lpf_hz and dterm_lpf_hz

* Gyro and Dterm low pass filters now use biquad filters developed by BorisB for Betaflight. Settings for these values from before these new filters were implemented should not be considered applicable anymore. Default values are:

gyro_lpf_hz = 60
dterm_lpf_hz = 40

These settings interact with gyro_lpf somehow, TODO: Figure out what this interaction actually is

### acro_plus_factor

Default is 0. Sets Acro+ "wow factor."

REVIEW: 
* acro_plus_factor - This setting changes the Rotations per second speed on the far ends of the stick.  Acro+ has an exponential curve on rotations per second of spin or roll rate, this number effect how extreme this is on the far ends of the stick.  More insight is needed on how this is directly related to roll rate/pitch rate but this setting amplifies the rotations per second on the extreme ends of the stick, after 75%-100%?? stick deflection.

### rc_rate
* rc_rate was re-purposed to be the acro+ wow factor in early builds, but this now has it's own setting in the CLI and RC_rate is the same as it in all other Base/Clean/Betaflight MWD's..


### Motor PWM variables
REVIEW:
* enable_fast_pwm: ??? (Default: OFF) - for brushed motors
* motor_pwm_rate: Sets the refresh rate of the ESC signal, a setting of 1000 would be a 1khz ESC refresh rate. 
(Default: 400 - I don't believe this to accurately reflect the value as controlled by the rf_loop_ctrl setting)
* Enabling the feature 'USE_PWM_RATE' will use normal PWM to the motors at a frequency set by the value set in 'motor_pwm_rate' at multishot/oneshot signal widths.
* When 'USE_PWM_RATE' is disabled the ESC update frequency will be in sync with the looptime.

**NOTE:**
Some ESCs will not calibrate at high PWM rates > 800hz, but once calibrated they operate fine at those rates. Trick is to set motor_pwm_rate to 400, calibrate the ESCs and then subsequently up the rate until you are satisfied.

## Default PIDs and Settings based on your ESC choice for F4 FCs
Since your ESC choice has a big impact on PIDs and setting, we are listing here "defaults" for Kiss, F330 and F39x (also VGood Firefly) ESCs.

Kiss

`````````feature USE_PWM_RATE`````````
`````````feature -MULTISHOT`````````
`````````feature ONESHOT125`````````
`````````set motor_pwm_rate=4000`````````
`````````set rf_loop_ctrl=H4`````````
`````````set pid_controller = LUX`````````
`````````set p_pitchf = 6.500`````````
`````````set i_pitchf = 1.500`````````
`````````set d_pitchf = 0.0.28`````````
`````````set p_rollf = 5.000`````````
`````````set i_rollf = 0.950`````````
`````````set d_rollf = 0.022`````````
`````````set p_yawf = 9.300`````````
`````````set i_yawf = 1.750`````````
`````````set d_yawf = 0.000`````````
`````````set gyro_lpf_hz = 70`````````
`````````set dterm_lpf_hz = 70`````````
`````````set yaw_pterm_cut_hz = 30`````````

F330

`````````feature USE_PWM_RATE`````````
`````````feature MULTISHOT`````````
`````````feature -ONESHOT125`````````
`````````set motor_pwm_rate=4000`````````
`````````set rf_loop_ctrl=H8`````````
`````````set pid_controller = LUX`````````
`````````set p_pitchf = 6.500`````````
`````````set i_pitchf = 1.500`````````
`````````set d_pitchf = 0.130`````````
`````````set p_rollf = 5.000`````````
`````````set i_rollf = 0.950`````````
`````````set d_rollf = 0.095`````````
`````````set p_yawf = 9.300`````````
`````````set i_yawf = 1.750`````````
`````````set d_yawf = 0.000`````````
`````````set gyro_lpf_hz = 75`````````
`````````set dterm_lpf_hz = 75`````````
`````````set yaw_pterm_cut_hz = 30`````````

F39X (and Firefly)

  `````````  feature USE_PWM_RATE`````````
    `````````feature MULTISHOT`````````
    `````````feature -ONESHOT125`````````
    `````````set motor_pwm_rate=16000`````````
    `````````set rf_loop_ctrl=H8`````````
    `````````set pid_controller = LUX`````````
    `````````set p_pitchf = 6.500`````````
    `````````set i_pitchf = 1.500`````````
    `````````set d_pitchf = 0.130`````````
    `````````set p_rollf = 5.000`````````
    `````````set i_rollf = 0.950`````````
    `````````set d_rollf = 0.100`````````
    `````````set p_yawf = 10.00`````````
    `````````set i_yawf = 1.750`````````
    `````````set d_yawf = 0.000`````````
    `````````set gyro_lpf_hz = 80`````````
    `````````set dterm_lpf_hz = 80`````````
    `````````set yaw_pterm_cut_hz = 30`````````

Chances are you can go up at least 20% on Kp and Kd but those default settings should get you pretty close to your perfect tune.


## Advanced ESC Calibration with MultiShot 
After calibrating your MultiShot flashed ESC with min_Command & max_throttle set to 1000 & 2000 you will want to find the corresponding values for lowest sable RPM and highest RPM. You can do this by using the motors tab and increasing throttle (starting from zero) for all motors until all spin consistently. Thats the value you want to use for "min_throttle". For max_throttle you will (advice would be to use a mostly depleted 3s lipo to reduce wear on the motor for this) want to spin up one motor to maximum and then lower it until you hear a rpm change (pitch of tone gets lower) and now just go back up one step to the highest rpm. Thats the value you want to use for max_throttle.

You can watch those videos showing the process:
* Screen Capture: https://www.youtube.com/watch?v=YWaef8cP0t8
* Camera View: https://www.youtube.com/watch?v=G2c6GYbeFzs

## Overview of Supported STM32F4 FlightController:
* OpenPilot Revolution
* TauLabs Sparky2
* OpenPilot Nano
* BlueJayF4 http://www.rcgroups.com/forums/showthread.php?t=2593106
* KKNGF4 (KopterKontrolNG) http://www.rcgroups.com/forums/showthread.php?t=2628430
* FalconF4 http://www.rcgroups.com/forums/showthread.php?t=2634785
* HooliganF4 (unreleased)

as RaceFlight being developed for STM32F4 FCs it will only show it's true potential with those FCs listed above, but it still supports (as of right now) F1 and F3 FCs, even without SPI gyros. It's tested on the following FCs.
* CC3D
* Naze32
* SPRF3
* BeeRotorF3
* 

### Table of Tested STM32F4 FlightController:

| Name | Gyro | max gyro read | status | reliability | availability |
| --- | --- | --- | --- | --- | --- |
| OpenPilot Revolution* | MPU6000 | 8khz (tested) | well tested | great | good |
| TauLabs Sparky2  | MPU9250 | 32khz (tested) | tested | mostly bad clones | good |
| OpenPilot Nano | MPU9250 | 16khz (untested) | tested | some bugs | bad |
| BlueJayF4 | MPU9250 | 32khz (untested)| tested | good | shipping right now |
| KKNGF4 | MPU6000/MPU6500 | 8khz/32khz (tested) | good | preproduction phase |
| FalconF4 | MPU9250 | 16khz (untested) | x | x | x |
| HooliganF4 | MPU9250 | 32khz (tested) | tested | looking good | not yet shipping |

*current recommendation, just works, reliably software and hardware wise.

Best place to get them:
* OpenPilot Revolution - http://www.banggood.com/-p-1000068.html

* TauLabs Sparky2 - http://www.hobbiesfly.com/multi-rotors/flight-controller/taulabs-sparky2-0.html

* OpenPilot Nano - no longer sold

* BlueJayF4 - https://bluejayrc.com

* KKNGF4 - write him a PM :) http://www.rcgroups.com/forums/showthread.php?t=2628430

* FalconF4 - http://www.farwestrotors.com

* HooliganF4 - soon to be released here http://ubuyadrone.com