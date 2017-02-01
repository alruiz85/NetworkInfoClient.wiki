# NetworkInfoClient

## Introducción
NetworkInfoClient es una aplicación que actúa como cliente frente al servidor [NetworkInfoServer](https://github.com/alruiz85/NetworkInfoServer).

El objetivo es establecer una comunicación con el servidor, enviar peticiones, en concreto "getRadio", y tras recibir la información mostrarla en pantalla.

## Información
La aplicación se compone de dos clases, una es un JFrame, cuya principal misión es la de mostrar información en una pantalla de logs, y un par de botones para iniciar el cliente y enviar peticiones.

La segunda clase extiende de Thread y se encarga de crear un socket para establecer la comunicación con el servidor.
Además incorpora un listener para mostrar en la vista los mensajes e información que llegan del servidor, y el método sendMessage nos permite enviar mensajes al servidor. 

## Funcionamiento
Leer en [NetworkInfoServer](https://github.com/alruiz85/NetworkInfoServer)


