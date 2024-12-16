## 1. Materiales
Para llevar a cabo este proyecto, necesitaremos los siguientes materiales:

### 1.1 Materiales necesarios:

### 1.1.1. **Kit de [Elegoo Smart Robot V4](https://www.elegoo.com/blogs/arduino-projects/elegoo-smart-robot-car-kit-v4-0-tutorial?srsltid=AfmBOoqh69lwhB4p94bmjPMUcalGrR8RWpb2VWuAQkhJbaQFTdQB67Ph)**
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

### 1.1.2. **Cámara compatible**
   - **Modelo**: OV2640
   - Función: Captura de imágenes y procesamiento de datos para detección de manos y obstáculos.

### 1.1.3. **Piezas de [LEGO](https://www.lego.com/es-es/product/lego-large-creative-brick-box-10698)**
   - 1000 piezas para personalización y soporte estructural del robot.

### 1.1.4. **Portátil**
   - Utilizado para programación, procesamiento de datos y control remoto.

### 1.1.5 Software Utilizado

- **Arduino IDE**
   - Para programación de microcontroladores y control de sensores/actuadores.

-  **OpenCV**
   - Biblioteca para procesamiento de imágenes, detección de objetos y análisis visual.

- **Python**
   - Control de alto nivel.
   - Integración con OpenCV para procesamiento de imágenes y análisis de datos.

### 1.2 Planos

