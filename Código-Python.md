Vamos a describir los principales ficheros que tienen que copiarse en la controladora (Raspberry Pi) en la carpeta `/home/pi/cubotino/src`

> **_Cubotino_T.py_**: Script principal del robot 

> **_Cubotino_T_moves.py_**: Traduce la solución del cubo en movimientos del robot (notación Singmaster)

> **_Cubotino_T_servos.py_**: Gestiona los servos del robot

> **_Cubotino_T_set_picamera_gain.py:**:  Gestiona los ajustes de ganancia de la cámara (usando en OS10 Buster)

> **_Cubotino_T_Logo_265x212_BW.jpg_**: Logo de Cubotino para mostrar en la pantalla

>**_Cubotino_T_display.py_**: Gestión de la pantalla del Cubotino

>**_Cubotino_T_servos_GUI.py_**: Interfaz para ayudar en la configuración de los servos y la cámara

>**_get_macs_AF.py_**: Chequea la dirección RPI MAC para ajustarse a diferentes configuraciones en diferentes robots

>**_Cubotino_T_camera_OSXX.py_**: Gestión de la cámara en versión XX de sistema (OS 10 (Buster) o OS 11 (Bulleye))

>**_Cubotino_T_pigpiod.py_**: Para / arranca pigpiod al arranque del robot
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