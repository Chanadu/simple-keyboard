# 015 - Powering the RF Module

## Context

how to power the module off the charger and tell how much battery is left

## Alternatives

- REG0 DC/DC
    - more efficient but needs a 10uH inductor rated for at least 80mA on each side
- voltage divider on BAT
    - could read the battery with usb plugged in
    - needs isolation and another analog pin

## Decision

REG0 LDO, internal LFRC and VDDHDIV5

## Rationale

the module already has the REG1 inductor
can use the internal clock and skip the 32.768kHz crystal and its caps with the right firmware
i only need a rough idea of the battery level

## Wiring

- Raytac rev L page 38, section 8.2
    - DCCH open, REGOUT0 set to 3V
    - 10uF each on VDD, VDDH and VBUS (C11, C24, C25)
    - 27omh on D+ and D- (R30 and R31), route as a differential pair
    - C25 plus charger IN is 14.7uF, check inrush
- keep copper, screws and the battery clear of the antenna on both sides
- 5 x 6 matrix takes 11 pins, leds 6, encoder 3 and CC 2
    - 22 before charger controls, status and debug

## Battery level

VDDH follows the battery with usb unplugged
compare it to BAT under load and check where the 3V rail drops out
the diode calculation in 008 depends on that voltage
stop the capacity test at the first power, radio or key scan failure or battery limit
measure current over time to get mAh

## Sources

- https://atta.szlcsc.com/upload/public/pdf/source/20230606/35774BD2C96BA53AFB7E2DA8EC789E8F.pdf#page=38
- https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/saadc.html
- https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/power.html
- https://jlcpcb.com/partdetail/C25190
