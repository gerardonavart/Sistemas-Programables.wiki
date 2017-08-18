# PRACTICA1: CONEXIÓN DE UNA FOTORESISTENCIA

## Descripción de la practica


se llevará acabó la programación e instalación de una fotoresistencia, que se montará en una protoboard.

## Objetivo

Comprender el funcionamiento de la fotoresistencia, así como la conexión de la misma utilizando un 

## Materiales
* 1 Placa Arduino uno
* 1 Fotoresistencia 
* Cable para protoboard
* 1 Protoboard
* 1 LED
* 1 Resistencia de 1 kilo ohm

## Procedimiento
1. Cargamos el programa en el Arduino UNO
 codigo que se implementa en el Arduino.

`` const int ledpin=13;
`` const int ldrpin=A0;
`` void setup()
`` {
`` Serial.begin(9600);
``  pinMode(ledpin, OUTPUT);
``  pinMode(ldrpin, INPUT);
``  }
``  void loop() 
`` {

``  int ldrStatus=analogRead(ldrpin);
``  Serial.print(ldrStatus);
`` Serial.print("\n");
`` if(ldrStatus>100)
`` digitalWrite(ledpin,HIGH);
`` else
`` digitalWrite(ledpin,LOW);
`` delay(100);
`` }

2. Debemos armar el circuito como se muestra en el siguiente diagrama. 

 ![](https://photos.google.com/photo/AF1QipOXWUGnIckwQJv9XohkI02Tv8yL9mCdP9yPfVBO)

3. De la parte del Arduino UNO ubicamos la parte análoga y del conector denominado A0 va a salir un cable así a la Protoboard aun extremo de nuestra fotoresistencia.
4. El otro extremo de la fotoresistencia se conectará a la alimentación del positivo (recordar que la fotoresistencia no tiene polaridad.).  
5. Dela parte de los conectores de digital conectar del puerto GND a la protoboard con la alimentación negativa.
6. Posteriormente el puerto 13 se conecta la protoboard en un extremo de la resistencia de 1 kilo ohm, el otro extremo va conectado al extremo del LED positiva, el otro extremo del LED va conectado a la alimentación negativa.
Así concluimos la conexión del sensor en la protoboard

Nota: Recordar que el LED tienen polaridad y hay que respetarla.

## Liga del video
Conexión de la fotoresistencia: https://youtu.be/TATvSclthYY

