# Guide
This guide is a compilation of useful commands for the Raspberry.

**Import Gpio library**

    import RPi.GPIO as GPIO
=

**Relay initial setup**

    for pin in range(2, 10):
        GPIO.setup(pin, GPIO.OUT)
        GPIO.output(pin, GPIO.HIGH)
=

**Temperature and humidity sensor**

The sensor name is DHT22. PINS: 3.3V, data, None, Gnd.

Instalation:

    $ git clone https://github.com/adafruit/Adafruit_Python_DHT.git
    $ cd Adafruit_Python_DHT
    $ sudo apt-get install build-essential python_dev
    $ sudo python setup.py install

Tutorial:

    >>> import Adafruit_DHT as dht
    >>> input_pin = 24
    >>> h,t = dht.read_retry(dht.DHT22, input_pin)
    >>> print 'Temp={0:0.1f}*C Humidity={1:0.1f}%'.format(t,h)

[Video Tutorial](https://www.youtube.com/watch?v=IHTnU1T8ETk)

=

**Motion Sensor

The sensor name is HC-SR501. PINS: 5V, output 3.3V, Gnd.

Tutorial:

    >>> sensor_pin = 10
    >>> GPIO.setup(sensor_pin, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
    >>> while True:
    >>>     sleep(1)
    >>>     if GPIO.input(sensor_pin):
    >>>         GPIO.output(relay_pin, GPIO.LOW)
    >>>     else:
    >>>         GPIO.output(relay_pin, GPIO.HIGH)

[Video Tutorial](https://www.youtube.com/watch?v=dQY6hNA53oM)

=

**MonogoDB for RbPI2**

MongoDB does not compile for ARM after version 2.6.3.

[http://andyfelong.com/wp-content/uploads/2015/02/mongodb.zip](Download MongoDB 2.6.3 ARM binaries)

> NOTE: For the binaries to work you need to performe an upgrade. 
Type $ sudo mongodb/bin/mongod --dbpath data/db --upgrade

=

**Pins**

The GPIO.BOARD option specifies that you are referring to the pins by the number of the pin the the plug - i.e the numbers printed on the board (e.g. P1) and in the middle of the diagrams below.

The GPIO.BCM option means that you are referring to the pins by the "Broadcom SOC channel" number, these are the numbers after "GPIO" in the green rectangles around the outside of the below diagrams:

    >>> GPIO.setmode(GPIO.BCM)    #setup BCM GPIO numbering

![](http://www.element14.com/community/servlet/JiveServlet/previewBody/68203-102-6-294412/GPIO.png)

=