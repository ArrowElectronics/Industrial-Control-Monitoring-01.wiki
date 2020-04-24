# ICM-01: Industrial-Control-Monitoring-01

The Industrial-Control-Monitoring-01 (ICM-01) kit is an evaluation board based on the LTC2983 temperature
measurement system. It enables both configuration, and reading measurement results over a standard RS485 channel.
Configuration modes are accessed using on-board switches. Additional information on the state of the system is offered by colored LEDs on board.

The kit offers a default configuration, in which the system periodically measures temperature using a K-type thermocouple with on board cold junction compensation. There is also a user defined configuration in which various other sensor types can be measured. Examples include applications with a low rate of signal change such as pressure, strain gauge, etc. making this kit a good reference design or starting point for industrial control systems. Please contact Arrow to discuss supported use cases.

The ICM-01 kit (Figure below) comprises the following four components:
* ICM-01 Board
* ICM-01 Firmware

The user must provide the following items to evaluate the ICM-01 kit:
* Micro USB Cable - Connects the ICM-01 to the USB port of a PC for the purpose of firmware programming
* RS485-USB Virtual COM Port Cable - Allows ICM-01 to send temperature data to PC
* K-type Thermocouples - For measuring temperature
* PC Serial Terminal Software

### Product Image
<p align="left"><img src="https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Top_assembly_with_descriptions%20Parts%20Reference%20Designators.jpg" >
</p>  

<p align="left"><img src="https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Top_assembly_with_descriptions.jpg" >
</p> 
<br>
&nbsp;
<br>


<p align="center">
<img src="https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Temperature%20Sensor-Pin%20assignments.jpg" width="400">
<br>
<b>Figure: Temperature Sensor - Pin Assignments </b>
</p>
  
### Block Diagram
![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Block%20Diagram.png)  

### Description
PC Serial Terminal Software can be used to send commands to the ICM-01 Board. These commands are sent via a virtual COM port via a USB connection. They are then converted to RS485 using a converter cable. The ICM-01 board receives this data and responds with measurement results, which are received by the PC Serial Terminal Software and displayed to the user.

LED functionality is described in the table above. Note that there is also a third LED, LD3, which is a status indicator of the DAPLink interface MCU.

Most types of USB to RS485 converters should work properly, but since the RS485 standard doesn't specify a connector pinout configuration, it is important to insure the DB9 pinout matches that of the schematic.

This [SerialComm](https://www.serialcomm.com/USB_adapters/USB_converters/usb_to_rs485_adapter/usb_to_rs485_adapter.product_general_info.aspx) converter uses the correct pin configuration for our board.
  
Another possible solution is to use an adapter such as [this product from FTDI](https://www.ftdichip.com/Products/Cables/USBRS485.htm) and wiring it directly into a mating DB9 connector with the correct pinout.

The board has been designed to be powered by the external 24V power source. The board may also be programmed while receiving power from the external source. The board may also be powered by USB while programming, but this is offered only as a convenience. USB power should not be used while the board is taking measurements in normal operation.

### Further Details
See [product brief](../blob/master/Product%20Brief/ICM-01_PB.pdf) for a summary of product features and benefits.

### Featured Products
[Analog Devices ADUM4160](https://www.arrow.com/en/products/search?cat=&q=ADUM4160&r=true): Full/Low Speed USB Digital Isolator  
[Analog Devices ADUM5020](https://www.arrow.com/en/products/search?cat=&q=ADUM5020&r=true): Low Emission 500 mW Isolated DC-to-DC Converter    
[Analog Devices LT8303](https://www.arrow.com/en/products/search?cat=&q=LT8303&r=true): 100VIN Micropower Isolated Flyback Converter with 150V/450mA Switch   
[Analog Devices LTC3419](https://www.arrow.com/en/products/search?cat=&q=LTC3419&r=true): Dual Monolithic 600mA Synchronous Step-Down Regulator  
[Analog Devices LT3045](https://www.arrow.com/en/products/search?cat=&q=LT3045&r=true): 20V, 500mA, Ultralow Noise, Ultrahigh PSRR Linear Regulator  
[Analog Devices LTC2983](https://www.arrow.com/en/products/search?cat=&q=LTC2983&r=true): Multi-Sensor High Accuracy Digital Temperature Measurement System  
[Analog Devices ADM2687](https://www.arrow.com/en/products/search?cat=&q=ADM2687&r=true): 500 kbps, 5 kV rms Signal & Power Isolated RS-485 Transceiver with ±15 kV ESD Protection  
[STMicro STM32F103](https://www.arrow.com/en/products/search?q=STM32F103&cat=&r=true&promoGroupLevel=main&filters=Manufacturer_name:STMicroelectronics;): Medium-density performance line ARM<sup>®</sup>-based 32-bit MCU    
[STMicro STM32L443](https://www.arrow.com/en/products/search?cat=&q=STM32L443&r=true): Ultra-low-power ARM<sup>®</sup> Cortex<sup>®</sup>-M4 32-bit MCU+FPU  

## Next Steps
* [Quick Start](Quick-Start)
* [Flash Programmer](Flash-Programmer)

## Reference documentation  
* [BOM](../blob/master/BOM/AR_SDAB_V2p1_DEFAULT_BOM.xlsx)  
* [Schematics](../blob/master/schematics/AR_SDAB_V2p1_DEFAULT_SCH_2020-03-23.PDF)
* [PCB CAD Layout Files](../blob/master/pcb_assembly_altium_source/pcb_assembly_altium_source.zip)
