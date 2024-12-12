# Wiki del Proyecto de Mecatrónica del Grupo 1

## 1. Introducción

Bienvenidos a la Wiki del proyecto "Follow Gesture". Somos el Grupo 1 de la asignatura de Mecatrónica de la carrera Ingeniería Robótica Software en la Universidad Rey Juan Carlos.

<div align="center">
    <img src="https://github.com/user-attachments/assets/0b4131dc-acc5-453f-879a-5d11abdf475d"/>
</div>

Este repositorio documenta el desarrollo de un sistema de seguimiento de mano para el robot de Elegoo V4, diseñado para reconocer y seguir los movimientos de una mano en tiempo real. Nuestro equipo está conformado por:
- **[Rubén Bautista Barajas](https://github.com/Ruben249)**
- **[Víctor Jiménez Trueba](https://github.com/vjimenez2021)**
- **[Mario Delicado Díaz](https://github.com/mdelicado2021)**

## 2. Objetivo

El objetivo de este proyecto es implementar un sistema que permita al robot [Elegoo V4](https://www.elegoo.com/blogs/arduino-projects/elegoo-smart-robot-car-kit-v4-0-tutorial?srsltid=AfmBOoqh69lwhB4p94bmjPMUcalGrR8RWpb2VWuAQkhJbaQFTdQB67Ph) identificar una mano humana y seguir sus movimientos. Para darle un toque personal al diseño, hemos añadido 1000 piezas de [LEGO](https://www.lego.com/es-es/product/lego-large-creative-brick-box-10698) que permiten crear piezas protectoras para las partes más sensibles del robot además de darle un toque personal.

## 3. Materiales
Para llevar a cabo este proyecto, necesitaremos los siguientes materiales:

### 3.1 Materiales necesarios:

### 3.1.1. **Kit de [Elegoo Smart Robot V4](https://www.elegoo.com/blogs/arduino-projects/elegoo-smart-robot-car-kit-v4-0-tutorial?srsltid=AfmBOoqh69lwhB4p94bmjPMUcalGrR8RWpb2VWuAQkhJbaQFTdQB67Ph)**
   - **Incluye**:
     - Motores
     - Servo cardán
     - Sensores:
       - Sensor de ultrasonido
       - Sensores infrarrojos para seguimiento de línea
       - Sensor fotoeléctrico
     - Controlador de motores: Chip TB6612 de doble canal
     - Módulo WiFi: ESP32-Wover
     - Cámara: OV2640
     - Batería de litio: 7.4V (duración de 2 horas en modo de seguimiento de línea)
   - **Tamaño**: 263 × 145 × 80 mm
   - **Peso**: 1140 g

### 3.1.2. **Cámara compatible**
   - **Modelo**: OV2640
   - Función: Captura de imágenes y procesamiento de datos para detección de manos y obstáculos.

### 3.1.3. **Piezas de [LEGO](https://www.lego.com/es-es/product/lego-large-creative-brick-box-10698)**
   - 1000 piezas para personalización y soporte estructural del robot.

### 3.1.4. **Portátil**
   - Utilizado para programación, procesamiento de datos y control remoto.

### 3.1.5 Software Utilizado

- **Arduino IDE**
   - Para programación de microcontroladores y control de sensores/actuadores.

-  **OpenCV**
   - Biblioteca para procesamiento de imágenes, detección de objetos y análisis visual.

- **Python**
   - Control de alto nivel.
   - Integración con OpenCV para procesamiento de imágenes y análisis de datos.

### 3.2 Planos
#### 3.2.1 Planos del ELEGOO

- Muestra el diseño completo y ensamblado del robot con todos los componentes colocados, incluyendo las ruedas, la cámara, los módulos electrónicos y la base principal.

<div align="center">
    <img src="https://github.com/user-attachments/assets/ead5f067-26f3-4946-bb7e-23f74485d6f4"/>
</div>


- Indica los pasos para conectar las ruedas al chasis principal. Se observa que incluye las ruedas, neumáticos de goma y las herramientas necesarias.

<div align="center">
    <img src="https://github.com/user-attachments/assets/d4247227-72d1-42b4-95db-0207ffa735bb"/>
</div>


- Resalta la selección de tornillos adecuados para fijar la placa de acrílico al chasis principal. Muestra cómo atornillarlos en la posición correcta para una base sólida.

<div align="center">
    <img src="https://github.com/user-attachments/assets/cf211edb-887a-451a-85f2-f1b4cebe9b5c"/>
</div>


- Detalla la instalación del motor y cómo conectar los componentes mecánicos al cuerpo principal del robot. Se observan las conexiones de cables y las piezas estructurales.

<div align="center">
    <img src="https://github.com/user-attachments/assets/2c87ac04-0b04-4a73-baa8-c573e6443cb5"/>
</div>


- Proporciona instrucciones sobre la dirección correcta para conectar los cables. Hace énfasis en las polaridades y la posición adecuada para evitar errores eléctricos.

<div align="center">
    <img src="https://github.com/user-attachments/assets/187feca6-01a7-4e33-b539-8098f8107cf1"/>
</div>


- Muestra un esquema detallado de los componentes electrónicos, como el módulo ultrasónico, la cámara, los servos y el rastreador de línea. Incluye indicaciones sobre cómo conectar la batería y los módulos a los pines correspondientes.

<div align="center">
    <img src="https://github.com/user-attachments/assets/c86b0ab6-89f3-4258-aedc-c0605c2917c0"/>
</div>


#### 3.2.2 Planos de estructura de protección
- Parachoques:
<img src="https://github.com/user-attachments/assets/243b4240-0a11-4c7d-bf5f-da53085553ce" width="400"/>
<img src="https://github.com/user-attachments/assets/c8c1a6c1-cfb0-4895-ac05-fe84ee872a20" width="445"/>
<img src="https://github.com/user-attachments/assets/cb9e19e6-644b-46c5-9183-c282ef7b354f" width="400"/>

- Capota:
<img src="https://github.com/user-attachments/assets/87a1fe24-7756-4541-af57-0abcb3e2a79f" width="400"/>
<img src="https://github.com/user-attachments/assets/ec16d4f2-8783-49ea-a333-a8385210ba37" width="471"/>
<img src="https://github.com/user-attachments/assets/2b01bb14-3f2d-475d-8492-0dcbf30632ce" width="400"/>

#### 3.2.3 Modelo fritzing

- Cableado y Hardware:

![imagen](https://github.com/user-attachments/assets/71ebd542-ace7-4f58-990e-a43b5705bfe5)

## 4. Instalación de Software

Sigue estos pasos para instalar y configurar el entorno necesario para el proyecto.

### 4.1 Instalación de Arduino IDE
1. Descarga e instala el [Arduino IDE](https://www.arduino.cc/en/software).
2. Configura la placa y el puerto para el esp32 de Elegoo V4:
   - Abre Arduino IDE.
   - Ve a **Tools > Board > AI Thinker ESP32-CAM**.
   - Configura el puerto donde esté conectado el Elegoo en tu ordenador.
3. Añadir el URL necesario para la esp32:
   - Ve a **File > Preferences > Additional Board Manager URL > Pegar: https://dl.espressif.com/dl/package_esp32_index.json**.

### 4.2 Instalación de Python y OpenCV
1. Instala Python desde [python.org](https://www.python.org/downloads/). Es necesario instalar la versión 3.8.3 ya que es la versión compatible con mediapipe.
2. Abre la terminal y ejecuta el siguiente comando para instalar OpenCV y mediapipe (es la librería que permite la detección de manos):
```bash
pip install opencv-python
pip install mediapipe
```

### 4.3 Instalación de Librerías Adicionales
Asegúrate de instalar todas las dependencias necesarias para controlar el Elegoo Smart Robot. Algunas librerías adicionales pueden incluir:
```bash
pip install numpy
pip install pyautogui
pip install paho-mqtt
```
Dentro del propio Arduino es necesario instalarse la libreria esp32 by Espressif systems:

![libreria](https://github.com/user-attachments/assets/a873babe-2391-4ca1-9566-86d2a26e9e67)

Para poder depurar la mensajería por MQTT, hemos instalado el mosquitto para poder ver lo que se publica en el topic.
```bash
sudo apt install mosquitto mosquitto-clients
```
### 4.4 Programación placa Arduino
Para programar la placa de Arduino para poder controlar los motres del coche y sus sensores, es necesario cambiar el board:

- Abre Arduino IDE.
- Ve a **Tools > Board > Arduino Uno**.

![Arduino_Uno](https://github.com/user-attachments/assets/390b3d45-9e7f-4a11-b59b-032ad7e998e7)

### 4.5 Conexión red wifi
Para que la comunicación sea viable es necesario que la ESP32 y el PC estén conectados a la misma red wifi. Para no publicar los mensajes enviados por el portátil en la red de la universidad hemos optado por utilizar nuestra wifi privada.


## 5. Desarrollo del Proyecto

### 5.1 Montaje del kit de Elegoo
En primer lugar, para disponer del material necesario se solicitó un kit Smart Robot Car V4.0 en los laboratorios de la universidad. Al venir por piezas, el primer paso era montarlo:

<div align="center">
    <img src="https://github.com/user-attachments/assets/71565e82-266e-4754-b637-4956f3afc815" width="700">
</div>


Una vez logramos montar el Smart robot, el siguiente paso fue construir la estructura LEGO para la protección del mismo.

### 5.2 Montaje de carrocería con LEGO
#### 5.2.1 Carcasa de Protección
La estructura principal del vehículo está rodeada por una carcasa colorida hecha con bloques de LEGO. Esta carcasa cumple dos funciones:

<img src="https://github.com/user-attachments/assets/3830689b-334b-48ed-b4d9-12408db953b2" alt="WhatsApp Image" width="400"/>
<img src="https://github.com/user-attachments/assets/920c14f4-b874-4afe-9a4c-c22cbd3d68f5" alt="WhatsApp Image" width="400"/>
<img src="https://github.com/user-attachments/assets/9c3ed772-ec0e-4523-b9a9-4f550002ea92" alt="WhatsApp Image" width="400"/>

   - Protección de Cables y Componentes: al encerrar los componentes electrónicos, como el controlador y los cables, evitamos que se dañen por contacto accidental con objetos externos o durante la manipulación.

   - Estabilidad: la estructura de LEGO aporta rigidez al montaje, lo cual ayuda a mantener los componentes en su lugar mientras el vehículo está en movimiento.

#### 5.2.2. Parachoques Frontal
En la parte delantera del vehículo, hemos agregado un parachoques hecho con piezas de LEGO que sobresale ligeramente. Este parachoques tiene dos propósitos:

   - Absorber Impactos: protege al vehículo en caso de colisiones frontales, evitando que los sensores y otros componentes reciban daños directos.

   - Integración con Sensores: se ha dejado espacio para un módulo de sensor ultrasónico, montado en la parte frontal, que permite la detección de obstáculos. Esto es esencial para la navegación autónoma, ya que el sensor ayuda a que el vehículo detecte y evite obstáculos en su trayectoria.


<img src="https://github.com/user-attachments/assets/f0110e33-ce9d-4211-9b1f-05d734b14d77" alt="WhatsApp Image" width="400"/>
<img src="https://github.com/user-attachments/assets/8cbbf73a-99fb-4642-a607-effa591d8b11" alt="WhatsApp Image" width="400"/>
<img src="https://github.com/user-attachments/assets/0cc913bb-7ed4-446e-a89b-d992318173ba" alt="WhatsApp Image" width="400"/>

#### 5.2.3 Mejora estética
Para darle a la estructura un diseño más elegante y monocromático, decidimos pintar todas las piezas de color negro mate.

#### 5.2.4 Ventajas del Diseño Modular con LEGO:
El uso de piezas de LEGO para la carcasa y el parachoques permite una gran flexibilidad y personalización. Se puede adaptar el diseño fácilmente según los cambios que se realicen en el hardware, y es sencillo desarmar y volver a montar la estructura para ajustes rápidos. Además, esta elección facilita que el proyecto sea accesible y seguro para trabajos experimentales, especialmente en entornos educativos.

#### 5.3.1 Programación en la esp32
Para programar la cámara y la conexión MQTT, es necesario usar la aplicación Arduino IDE anteriormente comentada.

#### 5.3.2 Programación python
Para procesar la información que nos proporciona la cámara, hay que usar una aplicación de programación al estilo de Visual Studio Code e instalarse las dependencias anteriormente indicadas.

#### 5.3.3
Por último, para programar la placa de arduino hay que usar también Arduino IDE.
Cabe destacar que cada vez que se sube código a la placa es necesario ponerla en modo upload, mientras que cuando queremos ejecutarlo hay que poner en cam.
A continuación adjunto una foto donde se puede apreciar la parte del arduino donde está esto que he comentado:

![IMG_2835](https://github.com/user-attachments/assets/de75e4a5-4245-410f-b381-56da90a4d1dd)

## 6. Resultados Esperados

Para permitir que el robot siga una mano, se utiliza OpenCV para identificar la forma de la mano en el video capturado y calcular su posición en relación con el robot. El algoritmo básico es el siguiente:

1. Captura continua de video con la esp-32.
2. Publicación de la imagen en un servidor.
3. Suscripción con un código python a la URL del servidor.
4. Procesamiento de la imagen con el código python con mediapipe.
5. Comunicación por MQTT entre el código python y la esp32.
6. Comunicación en serie entre la esp32 y el arduino.
7. Respuesta del arduino ante la información procesada.

## 7. Problemas encontrados

-El primer problema con el que nos hemos enfrentado ha sido que nuestra esp32, la esp32-Wroover, es un modelo distinto al normal, ya que está un poco modificada respecto a la original.
Esto nos causó que a la hora de incluir el modelo, no fuese el de la documentación de esp32 ni la que aparece en internet, sino que tuvimos que ir probando los modelos que aparecen en el código de ejemplo hasta encontrar el nuestro, ya que no aparecía en la documentación de Elegoo. El modelo es:
```bash
   #define CAMERA_MODEL_M5STACK_WIDE // Has PSRAM
```

-Otro error que nos entorpeció bastante fue que la cámara, cuando su fuente de alimentación era la batería del robot, hacía que la calidad del streaming bajase, quedándose incluso pillado. Para solucionar esto, ajustamos a mano unos valores del streaming. La mejor combinación de valores fuela siguiente:

![valores_streaming](https://github.com/user-attachments/assets/de58699a-d8f7-4459-a734-7aaa59507e41)

-Otro error que tuvimos que solventar fue que la versión 3.8.3 de python no es compatible con selenium, lo cual nos permitía abrir el navegador con python. Entonces, decidimos que lo mejor era abrirlo a mano nosotoros y capturar la pantalla con pyautogui.

-Un error muy tedioso que tuvimos fue que en la conexión en serie hay que añadir los pines dela esp32 para que se envíen los mensajes con exíto.

-El último error que tuvimos fue a la hora de transmitirse los mensajes entre la placa de arduino y la esp32. El problema consistía en que no solo se mandaban los caracteres correspondientes, sino que también se mandaba /n y /r. Para solucionarlos, cuando leíamos el mensaje, hacíamos message.tim(), siendo message la variable donde leíamos el mensaje en el arduino.
## 8. Mejoras futuras
La versión creada es la 1.1.4. Para un futuro, sería conveniente mejorar los siguientes aspectos:
- Cambiar la esp32-Wrover por la [ESP32-S3-WROOM](https://www.mouser.es/ProductDetail/Espressif-Systems/ESP32-S3-WROOM-1-N4R2?qs=Li%252BoUPsLEns3eX9krmrDyw%3D%3D&mgh=1&vip=1&utm_id=19105062713&gad_source=1&gclid=Cj0KCQiAx9q6BhCDARIsACwUxu5_8a5ou7l76bid9Mg_o7IE0RvswMV8w8LmJw1APA4z2PbKmPlrqlUaAj-2EALw_wcB), la cual es superior en términos de procesamiento y conectividad. Esto la hace más adecuada para nuestro proyecto, el cual necesitan una transmisión en vivo de alta calidad y una conectividad Wi-Fi más confiable. Además cuenta con soporte para Bluetooth 5.0.
- Añadir una [Raspberry Pi](https://www.raspberrypi.com/products/compute-module-5/?variant=cm5-104032) al chasis para que no sea necesario tener que usar el portátil y que sea más compacto.
- Diseñar e imprimir piezas en 3D para aumentar la robusted del chasis.  Aquí dejo algunos diseños:

## 9. Videos
- [Vídeo de procesamiento rápido](https://youtu.be/qPYxiZzbFzo)
- [Vídeo del comportamiento del robot](https://youtube.com/shorts/_fX-k46HrW0?si=R6bWQDq7aRyi7VcZ)
- [Cómo ejecutar el código](https://youtube.com/shorts/GqVxd4gRfF0?si=GTG-VgV9AdK9l83q)

## 10. Recursos Adicionales

- [Documentación de Elegoo Smart Robot V4](https://elegoo.com)
- [Documentación Diseño 3D](https://grabcad.com/library/elegoo-smart-robot-car-v3-0-1)
- [Guía de Instalación de OpenCV](https://opencv.org/releases/)
- [Documentación de Arduino IDE](https://www.arduino.cc/en/software)
- [Documentación de python](https://www.python.org/downloads/release/python-383/)
- [Documentación FreeCad](https://www.freecad.org/thankyou.php?url=https%3A%2F%2Fgithub.com%2FFreeCAD%2FFreeCAD%2Freleases%2Fdownload%2F1.0.0%2FFreeCAD_1.0.0-conda-Windows-x86_64-installer-1.exe&lang=es_ES)
- [Página Raspberry Pi](https://www.raspberrypi.com/products/compute-module-5/?variant=cm5-104032)
- [Página ESP32-S3-WROOM](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
