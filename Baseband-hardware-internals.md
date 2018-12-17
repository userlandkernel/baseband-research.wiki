# Baseband Hardware Internals
The hardware used differs per device and baseband chip and vendor of the chip, below is the hardware as propagated by the baseband firmware.

## iPhone 5 (CDMA) Qualcomm baseband  
[img coming soon]  

**Baseband name:** Qualcomm MDM9615.  
**Processor name:** Qualcomm Hexagon DSP6.  
**Radio Transceiver name:** Qualcomm RTR8600.  
**Software development kit:** [soon]   
**Nand manufacturer:** [soon]  
**Nand size:** [soon]  

### JTAG pins
[maybe later, or add em]

## iPhone 4S Qualcomm Baseband
**Baseband name:** Qualcomm  
**Baseband internal chip name:** Q6695 SSMFTSZ 4307  
**Processor name:** Hexagon DSP  
**Radio Transceiver name:** Qualcomm  
**Software development kit:** [soon]  
**Nand manufacturer:** Micron  
**Nand model:** MT29F4G16ABC / MT29F4G08ABC / MT29F2G16ABD / MT29F2G08ABD (Or, rare: KFN4G16Q2A-DEB8)  
**Nand density:** 4Gbit   
**Nand flash protocol:** Open NAND Flash Interface (ONFI) Protocol  
**Nand is one-time-programmable:** Yes  

NOTE: 
As you can see the model of the NAND explains the pagesize and the storage size.  
The identifier 4G means that the flash storage is 4Gbit in size, 2G means 2Gbit flash storage.  
The identifier 08 means x8 pagesize, thus 2112 bytes (2048 + 64 bytes).  
The identifier 16 means x16 pagesize, thus 1056 words (1024 + 32 words).  
Format example:  
`MT - 29F - 4G - 16 - A - B - C`  
`(MICRON TECH) - (FAMILY) - (NAND DENSITY) - (DEVICE WIDTH IN BITS) - LEVEL (A = SLC) - OPERATING VOLTAGE RANGE (A = 3.3V, B = 1.8V) - FEATURE SET`

