Bienvenidos a la wiki de mi trabajo de la asignatura de Microcontroladores del Máster Universitario en Ingeniería Electromecánica de la Escuela Técnica Superior de Ingeniería y Diseño Industrial de la UPM.

# Control de un ascensor

## Descripción general del trabajo

El trabajo consiste en controlar la velocidad de un ascensor y controlar su funcionamiento. En lugar de utilizar un driver que permita controlar la tensión de alimentación del motor de 12V mediante PWM, se utiliza un rectificador controlado de media onda, que es más representativo de los sistemas de electrónica de potencia que se pueden utilizar en instalaciones reales. Dado el reducido tamaño de la maqueta, no es necesario implementar un rectificador de onda completa.

Además de dicho control de velocidad, se pretende implementar el resto de la lógica del sistema.

## Objetivos principales

* Controlar la velocidad del ascensor mediante la variación de la tensión de alimentación de un motor de corriente continua.

* Programar la lógica del sistema (llamada del ascensor, acudir a una determinada planta...)

## Objetivos secundarios

* Realizar el control de velocidad mediante un rectificador controlado de media onda construido con un tiristor. Para ello se deberá implementar un circuito de detección de paso por cero de la onda de corriente alterna.

* Implementar comunicaciones (vía UART, Bluetooth, WiFi o I2C) para comunicar el microcontrolador con una placa Raspberry, lo que a su vez servirá de unión con el trabajo de la asignatura de Computadores y Programación, donde en principio se desarrollaría un sistema para la cabina del ascensor.