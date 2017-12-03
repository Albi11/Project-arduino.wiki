![](https://github.com/Albi11/Project-arduino/blob/master/circuitos/leds%20esquema.png)

_Connection diagram: This is how we connect the leds at the arduino._

To start working with Neopixels we have to download a library from Adafruit and here he have an small explanation to understand the code that we import:

````java
#include <Adafruit_NeoPixel.h>
````

All NeoPixel sketches begin by including the header file


````java
#define PIN            6
#define NUMPIXELS      6
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);
````

The first line assigns a number to the symbol “PIN” for later reference. 
The last line declares a NeoPixel object. We’ll refer to this by name later to control the strip of pixels. There are three parameters or arguments in parenthesis:
* The number of sequential NeoPixels in the strip. 
* The pin number to which the NeoPixel strip (or other device) is connected.
* A value indicating the type of NeoPixels that are connected.



````java
void setup() {
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  pixels.begin(); // This initializes the NeoPixel librar

    }
````

Then, in the setup() function, call begin() to prepare the data pin for NeoPixel output.

````java
void loop() {

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.

  for(int i=0;i<NUMPIXELS;i++){

    // pixels.Color takes RGB values, from 0,0,0 up to 255,255,255
    pixels.setPixelColor(i, pixels.Color(0,150,0)); // Moderately bright green color.

    pixels.show(); // This sends the updated pixel color to the hardware.

    delay(delayval); // Delay for a period of time (in milliseconds).

  }
}
````
setPixelColor() does not have an immediate effect on the LEDs. To “push” the color data to the strip, call show().  


Here we can see two different codes where we started to change Adafruit library sample:

This code change the colour of the leds with a button but a random colour.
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
int boton = 5;
int i = 0;
int j = 0;
int z;
int y;
int x;
// How many NeoPixels are attached to the Arduino?
#define NUMPIXELS      10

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
  pinMode(boton, INPUT);

  for (int i = 0; i < NUMPIXELS; i++) {
    pixels.setPixelColor(i, pixels.Color(0, 0, 0)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.

  }

}

void loop() {

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.
  int valor = digitalRead (boton);

  if ( valor == HIGH) {
    int randNumber = random(1000);
    int randNumber2 = random(1000);
    int randNumber3 = random(1000);
    pixels.setPixelColor(i, pixels.Color(randNumber, randNumber2, randNumber3)); // Moderately bright green color.
    pixels.show(); // This sends the updated pixel color to the hardware.
    delay(1000);
   

  }

}
````

This code change the colour of the leds with a button.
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
int boton = 5;
int i;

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
  pinMode(boton, INPUT);
  
    for (int i = 0; i < NUMPIXELS; i++) {

      // pixels.Color takes RGB values, from 0,0,0 up to 255,255,255
      pixels.setPixelColor(i, pixels.Color(2, 2, 2)); // Moderately bright green color.

      pixels.show(); // This sends the updated pixel color to the hardware.

    }
}

void loop() {

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.
  int valor = digitalRead (boton);


  if ( valor ==HIGH){
    for (int i = 0; i < NUMPIXELS; i++) {
      pixels.setPixelColor(i, pixels.Color(0, 0, 0)); // Moderately bright green color.
      pixels.show(); // This sends the updated pixel color to the hardware.
    }

  }
}
````


We've taken most parts of the code, referenced in:
* Adafruit library https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation
* https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-use




