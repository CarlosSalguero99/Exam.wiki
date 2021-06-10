# Protocolo de sanidad COVID-19
# Entrada Segura
Nombre del Proyecto:

Dispositivo de Sanidad Automatizado

## Integrantes
* Carlos Jesús Salguero Rosales (A01732325)
* Laura Patricia Carrasco Molina (A01731531)
* Víctor Darío Alor López (A01731643)
## Introducción
En el ultimo año hemos vivido una situación muy complicada para toda la sociedad y en todos los ámbitos. El COVID-19 resulto ser una de las situaciones de gran impacto, sin embargo, como sociedad hemos podido salir adelante y listo para afrontar lo que se aproxime. No obstante, debemos seguir con los protocolos de seguridad para que esta enfermedad no se siga propagando y volvamos a tener una nueva normalidad. Es por eso que diseñamos un sistema el cual nos permite hacer la entrada a cualquier local comercial más seguro, ágil e incluso con la recopilación de datos.
## Desarrollo
Para este proyecto el sistema implementado cuenta con tres sensores los cuales son: un sensor de temperatura, un sensor de proximidad y un push button el cual funcionará como un dispensador de gel. Todo esto será implementado a través de una Raspberry y un Arduino los cuales se comunicarán por medio de los protocolos de UART e I2C.
Para la recopilación de datos se utilizara la aplicación de WIA la cual se actualizará cada 10 segundos y en esta nos mostrada los datos obtenidos como lo son la temperatura de las personas, la proximidad del sensor al tomar la temperatura y si es que presiono el botón para poder tomar gel y acceder al local. 

## Diagrama de Conexiones
https://drive.google.com/file/d/1Xq3szRQ_m6mMBXBKODIwNmF1H87VKEQe/view?usp=sharing

### Conexiones Arduino:
https://drive.google.com/file/d/1wVCR7esJUi2ocdu7TRQF3_MM_yEOTJJA/view?usp=sharing
https://drive.google.com/file/d/19_vRoYZeCT36IO0GAbvrKWM8qpOKSKt0/view?usp=sharing


### Conexiones de Raspberry:
https://drive.google.com/file/d/1hjC962y2dg_uDtG76Hf2pQwjQzEq7v1K/view?usp=sharing
https://drive.google.com/file/d/1jsGewmk1xtW8lNRI5x94TGeodBstQCMt/view?usp=sharing
## Videos

https://youtu.be/D2TLoMchnRk

## Secuencia y Guía de Usuario

Nuestro sistema funciona de una manera simple. Al iniciar nos mostrara un mensaje de bienvenida el cual será mostrado en la interfaz de usuario. Posteriormente nos tendremos que acercar al sensor para que tome nuestra temperatura, en caso de estar lejos del sensor, la interfaz nos indicara que nos acerquemos. Una vez cerca del sensor de temperatura, nos la tomara y nos la mostrara en la misma interfaz. Para finalizar nos pedirá oprimir el botón que nos dispensará el gel antibacterial, una vez cumpliendo todos los requisitos, nos mostrará una luz verde que nos dará acceso al local. En caso de no cumplir, ya sea con la temperatura o al oprimir el botón, se encenderá una luz roja que nos negara el acceso.

## Código
`
