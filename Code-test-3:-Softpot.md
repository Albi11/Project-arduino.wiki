THE OBJECTIVE IS CONTROL THE LEDS THAT WE TURN ON WITH THE SOFTPOT

![](https://github.com/Albi11/Project-arduino/blob/master/circuitos/pot%20lineal%20esquema.png)
_Connection Diagram. This is how the Softpot is connect to the arduino_

Softpot and the potentiometer consist on the same idea although one is linear and the other rotative. 
As we have 60 pixels we are going to use two Softpots. 

Here we are going to put the code evolution to understand the last one...
First we were centered again in understanding how the pot works and we've done with three normal leds, and controling wich one turns on depending on the value that we recieve trhough the pot:

````java
int potenciometro = A1;
int val = 0;
int led1 = 3;
int led2 = 4;
int led3 = 2;

void setup(){
  Serial.begin(9600);
  pinMode (led1, OUTPUT);
  pinMode (led2, OUTPUT);
  pinMode (led3, OUTPUT);
  pinMode (potenciometro, INPUT);
}
 
void loop(){
  val = analogRead(potenciometro);
  Serial.println(val);
  delay(10);
  if (val<=100){
    digitalWrite(led1, HIGH);
    digitalWrite(led2, LOW);
    digitalWrite(led3, LOW);
   
  }
  else if (val<=250 && val>100){
    digitalWrite(led2, HIGH);
    digitalWrite(led1, LOW);
    digitalWrite(led3, LOW);
  }
   else if (val<=1023 && val>250){
    digitalWrite(led3, HIGH);
    digitalWrite(led2, LOW);
    digitalWrite(led1, LOW);
}
}
````


Then, we wanted to start working on Adafruit code with the softpot, and we've done the next code that works with a map and turn on the pixel that corresponds with the part we've touched. 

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
#define NUMPIXELS      10

// When we setup the NeoPixel library, we tell it how many pixels, and which pin to use to send signals.
// Note that for older NeoPixel strips you might need to change the third parameter--see the strandtest
// example for more information on possible values.
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

int delayval = 500; // delay for half a second
const int lectpot = A0; // Conexión del potenciómetro al pin A1
int brillo; // Variable tomada de la lectura del pot
int val; // Variable de salida del brillo


void setup() {
  // This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  // End of trinket special code

  pixels.begin(); // This initializes the NeoPixel librar
 Serial.begin(9600);
 pinMode (lectpot, INPUT);
    }


void loop() {

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.

brillo = analogRead (lectpot); // Lectura del valor del pot
val = map(brillo, 0, 1023, 0, 10); // Se escala la lectura del pot
delay(100);
    for (int i = 0; i < NUMPIXELS; i++) {
      pixels.setPixelColor(val, pixels.Color(2,2, 2)); // Moderately bright green color.
      pixels.show(); // This sends the updated pixel color to the hardware.
    }
    Serial.println(brillo);
}
````


We have detected a problem with this code using map: Potentiometer goes through 0 to 1023 but not in a proportionally way, in fact is an exponential one. FOr our idea, doesn't work. So, we've create our way instead of using map, just with intervals.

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
int i = 0;

// How many NeoPixels are attached to the Arduino?
#define NUMPIXELS      60

// When we setup the NeoPixel library, we tell it how many pixels, and which pin to use to send signals.
// Note that for older NeoPixel strips you might need to change the third parameter--see the strandtest
// example for more information on possible values.
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

int delayval = 500; // delay for half a second
const int lectpot1 = A0; // Conexión del potenciómetro al pin A1
const int lectpot2 = A2; // Conexión del potenciómetro al pin A1
int brillo; // Variable tomada de la lectura del pot
int val; // Variable de salida del brillo


void setup() {
  // This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  // End of trinket special code

  pixels.begin(); // This initializes the NeoPixel librar
  Serial.begin(9600);
  pinMode (lectpot1, INPUT);
  pinMode (lectpot2, INPUT);
}


void loop() {

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.

  int pot = analogRead (lectpot1); // Lectura del valor del pot
  int pot2 = analogRead (lectpot2);


  if (pot > 5 && pot < 18) {
    pixels.setPixelColor(0, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(30, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 19 && pot < 47) {
    pixels.setPixelColor(1, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(31, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 48 && pot < 69) {
    pixels.setPixelColor(2, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(32, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 69 && pot < 84) {
    pixels.setPixelColor(3, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(33, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 84 && pot < 100) {
    pixels.setPixelColor(4, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(34, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 100 && pot < 113) {
    pixels.setPixelColor(5, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(35, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 113 && pot < 129) {
    pixels.setPixelColor(6, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(36, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 129 && pot < 147) {
    pixels.setPixelColor(7, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(37, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 147 && pot < 170) {
    pixels.setPixelColor(8, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(38, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 170 && pot < 195) {
    pixels.setPixelColor(9, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(39, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }


  if (pot > 195 && pot < 235) {
    pixels.setPixelColor(10, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(40, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }


  if (pot > 235 && pot < 291) {
    pixels.setPixelColor(11, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(41, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }


  if (pot > 291 && pot < 382) {
    pixels.setPixelColor(12, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(42, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 382 && pot < 515) {
    pixels.setPixelColor(13, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(43, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot > 515 && pot < 822) {
    pixels.setPixelColor(14, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(44, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }



  if (pot2 > 5 && pot2 < 18) {
    pixels.setPixelColor(15, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(46, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 19 && pot2 < 47) {
    pixels.setPixelColor(17, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(47, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 48 && pot2 < 69) {
    pixels.setPixelColor(18, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(48, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 69 && pot2 < 84) {
    pixels.setPixelColor(19, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(49, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 84 && pot2 < 100) {
    pixels.setPixelColor(i + 4, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(i + 34, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 100 && pot2 < 113) {
    pixels.setPixelColor(20, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(50, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 113 && pot2 < 129) {
    pixels.setPixelColor(21, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(51, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 129 && pot2 < 147) {
    pixels.setPixelColor(22, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(52, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 147 && pot2 < 170) {
    pixels.setPixelColor(23, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(53, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 170 && pot2 < 195) {
    pixels.setPixelColor(24, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(54, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }


  if (pot2 > 195 && pot2 < 235) {
    pixels.setPixelColor(25, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(55, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }


  if (pot2 > 235 && pot2 < 291) {
    pixels.setPixelColor(26, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(56, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }


  if (pot2 > 291 && pot2 < 382) {
    pixels.setPixelColor(27, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(57, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 382 && pot2 < 515) {
    pixels.setPixelColor(28, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(58, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  if (pot2 > 515 && pot2 < 822) {
    pixels.setPixelColor(29, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.setPixelColor(59, pixels.Color(2, 2, 2)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
  }

  Serial.println("pot:" );
  Serial.println(pot);
  delay(1000);
  Serial.println("pot2:" );
  Serial.println(pot2);
}
````