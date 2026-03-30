# Wokwi-assignment-
wokwi assignment simulating esp and sensors

https://wokwi.com/projects/459898845656050689

1. Sensor Connections in Wokwi

This project simulates an ESP32-based environmental monitoring system using a BME280 sensor, PIR motion sensor, push button, LED, and potentiometer.

Connections:

BME280 (I2C)
VCC → 3.3V
GND → GND
SDA → GPIO 21
SCL → GPIO 22
OLED (if used in extension)
VCC → 3.3V
GND → GND
SDA → GPIO 21
SCL → GPIO 22
PIR Sensor
VCC → 5V / 3.3V
GND → GND
OUT → GPIO 27
Push Button

One side → GPIO 14
Other side → GND
Uses internal pull-up
LED
Anode → GPIO 2
Cathode → GND (via resistor)
Potentiometer
Left → 3.3V
Right → GND
Middle (wiper) → GPIO 34

2. Pin Mappings
   Component	      GPIO Pin
   LED	               2
   Button	            14
   PIR Sensor	        27
   Potentiometer	    34 (ADC)
   I2C SDA (BME280)	  21
   I2C SCL (BME280)	  22

3. Low-Power Logic

The system implements a simple software-based power optimization strategy using activity detection:
Motion-based wake-up
  PIR sensor interrupt (motionDetected) resets sleep mode
  Updates lastMotionTime
Sleep trigger
  If no motion detected for 30 seconds, system enters sleep mode
Reduced activity in sleep
  Sensor readings stop
  Only minimal operations (like heartbeat) continue
Button interrupt
  Toggles system between active and standby modes
  Debounced using time check (10 ms)

4. System Modes
1. Active Mode
Condition: activeMode = true AND sleepMode = false
Behavior:
Reads BME280 sensor every 5 seconds
Reads potentiometer value

Sends JSON data via Serial:

{"cTemperature":xx,"humidity":xx,"pressure":xx,"pot":xx}
SPI simulation toggles LED every 2 seconds

2. Standby Mode
Condition: activeMode = false
Triggered by:
Button press interrupt
Behavior:
Sensor readings are disabled
System remains responsive to interrupts
LED indicates mode state

3. Sleep Mode
Condition: No motion for 30 seconds
Behavior:
Sensor readings are paused
System consumes minimal processing
Can be exited via:
PIR motion detection interrupt


5. Interrupt Summary
  Interrupt Source	Function	        Purpose
  Button (GPIO 14)	handleButton()	  Toggle Active/Standby mode
  PIR (GPIO 27)	    motionDetected()	Wake system from sleep

6. Timing Overview
  Task	            Interval
  Sensor Read	      5 sec
  SPI Simulation	  2 sec
  Sleep Timeout	    30 sec

7. Key Features
Interrupt-driven design (efficient and responsive)
Low-power behavior using inactivity detection
Periodic sensor acquisition
JSON-formatted serial output
Simulated SPI communication via heartbeat
