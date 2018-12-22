# Rough estimate
## Proposed satellite packet data contents
This packet type is for sending via satellite. We have much more capacity through cellular that the format can be determined later / more flexible.

This format prioritises conciseness of data vs flexibility; e.g. cannot measure top speed of Kawasaki Ninja H2 superbike (300+ kmh). This also avoids doing onboard calculation e.g. merging date information and time information into unix timestamps.
- 1 byte header
(information from NMEA183 GGA message)
- 3 byte : UTC timestamp converted to number of milisecond in a day (max value 8640000, which is less than 2^24=16777216)
- 3 byte : latitude  (should be able to pack this somehow)
- 4 byte : longitude (should be able to pack this somehow)
- 2 byte : altitude in meters, max value +- 32768m
(Information from other messages)
- 3 byte : Date information (should be able to pack this somehow)
- 1 byte : Ground speed in Km/H , max value 256 Km/H
- 2 byte checksum

Total: 19 bytes
Let's add 1 byte in case I miscalculate data packing above, so 20 bytes per packet.

## Rough calculation
- Each message takes 20 bytes
- Assume send message every 5s; so 720 messages per hour.
- Assume dumbly we cover 9 hours per day for 7 days (Mon - Sat)
- 20 * 720 * 9 * 7 = 907200 bytes total per car
- Assume 50 cars; 50 * 907200 = 45360000 bytes (~45MB) for the race

## Rough calculation - high resolution reporting
- Assume send message every 1 s; so 3600 messages per hour
- All other assumptions the same
- 20 * 240 * 9 * 7 = 4536000 (~4.5MB) bytes total per car
- Assume 50 cars; 50 * 4536000 = 226800000 bytes (~226MB) for the race
Caveat: No guarantee that our satmodem can send message every 1s; may need persistent data connection for this?

# Optimised estimate
## Optimisation Assumptions
- During periods of Telstra coverage we will use Telstra and disable satellite.
- Telstra coverage 30% of the total distance.
- 8 Control stops have Telstra coverage (Kulgera being exception)
- Port Augusta to Adelaide has full Telstra coverage.
    - Consequently, once the PA control stop closes we do not *need* satellite coverage anymore since everyone who is still racing will have cell coverage

## Optimised calculations
TBD

If the rough calc above is fine (<1MB/car!) maybe we don't need to put work into these tricky optimisations and only implement GSM / satellite switchover.