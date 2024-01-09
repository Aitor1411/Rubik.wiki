Vamos a describir los principales ficheros que tienen que copiarse en la controladora (Raspberry Pi) en la carpeta `/home/pi/cubotino/src`

> **_Cubotino_T.py_**: Script principal del robot 

> **_Cubotino_T_moves.py_**: Traduce la solución del cube en movimientos del robot (notación Singmaster)

Cubotino_T_servos.py | Manages the servos
Cubotino_T_set_picamera_gain.py | Manages the Camera gains settings
Used with OS 10 (Buster)
Cubotino_T_Logo_265x212_BW.jpg
Cubotino logo, plot on display
Cubotino_T_display.py
Display management
From 6th August 2022
Cubotino_T_servos_GUI.py
GUI to help the servos and camera settings.
From 18th April 2023
get_macs_AF.py
Checks the Rpi mac address, to match different settings on different robots.
From 18th April 2023
Cubotino_T_camera_OS10.py
Camera management, OS 10 (Buster)
From 12th October 2023
Cubotino_T_camera_OS11.py
Camera management, OS 11 (Bullseye)
From 12th October 2023
Cubotino_T_pigpiod.py
Stop / start pigpiod at robot start
From 12th October 2023
Cubotino_T_settings.txt
Json file with settings for Cubotino_T.py script
Default values, to start the tuning
Cubotino_T_settings_AF.txt
Optimized values for my robot
Cubotino_T_servo_settings.txt
Json file with settings for Cubotino_T_servos.py script
Default values, to start the tuning
Cubotino_T_servo_settings_AF.txt
Optimized values for my robot
Cubotino_T_bash.sh
Bash file to start-up the robot script automatically after Rpi boots