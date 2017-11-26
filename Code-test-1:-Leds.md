To start working with Neopixels we have to download a library from Adafruit and here he have an small explanation to understand the code that we import:



````java#include <Adafruit_NeoPixel.h>``

All NeoPixel sketches begin by including the header file


````java
#define PIN            6
#define NUMPIXELS      6
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);
````

The first line assigns a number to the symbol “PIN” for later reference. 
The last line declares a NeoPixel object. We’ll refer to this by name later to control the strip of pixels. There are three parameters or arguments in parenthesis:
*The number of sequential NeoPixels in the strip. 
*The pin number to which the NeoPixel strip (or other device) is connected.
*A value indicating the type of NeoPixels that are connected.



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



