We present our final code.
We've taken some parts of the code, referenced in:
* Adafruit library https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation
* Proximity sensor https://www.luisllamas.es/medir-distancia-con-arduino-y-sensor-de-ultrasonidos-hc-sr04/
````java
// NeoPixel Ring simple sketch (c) 2013 Shae Erisson
// released under the GPLv3 license to match the rest of the AdaFruit NeoPixel library

#include <Adafruit_NeoPixel.h>
#ifdef __AVR__
#include <avr/power.h>
#endif

// Which pin on the Arduino is connected to the NeoPixels?
// On a Trinket or Gemma we suggest changing this to 1
// Which pin we are going to use for the Neopixels
#define PIN            6
int i;

// How many NeoPixels are attached to the Arduino? Our quantity is 60
#define NUMPIXELS      15

// When we setup the NeoPixel library, we tell it how many pixels, and which pin to use to send signals.
// Note that for older NeoPixel strips you might need to change the third parameter--see the strandtest
// example for more information on possible values.
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);


const int lectpot = A1; // Conection of the pot to the pin A1
const int lectpot1 = A0; // Conection of the softpot1 to the pin A0
const int lectpot2 = A2; // Conection of the softpot2 to the pin A2
int brillo; // Variable get it from the lecture of the pot
int val1; // Variable that we obtain from mapping (colours with potentiometer values)
int val2; // Variable that we obtain from mapping (colours with potentiometer values)
int val3; // Variable that we obtain from mapping (colours with potentiometer values)
int vector[NUMPIXELS]; //Create a vector that go through the number of pixels we have
const int EchoPin = 3;
const int TriggerPin = 2;
const int LedPin = 6;
long duration, distanceCm;
int val = 255; //we initialize the val to 255 because it has to start with a value the first time we touch the softpots


void setup() {
  // This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  // End of trinket special code

  // This initializes the NeoPixel library
  pixels.begin();
  Serial.begin(9600);
  //Define which pinMode is, output or input
  pinMode(LedPin, OUTPUT);
  pinMode(TriggerPin, OUTPUT);
  pinMode(EchoPin, INPUT);
  pinMode (lectpot, INPUT);
  pinMode (lectpot1, INPUT);
  pinMode (lectpot2, INPUT);

  //Inicialize all the pixels off
  for (int i = 0; i < NUMPIXELS; i++) {
    vector[i] = 0;
    pixels.setPixelColor(i, pixels.Color(0, 0, 0));
    pixels.show();
  }
}


