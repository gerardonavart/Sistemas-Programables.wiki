# Módulo WiFi ESP8266
## Sistemas Programables | Ingeniería en Sistemas Computacionales | Instituto Tecnológico Superior de Huichapan
### Integrantes del Equipo:
* Gerardo Nava Arteaga
* Edwin Alan Segovia Rivera
* Carlos Javier Doniz Castillo
* Oziel Hernández Hernández
* Erik Omar Cruz Moreno
* Roman Doniz Castillo
## Descripción
Es un protocolo de conexión de dispositivos electrónicos de forma inalámbrica. Permite que dichos dispositivos se conecten a Internet a través de un punto de acceso de red inalámbrica, aunque tambien se puede utilizar para comunicar dispositivos sin la necesidad de tener acceso directo a internet. Este protocolo de comunicación fué concebido bajo la necesidad de establecer un mecanismo de conexión inalámbrica que fuera compatible con diferentes dispositivos.
Para esta práctica, se pueden utilizar dos tipos de dispositivos para comunicación WiFi:
* WiFi Shield Arduino: Similar al Shield utilizado para la conexión utilizando el protocolo Ethernet, permite crear un servidor web, funcionar como cliente, o ambos, utilizando el IDE de Arduino para ser programado. De cierta manera es más facil de utilizar, al funcionar bajo el mismo lenguaje de programación de un Arduino normal, siendo necesarias solo unas cuantas librerias. La principal desventaja de este dispositivo, es su alto costo.
* Módulo de WiFi ESP8266: Es un módulo que cuenta con su propia memoria y procesador para funcionar. Es más barato, pero su conexión a la placa Arduino y su funcionamiento suelen ser un problema, ya que este funciona bajo comandos AT, similares a los que utiliza el módulo de bluetooth.
## Objetivo
Conocer un relevador y probar su funcionamiento, así como conocer sus aplicaciones.
## Materiales
* Una placa protoboard
* Una placa Arduino UNO
* Un módulo de WiFi ESP8266
* Cables de conexión rápida
* Cables para protoboard
## Procedimiento
### Diagrama de conexión
![Diagrama conexión ESP8266](https://image.ibb.co/nHdTB5/ESP8266.png)
### Código de Programación (Configuración) en Arduino
`#include <SoftwareSerial.h>`
`SoftwareSerial BT1(3, 2); // RX | TX`
`char txt;`
`void setup()`
  `{  Serial.begin(9600);`
     `BT1.begin(9600);`
   `}`

`void loop()`
  `{if (Serial.available())`
   `{txt = Serial.read();`
    `BT1.print(txt);`
   `}    `
   `if (BT1.available())`
   `{txt = BT1.read();`
    `Serial.print(txt);`
   `}`
  `}`

## Código de Programación (Prueba) Arduino
`#include <SoftwareSerial.h>`
`SoftwareSerial BT1(3, 2); // RX | TX`
`int n1=0;`

`void setup()`
  `{Serial.begin(9600);`
   `BT1.begin(9600);`
   `pinMode(8,OUTPUT);`
   `pinMode(9,OUTPUT);`
   `}`



`void loop() `
`{ while (BT1.available() >0 )`
  `{char c = BT1.read();`
  `if (c == 71) `
  `{Serial.println("peticion web enviada");`
   `delay(500);`
   `servidor();`
     `}`
 `}`
 
`}`



`void escribir(String text)`
`{BT1.print("AT+CIPSEND=0,");  `
 `BT1.println(text.length());`
 `if (BT1.find(">"))             // Si se recibe el mensaje`
 `{Serial.println(text);`
  `BT1.println(text);            //mandamos el mensaje por el wifi `
  `delay(10);`
  `while ( BT1.available() > 0 ) `
  `{if (  BT1.find("SEND OK") )  //buscamos "ok" y luego salimos`
   `break; `
  `}`
 `}`
`}`

`void servidor(void) `
    `{ escribir("<!DOCTYPE HTML>");`
      `escribir("<html>");                                                  //una pagina web necesita esto <HTML> y </HTML> es el inicio y fin del documento`
      `escribir("<head><title>Prueba arduino esp8266 html :)</title>");    //nombre de la pestaña que llevara la pagina`
      `escribir("<meta http-equiv=\"refresh\" content=\"10\"></head>");    //tiempo para refrescar la pagina web`
      `escribir("<body><h1> <FONT SIZE=\"5\" COLOR=\"red\"> ejemplos </h1>");                              //titulo del inicio de la pagina`
      `escribir(" <BODY BGCOLOR=\"black\"> ");  `
      `escribir("<a href=\"http://www.lifeder.com/wp-content/uploads/2014/09/frases-para-pensar-abraham-lincoln.png\" target=\"_blank\"><img src=\"https://i.pinimg.com/736x/b4/79/f1/b479f19e996509b79bb758f40fb55a24--spiritual-enlightenment-healthy-mind.jpg\"  WIDTH=500 HEIGHT=500 BORDER=0  /></a><br /><br />");`
      `//Cargamos una imagen `
                              
         `for (int n1 = 0; n1 < 3; n1++) `
         `{ int lectura = analogRead(n1);`
            `escribir("<FONT FACE=\"Arial\" SIZE=\"5\" COLOR=\"blue\"> entrada del sensor </FONT>"); //escribimos y cambiamos el tamaño, letra y color`
            `escribir("(a");`
            `escribir( String(n1));  `
            `escribir(")");`
            `escribir(" es ");`
            `escribir(String(lectura));  //imprimimos la variable`
            `escribir("<br />");`
            `escribir("<br />");`
          `}`

           `for (int n2 = 8; n2 < 10; n2++) `
         `{ int estado = digitalRead(n2) ;`
            `escribir("<FONT FACE=\"Arial\" SIZE=\"5\" COLOR=\"green\"> entrada digital </FONT>"); //escribimos y cambiamos el tamaño, letra y color`
            `escribir("(pin");`
            `escribir( String(n2));  `
            `escribir(")");`
            `escribir(" es ");`
            `escribir(String(estado));  //imprimimos la variable`
            `escribir("<br />");`
            `escribir("<br />");`
          `}`
            
            `escribir("<DIV align=\"center\"><A HREF=\"http://www.example.com\" target=\"_blank\">hetpro.com</a><BR></DIV>");`

       `delay(1);`
       `BT1.println("AT+CIPCLOSE=0");`
       `//delay(500);`
    `}`


### Video en Youtube
[Módulo WiFi ESP8266](https://youtu.be/qh_-IAzmasQ)

