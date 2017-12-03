THE OBJECTIVE IS TO REGULATE THE LIGHT WITH THE SENSOR

To start working with this element we must know how to connect it:

![](https://github.com/Albi11/Project-arduino/blob/master/circuitos/distancia%20esquema.png)
_Connection Diagram. This is how is connect with the arduino._

Here we can see how work this sensor
![](https://github.com/Albi11/Project-arduino/blob/master/fotos/sensor%20ultrasonico%20funcionamiento.jpg)


This is the code of the sensor, we have copied the code and change some parts to make it better for our objective to see what happened with this code

````java
const int EchoPin = 3;
const int TriggerPin = 2;
const int LedPin = 6;
long duration, distanceCm;
int val;
 
void setup() {
   Serial.begin(9600);
   pinMode(LedPin, OUTPUT);
   pinMode(TriggerPin, OUTPUT);
   pinMode(EchoPin, INPUT);
}
 
void loop() {
   int cm = ping(TriggerPin, EchoPin);
   Serial.print("Distancia: ");
   Serial.println(cm);
   delay(1000);
   val = map(distanceCm, 5,30 , 0, 255); // Se escala la lectura ddel sensor de distancia
   analogWrite (LedPin, val); // Selección pin de salida e intensidad
   if (distanceCm>30 || distanceCm<5){
    analogWrite( LedPin,0);
   }
}
 
int ping(int TriggerPin, int EchoPin) {

   
   digitalWrite(TriggerPin, LOW);  //para generar un pulso limpio ponemos a LOW 4us
   delayMicroseconds(4);
   digitalWrite(TriggerPin, HIGH);  //generamos Trigger (disparo) de 10us
   delayMicroseconds(10);
   digitalWrite(TriggerPin, LOW);
   
   duration = pulseIn(EchoPin, HIGH);  //medimos el tiempo entre pulsos, en microsegundos
   
   distanceCm = duration * 10 / 292/ 2;   //convertimos a distancia, en cm
   return distanceCm;
   
}
````


And here we mixed Adafruit code with the lecture of the sensor, we've taken a mix of both codes and we produce that one:

````java
// NeoPixel Ring simple sketch (c) 2013 Shae Erisson
// released under the GPLv3 license to match the rest of the AdaFruit NeoPixel library

#include <Adafruit_NeoPixel.h>
#ifdef __AVR__
#include <avr/power.h>
#endif

// Which pin on the Arduino is connected to the NeoPixels?
// On a Trinket or Gemma we suggest changing this to 1
#define PIN            6
int i;

// How many NeoPixels are attached to the Arduino?
#define NUMPIXELS      4

// When we setup the NeoPixel library, we tell it how many pixels, and which pin to use to send signals.
// Note that for older NeoPixel strips you might need to change the third parameter--see the strandtest
// example for more information on possible values.
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

int delayval = 500; // delay for half a second
const int EchoPin = 3;
const int TriggerPin = 2;
const int LedPin = 8;
long duration, distanceCm;
int val;




void setup() {
  // This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  // End of trinket special code

  pixels.begin(); // This initializes the NeoPixel library.
  Serial.begin(9600);
  pinMode(LedPin, OUTPUT);
  pinMode(TriggerPin, OUTPUT);
  pinMode(EchoPin, INPUT);

}


void loop() {

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.
  int cm = ping(TriggerPin, EchoPin);
  Serial.print("Distancia: ");
  Serial.println(cm);
  delay(1000);
  val = map(distanceCm, 5, 400 , 0, 255); // Se escala la lectura ddel sensor de distancia




  if (distanceCm <= 20 && distanceCm >= 5) {

    for (int i = 0; i < NUMPIXELS; i++) {
      pixels.setPixelColor(i, pixels.Color(val, val, val)); // Moderately bright green color.

    }
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

}




int ping(int TriggerPin, int EchoPin) {

   
   digitalWrite(TriggerPin, LOW);  //para generar un pulso limpio ponemos a LOW 4us
   delayMicroseconds(4);
   digitalWrite(TriggerPin, HIGH);  //generamos Trigger (disparo) de 10us
   delayMicroseconds(10);
   digitalWrite(TriggerPin, LOW);
   
   duration = pulseIn(EchoPin, HIGH);  //medimos el tiempo entre pulsos, en microsegundos
   
   distanceCm = duration * 10 / 292/ 2;   //convertimos a distancia, en cm
   return distanceCm;
   
}
````
Reference:
* Adafruit library https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation
* Proximity sensor https://www.luisllamas.es/medir-distancia-con-arduino-y-sensor-de-ultrasonidos-hc-sr04/