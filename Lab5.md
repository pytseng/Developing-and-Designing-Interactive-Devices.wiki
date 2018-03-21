# Lab5
## Part A. Writing to the Serial Monitor
a. Based on the readings from the serial monitor, what is the range of the analog values being read?
0-1023.

b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have(hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?
10 bits, 10 bits

## Part B. Voltage Varying Sensors
1. IR Distance Sensor
a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?
The curve looks similar, while under 10 cm, the voltage grows positively with the distance. The voltage drops after surpass 10cm.

2. Accelerometer
a. Include your accelerometer read-out code in your write-up.
Code here.
```C++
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
```

## Part C. Count/Time-Based Sensors
```C++
#include <LiquidCrystal.h>
#include <Time.h>
#include <pitches.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);


#define ENC_A 9 //these need to be digital input pins 
#define ENC_B 10




int read_encoder() {
  static int enc_states[] = {
    0,-1,1,0,1,0,0,-1,-1,0,0,1,0,1,-1,0  };
  static byte ABab = 0;
  ABab *= 4;                   //shift the old values over 2 bits
  ABab = ABab%16;      //keeps only bits 0-3
  ABab += 2*digitalRead(ENC_A)+digitalRead(ENC_B); //adds enc_a and enc_b values to bits 1 and 0
  return ( enc_states[ABab]);
 
 
}

void setup() {

  pinMode(ENC_A, INPUT_PULLUP); 
  pinMode(ENC_B, INPUT_PULLUP);  
  Serial.begin (9600); 
  Serial.println("Start"); 
  lcd.begin(16, 2);
  lcd.print("Yooo");  
}


void loop() {
  static unsigned int counter4x = 0;      //the SparkFun encoders jump by 4 states from detent to detent
  static unsigned int counter = 0;
  static unsigned int prevCounter = 0;
  int tmpdata;

	tmpdata = read_encoder();
	if( tmpdata) {
		counter4x += tmpdata;
		counter = counter4x/4;
		if (prevCounter != counter){
		  Serial.print("Counter value: ");
		  Serial.println(counter);
			lcd.noDisplay();
			lcd.clear();
			lcd.setCursor(0,0);
			delay(100);
			lcd.display();
			lcd.print(counter);
			delay(100);			  
		}
		prevCounter = counter;
	}

	
}
```

## Part D. Logging values to the EEPROM and reading them back<br>
1.Design your logger
a. Turn in a copy of your final state diagram.
[link to image](https://drive.google.com/open?id=1c7EwbT-I_V4ycmJGClNmMBhKW7tJzCJU) <br>
2.Reading and writing values to the Arduino EEPROM<br>
a. How many byte-sized data samples can you store on the Atmega328? 1024 byte<br>
b. How would you get your analog data from the ADC to be byte-sized? analog_data_value/4

# Survival laser beam
[Demo Video](https://youtu.be/zkxQt76c5qs)
This is a cool survival gadget for surviving through the zombie apocalypse. When you want to get your way through a bunch of zombies, just tilt this stuff, then it will emit a powerful laser beam to demolish all those creatures in front of you. Meanwhile, this gadget record the humidity, temperature, and heat-index when emitting laser so you can check those record after you are in a safer area. 
[link to image](https://drive.google.com/open?id=1WmHsTGAto68DZlvpmiLmJddyIT4ffUx9)
```C++
#include <LiquidCrystal.h>
#include <DHT.h>
#include <EEPROM.h>
 
#define DHTTYPE DHT11
#define DHTPIN A1 
  
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

DHT dht(DHTPIN, DHTTYPE);

int addr_read = 0;
int addr_write = 0;
int sensorPin = A0;
int output_laser = 7;
byte value;


  
void setup(){   
	pinMode(output_laser, OUTPUT);
	lcd.begin(16, 2);
 	lcd.print("Yooo");   
	Serial.begin(9600);
	Serial.println("Survive!!!");
	dht.begin();
}
  
void loop(){ 
	delay(200);
	float h = dht.readHumidity();
	float t = dht.readTemperature();
	if (isnan(h) || isnan(t)) {
		Serial.println("Failed to read from DHT sensor!");
		return;
	}
	float hic = dht.computeHeatIndex(t, h, false);

	if(analogRead(sensorPin)>50) {		
		digitalWrite(output_laser, HIGH);

		// write
	  	// Serial.print("Humidity: ");
	  	// Serial.print(h);
	  	// Serial.print(" %\t");
	  	// Serial.print("Temperature: ");
	  	// Serial.print(t);
	  	// Serial.print(" *C\t");
	  	// Serial.print("Heat index: ");
	  	// Serial.print(hic);
	  	// Serial.println(" *C ");	
		delay(100);
		lcd.clear();
		lcd.setCursor(0,0);
		lcd.print("H:");
		EEPROM.write(addr_write, h);
		addr_write = addr_write + 1;
		lcd.print(int(h));
		lcd.print("% ");
		lcd.print("T: ");

		EEPROM.write(addr_write, t);
		addr_write = addr_write + 1;
		lcd.print(int(t));
		lcd.print("C ");
		lcd.setCursor(0,1);

		EEPROM.write(addr_write, hic);
		addr_write = addr_write + 1;				
		lcd.print("HI: ");
		lcd.print(int(hic));
		lcd.print("C now");
		delay(100);

		Serial.print("addr_write");
		Serial.print(addr_write);
		Serial.print("\t");
		Serial.println(h);

				// to be fix, shouldn't count maximum like this, will surpass maximum
		if (addr_write == EEPROM.length()) {
			addr_write = 0;
		}






		addr_read = 0;

	}else {
		digitalWrite(output_laser, LOW);
		// read



			
		if (addr_read == EEPROM.length()) {
			addr_read = 0;
		}

		delay(100);
		lcd.clear();
		lcd.setCursor(0,0);
		h = EEPROM.read(addr_read);
		Serial.print("addr_read");
		Serial.print(addr_read);
		Serial.print("\t");
		Serial.println(h);
		addr_read = addr_read + 1;		
		lcd.print("H:");
		lcd.print(int(h));
		lcd.print("% ");

		t = EEPROM.read(addr_read);
		addr_read = addr_read + 1;		
		lcd.print("T: ");
		lcd.print(int(t));
		lcd.print("C ");
		lcd.setCursor(0,1);

		hic = EEPROM.read(addr_read);
		addr_read = addr_read + 1;			
		lcd.print("HI: ");
		lcd.print(int(hic));
		lcd.print("C back");

		delay(100);	

		addr_write = 0;
	}

}  
```


