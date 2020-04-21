# Demo Experiences

There are two Demo Experiences: Default Experience, User Defined Experience. For either experience you must provide the appropriate power to J5 and set the jumper as shown on the main page to set J5 as the power source.

## Default Experience
The Default Experience offers a specific type of measurement and requires no further user configuration. The measurement requires a K-type thermocouple connected across channels 1 and 2 (by connecting to the appropriate pins on J2). The Default Experience also enables cold-junction compensation using an on-board RTC which is by default connected to channels 17, 18, 19, and 20. The temperature is measured periodically every 2 seconds.

## User Defined Experience
The User Defined Experience allows the user to configure the sensor IC as desired using the channels for virtually any functionality supported by the sensor IC. See [Channel 17-20 Connectivity](#Channel-17-20-Connectivity) below for more details on making these channels generically available in the User Defined Experience. In User Defined Experience you must first configure the board by sending a series of frames via the serial connection. The steps are as follows:

1. Set the system to Configuration mode using the DIP switches as shown on the main page.  
2. Send the necessary configuration frames over the RS485 channel (see [frame definitions](#Frame-definitions))  
3. Set the system to Run mode using the DIP switches as shown on the main page.

Once returning to Run mode, the system will carry out the required measurement and transmit results over RS485.

# Modes of Operation
The operation mode is set by DIP switches as shown in the image on the main page. There are three modes: Configuration Mode, Auto Mode, and Run Mode.

## Configuration Mode
Configuration Mode is only used in the User Defined Experience. In this mode, the user sends frames to the board via a serial connection. During this mode the user may configure board parameters such as channel configuration, sample rate, and measurement method. These configuration parameters persist either until the board loses power, until the parameters are rewritten by sending further serial frames, or until the Auto Mode is entered.

## Auto Mode
Auto Mode is only used in the Default Experience. The user merely toggles into the Auto Mode and then immediately the board becomes automatically configured for the Default Experience. At this point the user can toggle to Run Mode and start measurement.

## Run Mode
In Run Mode, the board takes one or more measurements and sends the results across the serial connection. The operation in Run Mode depends on how the board was previously configured either in Configuration Mode or Auto Mode.


# Methods of measurement

There are two methods of measurement: single Measurement and periodic measurement. In the User Defined Experience the user can configure the board to use either method of measurement. The Default Experience is pre-configured to use the periodic measurement method.

## Single measurement method

In the single measurement method, the system performs a single measurement of each the enabled channels.  

In order to initiate a single measurement on a given channel:  
1. Set the system to Configuration mode using the DIP switches as shown on the main page.  
2. Send frame to start measurement over the RS485 channel (see [frame definitions](#Frame-definitions))  
3. Set the system to Run mode using the DIP switches as shown on the main page.

After returning to Run mode, the system will carry out the required measurement and transmit
the result over RS485. 

## Periodic measurement  

In case of periodic measurement, the system performs temperature measurements on a set of previously configured channels consecutively.  

In order to set up periodic measurement:  
1. Set the system to Configuration mode using the DIP switches as shown on the main page.
2. Send frame to enable the required set of channels (see [frame definitions](#Frame-definitions))  
3. Send frame to set the periodic rate  
4. Send frame to start periodic measurement  
5. Set the system to Run mode using the DIP switches as shown on the main page.
  
After returning to run mode, the system will carry out the required measurements consecutively on the enabled channels. The time delay between each measurement is the periodic rate set.  

## Default configuration  

The default configuration of the data acquisition system executes periodic measurements with a period of 2 seconds. Measurements are carried out on a K-type thermocouple connected between channels 1 and 2, with cold junction compensation based on the measurements of the mounted RTD on channels 17 to 20.  

# RS485 protocol specification  

## Physical layer 
 
* Baud rate = 9600 bit/s
* 1 Start bit
* 8 data bits
* 1 Stop bit
* No parity
* MSB first  

## Frame definitions  

The configuration data, and measurement results are transmitted bytewise in raw binary format. The definitions of the frames of communication are the following.  

Every frame begins with the operation code byte, which identifies the frame. Depending on the frame, a variable number of data bytes may follow. See the opcode bytes in the Table below.  

| Opcode | Name |
|--------|------|
| 0xF0 | RAW_CH_CONFIG |
| 0xF1 | ENABLE_CH |
| 0xF2 | SAMPLE_RATE |
| 0xF3 | START_MEAS |
| 0xF4 | START_PERIODIC |
| 0xF5 | STOP_PERIODIC |
| 0xF6 | MEAS_RESULTS |
| 0xF7 | MEAS_ERROR |

**Table: Opcode Names**  

A detailed description of the possible communication frames is the following.  

### Configuration frames  

Configuration frames are received by the evaluation system while it is in Configuration mode. In case of sending incorrect configuration data, the frames may be retransmitted to correct. Auto mode may be used as an operational starting point.  

**RAW_CH_CONFIG**  
Configure a channel of the LTC2983 temperature measurement system.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Raw_CH_Config.PNG)  

CH identifies the channel to be configured, binary coded unsigned integer number in the range of 1 to 20.  

B4-B1 contain the 32 bits of configuration flags used to configure the given channel. The bytes follow big-endian order, the first bit of B4 is bit 31, the last bit of B1 is bit 0. See the [datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/2983fc.pdf) for the meaning and function of individual configuration bits.  

**ENABLE_CH**  
Enable a set of channels for periodic measurement.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Enable_CH.PNG)  
    

EN4-EN1 bytes identify channels to be enabled or disabled. The bytes follow big-endian order, the first bit of EN4 is bit 31, the last bit of EN1 is bit 0. Bits 31-20 are unused. Writing ‘1’ in bit n enables channel (n+1) of the measurement system. Writing ‘0’ in bit n disables channel (n+1) of the measurement system.  

**SAMPLE_RATE**  
Configures the frequency of periodic measurement.

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Sample_Rate.PNG)    

SR identifies the time period between consecutive measurements. The valid SR values and the corresponding time periods are listed in the Table below.  

| SR value | Time period |
|----------|-------------|
| 0x01 | One second |
| 0x02 | Two seconds |
| 0x03 | Five seconds |
| 0x04 | Ten seconds |
| 0x05 | Thirty seconds |
| 0x06 | Sixty seconds | 

**Table: Sample rates**  

**START_MEAS**  
Initiate single measurement.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Start_Meas.PNG)     

CH identifies the channel to be measured, binary coded unsigned integer number in the range of 1 to 20.  

**START_PERIODIC**  
Start periodic measurement on previously configured and enabled channels, with previously configured time period.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Start_Periodic.PNG)  

Single byte transaction.  

**STOP_PERIODIC**  
Stop periodic measurement.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Stop_Periodic.PNG)     

Single byte transaction.  

### Result frames  

Result frames are transmitted by the evaluation system while it is in Run mode.  

**MEAS_RESULTS**  
Temperature results. The system transmits the measured temperature in degrees C, in case the measurement took place correctly, and did not yield any faults.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Meas_Results.PNG)     

