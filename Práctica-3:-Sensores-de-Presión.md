# Sensores de Presión
## Sistemas Programables | Ingeniería en Sistemas Computacionales | Instituto Tecnológico Superior de Huichapan
### Integrantes del Equipo:
* Gerardo Nava Arteaga
* Edwin Alan Segovia Rivera
* Carlos Javier Doniz Castillo
* Oziel Hernández Hernández
* Erik Omar Cruz Moreno
* Roman Doniz Castillo
## Descripción
Son dispositivos que miden la presión que se ejerce sobre un área determinada y la mide en unidades, cada vez que se ejerce o produce una delfexión, distorsión o cambio de volumen o dimensión. Pueden responder a la presión de un vacío perfecto (sensores de presión absoluta), a la presión atmosférica (sensores de presión manométrica), o a la presión de un segundo sistema (sensores de presión diferencial).
Existen distintos tipos de sensores:
* Sensor de presión absoluta: Cuenta con una cámara de referencia con una presión de referencia (vacío) calibrada, la cual realiza un cambio de voltaje al modificarse la calibración con la presión ejercida.
* Sensor de presión atmosférica: Cuenta con un barómetro, que mide la presión ejercida por la atmósfera terrestre.
* Sensor de presión relativa: Capta la variación de presión mediante la deformación de una membrana, que indica la diferencia de la presión ambiental.
* Sensor de presión diferencial: Miden la presión de una fuerza ejercida en dos puntos.
* Sensor de presión vacío: Miden la intensidad de la fuerza ejercida sobre un objeto previamente calibrado.
## Objetivo
Conocer un sensor de presión y probar su funcionamiento, así como conocer sus aplicaciones.
## Materiales
* Una placa protoboard
* Una placa Arduino UNO
* Un sensor de presión de fuerza-resistivo SEN-0066
* Un led
* Una resistencia de 330 Ohms
* Cables de conexión rápida
* Cables para protoboard
## Procedimiento
### Diagrama de Conexión
![Diagrama conexión Sensor Presion](https://image.ibb.co/fSERga/Presi_n.jpg)
### Código de programación en Arduino
int sensorPin = 2;
int ledPin = 13;
int sensorValue = 0;

void setup() {
// put your setup code here, to run once:
pinMode(ledPin, OUTPUT); 
Serial.begin(19200)
}

void loop() { 
// put your main code here, to run repeatedly:
sensorValue = analogRead(sensorPin); 
digitalWrite(ledPin, HIGH); 
delay(sensorValue);
digitalWrite(ledPin, LOW); 
delay(sensorValue); 
Serial.print(sensorValue);
Serial.print("\n");
}
### Video en Youtube
[Sensor de Presión](https://youtu.be/HKBzJtNFRSo)