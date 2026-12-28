# Conenct-4-card
---
### What is this project
* This is a PCB that can be used to play connect 4. It is this small because I wanted to make it travel sized.

--- 
### Why I made this project
* I wanted to make small "board game" that can be brought anywhere.
* Why this size: because everyone brings their wallets everywhere and a debt card sized PCB with some components that dont stick out too much can be brought everywhere.

--- 
### Images
* The PCB schematic:
<img width="600" height="550" alt="Schematic" src="Images/Schematic.png" />

* The layers separated (front and back):

<p>
<img width="50%" alt="PCB front" src="Images/PCB%20front.png" />
<img width="47.8%" alt="PCB back" src="Images/PCB%20back.png" />
</p>


* The 3d model of the PCB (front and back):

<p>
<img width="48.5%" alt="PCB 3D model front" src="Images/PCB%203D%20model%20front.png" />
<img width="49.4%" alt="PCB 3D model back" src="Images/PCB%203D%20model%20back.png" />
</p>

--- 
### BOM
| Product | Manufacturer | Quantity | Price |
|---------|--------------|----------|-------|
| PCB | JLCPCB | 5 pcs | $9 |
| [SK6812MINI-E RGB LED](https://store.comet.bg/en/Catalogue/Product/5517167/) | Dongguan Occidental Optoelectronics | 100 pcs | $14.97 |
| [ATtiny816-SN microcontroller](https://store.comet.bg/en/Catalogue/Product/30533/) | Microchip | 2 pcs  | $2.29 |
| [CH340C USB-to-serial](https://store.comet.bg/en/Catalogue/Product/47708/) | WCH | 2 pcs | $1.24 |
| [USB-C receptacle 217B-CA05, 16-pin](https://store.comet.bg/en/Catalogue/Product/26764/) | Attend | 2 pcs  | $1.93 |
| [Tact switch 6x6x4.3 mm, THT (TS-061)](https://store.comet.bg/en/Catalogue/Product/2682/) | - | 10 pcs  | $0.42 |
| [1N4148W diode, SOD-123](https://store.comet.bg/en/Catalogue/Product/45972/) | Micro Commercial Components | 10 pcs  | $0.13 |
| [500 mA resettable fuse, 0603 (MF-FSMF050X-2)](https://store.comet.bg/en/CatalogueFarnell/Product/498047/) | Bourns | 10 pcs  | $6.95 |
| [100 nF 50 V capacitor, 0603](https://store.comet.bg/en/Catalogue/Product/38000/) | Yageo | 100 pcs | $0.32 |
| [10 µF 16 V capacitor, 0603](https://store.comet.bg/en/Catalogue/Product/38332/) | Samsung | 10 pcs  | $0.70 |
| [470 Ω 1% resistor, 0603](https://store.comet.bg/en/Catalogue/Product/4401/) | Uni Ohm | 20 pcs  | $0.20 |
| [5.1 kΩ 1% resistor, 0603](https://store.comet.bg/en/Catalogue/Product/4412/) | Uni Ohm | 20 pcs  | $0.20 |
| **Parts from Comet, without VAT** | | | **$29.35** |
| **Parts from Comet, with VAT** | | | **$35.22** |
|**All parts total**| | |**$43.22**|

--- 
### Assembly Instructions
1. Solder the USB-C port, both chips and the small parts on the back of the PCB, following the KiCad files. Check that the 5V and GND pads are not shorted.
2. Plug in the USB-C cable. A new COM port (CH340) should appear on the computer. (If it doesn't, flip the plug, install the CH340 driver or check the soldering)
3. Unplug it and solder the 42 LEDs from the back. Match the cut corner of each LED with the one drawn on the PCB and be quick, because they break if they get too hot.
4. Put the 4 buttons in from the front, solder them on the back and cut the long legs.
5. Upload the code and the card is ready to use, ENJOY!

### Code
* The code is not here yet. I will make it once the PCB comes, so I can test it on the real board.
* It will be uploaded through the same USB-C port, so no extra programmer is needed. The LEDs stay off until then.

---  
### Credits 
* Designed and built by (Anton/ Anton-2785-bit) 
* Inspired by one reel and photos 
