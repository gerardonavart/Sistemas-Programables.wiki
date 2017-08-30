# Actuadores Eléctricos - Relevador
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
Conocer un relevador y probar su funcionamiento, así como conocer sus aplicaciones.
## Materiales
* Una placa protoboard
* Una placa Arduino UNO
* Un sensor de movimiento
* Un relevador
* Una resistencia de 330 ohms.
* Un foco de corriente alterna
* Un transistor 
* Cables de conexión rápida
* Cables para protoboard
## Procedimiento
### Diagrama de conexión
![Diagrama conexión relevador](https://image.ibb.co/im6ibk/Relevador.png)
### Código de Programación Básico en Arduino
const int pinSensor=3;

const int pinTransistor=4;

int estado;

void setup() {

  // put your setup code here, to run once:

  pinMode(pinSensor, INPUT);

  pinMode(pinTransistor, OUTPUT);

  digitalWrite(pinTransistor, LOW);  

}

void loop() {

  // put your main code here, to run repeatedly:

  estado=digitalRead(pinSensor);      //lEEMOS EL ESTADO DEL SENSOR

  if(estado==HIGH){                   //SI HAY MOVIMIENTO

    digitalWrite(pinTransistor, HIGH);//ENCENDEMOS EN TRANSISTOR

  } else {                             //SI NO HAY MOVIMIENTO

    digitalWrite(pinTransistor, LOW); //APAGAMOS EL TRANSISTOR

  }
  
}
### Video en Youtube
[Relevador](https://youtu.be/g9sdNGNr6Bs)

