# Treat Dispenser
# Amelia Bolin, James Nichols, and Thomas Ruggles

# Summary
The team was tasked with creating a circuits project to demonstrate our abilities and skills developed during BAE 305. Thus the team decided to create a pet treat dispenser. This dispenser would use a motion sensor to detect if an animal was nearby then signal a stepper motor to spin and dispense treats. A camera would then record the animal enjoying their treat and the video would be emailed to the owner. A text would also be sent to the owner to notify them of their animal getting a treat and how many treats were dispensed per day. A load cell was also implemented to monitor the weight of the dispenser so that when treats were running low the owner could be notified via text message. This was accomplished utilizing a Raspberry Pi as the micro-controller. Once all of the individual systems were set-up and tested they were implemented together and the treat dispenser was created.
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
The load cell was then implemented using the below schematic and the script Load.py was created through modifications of a script from https://github.com/tatobari/hx711py. This script conducted a tare on the cell seroing out the weight when it first turned on. It then would read the weight of the dispenser and if the weight was below 25 grams would send a text to the owner notifying them that the treats were low. This script is shown below.
![](https://github.com/jtni225/305-TreatDispenser/blob/master/Load_Cell_schem.png)
```python
import time
import sys
from twilio.rest import Client

EMULATE_HX711=False

if not EMULATE_HX711:
    import RPi.GPIO as GPIO
    from hx711 import HX711
else:
    from emulated_hx711 import HX711

def cleanAndExit():
    print "Cleaning..."

    if not EMULATE_HX711:
        GPIO.cleanup()

    print "Bye!"
    sys.exit()

hx = HX711(23, 24)

# I've found out that, for some reason, the order of the bytes is not always the same between versions of python, numpy and the hx711 itself.
# Still need to figure out why does it change.
# If you're experiencing super random values, change these values to MSB or LSB until to get more stable values.
# There is some code below to debug and log the order of the bits and the bytes.
# The first parameter is the order in which the bytes are used to build the "long" value.
# The second paramter is the order of the bits inside each byte.
# According to the HX711 Datasheet, the second parameter is MSB so you shouldn't need to modify it.
hx.set_reading_format("MSB", "MSB")

# HOW TO CALCULATE THE REFFERENCE UNIT
# To set the reference unit to 1. Put 1kg on your sensor or anything you have and know exactly how much it weights.
# In this case, 92 is 1 gram because, with 1 as a reference unit I got numbers near 0 without any weight
# and I got numbers around 184000 when I added 2kg. So, according to the rule of thirds:
# If 2000 grams is 184000 then 1000 grams is 184000 / 2000 = 92.
#hx.set_reference_unit(113)
hx.set_reference_unit(289803/588)

hx.reset()

hx.tare()

print "Tare done! Add weight now..."

# to use both channels, you'll need to tare them both
#hx.tare_A()
#hx.tare_B()

while True:
    try:
        # These three lines are usefull to debug wether to use MSB or LSB in the reading formats
        # for the first parameter of "hx.set_reading_format("LSB", "MSB")".
        # Comment the two lines "val = hx.get_weight(5)" and "print val" and uncomment these three lines to see what it prints.

        # np_arr8_string = hx.get_np_arr8_string()
        # binary_string = hx.get_binary_string()
        # print binary_string + " " + np_arr8_string

        # Prints the weight. Comment if you're debbuging the MSB and LSB issue.
        val = hx.get_weight(5)
        print val

	if val < 10:
		account_sid = ''
		auth_token = ''
		client = Client(account_sid, auth_token)

		message = client.messages \
                		.create(
                     		body="Treats Low",
                     		from_='',
                     		to=''
                 		)

		print(message.sid)
	time.sleep(10)
        # To get weight from both channels (if you have load cells hooked up
        # to both channel A and B), do something like this
        #val_A = hx.get_weight_A(5)
        #val_B = hx.get_weight_B(5)
        #print "A: %s  B: %s" % ( val_A, val_B )

        hx.power_down()
        hx.power_up()
        time.sleep(0.1)

    except (KeyboardInterrupt, SystemExit):
        cleanAndExit()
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
With everything assembled the final script was run and treats were successfully Dispensed. The Load cell script was run separately in order to accurately detect treat levels.

# Results/Future Work
The treat dispenser was successful in accomplishing its goals. It was able to properly identify when an animal walked nearby, trigger the motor, record the animal eating, and text and email the owner on almost every trial conducted. It was also simultaneously able to use the load cell to properly determine the weight of the dispenser and notify the owner if treats were running low. However, there were difficulties encountered with the load cell properly reading weight on every trial. Thus, we recommend for future work that more solid connections with the load cell be implemented so that the owners do not receive improper notifications of low treat levels.