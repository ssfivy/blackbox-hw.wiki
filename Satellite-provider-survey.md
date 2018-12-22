# Satellite owners
These guys own infrastructure, usually also makes their own modem, and don't offer IoT pricing information via website. Some of their modems have automatic switchover to GSM network; maybe worth considering? They tend to be mostly big standalone units.

Also, see [this link](https://www.unidata.com.au/support/technical-white-papers/satellite-airtime-pricing-models/) for someone's comparison between different pricing models (unsure on how up to date this is)

## [Iridium](https://www.iridium.com/iot-products/)
- [Iridium SMS](https://www.iridium.com/services/iridium-sms/)
- [Iridium SBD](https://www.iridium.com/services/iridium-sbd/)
    - SBD latency is between 6-22 second. Source wikipedia [here](https://en.wikipedia.org/wiki/Iridium_Communications#Short_burst_data), quoting [this report](http://www.dodccrp.org/events/10th_ICCRTS/CD/papers/233.pdf)

## [Globalstar](https://www.globalstar.com/en-us/products/iot)
- [service plans](https://www.globalstar.com/en-us/products/service-plans) available for devices but not embedded modules.
- https://www.globalstar.com/en/index.php?cid=106&sidenav=25 -- Integrated GPS and Simplex transmission via Globalstar.
- owns SPOT

## [Inmarsat]()
- Either [IsatM2M](https://www.inmarsat.com/service/isatm2m/) or [IsatData Pro](https://www.inmarsat.com/service/isatdata-pro/)
- [Service comparison PDF](https://www.inmarsat.com/wp-content/uploads/2014/06/Enterprise-services-May-2014.pdf)

## [Thuraya](https://thuraya.com/products-list)
- Smallest hardware is [this](https://thuraya.com/ft2225), maybe not small enough?
- Pretty sure we used these guys in 2011; no complaints

## [Orbcomm](https://www.orbcomm.com/en/hardware/devices/modems)
- Need to fill in form to find reseller information, can't find much else

## [O3b Networks](https://www.o3bnetworks.com/)
- Seems to be bought by another company, not much info on website.

## [Optus](https://www.optus.com.au/enterprise/networking/satellite)
- Seems like fixed location only
- Collaboration with Thuraya

# Resellers

## [Pivotel](https://www.pivotel.com.au/)
- Australia based (=can call customer support easily). Resells half of the list above.
- iridium inmarsat thuraya globalstar plans
- Pricing displayed on website seems for individual users; e.g. if I'm a guy who need to go to outback a lot and I need a phone long term.
- Has Iridium SBD page but no pricing information.
- http://www.pivotel.com.au/globalstar_stx3.php -- This claims to have been used in SPOT Trace. Simplex (one way), but reasonably low power. Looks like Globalstar build the SPOT trackers. 

## [Rock Seven](http://www.rock7mobile.com/products)
- UK-based (=harder to get support due to timezone). Uses Iridium modems. Seems hacker-friendly considering Sparkfun sells them.
- Pricing seems absolutely insane (£0.04 / msg @ 50Bytes), but says they have better plans.
- [Rockblock](http://www.rock7mobile.com/products-rockblock), also sold by [Sparkfun](https://www.sparkfun.com/products/13745)
- [Rockblock 9603](http://www.rock7mobile.com/products-rockblock-9603), also sold by [Sparkfun](https://www.sparkfun.com/products/14498)
- [GNSS, Iridium, GSM in one compact package](http://www.rock7mobile.com/products-rockair)
- [Iridium SBD](http://www.rock7mobile.com/products-iridium-sbd) offering don't list pricing

## [m2mconnectivity](https://m2mconnectivity.com.au/technologies/satellite/)
- Australia based. Can provide satellite and cellular from one vendor.
- Pretty sure they're related to [m2mone](https://www.m2mone.com.au/) which resells telstra.
- [Satellite modem offering](https://m2mconnectivity.com.au/products/4g-3g-m2m-iot-modems/satellite-modems/)

## [Fastwave](http://systems.fastwave.com.au/telemetry/iridium-short-burst-data/)
- No modem hardware or data pricing information

## Orbital Satcom
- Florida, US based (=harder to get support due to timezone).  Resells half of the list above.
- iridium inmarsat thuraya globalstar plans
- Sells globalstar_stx3. Looks like this costs $120 for the unit and $37 for the one month we'd require it to be activated (https://www.orbitalsatcom.com/globalstar-stx3-simplex-modem)
    - *Subject to fair usage policy (minimum message transmission frequency every 30 mins)

## [Satellite Phone Store](https://satellitephonestore.com/iridium-sdb)
- The only Iridium SBD pricing I can found
- Seems too expensive for our data requirement? Maybe Iridium SBD isn't what we want?

## [SPOT](https://au.findmespot.com/en/index.php?cid=131)
- Existing standard to compare against.
