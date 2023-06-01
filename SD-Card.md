# Table of Contents
1. [Introduction](#Introduction)
> * [Used modules & PinOut](#Used-modules)
2. [Wiring](#Wiring)
> * [Arduino MEGA2560](#Arduino-MEGA2560)
> * [Arduino UNO](#Arduino-UNO)
3. [Troubleshooting](#Troubleshooting)
> * [Init is failing](#Init-is-failing)
> * [Directorys and Files will not create](#Directorys-and-Files-will-not-create)


# Introduction
## Used modules
I'm currently using an SD Module in normal size (no micro SD) because i have more normal sized SDHC Cards. I bought this modules on amazon in germany ( [Link to AmazonDE](https://www.amazon.de/gp/product/B078SYJQ5F/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) ).


* TODO: Inserting Picture of Pinout

# Wiring
## Arduino MEGA2560
* TODO: Inserting Picture of Pinout
## Arduino UNO
* TODO: Inserting Picture of Pinout

# Troubleshooting
## Init is failing
* if you use the 5V power supply, don't use the 3.3V Pin and play safe that the Voltage is >=5V. In my case it was helpful to increase the Voltage (of my LM317 power supply Circuit) up to 5.1V to prevent voltage drops (for the case that you have more modules connect on 5V the power supply)
* If you use DC Power Connector for power supply of Arduino: Disconnect the plug while you debugging over USB Interface

## Directorys and Files will not create
* TODO: Inserting content
