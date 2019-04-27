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

# Assembly/Testing:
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
A twillo and Gmail account were then set up for the dispenser and the scripts Myemail2.py and Text.py. Myemail2 was used to verify that an email containing the video of the animal eating could successfully be sent and Test was used to verify that a text could successfully be sent to the animal owner from the Twillo account.
```python
# Download the helper library from https://www.twilio.com/docs/python/install
from twilio.rest import Client


# Your Account Sid and Auth Token from twilio.com/console
account_sid = ''
auth_token = ''
client = Client(account_sid, auth_token)

message = client.messages \
                .create(
                     body="Treat dispenser on!",
                     from_='',
                     to=''
                 )

print(message.sid)
```
```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.base import MIMEBase
from email import encoders

email_user = ''
email_password = ''
email_send = ''

subject = 'Treat Time!'

msg = MIMEMultipart()
msg['From'] = email_user
msg['To'] = email_send
msg['Subject'] = subject

body = 'Hi there, your pet just got a treat!'
msg.attach(MIMEText(body,'plain'))

filename='/home/pi/Desktop/Treat/video.h264'
attachment  =open(filename,'rb')

part = MIMEBase('application','octet-stream')
part.set_payload((attachment).read())
encoders.encode_base64(part)
part.add_header('Content-Disposition',"attachment; filename= "+filename)

msg.attach(part)
text = msg.as_string()
server = smtplib.SMTP('smtp.gmail.com',587)
server.starttls()
server.login(email_user,email_password)


server.sendmail(email_user,email_send,text)
server.quit()
```
Once all components were verified to work individually they were incorporated together with the treat canister and the final script, shown below was created.
```python
import RPi.GPIO as GPIO
import time
from picamera import PiCamera
from time import sleep
from twilio.rest import Client
from twilio.rest import Client
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.base import MIMEBase
from email import encoders

camera = PiCamera()

GPIO.setwarnings(False)

# set pins to that of the board
GPIO.setmode(GPIO.BOARD)

# set pin 11 as input for motion sensor
GPIO.setup(11,GPIO.IN)
# set pin 3 as output for LED
GPIO.setup(3,GPIO.OUT)

# set the control pins for the stepper motor
control_pins = [31,33,35,37]
for pin in control_pins:
	GPIO.setup(pin, GPIO.OUT)
	GPIO.output(pin, 0)

# This block will read the motion sensor and print "Nope" to the terminal if no
# motion is detected and "Yes" if there is motion while also turning on an LED
while True:
    i=GPIO.input(11)
    if i==0:
        print "Nope",i
        time.sleep(1)
    elif i==1:
        print "Yes",i
        GPIO.output(3,1)

# If motion is detected the following mototr sequence will begin to dispense a
# treat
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

# all motor pins are turned off once a treat is dispensed
	for pin in control_pins:
               GPIO.setup(pin, GPIO.OUT)
               GPIO.output(pin, 0)

# The camera will then turn on and record a 10 second video with a preview
        camera.start_preview()
        camera.start_recording('/home/pi/Desktop/Treat/video.h264')
        sleep(10)
        camera.stop_recording()
        camera.stop_preview()

# The Pi will then notify the phone number entered in the "to" section with the
# body message
	account_sid = ''
	auth_token = ''
	client = Client(account_sid, auth_token)
        message = client.messages \
                .create(
                     body="Your pet just got a treat!",
                     from_='',
                     to=''
                 )

# The message ID is then printed to the terminal
	print(message.sid)

# The sequence to send an email of the video begins below is the set accounts
	email_user = ''
	email_password = ''
	email_send = ''

	subject = 'Treat Time!'

	msg = MIMEMultipart()
	msg['From'] = email_user
	msg['To'] = email_send
	msg['Subject'] = subject

# Sets body of email and video attachments
	body = 'Hi there, your pet just got a treat!'
	msg.attach(MIMEText(body,'plain'))

	filename='/home/pi/Desktop/Treat/video.h264'
	attachment  =open(filename,'rb')

# The following 2 blocks builds the email
	part = MIMEBase('application','octet-stream')
	part.set_payload((attachment).read())
	encoders.encode_base64(part)
	part.add_header('Content-Disposition',"attachment; filename= "+filename)

	msg.attach(part)
	text = msg.as_string()
	server = smtplib.SMTP('smtp.gmail.com',587)
	server.starttls()
	server.login(email_user,email_password)

# This block sends the email
	server.sendmail(email_user,email_send,text)
        server.quit()

# Turns LED off
	GPIO.output(3,0)

# Dispenser waits 10 seconds before dispensing again
        time.sleep(10)
```
With everything assembled the final script was run and treats were successfully Dispensed. 