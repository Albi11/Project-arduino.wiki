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
#define NUMPIXELS      60

// When we setup the NeoPixel library, we tell it how many pixels, and which pin to use to send signals.
// Note that for older NeoPixel strips you might need to change the third parameter--see the strandtest
// example for more information on possible values.
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

int delayval = 500; // delay for half a second
const int lectpot = A1; // Conexión del potenciómetro al pin A1
const int lectpot1 = A0; // Conexión del potenciómetro al pin A1
const int lectpot2 = A2; // Conexión del potenciómetro al pin A1
int brillo; // Variable tomada de la lectura del pot
int val1; // Variable de salida del brillo
int val2; // Variable de salida del brillo
int val3; // Variable de salida del brillo
int vector[NUMPIXELS];
const int EchoPin = 3;
const int TriggerPin = 2;
const int LedPin = 6;
long duration, distanceCm;
int val;


void setup() {
  // This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
  if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
  // End of trinket special code

  pixels.begin(); // This initializes the NeoPixel librar
  Serial.begin(9600);
  pinMode(LedPin, OUTPUT);
  pinMode(TriggerPin, OUTPUT);
  pinMode(EchoPin, INPUT);
  pinMode (lectpot, INPUT);
  pinMode (lectpot1, INPUT);
  pinMode (lectpot2, INPUT);
  for (int i = 0; i < NUMPIXELS; i++) {
    vector[i] = 0;
    pixels.setPixelColor(i, pixels.Color(0, 0, 0));
    pixels.show();
  }
}


void loop() {
  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.
  int cm = ping(TriggerPin, EchoPin);
  Serial.print("Distancia: ");
  Serial.println(cm);
  int pot = analogRead (lectpot1); // Lectura del valor del pot
  delay(100);
  int pot2 = analogRead (lectpot2);


  if (pot > 10 && pot < 18) {
    vector [0] = 1;
    vector [30] = 1;
  }

  else if (pot > 19 && pot < 47) {
    vector [1] = 1;
    vector [31] = 1;
  }

  else if (pot > 48 && pot < 69) {
    vector [2] = 1;
    vector [32] = 1;
  }

  else if (pot > 69 && pot < 84) {
    vector [3] = 1;
    vector [33] = 1;
  }

  else if (pot > 84 && pot < 100) {
    vector [4] = 1;
    vector [34] = 1;
  }

  else if (pot > 100 && pot < 113) {
    vector [5] = 1;
    vector [35] = 1;
  }

  else if (pot > 113 && pot < 129) {
    vector [6] = 1;
    vector [36] = 1;
  }

  else if (pot > 129 && pot < 147) {
    vector [7] = 1;
    vector [37] = 1;
  }

  else if (pot > 147 && pot < 170) {
    vector [8] = 1;
    vector [38] = 1;
  }

  else if (pot > 170 && pot < 195) {
    vector [9] = 1;
    vector [39] = 1;
  }


  else if (pot > 195 && pot < 235) {
    vector [10] = 1;
    vector [40] = 1;
  }


  else if (pot > 235 && pot < 291) {
    vector [11] = 1;
    vector [41] = 1;
  }


  else if (pot > 291 && pot < 382) {
    vector [12] = 1;
    vector [42] = 1;
  }

  else if (pot > 382 && pot < 515) {
    vector [13] = 1;
    vector [43] = 1;
  }

  else if (pot > 515 && pot < 822) {
    vector [14] = 1;
    vector [44] = 1;
  }


  if (pot2 > 5 && pot2 < 18) {
    vector [15] = 1;
    vector [45] = 1;
  }

  else if (pot2 > 19 && pot2 < 47) {
    vector [16] = 1;
    vector [46] = 1;
  }

  else if (pot2 > 48 && pot2 < 69) {
    vector [17] = 1;
    vector [47] = 1;
  }

  else if (pot2 > 69 && pot2 < 84) {
    vector [18] = 1;
    vector [48] = 1;
  }

  else if (pot2 > 84 && pot2 < 100) {
    vector [19] = 1;
    vector [49] = 1;
  }

  else if (pot2 > 100 && pot2 < 113) {
    vector [20] = 1;
    vector [50] = 1;
  }

  else if (pot2 > 113 && pot2 < 129) {
    vector [21] = 1;
    vector [51] = 1;
  }

  else if (pot2 > 129 && pot2 < 147) {
    vector [22] = 1;
    vector [52] = 1;
  }

  else if (pot2 > 147 && pot2 < 170) {
    vector [23] = 1;
    vector [53] = 1;
  }

  else if (pot2 > 170 && pot2 < 195) {
    vector [24] = 1;
    vector [54] = 1;
  }


  else if (pot2 > 195 && pot2 < 235) {
    vector [25] = 1;
    vector [55] = 1;
  }


  else if (pot2 > 235 && pot2 < 291) {
    vector [26] = 1;
    vector [56] = 1;
  }


  else if (pot2 > 291 && pot2 < 382) {
    vector [27] = 1;
    vector [57] = 1;
  }

  else if (pot2 > 382 && pot2 < 515) {
    vector [28] = 1;
    vector [58] = 1;
  }

  else if (pot2 > 515 && pot2 < 822) {
    vector [29] = 1;
    vector [59] = 1;
  }

  Serial.println("pot:" );
  Serial.println(pot);
  Serial.println("pot2:" );
  Serial.println(pot2);

  if (distanceCm <= 20 && distanceCm > 5) {
    val = map(distanceCm, 5, 400 , 0, 255); // Se escala la lectura ddel sensor de distancia
    Serial.print("Val: ");
    Serial.print(val);
    for (int i = 0; i < NUMPIXELS; i++) {
      if ( vector[i] == 1) {
        pixels.setPixelColor(i, (val1 * val / 9) , (val2 * val / 9), (val3 * val / 9));
        pixels.show();
      }
    }
  }
  if (distanceCm <= 5) {
    for (int i = 0; i < NUMPIXELS; i++) {
      vector[i] = 0;
      pixels.setPixelColor(i, pixels.Color( 0, 0, 0));
      pixels.show();
    }
  }

  // For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus one.
  brillo = analogRead (lectpot); // Lectura del valor del pot
  val1 = map(brillo, 0, 1023, 222, 255); // Se escala la lectura del pot
  val2 = map(brillo, 0, 1023, 0, 255);
  val3 = map(brillo, 0, 1023, 0, 4);
  for (int i = 0; i < NUMPIXELS; i++) {
    if (vector[i] == 1) {
      pixels.setPixelColor(i, (val1 * val / 9) , (val2 * val / 9), (val3 * val / 9)); // Moderately bright green color.
      pixels.show(); // This sends the updated pixel color to the hardware.
    }
  }
}




int ping(int TriggerPin, int EchoPin) {
  
  digitalWrite(TriggerPin, LOW);  //para generar un pulso limpio ponemos a LOW 4us
  delayMicroseconds(4);
  digitalWrite(TriggerPin, HIGH);  //generamos Trigger (disparo) de 10us
  delayMicroseconds(10);
  digitalWrite(TriggerPin, LOW);

  duration = pulseIn(EchoPin, HIGH);  //medimos el tiempo entre pulsos, en microsegundos

  distanceCm = duration * 10 / 292 / 2;  //convertimos a distancia, en cm
  return distanceCm;
}


````