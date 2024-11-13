# Wiki del Proyecto de Mecatrónica del Grupo 1

## 1. Introducción

Bienvenidos a la Wiki del proyecto "Follow Gesture". Somos el Grupo 1 de la asignatura de Mecatrónica de la carrera Ingeniería Robótica Software en la Universidad Rey Juan Carlos.

![logo_urjc](https://github.com/user-attachments/assets/0b4131dc-acc5-453f-879a-5d11abdf475d)

Este repositorio documenta el desarrollo de un sistema de seguimiento de mano para el robot de Elegoo V4, diseñado para reconocer y seguir los movimientos de una mano en tiempo real. Nuestro equipo está conformado por:
- **[Rubén Bautista Barajas](https://github.com/Ruben249)**
- **[Víctor Jiménez Trueba](https://github.com/vjimenez2021)**
- **[Mario Delicado Díaz](https://github.com/mdelicado2021)**

## 2. Objetivo

El objetivo de este proyecto es implementar un sistema que permita al robot [Elegoo V4](https://www.elegoo.com/blogs/arduino-projects/elegoo-smart-robot-car-kit-v4-0-tutorial?srsltid=AfmBOoqh69lwhB4p94bmjPMUcalGrR8RWpb2VWuAQkhJbaQFTdQB67Ph) identificar una mano humana y seguir sus movimientos. Para darle un toque personal al diseño, hemos añadido 1000 piezas de [LEGO](https://www.lego.com/es-es/product/lego-large-creative-brick-box-10698) que permiten crear un soporte personalizado para el portátil, extendiendo la funcionalidad del coche original de Elegoo.

## 3. Materiales

Para llevar a cabo este proyecto, necesitaremos los siguientes materiales:
- **Kit de [Elegoo Smart Robot V4](https://www.elegoo.com/blogs/arduino-projects/elegoo-smart-robot-car-kit-v4-0-tutorial?srsltid=AfmBOoqh69lwhB4p94bmjPMUcalGrR8RWpb2VWuAQkhJbaQFTdQB67Ph)**
![Coche-Elegoo](https://github.com/user-attachments/assets/b053d226-fa29-4d91-a783-cbdf71516a32)

- **Cámara compatible** (para capturar imágenes y realizar procesamiento de imagen)
- **Sensor de ultrasonido y otros sensores incluidos en el kit**
- **1000 piezas de [LEGO](https://www.lego.com/es-es/product/lego-large-creative-brick-box-10698)** para la personalización y soporte
- **Portátil**
- **Software**:
  - **Arduino IDE** (para programación de microcontroladores)
  - **OpenCV** (para procesamiento de imagen y detección de mano)
  - **Python** (para control de alto nivel y procesamiento de datos)

## 4. Instalación de Software

Sigue estos pasos para instalar y configurar el entorno necesario para el proyecto.

### 4.1 Instalación de Arduino IDE
1. Descarga e instala el [Arduino IDE](https://www.arduino.cc/en/software).
2. Configura la placa y el puerto para el Elegoo V4:
   - Abre Arduino IDE.
   - Ve a **Herramientas > Placa > Elegoo Smart Robot V4**.
   - Configura el puerto donde esté conectado el Elegoo.

### 4.2 Instalación de Python y OpenCV
1. Instala Python desde [python.org](https://www.python.org/downloads/).
2. Abre la terminal y ejecuta el siguiente comando para instalar OpenCV:
   ```bash
   pip install opencv-python

### 4.3 Instalación de Librerías Adicionales
Asegúrate de instalar todas las dependencias necesarias para controlar el Elegoo Smart Robot. Algunas librerías adicionales pueden incluir:
   ```bash
   pip install numpy
   ```
## 5. Desarrollo del Proyecto

### 5.1 Montaje del Follow Gesture
Lo primero fue ir al laboratorio a por el coche, el cual nos venía desmontado, por lo cual el primer paso de todo era montarlo:

![Montar](https://github.com/user-attachments/assets/8af61d15-88ac-4145-8a85-b81ed0ec1b7b)

Una vez logramos montar el Smart robot, fue necesario usar las piezas de lego para darle un toque especial y poder colocar nuestro ordenador en el elegoo.


### 5.2 Diseño del Algoritmo de Seguimiento de Mano
Para permitir que el robot siga una mano, se utiliza OpenCV para identificar la forma de la mano en el video capturado y calcular su posición en relación con el robot. El algoritmo básico es el siguiente:

1. Captura continua de video.
2. Detección de la mano mediante procesamiento de imagen.
3. Cálculo de la posición relativa de la mano respecto a la posición del robot.
4. Movimiento del robot en respuesta a la posición detectada de la mano.

### 5.3 Programación de la Comunicación entre Python y Arduino
Se estableció un sistema de comunicación serial entre Python y el microcontrolador del Elegoo. En este caso, Python envía los datos de la posición de la mano al Arduino, que interpreta los comandos y controla los motores del robot.

### 5.4 Montaje de carrocería con LEGO
1. Carcasa de Protección: La estructura principal del vehículo está rodeada por una carcasa colorida hecha con bloques de LEGO. Esta carcasa cumple dos funciones:
        Protección de Cables y Componentes: Al encerrar los componentes electrónicos, como el controlador y los cables, evitamos que se dañen por contacto accidental con objetos externos o durante la manipulación.
        Estabilidad: La estructura de LEGO aporta rigidez al montaje, lo cual ayuda a mantener los componentes en su lugar mientras el vehículo está en movimiento.

2.Parachoques Frontal: En la parte delantera del vehículo, hemos agregado un parachoques hecho con piezas de LEGO que sobresale ligeramente. Este parachoques tiene dos propósitos:
        Absorber Impactos: Protege al vehículo en caso de colisiones frontales, evitando que los sensores y otros componentes reciban daños directos.
        Integración con Sensores: Se ha dejado espacio para un módulo de sensor ultrasónico, montado en la parte frontal, que permite la detección de obstáculos. Esto es esencial para la navegación autónoma, ya que el sensor ayuda a que el vehículo detecte y evite obstáculos en su trayectoria.

Componentes Utilizados

    Piezas de LEGO: Utilizadas para construir tanto la carcasa como el parachoques. Su uso facilita modificaciones rápidas y una estética visual atractiva.
    Sensor Ultrasónico: Integrado en la estructura frontal para la detección de obstáculos.
    Controlador Elegoo: Alojado dentro de la carcasa de LEGO para mantener la protección del sistema electrónico.

Ventajas del Diseño Modular con LEGO

El uso de piezas de LEGO para la carcasa y el parachoques permite una gran flexibilidad y personalización. Se puede adaptar el diseño fácilmente según los cambios que se realicen en el hardware, y es sencillo desarmar y volver a montar la estructura para ajustes rápidos. Además, esta elección facilita que el proyecto sea accesible y seguro para trabajos experimentales, especialmente en entornos educativos.


## 6. Resultados Esperados

Se espera que el robot pueda:
- Detectar la mano del usuario en tiempo real.
- En función de si la mano está abierta o cerrada, avanza o retrocede.

## 7. Recursos Adicionales

- [Documentación de Elegoo Smart Robot V4](https://elegoo.com)
- [Guía de Instalación de OpenCV](https://opencv.org/releases/)
- [Documentación de Arduino IDE](https://www.arduino.cc/en/software)
