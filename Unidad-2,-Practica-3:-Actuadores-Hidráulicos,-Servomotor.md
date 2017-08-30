# Actuadores Hidráulicos - Servomotor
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
Conocer un servomotor y probar su funcionamiento, así como conocer sus aplicaciones.
## Materiales
* Una placa protoboard
* Una placa Arduino UNO
* Un servomotor
* Un potenciómetro
* Cables de conexión rápida
* Cables para protoboard
## Procedimiento
### Diagrama de conexión
![Diagrama conexión servo](https://image.ibb.co/isMibk/Servo.png)
### Código de Programación Básico en Arduino
#include <Servo.h>
 
// Declaramos la variable para controlar el servo
Servo servoMotor;
 
void setup() {

  // Iniciamos el monitor serie para mostrar el resultado

  Serial.begin(9600);
 
  // Iniciamos el servo para que empiece a trabajar con el pin 9

  servoMotor.attach(9);
 
  // Inicializamos al ángulo 0 el servomotor

  servoMotor.write(0);

}
 
void loop() {
 
  // Vamos a tener dos bucles uno para mover en sentido positivo y otro en sentido negativo

  // Para el sentido positivo

  for (int i = 0; i <= 180; i++)

  {

    // Desplazamos al ángulo correspondiente

    servoMotor.write(i);

    // Hacemos una pausa de 25ms

    delay(25);

  }
 
  // Para el sentido negativo

  for (int i = 179; i > 0; i--)

  {

    // Desplazamos al ángulo correspondiente

    servoMotor.write(i);

// Hacemos una pausa de 25ms

delay(25);
}

}
### Video en Youtube
[Servomotor](https://youtu.be/yIjeMSnPfiQ)