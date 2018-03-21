# Lab5
## Part A. Writing to the Serial Monitor
a. Based on the readings from the serial monitor, what is the range of the analog values being read?
0-1023.

b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have(hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?
10 bits, 10 bits

## Part B. Voltage Varying Sensors
1. IR Distance Sensor
a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?
The curve looks similar, as the distance increase, the voltage increase.however, fluctuate between 300 - 600 most of the time.


2. Accelerometer
a. Include your accelerometer read-out code in your write-up.
Code here.
`
#include <LiquidCrystal.h>
#include <Time.h>
#include <pitches.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);


#define ENC_A 9 //these need to be digital input pins 
#define ENC_B 10

int sensorPin = A0;
int ledPin = 13; 
int sensorValue = 0;
const int groundpin = 18;             // analog input pin 4 -- ground
const int powerpin = 19;              // analog input pin 5 -- voltage
const int xpin = A3;                  // x-axis of the accelerometer
const int ypin = A2;                  // y-axis
const int zpin = A1;                  // z-axis (only on 3-axis models)



void setup() {
  pinMode(groundpin, OUTPUT);
  pinMode(powerpin, OUTPUT);
  digitalWrite(groundpin, LOW);
  digitalWrite(powerpin, HIGH);  
  Serial.begin (9600); 
  Serial.println("Start"); 
  lcd.begin(16, 2);
  lcd.print("Yooo");    
}


void loop() {
  // delay before next reading:
  delay(100);
	lcd.noDisplay();
	lcd.clear();
	lcd.setCursor(0,0);
	delay(100);
	lcd.display();
	lcd.print(analogRead(xpin));
	lcd.print("\t");
	lcd.print(analogRead(ypin));
	lcd.print("\t");
	lcd.print(analogRead(zpin));
	lcd.println();
	delay(100);	


}
`

## Part C. Count/Time-Based Sensors


## Part D. Logging values to the EEPROM and reading them back

