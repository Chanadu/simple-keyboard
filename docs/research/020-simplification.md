# 020 - Battery and Status Lights

## Context

how to have 3 green battery lights and one rgb light per side without adding a bunch of parts

## Alternatives

- 4 full rgb leds per half
    - would need 12 pins per side and originally had 24 mosfets total
- separate yellow green leds
    - 6 C2289 cost $0.0636 but could add another $3.07 feeder fee
    - more voltage to spare if the green ends up too dim

## Decision

4 MHT196RGBCT per half, only hook up green on the 3 battery lights

## Rationale

already paying for the rgb feeder
6 more of the same led cost $0.5826 so thats about $2.55 cheaper with one extra feeder
only need 6 pins per side and can use the same 2komh resistors as ILIM

## Wiring

- common anodes to regulated VDD
- leave the red and blue pads on the battery lights isolated
- one 2komh resistor per used cathode, active low with high drive
- set the latch high before enabling the output
- turn everything off before System OFF
- only show battery level briefly with usb unplugged, check VDDHDIV5 against an actual discharge

## Current

3V / 1980omh = 1.52mA max per pin even ignoring the led drop
9.10mA for all 6 before rounding

- up to +4dBm radio output, REG0 allows 25mA external
- above +4dBm that drops to 5mA
    - include the other loads and turn off or limit the lights
- 1.8V red gives about 0.6mA
- 2.5V green or blue gives about 0.25mA before GPIO drop
    - at 3V forward voltage theres no headroom
    - try it in the case with a low battery and check color balance and sleep current

## Cost for both halves

- $8.06 saved on posts and $1.16 on screws before printing
- $1.9464 saved on leds and drivers
- replacing the two resistors for R7 with one 27komh saves $0.0034 and 2 placements but adds a basic part number
- $19.39 for the programmer and headers instead of $3 for leads
- $5.2202 more overall

the bom combines parts with the same part number
still need to check charging time, capacity, usb protection and case clearance

## Both halves

| Both halves | Previous | Proposed |
|---|---:|---:|
| RGB packages | 8 | 8 |
| Green-only battery positions | 0 | 6 |
| MOSFETs and gate resistors | 48 | 0 |
| Current resistors | 24 | 12 |
| Total indicator placements | 80 | 20 |
| GPIO per half | 12 | 6 |
| Parts cost | $2.7424 | $0.7960 |

## Sources

- [019](019-order-cost.md)
- [Nordic GPIO](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/gpio.html)
- [Nordic power](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/power.html)
- [Yellow-green alternative](https://jlcpcb.com/partdetail/C2289)
- [RGB LED](https://jlcpcb.com/partdetail/C7470856)
- [2 komh resistor](https://jlcpcb.com/partdetail/C22975)
