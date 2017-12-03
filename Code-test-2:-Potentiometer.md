OBJECTIVE: CHANGE THE COLOUR WITH A POT 

![](https://github.com/Albi11/Project-arduino/blob/master/circuitos/pot%20esquema.png)

_Connection Diagram. This is how we connect the potentiometer to the arduino_


To understand how a potentiometer works we can see this schematic ilustration:  


![](https://github.com/Albi11/Project-arduino/blob/master/fotos/Variable-Resistor-Terminals.jpg)

Here we're going to introduce the evolution of the codes we've been though...
First we wanted to understand the code for the pot and also apply the map function, we just take a led without Neopixels.

````java
const int led = 7; // Connecting the LED to pin 7

const int lectpot = A1; // Connection of the potentiometer to pin A1

int brillo; // Variable taken from reading the pot

int intled; // Brightness output variable

void setup() {

pinMode (led, OUTPUT); // The LED pin is defined as output

Serial.begin(9600);
}

void loop() {

brillo = analogRead (lectpot); // Reading the value of the pot

intled = map(brillo, 0, 1023, 0, 255); // The reading of the pot is scaled

analogWrite (led, intled); // Output pin selection and intensity
delay(100);
Serial.print(brillo);
}


````


We also did the code with Neopixels in this case with intervals without map function to see the difference.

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

int potenciometro=1;
// How many NeoPixels are attached to the Arduino?
#define NUMPIXELS      6

// When we setup the NeoPixel library, we tell it how many pixels, and which pin to use to send signals.
// Note that for older NeoPixel strips you might need to change the third parameter--see the strandtest
// example for more information on possible values.
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

int delayval = 500; // delay for half a second

void setup() {
  // This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  // End of trinket special code

  pixels.begin(); // This initializes the NeoPixel library.
  pinMode(potenciometro, INPUT);

      for (int i = 0; i < NUMPIXELS; i++) {

      // pixels.Color takes RGB values, from 0,0,0 up to 255,255,255
      pixels.setPixelColor(i, pixels.Color(2, 2, 2)); // Moderately bright green color.

      pixels.show(); // This sends the updated pixel color to the hardware.

    }

}

void loop() {

int valor=analogRead(potenciometro);


  if ( valor <= 500 ){
    for (int i = 0; i < NUMPIXELS; i++) {
      pixels.setPixelColor(i, pixels.Color(2, 2, 2)); // Moderately bright green color.
      pixels.show(); // This sends the updated pixel color to the hardware.
    }
  }

 else  if ( valor > 500 ){
    for (int i = 0; i < NUMPIXELS; i++) {
      pixels.setPixelColor(i, pixels.Color(255, 0, 255)); // Moderately bright green color.
      pixels.show(); // This sends the updated pixel color to the hardware.
    }
    
  }
}
````

The final code we want to introduce to the final one is with map, here we see how turning the pot, the color change also, we've donde three _Val_ corresponding to each colour we've chose.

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
const int lectpot = A1; // Conexión del potenciómetro al pin A1
int brillo; // Variable tomada de la lectura del pot
int val1; // Variable de salida del brillo
int val2; // Variable de salida del brillo
int val3; // Variable de salida del brillo


void setup() {
  // This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  // End of trinket special code

  pixels.begin(); // This initializes the NeoPixel librar
 Serial.begin(9600);
    }


void loop() {

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.

brillo = analogRead (lectpot); // Lectura del valor del pot
val1 = map(brillo, 0, 1023, 222, 255); // Se escala la lectura del pot
val2= map(brillo,0,1023,0,255);
val3=map(brillo,0,1023,0,4);

    for (int i = 0; i < NUMPIXELS; i++) {
      pixels.setPixelColor(i, pixels.Color(val1, val2, val3)); // Moderately bright green color.
      pixels.show(); // This sends the updated pixel color to the hardware.
    }
    Serial.print(brillo);
}


````