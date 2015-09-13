# Guide
This guide is a compilation of useful commands for the Raspberry.

**Import Gpio library**

    import RPi.GPIO as GPIO
=

**Relay initial setup**

    GPIO.setmode(GPIO.BCM)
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

=

**MonogoDB for RbPI2**

MongoDB does not compile for ARM after version 2.6.3.

[http://andyfelong.com/wp-content/uploads/2015/02/mongodb.zip](Download MongoDB 2.6.3 ARM binaries)

> NOTE: For the binaries to work you need to performe an upgrade. 
Type $ sudo mongodb/bin/mongod --dbpath data/db --upgrade

=

![](http://www.element14.com/community/servlet/JiveServlet/previewBody/68203-102-6-294412/GPIO.png)