CH identifies the channel corresponding to the measurement result.  

T4-T1 hold the measured temperature value. The bytes follow big-endian order, the first bit of T4 is bit 31, the last bit of T1 is bit 0. The value is in Q22.10, two’s complement format, where the upper 22 bits are the integer part, and the lower 10 bits are the fractional part.  

**MEAS_ERROR**  
Error flags. In case a measurement yielded faults, the system transmits the error flags returned by the LTC2983 device.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Meas_Error.PNG)     

CH identifies the channel corresponding to the measurement result.  

ERR holds the value of error flags. See the [datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/2983fc.pdf) for the description of the individual bits.  

## Example: evaluation of the protocol  

Using a USB to RS485 serial converter allows direct configuration of the measurement system from a PC environment. The configuration and measurement functionalities may be validated using a terminal software capable of transmitting and receiving raw binary data. [HTerm](http://der-hammer.info/pages/terminal.html) is a free terminal emulator that allows transmitting in binary or hexadecimal format, as well as flexible formatting and printing of received data. Examples of received and transmitted frames using HTerm are shown in the below Figure.  

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Frames_in_Terminal_Emulator.PNG)     

**Figure: Received and transmitted frames in terminal emulator** 

## Channel 17-20 Connectivity
Channels 17 - 20 are connected to the on-board RTC as well as the header. The RTC connection is enabled by default. To connect external signals to these channels via the header you must remove the resistors as shown in the image below. ANION INSERT IMAGE.