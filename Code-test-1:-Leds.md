```java
const int led = 7; // Conexión del LED al pin 5

const int lectpot = A1; // Conexión del potenciómetro al pin A1

int brillo; // Variable tomada de la lectura del pot

int intled; // Variable de salida del brillo

void setup() {

pinMode (led, OUTPUT); // Se difine el pin del LED como salida

Serial.begin(9600);
}

void loop() {

brillo = analogRead (lectpot); // Lectura del valor del pot

intled = map(brillo, 0, 1023, 0, 255); // Se escala la lectura del pot

analogWrite (led, intled); // Selección pin de salida e intensidad
delay(100);
Serial.print(brillo);
}