void loop() {
  //we call the function ping
  int cm = ping(TriggerPin, EchoPin);
  Serial.print("Distancia: ");
  Serial.println(cm);
  int pot = analogRead (lectpot1); //Lecture of the value of the softpot1
  int pot2 = analogRead (lectpot2); //Lecture of the value of the softpot2

  //There are 15 intervals to separate the values we recieved from the softpot (0-1023), and the same action for the second softpot.
  //Inside each interval we save on the vector we've created the value 1 or 0, if is 1 it means it has to light up
  if (pot > 10 && pot < 18) { vector [0] = 1; vector [30] = 1; }

  else if (pot > 19 && pot < 47) { vector [1] = 1; vector [31] = 1; }

  else if (pot > 48 && pot < 69) { vector [2] = 1; vector [32] = 1; }

  else if (pot > 69 && pot < 84) { vector [3] = 1; vector [33] = 1; }

  else if (pot > 84 && pot < 100) { vector [4] = 1; vector [34] = 1; }

  else if (pot > 100 && pot < 113) { vector [5] = 1; vector [35] = 1; }

  else if (pot > 113 && pot < 129) { vector [6] = 1; vector [36] = 1; }

  else if (pot > 129 && pot < 147) { vector [7] = 1; vector [37] = 1; }

  else if (pot > 147 && pot < 170) { vector [8] = 1; vector [38] = 1; }

  else if (pot > 170 && pot < 195) { vector [9] = 1; vector [39] = 1; }

  else if (pot > 195 && pot < 235) { vector [10] = 1; vector [40] = 1; }

  else if (pot > 235 && pot < 291) { vector [11] = 1; vector [41] = 1; }

  else if (pot > 291 && pot < 382) { vector [12] = 1; vector [42] = 1; }

  else if (pot > 382 && pot < 515) {vector [13] = 1; vector [43] = 1; }

  else if (pot > 515 && pot < 822) { vector [14] = 1; vector [44] = 1; }

  if (pot2 > 10 && pot2 < 18) { vector [15] = 1; vector [45] = 1; }

  else if (pot2 > 19 && pot2 < 47) { vector [16] = 1; vector [46] = 1; }

  else if (pot2 > 48 && pot2 < 69) { vector [17] = 1; vector [47] = 1; }

  else if (pot2 > 69 && pot2 < 84) { vector [18] = 1; vector [48] = 1; }

  else if (pot2 > 84 && pot2 < 100) { vector [19] = 1; vector [49] = 1; }

  else if (pot2 > 100 && pot2 < 113) { vector [20] = 1; vector [50] = 1; }

  else if (pot2 > 113 && pot2 < 129) { vector [21] = 1; vector [51] = 1; }

  else if (pot2 > 129 && pot2 < 147) { vector [22] = 1; vector [52] = 1; }

  else if (pot2 > 147 && pot2 < 170) { vector [23] = 1; vector [53] = 1; }

  else if (pot2 > 170 && pot2 < 195) { vector [24] = 1; vector [54] = 1; }

  else if (pot2 > 195 && pot2 < 235) { vector [25] = 1; vector [55] = 1; }

  else if (pot2 > 235 && pot2 < 291) { vector [26] = 1; vector [56] = 1; }

  else if (pot2 > 291 && pot2 < 382) { vector [27] = 1; vector [57] = 1; }

  else if (pot2 > 382 && pot2 < 515) { vector [28] = 1; vector [58] = 1; }

  else if (pot2 > 515 && pot2 < 822) { vector [29] = 1; vector [59] = 1; }
  
  Serial.println("pot:" );
  Serial.println(pot);
  Serial.println("pot2:" );
  Serial.println(pot2);
  Serial.println("vector:" );


  //Here we introduce the sensor of distance, we accurate the interval we want to regulate the light
  if (distanceCm <= 20 && distanceCm > 4) {
    val = map(distanceCm, 4, 20 , 0, 255); //we have the relation between distance and a value of the brightness

    for (int i = 0; i < NUMPIXELS; i++) { //this for goes through all the pixels and paints the ones that have a 1 in the variable vector, that means the ones that we've turn on with the softpots
      if ( vector[i] == 1) {
        pixels.setPixelColor(i, (val1 * val / 255) , (val2 * val / 255), (val3 * val / 255)); //formula that mantain the colour
        pixels.show(); // This sends the updated pixel color to the hardware.
      }
    }
  }
  if (distanceCm <= 4) { //we turn off the leds, if the distance is less that 4 cm and we re-start the process by putting the vector to 0
    for (int i = 0; i < NUMPIXELS; i++) {
      vector[i] = 0;
      pixels.setPixelColor(i, pixels.Color( 0, 0, 0));
      pixels.show(); // This sends the updated pixel color to the hardware.
    }
  }


  Serial.print("Val: ");
  Serial.print(val);

  brillo = analogRead (lectpot); // We read the value of the pot from 0 to 1023, regulate the color
  val1 = map(brillo, 0, 1023, 222, 255); //we make three vals to control the colours of the light and we map the pot value with the light values
  val2 = map(brillo, 0, 1023, 0, 255);
  val3 = map(brillo, 0, 1023, 0, 4);
  for (int i = 0; i < NUMPIXELS; i++) { //this for goes through all the pixels and paints the ones that have a 1 in the variable vector, that means the ones that we've turn on with the softpots
    if (vector[i] == 1) {
      pixels.setPixelColor(i, (val1 * val / 255) , (val2 * val / 255), (val3 * val / 255)); //formula that gives the colour we want with the intensity we've chosen
    }
  }
}



//function that we call for the proximity sensor
int ping(int TriggerPin, int EchoPin) {

  digitalWrite(TriggerPin, LOW);  //to generate a clean pulse we put LOW 4us
  delayMicroseconds(4);
  digitalWrite(TriggerPin, HIGH);  //we generate Trigger (shot) of 10us
  delayMicroseconds(10);
  digitalWrite(TriggerPin, LOW);

  duration = pulseIn(EchoPin, HIGH);  //we measure the time between pulses, in microseconds

  distanceCm = duration * 10 / 292 / 2;  //we convert to distance, in cm
  return distanceCm;
}




````