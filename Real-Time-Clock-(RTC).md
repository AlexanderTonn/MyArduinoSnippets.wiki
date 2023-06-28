# Table of Contents
1. [Introduction](#Introduction)
2. [Used modules & PinOut](#Used-modules)
3. [Wiring](#Wiring)
4. [Arduino MEGA2560](#Arduino-MEGA2560)
5. [Arduino UNO](#Arduino-UNO)
6. [Troubleshooting](#Troubleshooting)
7. [Workflows](#Workflows)
8. [List of references](#list-of-sources)

# Introduction

My repository: https://github.com/AlexanderTonn/MyArduinoSnippets/tree/main/RealTimeClock

Repository of Northern Widget: https://github.com/NorthernWidget/DS3231

# Used-modules

I'm currently using the DS3231 RTC.

![image](https://github.com/AlexanderTonn/MyArduinoSnippets/assets/1369213/8f453647-48cb-495b-882e-f2433e96100f)

# Wiring

## Arduino-MEGA2560

The following pictures are showing an DS1307, but the wiring is the same wiring (SDA, SCL, VCC & GND). 

**Please check the supported voltage level before turning on the power supply**. In my case the DS3231 is working with 3.3V, but as far as i know there are also 5V modules. 

![image](https://github.com/AlexanderTonn/MyArduinoSnippets/assets/1369213/5eb9542c-f521-492b-9b2f-a3bd0591f633)


## Arduino-UNO

# Troubleshooting

# Workflows

## My Setup Wizard
In my repository you can find the function "ds3231SetupHandler". This function allows you to setup the DS3231 by terminal input through the standard serial interface. 

**If you calling the function you will get a option overview through serial output:**
``` 
######### RTC Time Init! #########
usage: <option>,<value>
Available Options - please consider the format!
1 = Year (YY)
2 = Month (MM)
3 = Day (DD)
4 = Day of Week (d)
5 = Hour (HH)
6 = Minutes (MM)
7 = Seconds (SS)
8 = Clockmode (1=12h / 0=24h)
9 = Cancel 

``` 
As explained in the serial output you have to insert two parameters: The number of the option and the correct value. I also programmed a loop if you want to adjust several time settings. For example if you want to change the day on "22" you have to insert ```3,22```. After commit with [Enter] you will get following serial output:

``` 
The RTC was set on: 
23/6/22
Current Day of Week: 5
Current Time: 8 : 41 : 25
Do you want change more option?(Y/N)
```

Now you can insert ```Y``` or ```N``` (lower case will also work). If you insert ```Y``` you will start again from the option overview (see above). With ```N``` you can exit the setup Handler. 

If you typed a wrong syntax or invalid values you will also get a terminal output and you will start again from the option overview.
``` 
Invalid <value>
Please consider the syntax: <option>,<value>
usage: <option>,<value>
``` 

# list-of-sources
* [DS3231 Pinout by AZ Delivery](https://www.az-delivery.de/products/ds3231-real-time-clock)
* [MEGA2560 Pinout created with Wokwi](https://wokwi.com/)