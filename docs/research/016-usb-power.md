# 016 - USB Power

## Context

how much current can each half take from usb and what happens if the voltage is too high

## Alternatives

- TUSB320LI
    - handles CC even with a dead battery
    - $0.793 each but standard assembly only
- TPS259531
    - can let 5.7V through, the limit is 5.5V
- TPS25961
    - fixed setting can trip as high as 6.5V
    - adjustable still needs a divider, stock unclear

## Decision

TPS25940A and read both CC pins with the nRF52840 for the prototype

## Rationale

can use the same 5.1komh resistors and add a 220omh resistor below each one
$0.0064 extra for both halves
the part i still need to figure out is how accurately i can read that small of a voltage

## CC pins

- CC1 through 5.1komh to AIN, then 220omh to ground
    - same thing on CC2 with a separate AIN
    - turn off the pulls and digital inputs, keep ESD protection
- 5.32komh total, 5.267-5.373komh at 1%, within 5.1komh +-10%
- 5.5V on CC would give up to 232mV at the tap
    - check leakage, injection and transients with the MCU off too

| Source | CC range | AIN including resistor corners |
|---|---:|---:|
| Default | 0.25-0.61 V | 10.14-25.72 mV |
| 1.5 A | 0.70-1.16 V | 28.39-48.90 mV |
| 3 A | 1.31-2.04 V | 53.14-86.00 mV |

- 12 bit SAADC, internal 0.6V reference, gain 4, calibrate offset
- only 2.68mV between default and 1.5A
    - splitting the difference would need less than 1.34mV total error
    - try 40mV for fast mode only after measuring less than 5mV error including ground offset, noise, leakage and temperature
    - some 1.5A ports will stay at the default speed
- need VBUS and exactly one stable active CC pin
    - fall back if ambiguous or saturated
    - check both cable orientations, sleep and changes in advertised current within usb timing limits

## Charger

100komh to ground on each EN pin, CE low by default

- EN2/EN1
    - 00 USB100 at reset and when off
    - 01 USB500 once allowed
    - 10 ILIM at 800mA with verified extra current
    - 11 standby for suspend
    - go through 00 when changing limits

USB100 can already draw 100mA before counting anything else
check the total with the MCU off and in suspend
a dead battery might time out at low current
if it needs to charge faster while off, look at the TUSB320LI again with its own CC termination

## Overvoltage

VBUS through transient protection and the eFuse, then split to charger IN and module VBUS

- OVP 22komh over 5.1komh
    - 0.99 x (1 + 22/5.1) = 5.26V
    - 0.97-1.01V threshold, +-100nA leakage and 1% resistors give 5.069-5.457V before temperature drift
    - could cut off early and need unplugging to reset
    - only 43mV left at the high end. scope it with a dummy load before connecting the module
- eFuse ILIM 68komh to ground, 89/68 = 1.31A typical
    - charger has its own 800mA limit
- 10nF on IN and 10nF from dVdt to ground
    - TI equation 2 gives 4.15ms at 5V
    - 14.7uF takes about 17.7mA during that ramp before charger startup
    - check plug-in charge, startup under load, shorts and ringing
- DEVSLP low, check EN/UVLO and unused status pins against the datasheet

## Capacitors

need at least 4.7uF each on BAT and OUT
one 10uF X5R at -10% tolerance and -15% temperature allowance gives 7.65uF before bias and aging
would need 61.4% left with one or 30.7% with two
two at +10% and +15% gives 25.3uF, under 47uF

- keep two C19702 per node, $0.0848 total
    - removing four saves $0.0424
    - four 22uF C12891 would cost $0.32 and take 1206 pads
- couldnt verify a guaranteed bias curve
    - measure at 4.141V BAT and 5.5V OUT over temperature
    - check the 4.7uF on IN stays within 1-10uF and check all 3 module caps

## Sources

- [ST AN5225, CC voltage ranges](https://www.st.com/resource/en/application_note/an5225-usb-typec-and-power-delivery-technology-stmicroelectronics.pdf#page=10)
- [USB-IF functional tests](https://www.usb.org/sites/default/files/USB%20Type%20C%20Functional%20Test%20Specification%202024%2003%2003.pdf)
- [Nordic SAADC](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/saadc.html)
- [TI charger](https://www.ti.com/lit/ds/symlink/bq24072t.pdf)
- [TI TPS25940](https://www.ti.com/lit/ds/symlink/tps25940.pdf)
- [TI TPS2595](https://www.ti.com/lit/ds/symlink/tps2595.pdf)
- [TI TPS25961](https://www.ti.com/lit/ds/symlink/tps25961.pdf)
- [TI TUSB320LI](https://www.ti.com/lit/ds/symlink/tusb320li.pdf)
- [JLCPCB 22 uF](https://jlcpcb.com/partdetail/C12891)
- [JLCPCB detector](https://jlcpcb.com/partdetail/C2836598)
