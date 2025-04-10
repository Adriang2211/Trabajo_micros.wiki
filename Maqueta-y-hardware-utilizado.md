# La maqueta

...

# Los componentes

En esta sección se introducen brevemente los componentes que se han empleado en la construcción de la maqueta.

![](https://github.com/Adriang2211/Trabajo_micros/blob/main/Trabajo_micros/Images_wiki/Esquema_general_maqueta_rev1.svg)

## Alimentación del sistema

Para alimentar la maqueta, existen dos fuentes de alimentación. Por una parte, mediante un USB se proporcionan 5V a la placa de desarrollo con el PSoC, que a su vez reduce esta tensión a 3.3V. Por otra parte, para las etapas de potencia, se utiliza la corriente alterna de la red. Mediante un transformador monofásico de 50W, se reduce la tensión a 12Vac para mayor seguridad. Esto significa que las corrientes de pico rondarán los 17V. En consecuencia, el rectificador es capaz de proporcionar en la práctica alrededor de 16Vdc como máximo. Gracias a que es un rectificador controlado, por software, se limitará la tensión aplicada al motor elegido, que es de 12V como se explicará más adelante.

## PSoC 6

## Motor con encoder

En un ascensor real, la cabina no se acciona únicamente con un motor que recoge o libera cable. Existe un sistema de contrapesos que reduce la carga del sobre el motor. Sin embargo, en este caso, al tratarse de una pequeña maqueta y por simplicidad, un motor en lo alto de la maqueta acciona una polea sobre la que se enrolla el cable, que va directamente unido a la cabina.

El motor elegido es un motor de corriente continua alimentado a 12V. Este motor gira a 6000rpm. No obstante, posee una reductora con relación 1:150, que permite reducir la velocidad de giro a 40rpm, una velocidad más adecuada para este sistema. Además, gracias a la reductora, se dispone del par suficiente para elevar la cabina del ascensor.

Para invertir el sentido de giro, se ha optado por el uso de dos relés que invierten las conexiones del motor. Los relés se han conectado de tal forma que en caso de fallo, no produzcan un cortocircuito. El uso de relés permite evitar la construcción de un rectificador de onda completa, que sí que podría generar tensiones negativas a la salida. Sin embargo, la construcción de este rectificador sería algo más compleja y cara, puesto que serían necesarios dos circuitos completos de detección de paso por cero y disparo del tiristor, y 4 tiristores en lugar de uno.

## Rectificador controlado de media onda

El rectificador se ha construido con un tiristor. Para controlar la tensión a la salida, el microcontrolador elige el momento en el que dispara el tiristor, es decir, el momento en el que empieza a conducir.

Para lograr elegir correctamente el momento en el que dispara el tiristor, es necesario utilizar un sistema que permita detectar el paso por cero de la onda de corriente alterna de la entrada.

Por seguridad, para aislar el microcontrolador (que funciona a 3.3V) de la tensión de alimentación alterna (12Vac), se han empleado optoacopladores tanto para el disparo del tiristor como para la detección del paso por cero. Además, si no se utilizasen optoacopladores, el disparo del tiristor sería más complicado debido a la ausencia de una referencia de tensión común para el microcontrolador y para el tiristor, conectado al suministro de corriente alterna.

Lógicamente, uno de los mayores problemas del uso de un rectificador controlado de media onda es el rizado de la tensión de salida. Para reducirlo, ha sido necesario el uso de un condensador de gran capacidad, concretamente de 1mF. También se han conectado condensadores en la entrada del rectificador para reducir los armónicos generados, que además producen un calentamiento innecesario e indeseable del transformador.

## Monitorización de la tensión

Se emplea un voltímetro de panel que necesita ser alimentado con un suministro de corriente continua independiente del motor. Esto se debe a que si se usa la salida del mismo rectificador, cuando el motor esté parado o funcione a velocidades muy bajas, la tensión no sería suficiente para alimentar el voltímetro.

Por este motivo, se opta por construir otro rectificador de media onda con otro tiristor. Aunque el voltímetro puede trabajar a tensiones elevadas de alimentación según sus especificaciones, se opta por reducir la tensión. Para ello se controla el disparo del tiristor con un divisor de la tensión de alimentación alterna conectado a su puerta. De este modo, comenzará a conducir cuando la onda de alterna alcance un determinado valor fijo de voltaje.
