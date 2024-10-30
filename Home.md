# Wiki del Proyecto: Elegoo Smart Robot V4 – Seguimiento de Mano

## 1. Introducción

Bienvenidos a la Wiki del proyecto "Smart Robot de Elegoo V4 – Seguimiento de Mano". Este repositorio documenta el desarrollo de un sistema de seguimiento de mano para el robot de Elegoo V4, diseñado para reconocer y seguir los movimientos de una mano en tiempo real. Nuestro equipo está conformado por:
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
