# Table of Contents
1. [Introduction](#Introduction)
> * [Used modules & PinOut](#Used-modules)
2. [Wiring](#Wiring)
> * [Arduino MEGA2560](#Arduino-MEGA2560)
> * [Arduino UNO](#Arduino-UNO)
3. [Troubleshooting](#Troubleshooting)
> * [Init is failing](#Init-is-failing)
> * [Directorys and Files will not create](#Directorys-and-Files-will-not-create)
4. [Workflows](#Workflows)
> * [Creeating directorys & files](#creeating-directorys--files)
5. [Repository insights](#Insight-into-offical-Repository)
> * [Utility](#Useful-Utility-Functions)
>> * [sdFile Flags](#sdfileopen-flags)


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

# Workflows
## Creeating directorys & files
* TODO: Inserting content

# Insight into offical Repository
https://github.com/arduino-libraries/SD/tree/master

## Useful Utility Functions
While coding i read the official library for understanding several functions. In this way i found a useful 

### sdFile.open FLAGs
If you open files you can add flags if you have specific usages. For example if you want to append data into a file you can use the flag "O_APPEND". 

**Possible Flags**
| Flag          | Function      | 
| :-------------: |-------------| 
| O_READ        | Open for reading    | 
| O_RDONLY      | Same as O_READ      |   
| O_WRITE       | Open for writing    |    
| O_WRONLY      | Same as O_WRITE    | 
| O_RDWR        | Open for reading and writing      |   
| O_APPEND      | If set, the file offset shall be set to the end of the file prior to each write    |    
| O_CREAT       | If the file exists, this flag has no effect except as noted under O_EXCL below. Otherwise, the file shall be created     |   
| O_EXCL        | If O_CREAT and O_EXCL are set, open() shall fail if the file exists    |  
| O_SYNC        | Call sync() after each write.  This flag should not be used with write(uint8_t), write_P(PGM_P), writeln_P(PGM_P), or the Arduino Print class. These functions do character at a time writes so sync() will be called after each byte     |   
| O_TRUNC        | If the file exists and is a regular file, and the file is successfully opened and is not read only, its length shall be truncated to 0    | 
* TODO: Inserting content