#### 1.2.1 Planos del chasis
Aquí adjunto el enlace para poder ver los [planos proporcionados por elegoo](https://github.com/Ruben249/Mecatronica-Proyecto/blob/main/User_Manual_kit_elegoo.pdf). Los planos creados por nosotros parten de un modelo simplificado:
<img src="https://github.com/user-attachments/assets/0427c7a3-2639-4d56-bb8e-4be58418e8ee" width="800"/>
<img src="https://github.com/user-attachments/assets/97d9c03d-392b-4dfc-a666-9584f9fd8b65" width="800"/>

_Los ficheros en svg en el siguiente [enlace](https://github.com/Ruben249/Mecatronica-Proyecto/tree/main/vistas_acotadas/planos_svg/coche)_


#### 1.2.2 Planos de estructura de protección
- Parachoques:
<img src="https://github.com/user-attachments/assets/2e606768-8b0b-4275-8f5f-185e99c5fbb4" width="800"/>
<img src="https://github.com/user-attachments/assets/dc5faa80-d201-42ab-8e72-25684b538348" width="800"/>

_Los ficheros en svg en el siguiente [enlace](https://github.com/Ruben249/Mecatronica-Proyecto/tree/main/vistas_acotadas/planos_svg/parachoques)_

- Capota:
<img src="https://github.com/user-attachments/assets/4497b8be-78b5-4eca-be8d-6cf1a61ce44b" width="800"/>
<img src="https://github.com/user-attachments/assets/e62063a4-df59-482d-a744-b6b2587fabf5" width="800"/>

_Los ficheros en svg en el siguiente [enlace](https://github.com/Ruben249/Mecatronica-Proyecto/tree/main/vistas_acotadas/planos_svg/capota)_

- Funda cámara:
<img src="https://github.com/user-attachments/assets/afc07fe9-8d8f-4a62-8679-7b7059708ad6" width="800"/>

_Los ficheros en svg en el siguiente [enlace](https://github.com/Ruben249/Mecatronica-Proyecto/tree/main/vistas_acotadas/planos_svg/camera)_


#### 1.2.3 Planos de estructuras estéticas

- Alerón:
<img src="https://github.com/user-attachments/assets/ac97851a-ebbb-40b3-bf19-b5f50424e64e" width="800"/>
<img src="https://github.com/user-attachments/assets/8517a7ca-34e3-48c8-bc00-2af458f1332f" width="800"/>

_Los ficheros en svg en el siguiente [enlace](https://github.com/Ruben249/Mecatronica-Proyecto/tree/main/vistas_acotadas/planos_svg/aleron)_

#### 1.3 Modelo fritzing

- Cableado y Hardware:

![imagen](https://github.com/user-attachments/assets/9b2f5b6b-3264-4f60-bb09-87cc5ad2688f)



Aquí podéis descargar el [modelo](https://github.com/Ruben249/Mecatronica-Proyecto/blob/main/Modelos_Fritzing/Robot_Fritzing.fzz)

## 2. Instalación de Software

Sigue estos pasos para instalar y configurar el entorno necesario para el proyecto.

### 2.1 Instalación de Arduino IDE
1. Descarga e instala el [Arduino IDE](https://www.arduino.cc/en/software).
2. Configura la placa y el puerto para el esp32 de Elegoo V4:
   - Abre Arduino IDE.
   - Ve a **Tools > Board > AI Thinker ESP32-CAM**.
   - Configura el puerto donde esté conectado el Elegoo en tu ordenador.
3. Añadir el URL necesario para la esp32:
   - Ve a **File > Preferences > Additional Board Manager URL > Pegar: https://dl.espressif.com/dl/package_esp32_index.json**.

### 2.2 Instalación de Python y OpenCV
1. Instala Python desde [python.org](https://www.python.org/downloads/). Es necesario instalar la versión 3.8.3 ya que es la versión compatible con mediapipe.
2. Abre la terminal y ejecuta el siguiente comando para instalar OpenCV y mediapipe (es la librería que permite la detección de manos):
```bash
pip install opencv-python
pip install mediapipe
```

### 2.3 Instalación de Librerías Adicionales
Asegúrate de instalar todas las dependencias necesarias para controlar el Elegoo Smart Robot. Algunas librerías adicionales pueden incluir:
```bash
pip install numpy
pip install pyautogui
pip install paho-mqtt
```
Dentro del propio Arduino es necesario instalarse la libreria esp32 by Espressif systems:

<img src="https://github.com/user-attachments/assets/a873babe-2391-4ca1-9566-86d2a26e9e67" width="800">

Para poder depurar la mensajería por MQTT, hemos instalado el mosquitto para poder ver lo que se publica en el topic.
```bash
sudo apt install mosquitto mosquitto-clients
```
Una vez instalado, es necesario usar el siguiente comando en una terminal. Ten en cuenta que tiene que estar conectado a la misma red wifi que el portátil y la esp32:
```bash
mosquitto_sub -h test.mosquitto.org -p 1883 -t "gestos/mano"
```

### 2.4 Programación placa Arduino
Para programar la placa de Arduino para poder controlar los motres del coche y sus sensores, es necesario cambiar el board:

- Abre Arduino IDE.
- Ve a **Tools > Board > Arduino Uno**.

<img src="https://github.com/user-attachments/assets/390b3d45-9e7f-4a11-b59b-032ad7e998e7" width="800">

### 2.5 Conexión red wifi
Para que la comunicación sea viable es necesario que la ESP32 y el PC estén conectados a la misma red wifi. Para no publicar los mensajes enviados por el portátil en la red de la universidad hemos optado por utilizar nuestra wifi privada.


## 3. Desarrollo del Proyecto

### 3.1 Montaje del kit de Elegoo
En primer lugar, para disponer del material necesario se solicitó un kit Smart Robot Car V4.0 en los laboratorios de la universidad. Al venir por piezas, el primer paso era montarlo:

<div align="center">
    <img src="https://github.com/user-attachments/assets/71565e82-266e-4754-b637-4956f3afc815" width="800">
</div>
Para realizar un correcto montaje, este es el [manual de instrucciones](https://github.com/Ruben249/Mecatronica-Proyecto/blob/main/User_Manual_kit_elegoo.pdf) con los pasos a seguir.


Una vez logramos montar el Smart robot, el siguiente paso fue construir la estructura LEGO para la protección del mismo.

### 3.2 Montaje de carrocería con LEGO
#### 3.2.1 Carcasa de Protección
La estructura principal del vehículo está rodeada por una carcasa colorida hecha con bloques de LEGO. Esta carcasa cumple dos funciones:

<img src="https://github.com/user-attachments/assets/3830689b-334b-48ed-b4d9-12408db953b2" alt="WhatsApp Image" width="266.6"/>
<img src="https://github.com/user-attachments/assets/920c14f4-b874-4afe-9a4c-c22cbd3d68f5" alt="WhatsApp Image" width="266.6"/>
<img src="https://github.com/user-attachments/assets/9c3ed772-ec0e-4523-b9a9-4f550002ea92" alt="WhatsApp Image" width="266.6"/>

   - Protección de Cables y Componentes: al encerrar los componentes electrónicos, como el controlador y los cables, evitamos que se dañen por contacto accidental con objetos externos o durante la manipulación.

   - Estabilidad: la estructura de LEGO aporta rigidez al montaje, lo cual ayuda a mantener los componentes en su lugar mientras el vehículo está en movimiento.

#### 3.2.2. Parachoques Frontal
En la parte delantera del vehículo, hemos agregado un parachoques hecho con piezas de LEGO que sobresale ligeramente. Este parachoques tiene dos propósitos:

   - Absorber Impactos: protege al vehículo en caso de colisiones frontales, evitando que los sensores y otros componentes reciban daños directos.

   - Integración con Sensores: se ha dejado espacio para un módulo de sensor ultrasónico, montado en la parte frontal, que permite la detección de obstáculos. Esto es esencial para la navegación autónoma, ya que el sensor ayuda a que el vehículo detecte y evite obstáculos en su trayectoria.


<img src="https://github.com/user-attachments/assets/f0110e33-ce9d-4211-9b1f-05d734b14d77" alt="WhatsApp Image" width="266.6"/>
<img src="https://github.com/user-attachments/assets/8cbbf73a-99fb-4642-a607-effa591d8b11" alt="WhatsApp Image" width="266.6"/>
<img src="https://github.com/user-attachments/assets/0cc913bb-7ed4-446e-a89b-d992318173ba" alt="WhatsApp Image" width="266.6"/>

#### 3.2.3 Mejora estética
Para darle a la estructura un diseño más elegante y monocromático, decidimos pintar todas las piezas de color negro mate.

<img src="https://github.com/user-attachments/assets/fcf6ead1-8299-41f7-9e62-deb504dd2163" width="400"/>

#### 3.2.4 Ventajas del Diseño Modular con LEGO:
El uso de piezas de LEGO para la carcasa y el parachoques permite una gran flexibilidad y personalización. Se puede adaptar el diseño fácilmente según los cambios que se realicen en el hardware, y es sencillo desarmar y volver a montar la estructura para ajustes rápidos. Además, esta elección facilita que el proyecto sea accesible y seguro para trabajos experimentales, especialmente en entornos educativos.

#### 3.3.1 Programación en la esp32
Para programar la cámara y la conexión MQTT, es necesario usar la aplicación Arduino IDE anteriormente comentada.

#### 3.3.2 Programación python
Para procesar la información que nos proporciona la cámara, hay que usar una aplicación de programación al estilo de Visual Studio Code e instalarse las dependencias anteriormente indicadas.

#### 3.3.3 Programación placa Arduino
Por último, para programar la placa de arduino hay que usar también Arduino IDE.
Cabe destacar que cada vez que se sube código a la placa es necesario ponerla en modo upload, mientras que cuando queremos ejecutarlo hay que poner en cam.
A continuación adjunto una foto donde se puede apreciar la parte del arduino donde está esto que he comentado:

<div align="center">
    <img src="https://github.com/user-attachments/assets/de75e4a5-4245-410f-b381-56da90a4d1dd" width="800">
</div>

## 4. Resultados Esperados

Para permitir que el robot siga una mano, se utiliza OpenCV para identificar la forma de la mano en el video capturado y calcular su posición en relación con el robot. El algoritmo básico es el siguiente:

1. Captura continua de video con la esp-32.
2. Publicación de la imagen en un servidor.
3. Suscripción con un código python a la URL del servidor.
4. Procesamiento de la imagen con el código python y con mediapipe.
5. Comunicación por MQTT entre el código python y la esp32.
6. Comunicación en serie entre la esp32 y el arduino.
7. Respuesta del arduino ante la información procesada.

## 5. Problemas encontrados

-El primer problema con el que nos hemos enfrentado ha sido que nuestra esp32, la esp32-Wroover, es un modelo distinto al normal, ya que está un poco modificada respecto a la original.
Esto nos causó que a la hora de incluir el modelo, no fuese el de la documentación de esp32 ni la que aparece en internet, sino que tuvimos que ir probando los modelos que aparecen en el código de ejemplo hasta encontrar el nuestro, ya que no aparecía en la documentación de Elegoo. El modelo es:
```bash
   define CAMERA_MODEL_M5STACK_WIDE // Has PSRAM
```

-Otro error que nos entorpeció bastante fue que la cámara, cuando su fuente de alimentación era la batería del robot, hacía que la calidad del streaming bajase, quedándose incluso pillado. Para solucionar esto, ajustamos a mano unos valores del streaming. La mejor combinación de valores fuela siguiente:

![valores_streaming](https://github.com/user-attachments/assets/de58699a-d8f7-4459-a734-7aaa59507e41)

-Otro error que tuvimos que solventar fue que la versión 3.8.3 de python no es compatible con selenium, lo cual nos permitía abrir el navegador con python. Entonces, decidimos que lo mejor era abrirlo a mano nosotoros y capturar la pantalla con pyautogui.

-Un error muy tedioso que tuvimos fue que en la conexión en serie hay que añadir los pines dela esp32 para que se envíen los mensajes con exíto.

-El último error que tuvimos fue a la hora de transmitirse los mensajes entre la placa de arduino y la esp32. El problema consistía en que no solo se mandaban los caracteres correspondientes, sino que también se mandaba /n y /r. Para solucionarlos, cuando leíamos el mensaje, hacíamos message.tim(), siendo message la variable donde leíamos el mensaje en el arduino.

## 6. Mejoras futuras
La versión creada es la 1.1.4. Para un futuro, sería conveniente mejorar los siguientes aspectos:
- Cambiar la esp32-Wrover por la [ESP32-S3-WROOM](https://www.mouser.es/ProductDetail/Espressif-Systems/ESP32-S3-WROOM-1-N4R2?qs=Li%252BoUPsLEns3eX9krmrDyw%3D%3D&mgh=1&vip=1&utm_id=19105062713&gad_source=1&gclid=Cj0KCQiAx9q6BhCDARIsACwUxu5_8a5ou7l76bid9Mg_o7IE0RvswMV8w8LmJw1APA4z2PbKmPlrqlUaAj-2EALw_wcB), la cual es superior en términos de procesamiento y conectividad. Esto la hace más adecuada para nuestro proyecto, el cual necesitan una transmisión en vivo de alta calidad y una conectividad Wi-Fi más confiable. Además cuenta con soporte para Bluetooth 5.0.
- Añadir una [Raspberry Pi](https://www.raspberrypi.com/products/compute-module-5/?variant=cm5-104032) al chasis para que no sea necesario tener que usar el portátil y que sea más compacto.
- Implementarle en el software que gire a la izquierda o a la derecha
- Implementar el ultrasonidos para evitar colisiones.
- Implementar el servo para que si no encuentra una mano gire la cámara en busca de ella.

## 7. Videos
- [Vídeo de procesamiento rápido](https://youtu.be/qPYxiZzbFzo)
- [Vídeo del comportamiento del robot](https://youtube.com/shorts/_fX-k46HrW0?si=R6bWQDq7aRyi7VcZ)
- [Cómo ejecutar el código](https://youtube.com/shorts/GqVxd4gRfF0?si=GTG-VgV9AdK9l83q)

## 8. Recursos Adicionales

- [Documentación de Elegoo Smart Robot V4](https://elegoo.com)
- [Documentación Diseño 3D](https://grabcad.com/library/elegoo-smart-robot-car-v3-0-1)
- [Guía de Instalación de OpenCV](https://opencv.org/releases/)
- [Documentación de Arduino IDE](https://www.arduino.cc/en/software)
- [Documentación de python](https://www.python.org/downloads/release/python-383/)
- [Documentación FreeCad](https://www.freecad.org/thankyou.php?url=https%3A%2F%2Fgithub.com%2FFreeCAD%2FFreeCAD%2Freleases%2Fdownload%2F1.0.0%2FFreeCAD_1.0.0-conda-Windows-x86_64-installer-1.exe&lang=es_ES)
- [Página Raspberry Pi](https://www.raspberrypi.com/products/compute-module-5/?variant=cm5-104032)
- [Página ESP32-S3-WROOM](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
