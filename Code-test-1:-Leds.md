To start working with Neopixels we have to download a library from Adafruit and understand the code:



``#include <Adafruit_NeoPixel.h>``

All NeoPixel sketches begin by including the header file


````
#define PIN            6
#define NUMPIXELS      6
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);
````

The first line assigns a number to the symbol “PIN” for later reference. 
The last line declares a NeoPixel object. We’ll refer to this by name later to control the strip of pixels. There are three parameters or arguments in parenthesis:
*The number of sequential NeoPixels in the strip. 
*The pin number to which the NeoPixel strip (or other device) is connected.
*A value indicating the type of NeoPixels that are connected.



````
void setup() {
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  pixels.begin(); // This initializes the NeoPixel librar

    }
````

Then, in the setup() function, call begin() to prepare the data pin for NeoPixel output.
