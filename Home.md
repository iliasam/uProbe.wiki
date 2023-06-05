uProbe is a simple logic/oscilloscopic probe for electronic circuits in a highlighter case.  
  
**See this video**: https://youtu.be/MtbWYYT8b84  
  
Article (in Russian) about this device: https://radiokot.ru/artfiles/6639/  
  
## Supported operation modes
* Logic probe  
* Voltmeter (0-30V)  
* Frequency meter (10-200kHz, only positive polarity)  
* UART Baudrate measurement  
* Slow oscilloscope  

## Device description  

Main parts:  
* MCU - STM32F303CBT6  
* LCD - Color IPS 160x80 0.96", ST7735S.  
* PCB
* Needle - length 38mm or more  
* Marker (used as case) - Faber-Castell Textliner 48  
* Battery - LP602030 - Robiton, 6x20x30, 300 mA*h  
  
You can find PCB BOM here: https://github.com/iliasam/uProbe/blob/master/Schematic/BOM_v2_0.xlsx  
  
PCB Schematic:  
Original resolution: https://raw.githubusercontent.com/iliasam/uProbe/master/Schematic/Schematic_v2_0.png  
<img src="https://github.com/iliasam/uProbe/blob/master/Schematic/Schematic_v2_0.png " alt="drawing" width="900"/>   
  
PCB Top side:  
<img src="https://github.com/iliasam/uProbe/blob/master/Schematic/AssemblyTOP.png" alt="drawing" width="700"/>  
  
PCB Bottom side:  
<img src="https://github.com/iliasam/uProbe/blob/master/Schematic/AssemblyBOTTOM.png" alt="drawing" width="700"/>  
  
## Programming
MCU can be programmed with ST-Link programmer (or other with STM32 support), you need to connect pads SWCLK (P7), SWDIO (P6) (marked with white silk at the image above), GND to the programmer.  
You can find firmware here: https://github.com/iliasam/uProbe/tree/master/Firmware  
Compiled HEX file for programming: https://raw.githubusercontent.com/iliasam/uProbe/master/Firmware/firmware_1_5.hex  