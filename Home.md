# Welcome to the Aero wiki!

**_Bifarm Aero_** is an aeroponics toolkit running grow plans. 

The main goals are to provide desired habitats for plants with less efforts.  

# The core requirements

1. **Insulation**: The habitats are insulated environment for plants.

2. **Control**: The system can control habitats' internal climates, such as light exposure and temperature.

3. **Plan**: The environment control processes can be sequenced as repeatable grow plans.

4. **Customization**: The grow plans can be tuned individually according to various goals.

5. **Openness**: It provides programming interfaces for other automation processes, such as smart home solutions. 

# The main modules

## Prime Controller

It is the brain and dispatch center. The main responsibilities are 

1. providing grow plan run-time to execute the control instructions;

2. detecting and monitoring via sensors environment conditions, such as temperature and humidity;

3. dispatching orders to modules to make necessary adjustment on environment conditions;

4. taking instructions/feedbacks from humane as well as sending notifications and alerts;

5. providing interface to external automation processes;


## Atomized Nutrient Delivery

Bifarm Aero is a high-pressure aeroponics system. Plant roots are suspended in the air, and exposed to oxygen. The nutrient is pressurized and atomized through nozzles in a form of non-condensing mist. 

For more information about Aeroponics, follow <a href="https://en.wikipedia.org/wiki/Aeroponics" target="_blank"> Wikipedia</a>, and benefits of high-pressure aeroponics on <a href="http://aeroponicsdiy.com/make-your-own-high-pressure-aeroponics-system/" target="_blank">AeroponicsDIY.com</a>.


The delivery module consists of:

_**Reservoir**_, _**Pressure Booster Pump**_, _**Accumulator Tank**_, _**Solenoids**_, _**Atomizers**_, and optionally _**Filters**_

![Bifarm High Pressure Aeroponics](https://github.com/Bifarm/Aero/blob/master/images/hpa_diagram.png?raw=true)


## Root Temperature Conditioner



## Thermo-instalated Root Chamber


## Mobile App