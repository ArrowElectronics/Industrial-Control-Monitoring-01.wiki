# ICM-01: Industrial-Control-Monitoring-01

The Industrial-Control-Monitoring-01 (ICM-01) kit is an evaluation board based on the LTC2983 temperature
measurement system. It enables both configuration, and reading measurement results over a standard RS485 channel.
Configuration modes are accessed using on-board switches. Additional information on the state of the system is offered by colored LEDs on board. In default configuration, the system periodically measures temperature using a K-type thermocouple, with a cold junction on board.

The ICM-01 kit (Figure below) comprises the following four components:
* ICM-01 Board
* ICM-01 Firmware

The following items are required to evaluate the ICM-01 kit:
* Micro USB Cable – Connects the ICM-01 to the USB port of a PC for the purpose of firmware programming
* RS485-USB Virtual COM Port Cable - Allows ICM-01 to send temperature data to PC
* K-type Thermocouples - For measuring temperature
* PC Serial Terminal Software

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Top_assembly_with_descriptions_Mar20.jpg)  

<p align="center"><b>Figure: ICM-01 kit</b></p>

<p align="center">
<img src="https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Temperature%20Sensor-Pin%20assignments.png" width="450">
<br>
<img src="https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Temperature%20Sensor-Pin%20assignments.jpg" width="450">
<br>
<b>Figure: Temperature Sensor - Pin Assignments </b>
</p>


PC Serial Terminal Software can be used to send commands to the ICM-01 Board. These commands are sent via a virtual COM port via a USB connection. They are then converted to RS485 using a converter cable. The ICM-01 board receives this data and responds with measurement results, which are received by the PC Serial Terminal Software and displayed to the user.

See **iCOMOX Board Layout** [here](iCOMOX-Board-Layout)  

### Further Details
See [product brief](../blob/master/board_design/iCOMOX_PB.pdf) for a summary of product features and benefits.

### Featured Products
[Analog Devices ADUM4160](https://www.arrow.com/en/products/search?cat=&q=ADUM4160&r=true): Full/Low Speed USB Digital Isolator  
[Analog Devices ADUM5020](https://www.arrow.com/en/products/search?cat=&q=ADUM5020&r=true): Low Emission 500 mW Isolated DC-to-DC Converter    
[Analog Devices LT8303](https://www.arrow.com/en/products/search?cat=&q=LT8303&r=true): 100VIN Micropower Isolated Flyback Converter with 150V/450mA Switch   
[Analog Devices LTC3419](https://www.arrow.com/en/products/search?cat=&q=LTC3419&r=true): Dual Monolithic 600mA Synchronous Step-Down Regulator  
[Analog Devices LT3045](https://www.arrow.com/en/products/search?cat=&q=LT3045&r=true): 20V, 500mA, Ultralow Noise, Ultrahigh PSRR Linear Regulator  
[Analog Devices LTC2983](https://www.arrow.com/en/products/search?cat=&q=LTC2983&r=true): Multi-Sensor High Accuracy Digital Temperature Measurement System  
[Analog Devices ADM2687](https://www.arrow.com/en/products/search?cat=&q=ADM2687&r=true): 500 kbps, 5 kV rms Signal & Power Isolated RS-485 Transceiver with ±15 kV ESD Protection  

## Next Steps
* [Quick Start](Quick-Start)
* [Flash Programmer](Flash-Programmer)

## Reference documentation  
* [BOM](../blob/master/BOM%20and%20Schematics/COMOX-BOM.xlsx)
* [Schematics](../blob/master/BOM%20and%20Schematics/Schematics-iCOMOX-Smart-Mesh.pdf)
* [PCB CAD Layout Files](../blob/master/BOM%20and%20Schematics/Schematics-iCOMOX-Smart-Mesh.pdf)
* [Product Brochure](../blob/master/iCOMOX_Product_Brochure.pdf)
