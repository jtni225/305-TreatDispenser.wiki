# Treat Dispenser
# Amelia Bolin, James Nichols, and Thomas Ruggles

# Parts:
* ULN2003 5V Stepper Motor + ULN2003 Driver Board for Arduino
* Raspberry Pi Camera
* Raspberry Pi Model B+
* HX711 ADC Converter Breakout Module Digital Load Cell Weight Sensor 5KG
* 5V 3A power DC power adapter
* Container for Treats
* Jumper Wires

# Assembly:
The wiring for the treat dispenser was completed following the following schematics using the above components.
The first set-up was for the motor driver with the schematic shown below.
![](https://github.com/jtni225/305-TreatDispenser/blob/master/Motor_schem.png)
The motor was then tested using the following python script motor2.py.
```python
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BOARD)

control_pins = [31,33,35,37]

for pin in control_pins:
	GPIO.setup(pin, GPIO.OUT)
	GPIO.output(pin, 0)
	
halfstep_seq = [
	[1,0,0,0],
	[1,1,0,0],
	[0,1,0,0],
	[0,1,1,0],
	[0,0,1,0],
	[0,0,1,1],
	[0,0,0,1],
	[1,0,0,1]
]

for i in range(512):
	for halfstep in range(8):
		for pin in range(4):
			GPIO.output(control_pins[pin], halfstep_seq[halfstep][pin])
		time.sleep(0.001)
		
GPIO.cleanup()
```
The motion sensor with LED was then implemented using the following schematic.
![](https://github.com/jtni225/305-TreatDispenser/blob/master/Motion_schem.png)
The sensor was then tested using the following script, Motor2.py, which verified the motor could turn a full 180 degrees and power off.
```python
import RPi.GPIO as GPIO
import time

GPIO.setup(11,GPIO.IN)
GPIO.setup(3,GPIO.OUT)

while True:
    i=GPIO.input(11)
    if i==0:
        print "Nope",i
        time.sleep(1)
    elif i==1:
        print "Yes",i
        GPIO.output(3,1)
```
The Raspberry Pi Camera was then installed into the appropriate spot and tested using the following script, camera.py, which verified the camera powered on and was able to record video.
```python
from picamera import PiCamera
from time import sleep

camera = PiCamera()

camera.start_preview()
camera.start_recording('/home/pi/Desktop/Treat/video.h264')
sleep(10)
camera.stop_recording()
camera.stop_preview()
```