We present our final code.
We've taken some parts of the code, referenced in:
* Adafruit library https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation
* Proximity sensor https://www.luisllamas.es/medir-distancia-con-arduino-y-sensor-de-ultrasonidos-hc-sr04/
````java
// reference: AdaFruit NeoPixel library
#include <Adafruit_NeoPixel.h>
#ifdef __AVR__
#include <avr/power.h>
#endif

// Which pin on the Arduino is connected to the NeoPixels
// Which pin we are going to use for the Neopixels
#define PIN            6
int i;

// How many NeoPixels are attached to the Arduino? Our quantity is 60
#define NUMPIXELS      60

// When we setup the NeoPixel library, we tell it how many pixels, and which pin to use to send signals.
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
  if (pot > 10 && pot < 50) { vector [0] = 1; vector [30] = 1; }

  else if (pot > 50 && pot < 100) { vector [1] = 1; vector [31] = 1; }

  else if (pot > 100 && pot < 150) { vector [2] = 1; vector [32] = 1; }

  else if (pot > 150 && pot < 200) { vector [3] = 1; vector [33] = 1; }

  else if (pot > 200 && pot < 250) { vector [4] = 1; vector [34] = 1; }

  else if (pot > 250 && pot < 300) { vector [5] = 1; vector [35] = 1; }

  else if (pot > 300 && pot < 350) { vector [6] = 1; vector [36] = 1; }

  else if (pot > 350 && pot < 400) { vector [7] = 1; vector [37] = 1; }

  else if (pot > 400 && pot < 450) { vector [8] = 1; vector [38] = 1; }

  else if (pot > 450 && pot < 500) { vector [9] = 1; vector [39] = 1; }

  else if (pot > 500 && pot < 550) { vector [10] = 1; vector [40] = 1; }

  else if (pot > 550 && pot < 600) { vector [11] = 1; vector [41] = 1; }

  else if (pot > 600 && pot < 700) { vector [12] = 1; vector [42] = 1; }

  else if (pot > 700 && pot < 800) {vector [13] = 1; vector [43] = 1; }

  else if (pot > 800 && pot < 1000) { vector [14] = 1; vector [44] = 1; }

  if (pot2 > 10 && pot2 < 50) { vector [29] = 1; vector [59] = 1; }

  else if (pot2 > 50 && pot2 < 100) { vector [28] = 1; vector [58] = 1; }

  else if (pot2 > 100 && pot2 < 150) { vector [27] = 1; vector [57] = 1; }

  else if (pot2 > 150 && pot2 < 200) { vector [26] = 1; vector [56] = 1; }

  else if (pot2 > 200 && pot2 < 250) { vector [25] = 1; vector [55] = 1; }

  else if (pot2 > 250 && pot2 < 300) { vector [24] = 1; vector [54] = 1; }

  else if (pot2 > 300 && pot2 < 350) { vector [23] = 1; vector [53] = 1; }

  else if (pot2 > 350 && pot2 < 400) { vector [22] = 1; vector [52] = 1; }

  else if (pot2 > 400 && pot2 < 450) { vector [21] = 1; vector [51] = 1; }

  else if (pot2 > 450 && pot2 < 500) { vector [20] = 1; vector [50] = 1; }

  else if (pot2 > 500 && pot2 < 550) { vector [19] = 1; vector [49] = 1; }

  else if (pot2 > 550 && pot2 < 600) { vector [18] = 1; vector [48] = 1; }

  else if (pot2 > 600 && pot2 < 700) { vector [17] = 1; vector [47] = 1; }

  else if (pot2 > 700 && pot2 < 800) { vector [16] = 1; vector [46] = 1; }

  else if (pot2 > 800 && pot2 < 1000) { vector [15] = 1; vector [45] = 1; }
  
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
      pixels.show();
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