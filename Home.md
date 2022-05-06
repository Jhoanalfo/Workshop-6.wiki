Jhoan Sebastian Alvarado Forero
# Introducción
El Internet de las cosas (IoT) describe la red de objetos físicos que poseen sensores, software y otras tecnologías con el fin de conectarse e intercambiar datos con otros dispositivos y sistemas a través de Internet. En los últimos años, IoT se ha convertido en una de las tecnologías más importantes del siglo XXI. Con este podemos conectar objetos desde electrodomésticos, coches, termostatos, a Internet a través de dispositivos integrados, y con esto tener una comunicación entre personas, procesos y cosas.
Azure IoT Hub proporciona los bloques de creación para la creación de soluciones personalizadas para escenarios de IoT. 
Durante este trabajo buscaremos aprender acerca de esta plataforma, analizando y aprendiendo como hacer una conexión entre el simulador Raspberry Pi en línea y la nube, con el uso de Azure IoT Hub.
# Objetivo
Comprender y aplicar los conocimientos necesarios para leer datos de un sensor en el simulador de Raspberry Pi y enviar estos datos a un centro IoT.
# Elementos para el trabajo
## Sensor BME280
Este sensor tiene la capacidad de medir presión atmosférica, temperatura y humedad, además posee una precisión muy alta. En este ensamblaje se usa uno bastante pequeño lo que permite que se pueda usar para muchas aplicaciones, entre las más comunes están los drones para su autopiloto. Otras aplicaciones son: Monitoreo de clima, monitor de salud/fitness, automatización del hogar o domótica así como aire acondicionado.
#### Características técnicas:
 Sensor: Bosh BME280
* Temperatura: +/- 1Cº
* Humedad: +/- 3%
* Presión: +/- 1 hPa
* Alimentación: 3.3 a 5V
* Comunicación: I2C o SPI
* Dimensiones: 19x18x3 mm
* Peso: 1 gramo

## Raspberry Pi 3
Es un ordenador de placa única de formato compacto, que tiene como función el permitir desarrollar prototipos a nivel eléctrico e informático. 
Raspberry Pi es usado comúnmente para aplicaciones en colegios y universidades, ya que funciona como un computador pequeño pero con un costo mínimo en comparación a un computador de mesa o portátil. 
#### Características técnicas:
 
Placa base Raspberry Pi 3 tipo B+
* Procesador Broadcom BCM2837B0 Cortex-A53 64-bit SoC @ 1,4 GHz
* RAM: 1 GB LPDDR2 SDRAM
* Conexiones inalámbricas: Bluetooth 4.2 BLE, Wi-Fi Dual Band b/g/n/ac
* Conexión por cable: Gigabit Ethernet
* Decodificación y codificación H.264 1080p30
* Admite PoE 
* Lector de tarjetas micro-SD
* Header GPIO 40 pines
* Admite boot PXE
* Puerto de cámara CSI para conectar la cámara Raspberry Pi
* Puerto de visualización DSI para conectar la pantalla táctil Raspberry Pi
* 4 USB 2.0
* Compatible con los accesorios de Pi 3 Modelo B
* Alimentación 5V / 2,5 A 
![image](https://user-images.githubusercontent.com/82677572/167070214-e68d1834-5579-4ad0-81b6-edfa87615698.png)

#### _[30 usos de la Raspberry Pi que no conocías](https://www.ionos.es/digitalguide/servidores/know-how/un-vistazo-a-proyectos-basados-en-raspberry-pi/)_

## Azure IoT Hub
Azure IoT Hub es un servicio administrado, hospedado en la nube, que actúa como centro de mensajes para la comunicación entre una aplicación de IoT y los dispositivos conectados. Puede conectar millones de dispositivos y sus soluciones de back-end con confianza y de forma segura. La mayoría de los dispositivos se pueden conectar a un centro de IoT.("Conceptos de IoT y Azure IoT Hub", 2022)

#### Referencias:
¿Qué es el Internet de las cosas (IoT)?. Oracle.com. (2022). Retrieved 5 May 2022, from https://www.oracle.com/co/internet-of-things/what-is-iot/.

Sensor de Presión, Temperatura y Humedad BME280. Naylamp Mechatronics - Perú. (2022). Retrieved 5 May 2022, from https://naylampmechatronics.com/sensores-posicion-inerciales-gps/357-sensor-de-presion-temperatura-y-humedad-bme280.html.

Raspberry Pi 3 Model B+ - Placa base Raspberry Raspberry en LDLC. Ldlc.com. (2022). Retrieved 5 May 2022, from https://www.ldlc.com/es-es/ficha/PB00246555.html.

Connect Raspberry Pi web simulator to Azure IoT Hub (Node.js). Docs.microsoft.com. (2022). Retrieved 5 May 2022, from https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-raspberry-pi-web-simulator-get-started.

Conceptos de IoT y Azure IoT Hub. Docs.microsoft.com. (2022). Retrieved 5 May 2022, from https://docs.microsoft.com/es-es/azure/iot-hub/iot-concepts-and-iot-hub.


