# Actuadores Mecánicos - Motor a Pasos
## Sistemas Programables | Ingeniería en Sistemas Computacionales | Instituto Tecnológico Superior de Huichapan
### Integrantes del Equipo:
* Gerardo Nava Arteaga
* Edwin Alan Segovia Rivera
* Carlos Javier Doniz Castillo
* Oziel Hernández Hernández
* Erik Omar Cruz Moreno
* Roman Doniz Castillo
## Descripción
--TEORIA
## Objetivo
Conocer un motor a pasos y probar su funcionamiento, así como conocer sus aplicaciones.
## Materiales
* Una placa protoboard
* Una placa Arduino UNO
* Un puente H L293D
* Un motor a pasos M42SP-6TE
* Cables de conexión rápida
* Cables para protoboard
## Procedimiento
### Diagrama de conexión
![Diagrama conexión stepper](https://image.ibb.co/gkHjz5/Pasos.jpg)
### Código de Programación Básico en Arduino
#include <Stepper.h>
Stepper stepper(200, 8,9,10,11);

void setup() {

stepper.setSpeed(60);

}

void loop() {

stepper.step(200);

delay(1000);

stepper.step(-200);

delay(1000);

}
### Video en Youtube
[Motor a Pasos](https://youtu.be/ZsJFO9CVbgU)