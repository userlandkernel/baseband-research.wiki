# Baseband Overview

## What is a Baseband
> A baseband signal or low-pass signal is a signal that can include frequencies that are very near zero, by comparison with its highest frequency (for example, a sound waveform can be considered as a baseband signal, whereas a radio signal or any other modulated signal is not). - Wikipedia

But when talking about the Baseband as a device, we are talking about a chip with functionality for LTE implementations and receiving data via cellular networks.  
The frequency used for the up link and down link of data is a Baseband frequency.  

The baseband on Apple's mobile devices is completely separated from the rest of their hardware, the chip has its own processor, Secure Read-Only Memory, nand and Random Access Memory. 

## What uses a Baseband Device
- Smart watches that have built-in LTE functionality (e.g: it can have a SIM installed).
- Advanced proprietary wireless cards for big companies.  
- Cars (e.g: BMW, Tesla, etc.)
- Phones

## Communication to and on the Baseband

### AT Commands
The baseband accepts carrier commands as a form of communication.  
Most of the carrier commands are standards, but there are also proprietary ones that differ per vendor.
These commands can be sent over radio and over a serial device (e.g. HSIC USB or /dev/debug).

### Diagnostic packets
There are other more low-level ways of communicating with the baseband that can be sent to it via a diagnostic mode.  
Diags is a proprietary protocol used by Qualcomm.  
Via diags over USB or Software Defined Radio specific packets can be sent to the device with a response being sent back from the device to the sender.

### Recovery and Factory DFU
There are many packets for communicating with a baseband in Recovery or Factory DFU.  
More about these modes and the packets can be found here: [soon].


