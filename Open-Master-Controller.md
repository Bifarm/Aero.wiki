# Open Master Controller

The Open Master Controller will manage your entire aeroponic garden. It handles all aspects of timing, scheduling, I/O of sensors, logging, alerting and notifications. 

## Hardware 

The master controller is 
* combination of quad-core ARMv8 CPU and Atmega 2560 MPU, 
* with 8GB storage space, 
* supporting 802.11n Wireless LAN, 
* Bluetooth Low Energy (BLE) for discovery, 
* wired Ethernet,
* up to 4 standard UVC cameras
* standard 2.54mm pitch IO pins for sensors and drivers
* extendable with Satellite Controllers 
* extra 24V, 5V, and 3.3V IOs for external components
* input: 24VDC
* max current: 6A


80 pins of sensors and drivers, allows:

* Humidity/Temperature sensor
* Water proof temperature sensor
* Nutrient pressure sensor
* Nutrient temperature conditioning
* Climate temperature conditioning
* Multi-band adjustable LED light control
* 24VDC solid state relay driver for solenoids
* 3 of 24VDC driver for pumps
* 2 ultrasound liquid level sensors
* habitat door lock, sensor, indicator ready
* extra analog and digital circuit sensors

![Master Controller Pinout](https://github.com/Bifarm/Aero/blob/master/images/master_controller_pinout.png?raw=true)

## Software and APIs

The controller provides web-based open APIs for integration and programming. It uses JWT token authentication for both local only, and cloud based remote access. All remote access is through https protocol with encryption. 

The web api documentation and javascript library, as well as cross platform mobile app (iOS, Android) will be released as open source projects soon. 


## Grow Plans

In addition to the APIs for external control, the controller also hosts grow plan runtime to execute grow plan. The grow plan runtime and specification will be released as an open source project soon. 


## Discovery

There are multiple way of discover the system: mDNS (bonjour), BLE discovery, and Cloud Name Service (for internet connected appliances).