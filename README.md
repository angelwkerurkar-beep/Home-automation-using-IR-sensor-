# Home-automation-using-IR-sensor-
IR Sensor-Based Home Automation System using Arduino UNO detects nearby objects using an IR sensor and automatically controls a 5V DC fan through a relay module. A 16×2 I2C LCD displays the detection status and fan ON/OFF condition. This project demonstrates simple, low-cost automation using sensors, microcontrollers and relay-based switching.
 
Code

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

const int irSensor = 8;
const int relay1 = 9;
const int relay2 = 10;

void setup() {

  pinMode(irSensor, INPUT);
  pinMode(relay1, OUTPUT);
  pinMode(relay2, OUTPUT);

  // Relay OFF at startup
  digitalWrite(relay1, LOW);
  digitalWrite(relay2, HIGH);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("Home Automation");
  lcd.setCursor(0, 1);
  lcd.print("System Ready");

  delay(1500);
}

void loop() {

  int motion = digitalRead(irSensor);

  if (motion == LOW) {

    // Motion detected
    digitalWrite(relay1, HIGH);  // Fan ON

    lcd.setCursor(0, 0);
    lcd.print("Motion Detected ");

    lcd.setCursor(0, 1);
    lcd.print("Fan: ON         ");

  } 
  else {

    // No motion
    digitalWrite(relay1, LOW);   // Fan OFF

    lcd.setCursor(0, 0);
    lcd.print("No Motion       ");

    lcd.setCursor(0, 1);
    lcd.print("Fan: OFF        ");
  }

  delay(100);
}
