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

# Raspberry Pi 3
Es un ordenador de placa única de formato compacto, que tiene como función el permitir desarrollar prototipos a nivel eléctrico e informático. 
Raspberry Pi es usado comúnmente para aplicaciones en colegios y universidades, ya que funciona como un computador pequeño pero con un costo mínimo en comparación. 