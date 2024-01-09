Vamos a describir los principales ficheros que tienen que copiarse en la controladora (Raspberry Pi) en la carpeta `/home/pi/cubotino/src`

**CODIGO PYTHON**

> **_Cubotino_T.py_**: Script principal del robot 

> **_Cubotino_T_moves.py_**: Traduce la solución del cubo en movimientos del robot (notación Singmaster)

> **_Cubotino_T_servos.py_**: Gestiona los servos del robot

> **_Cubotino_T_set_picamera_gain.py_**:  Gestiona los ajustes de ganancia de la cámara (usando en OS10 Buster)

> **_Cubotino_T_Logo_265x212_BW.jpg_**: Logo de Cubotino para mostrar en la pantalla

> **_Cubotino_T_display.py_**: Gestión de la pantalla del Cubotino

> **_Cubotino_T_servos_GUI.py_**: Interfaz para ayudar en la configuración de los servos y la cámara

> **_get_macs_AF.py_**: Chequea la dirección RPI MAC para ajustarse a diferentes configuraciones en diferentes robots

> **_Cubotino_T_camera_OSXX.py_**: Gestión de la cámara en versión XX de sistema (OS 10 (Buster) o OS 11 (Bulleye))

> **_Cubotino_T_pigpiod.py_**: Para / arranca pigpiod al arranque del robot

**CONFIGURACIÓN:**

> Fichero JSON con la configuración para script _Cubotino_T.py_:
>> **_Cubotino_T_settings.txt_**: Valores por defecto para empezar el ajuste

>> **_Cubotino_T_settings_AF.txt_**: Valores optimizados para el robot

> Fichero JSON con la configuración del script _Cubotino_T_servos.py_:
>> **_Cubotino_T_servo_settings.txt_**: Valores por defecto para empezar el ajuste del servo
>> **_Cubotino_T_servo_settings_AF.txt_**: Valores optimizados para el robot

**SCRIPTS**

> **_Cubotino_T_bash.sh_**: Fichero **_bash_** para inicializar el script del robot automáticamente despues de que RPI arranque
