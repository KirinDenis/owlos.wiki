[Документация на русском языке здесь](https://github.com/KirinDenis/owlos/wiki/Home-RU)
# OWLOS
### [open source](#Open-Source) network operating system for managing IoT devices.
OWLOS includes:
- [RESTful, MQTT, OTA protocols supporting](#RESTful,-MQTT,-OTA-protocols-supporting)
- [Built-in script programming language](#Battle-Hamster-Script)
- [Multitasking](#Multitasking)
- [Cross-platform user interface (UI)](#UI)
- [Architecture based on device's drivers](#Drivers)

[Features](Features-EN) | [Easy Installation](How-to-install-EN) | [Usages Modes](Usage-modes-RU) | [License](https://github.com/KirinDenis/owlos/blob/master/LICENSE)

## Open Source
Developed by community of free developers, on a voluntary basis. Available for study and
non-commercial use. Distributed in accordance with the free and open source software development model.

### Network protocols
## Supports RESTful, MQTT, OTA protocols.
- RESTful server provides full-featured APIs for managing OWLOS IoT devices.
- MQTT agent publish IoT data on the broker.
- OTA allows to update OWLOS over the network.

### Battle Hamster Script
## Built-in programming language
Battle Hamster Script is a simple programming language for developing IoT micro-programs executed by a microcontroller. Typically, micro-programs manage IoT devices.

## Multitasking
In one microcontroller's Loop() cycle, several micro-programs can be executed. With the ability to control their priority, start, stop and debug execution process. 

### UI
## Cross-platform user interface.
OWLOS package includes cross-platform graphical user interface compatible with Linux, FreeBSD, Windows, MacOS, Android, iOS, and with most other network operating systems.


### Architecture based on device drivers
OWLOS architecture is built on the principles of using dynamic device drivers. That allows to change the set of phisycal devices connected to the microcontroller, without firmware update.