Anion: use this file: AR_SDAB_DEV V1 O1
User guide

Insert all text starting at "Processes of measurement"


## Processes of measurement 
 
### Single measurement  

In case of single measurement, the system performs a temperature measurement on a previously configured channel.  

In order to initiate a single measurement on a given channel:  
1. Set the system to Configuration mode using switch 1  
2. Send frame to start measurement over the RS485 channel (see **_frame definitions_**)  
3. Set the system to Run mode.  

After returning to Run mode, the system will carry out the required measurement and transmit
the result over RS485.  