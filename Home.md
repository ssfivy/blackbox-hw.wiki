Things discussed so far (also trying out this wiki for collaboration)

# Project scope & organisation
- Currently not official project. Have to design & build something working then propose adoption.
- Limit scope to creating satellite trackers + backend systems + frontend web interface. Everything else is stretch goal.
- Does not cover timing hardware / anything affecting official result.
- Possibly used in other events e.g. american, japan, european, boats etc
- Treat as commerical product development: use contract manufacturer for mass production, proper factory test jigs etc.
- Collaboration method TBD; This document is basically trying github wiki for collaboration (and seeing how well it worked against Confluence). Would be nice to keep everything in one place here.
- Location of physical automation tests etc TBD later on.

# Technical specs

## Desired specifications
- Fully sealed, self-contained
- 14 days uptime minimum
- GPS receiver
- Satellite uplink
- Frequent update rate (how often?)
- GPS Speed, Accelerometer, Temperature measurements
- Configuration / firmware update over wireless link (wifi, cellular?, NOT satellite)
- Open source design
- Wide temperature range
- OPTIONAL: Dual satellite / cellular uplink
- OPTIONAL: Wireless sensor connectivity for measuring fun stuff

## Previous implementations
- 2015: ATRACK + something else.
- 2017: SPOT TRACE modules https://www.findmespot.com/trace/

## Drawbacks of previous systems
2015 stuff is too expensive. 2017 stuff: 
- No updates when stopped
- Update rate is pushing every 2.5min. SPOT servers updates every 5min.
- No GPS speed. Have to interpolate.

## Random Ideas
- Would be great to be able to detect if car is trailering or not. Safe state detection?
- Wireless sensor to detect if car is driving under its own power. Current clamp on motor wiring?
- Wireless sensor for insolation
- Bluetooth low energy sensors -> connect to cycling sensors
- RFID receiver / IButton wireless dongle -> detect driver ID?

# Power consumption rough calculation

## Power consumption:
- A common Linux SoC, say Raspi Zero W, consumes about 120mA @ 5V = 0.6 W
- Satellite modem long term consumes about 150mA @ 5V = 0.75 W
- GPS Module consumes about 20mA @ 3V = 0.06W
Exclude the cellular module for now. 0.75 + 0.6 + 0.06 = 1.41 W

## Runtime:
- 14 days * 24 hr/day = 336 hours
- May be reduced if we go to sleep mode during the night

## Weight:
- Panasonic NCR18650B is about 243Wh/kg if new, but for longevity lets design with 80% of full capacity: 0.8 * 243 = 194 Wh/kg
- Assuming 100% power conversion efficiency, to supply 1.41W for 336 hours we need 1.41 * 336 = 473.76 Wh
So we need 473.76 / 194 = 2.44kg of batteries. Still comfortably far under the 5kg weight limit.

## Volume:
- 2.44 kg / 48.5 gr = 50.3 = 51 cells
- Total cell volume is pi*((18.5/2)^2) * 65.3 * 51 = 895193 mm3
- Box volume is 200 * 150 * 100 = 3000000 mm3
So the cells took about 30% of the volume of the box (assuming the cells are not solid...)

## Extra complications:
- We will have lots of lithium ion battery sitting in a sealed unventilated box under direct australian sun...
- 3G Modems are major power hogs - I forgot the figures from my last job but they are the single most power hungry component on the board by far (1W+ intermittent sounds about right). I expect we will be turning them off most of the time and only turn them on when we know we have coverage based on GPS latitude.
- Note that using a microcontroller can cut down the amount of battery needed massively; e.g. 45mA @ 3.3V = ~0.15 W, a saving of 0.45W or 30%.
- Note these are long term figures, peak currents can be much highers so do not use these figures for designing power supply circuit.

## Sources:
- https://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-zero-power
- http://raspi.tv/2017/how-much-power-does-pi-zero-w-use
- https://www.iridium.com/products/details/iridium-9603
- https://www.iridium.com/products/details/iridium-9602
- https://www.u-blox.com/sites/default/files/MAX-8_DataSheet_%28UBX-16000093%29.pdf
- http://www.batteryspace.com/prod-specs/NCR18650B.pdf
- and the bulletin from 2015 saying a single panasonic NCR18650B cell is 48.5 gr
- https://electronics.stackexchange.com/questions/321616/lte-vs-3g-power-cost-at-low-speed may also be useful

# Development tools
## PCB CAD tools
Short list of free PCB CAD tools I surveyed

- kicad: Allegedly not as bad as before. Some BGA, RF projects made with it.
- altium circuitmaker: Desktop software but seems to operate like SAAS; files stored all online, same with parts (except maybe export to full AD). Warning of performance degradation for 5000+via designs, no hard limits otherwise.
- mouser/NI multisim blue: 50 component design limit. Other restrictions notwithstanding, this
rules out multisim.
- digikey/mentor PADS maker edition: Limits: 1500 connections, 25inch2 pcb size, 6 layer/4signal.
- autodesk eagle 2 schematic sheet, 2 layer PCB, 80cm2 board size.

Some others I have heard about but not checked out:
- https://circuits.io/pcb
- https://upverter.com/
- RS designspark

I'm a bit worried regarding lock-in on all these offerings other than
kicad (100% free) and circuitmaker (upgrade to circuitstudio / AD isn't
as horrible as the others). We do have time until we have to pull the
trigger on these tools though. Probably pick circuitmaker tentatively since we're familiar with Altium. Also try to avoid Altium license from work so IP ownership is clear.

# Potential components
## Satellite Comms
- https://www.orbcomm.com/en/hardware/devices/modems
- http://www.pivotel.com.au/globalstar_stx3.php -- This claims to have been used in SPOT Trace. Simplex (one way), but reasonably low power. Looks like Globalstar build the SPOT trackers. Looks like this costs $120 for the unit and $37 for the one month we'd require it to be activated (https://www.orbitalsatcom.com/globalstar-stx3-simplex-modem)
    - SPOT is owned by Globalstar.
- https://www.globalstar.com/en/index.php?cid=106&sidenav=25 -- Integrated GPS and Simplex transmission via Globalstar.
- Full Iridium module from SparkFun (two-way, based on 9602 module from Iridium): https://www.sparkfun.com/products/13745
- Iridium module used on the sparkfun board: http://www.rock7mobile.com/products-rockblock

## Cellular module
Selection criteria:
- Coverage in the Australian Outback: Need Telstra 3G compatibility (4G would beneficial for longetivity, see [this newer pdf](https://www.telstra.com.au/content/dam/tcom/business-enterprise/machine-to-machine/pdf/telstra-m2m-certified-devices-modules.pdf) and [this older pdf](https://www.cooking-hacks.com/media/cooking/images/documentation/tutorial_kit_4g/telstra-m2m-certified-devices-modules.pdf))
- Frequency compatible with other events: USA, Europe, Japan, Middle east?
- Temperature range
- Power consumption
- EMI certification?

They're tricky to solder though (back in the day our HW guy spent a while trying to come up with how to make our PCB which has a few different stuff with different recommended temperature profiles), and need some RF tracks, unless someone made plug in modules for them. Note once you solder these kind of modules it is impossible to desolder ever.

### Sierra wireless
### Telit
### uBlox
- SARA-U201 (Global?) ?
### Gemalto
### SIMCom

## GPS receiver
There's plenty of these around and they all talk NMEA; selection probably more on supply chain, power consumption and form factor. If Linux they'll all go to gpsd anyway.
