## Programming the flash on the MCU

The Micro USB connector on the kit may be connected to a USB connection on a PC to program the flash of the STM32L4. If the board is not currently powered by the J5 connection, then the board may receive power via the USB connector. Review the diagram on the main page and insure the jumper is set properly for the desired power configuration. USB power is only intended for programming purposes, not for normal operation of the board.

Programming is enabled using the DAPLINK drag and drop functionality. This is supported with the secondary STM32F103 MCU.

### Onboard DAPLink device  
- Based on Arm MBED DAPLink
- STM32F103 CPU
- MSC - drag-n-drop programming flash memory
- CDC - virtual com port for log, trace and terminal emulation
- HID - CMSIS-DAP compliant debug channel
- WEBUSB HID - CMSIS-DAP compliant debug channel

![](https://github.com/ArrowElectronics/Industrial-Control-Monitoring-01/blob/master/Images/Onboard_DAPLink.PNG)  