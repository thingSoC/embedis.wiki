Within the [Arduino IDE](https://www.arduino.cc/en/Main/Software) you can explore the Embedis examples under :

> Files -> Examples -> Embedis -> Embedis

**Note Bene :** The default example uses EEPROM only, and will only function  
on boards with support for internal EEPROM (i.e. Arduino Uno/Leo/Mega/etc.),
or boards with support for emulated EEPROM, such as the ESP8266.
There are specific examples for boards with different capabilities, such as the Arduino Due,
that do NOT include EEPROM internal to the microprocessor.

<span class="badge-paypal"><a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&amp;hosted_button_id=5NPC24C7VQ89L" title="Donate to this project using Paypal"><img src="https://img.shields.io/badge/paypal-donate-yellow.svg" alt="PayPal donate button" /></a></span>

## Using The Embedis Command Line Interface

The Embedis command line interface (CLI) uses familiar SET/GET/DEL commands \n
for storing, retriving, and deleting key-value pairs in the persistant memory stores. \n
For example :

    ```
    set mykey somevalue
    +OK
    get mykey
    +somevalue
    del mykey
    :1
    ```
