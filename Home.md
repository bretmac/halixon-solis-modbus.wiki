# Welcome to the Halixon Modbus wiki!


## SUPPORT

This project has already taken more than 100 hours to just get the proof of concepts working and will take hundreds more to complete.  


## Project Objectives

Halixon Modbus will provide a mechanism to allow Solis/Ginlong inverter users to:

* Send Solis RS485 Modbus RTU data to an MQTT broker in realtime (target is every 5 seconds)
* Keep your SolisCloud data logger and SolisCloud access
* Over the Air software updates

Other exciting features will be added to this list.  Numerous proof of concept work is currently underway.

It is expected this solution could be integrated into Home Assistant, though my knowledge is limited.


## Platform

* Uses the abundant ESP32 S3 microcontroller with built-in WiFi (ESP32-S3-WROOM-1-N8R2)
* 8MB Flash
* 2MB PSRAM
* 512KB SRAM
* 2 x Xtensa® 32-bit LX7 running at 240Mhz
* Written in C
* Uses the esp-idf V5.x framework
* FreeRTOS


## Status

Check out the [Development System](https://github.com/bretmac/halixon-solis-modbus/wiki/Development-System) page to see the hardware in action.  This is working as expected and pretty much has worked "out the box".

The software development is the core task.  The proof of concept codebase is around 2,000 lines of code at this time.  None of which will make production.  The system was able to read and parse 159 values out of the first 300 registers starting from 33000 see [Register Dump](https://github.com/bretmac/halixon-solis-modbus/wiki/First-Register-Dump).

The ESP32, esf-idf and FreeRTOS are new to me.  All tasks are considered low confidence so a proof of concept must first take place.

Examples:

* Using the UART in RS485 mode
* Learning Modbus RTU protocol
* Sending commands / receiving responses
* Event handing using xQueue
* Task creation / management
* Logging
* and so on ...

There are lots more POCs to do:

* WiFi connection management
* Non-volatile storage for settings
* Over the air firmware updates
* Unit testing
* Component testing
* System testing
* and so on ...

The project works.  The next tasks in addition are:

* Care needs to be taken around signed/unsigned data in the register parsing
* Obtain a full 24 hours of data logger trace to analyse and document its behaviour
* Setup source control for the project
* Document the snags and lessons learned so far
* Using knowledge gained, start a cohesive design
* Aim to abstract the UART layer to allow automated testing

The current mindset is to use the xQueue for task communication and data transfer between major components.

