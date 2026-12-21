# 002 - Battery Charger

## Context

how to charge the battery while using the keyboard

## Alternatives

- BQ24072T
    - charges to 4.2V but could go up to 4.24V
    - the battery goes up to 4.23V
- BQ25185
    - 4.2V +-0.5% works
    - 6 hour timer, even at 600mA thats only 3600mAh before the current drops
    - would also have to check the fixed temperature limits

## Decision

BQ24079TRGTT (C2864659)

## Rationale

4.1V is fine since i only need 2000mAh out of the 4000mAh
can set the charge current, timer and temperature limits
the keyboard can be off and still charge

have to buy 6 even though i only need 2 ($10.65)

## Charging

- 4.059-4.141V from the charger, battery rated at 4.20 +-0.03V
- ISET, 1.5komh +-1%
    - 890 / 1500 = 593mA, 526-657mA with the 797-975 Aomh range
    - battery limit is 2A
    - (5V - 3V) x 0.593A = 1.19W just from charging
    - ground the exposed pad, use thermal vias and check the temperature in the case
- TMR, pin 14
    - 68komh + 2.7komh = 70.7komh (69.993-71.407komh)
    - 10 x R in komh x 35-55 seconds = 6.80-10.91 hours, typically 8.84
    - shortest timer at the lowest current gives about 3578mAh before taper
    - TI slows the timer in some cases. need to watch CHG when starting with a dead battery
    - if it times out, 5.1komh in parallel with ISET would give 768mA, up to 849mA. check usb limits and heat first. outside the 500-600mA goal
- ILIM, 2komh
    - 800mA total (743-859mA) including the keyboard
    - EN2/EN1 00 for USB100, 01 for USB500 (450-500mA), 10 only with enough advertised current
    - check suspend, plugging in, switch off and max load
- SYSOFF low, switch after OUT so the charge current stays out of the 300mA switch
    - OUT can get to 5.6V with a high input. VBUS and VDDH need to stay within 5.5V
- IN gets 4.7uF, BAT and OUT each get two 10uF caps
    - need 1-10uF on IN and 4.7-47uF on BAT and OUT after derating

## Temperature

the thermistor needs to measure the battery itself
if it comes loose it could just be measuring the air

- insulated MF52D 103F3435-100 on the pouch
- R6 33komh from IN to the divider
- R7 27komh in parallel with the thermistor to ground
- R8 100komh from the divider to TS
- for f = VTS / VIN, R in komh = 1 / ((1/f - 1)/33 - 1/27)
    - B3435 gives 9.81-40.24C
    - 1% resistors, beta from 3380 x 0.99 to 3435 x 1.01
    - cold at 24.5-25.5% gives 7.54-11.76C
    - hot at 12-13% gives 37.85-43.03C
    - open reads 45%, short reads 0%, both stop charging

check with a resistance simulator before connecting the battery
still need to account for the actual R/T curve, leakage, hysteresis and thermal lag
see TI figures 18 and 23

the old 405675 used 30.9komh, 18.7komh and 100komh for about 5-40C

## Chargers

| Criteria | BQ24072TRGTR | BQ25185DLHR | BQ24079TRGTT |
|---|---|---|---|
| Manufacturer | TI | TI | TI |
| Charging Voltage | 4.2V | Configurable | 4.1V |
| System Output | VBAT + 225mV | 4.5V | 5.5V |
| Maximum Charge Current | 1.5A | 1A | 1.5A |
| Power Path | Yes | Yes | Yes |
| Temperature Thresholds | Adjustable | Fixed | Adjustable |
| Safety Timer | Adjustable | Fixed | Adjustable |
| Package | QFN-16 (3x3mm) | WSON-10 (2.2x2mm) | QFN-16 (3x3mm) |
| Economy PCBA | Yes | Yes | Yes |
| Unit Cost | $2.6917 | $1.60 | $1.7749 |
| Minimum Preorder | 1 | 1 | 6 |

## Sources

- [BQ24079TRGTT](https://www.ti.com/lit/ds/symlink/bq24072t.pdf)
- [power subset](../../battery-candidate.csv)
- [BQ25185](https://www.ti.com/lit/ds/symlink/bq25185.pdf)
- [usb power and capacitors](016-usb-power.md)
- [R7 (27 komh)](https://jlcpcb.com/partdetail/C22967)
- [cost](019-order-cost.md)
- https://jlcpcb.com/partdetail/C2864659
- https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/recommended_op_conditions.html
