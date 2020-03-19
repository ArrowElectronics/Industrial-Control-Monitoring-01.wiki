# Processes of measurement 
 
## Single measurement  

In case of single measurement, the system performs a temperature measurement on a previously configured channel.  

In order to initiate a single measurement on a given channel:  
1. Set the system to Configuration mode using switch 1  
2. Send frame to start measurement over the RS485 channel (see [frame definitions](#Frame-definitions))  
3. Set the system to Run mode  

After returning to Run mode, the system will carry out the required measurement and transmit
the result over RS485. 

## Periodic measurement  

In case of periodic measurement, the system performs temperature measurements on a set of previously configured channels consecutively.  

In order to set up periodic measurement:  
1. Set the system to Configuration mode using switch 1  
2. Send frame to enable the required set of channels (see [frame definitions](#Frame-definitions))  
3. Send frame to set the periodic rate  
4. Send frame to start periodic measurement  
5. Set the system to Run mode  
  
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

Every frame begins with the operation code byte, which identifies the frame. Depending on the frame, a variable number of data bytes may follow. See the opcode bytes in Table below.  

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
