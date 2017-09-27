# Comunicación Bluetooth
## Sistemas Programables | Ingeniería en Sistemas Computacionales | Instituto Tecnológico Superior de Huichapan
### Integrantes del Equipo:
* Gerardo Nava Arteaga
* Edwin Alan Segovia Rivera
* Carlos Javier Doniz Castillo
* Oziel Hernández Hernández
* Erik Omar Cruz Moreno
* Roman Doniz Castillo
## Descripción
Es una especificación de comunicación que posibilita la transmisión de voz y datos entre diferentes dispositivos, mediante un enlace de radiofracuencia en la banda de 2.4 GHz. Este protocolo está diseñado específicamente a los dispositivos de bajo consumo, que requieren corto alcance de emisión y basados en transceptores de bajo costo. El bluetooth es utilizado actualmente en un gran número de dispositivos electrónicos, tales como smartphones, impresoras, auriculares, módems, wearables, entre otros.
## Objetivo
Conocer un módulo de bluetooth, conocer su funcionamiento, el protocolo de comunicación, así como conocer sus aplicaciones.
## Materiales
* Una placa protoboard
* Una placa Arduino UNO
* Un módulo bluetooth HC-05
* Cables de conexión rápida
* Aplicación Móvil "Arduino Bluetooth Controller"
## Procedimiento
### Diagrama de conexión
![Diagrama conexión módulo Bluetooth HC-05](https://image.ibb.co/cv0EjQ/Bluetooth_HC_05.png)
### Código de Programación (Configuración) en Arduino
`#include <SoftwareSerial.h>   // Incluimos la librería  SoftwareSerial  `
`SoftwareSerial BT(10,11);    // Definimos los pines RX y TX del Arduino conectados al Bluetooth`

`void setup(){`
  `Serial.begin(9600);   // Inicializamos  el puerto serie  `
   `BT.begin(38400);       // Inicializamos el puerto serie BT (Para Modo AT 2)`
  `Serial.println("Esperando comando ");`
`} `
 
`void loop()`
`{`
  `if(BT.available())    // Si llega un dato por el puerto BT se envía al monitor serial`
  `{`
    `Serial.write(BT.read());`
  `}`
 
  `if(Serial.available())  // Si llega un dato por el monitor serial se envía al puerto BT`
  `{`
     `BT.write(Serial.read());`
  `}`
  
`}`

### Video en Youtube
[Módulo Bluetooth HC-06](https://youtu.be/7HWWXL_O1wU)

