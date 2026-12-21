# 009 - RGB LEDs

## Context

which leds to use if i want 4 per half

## Alternatives

- MHS110RGBCT
    - bigger and needs a little more voltage for green
- MHPA3528RGBCT
    - takes up the most space

## Decision

MEIHUA MHT196RGBCT (C7470856)

## Rationale

smallest of the 3 and the green and blue have the lowest max voltage drop
$0.0971 each, extended part

originally i was going to run all 4 off the switched supply with mosfets and adjust brightness with PWM
now only one needs all 3 colors

## LEDs

| Criteria | MHT196RGBCT | MHS110RGBCT | MHPA3528RGBCT |
|---|---|---|---|
| Red Vf | 1.6-2.1V | 1.6-2.3V | 1.7-2.3V |
| Green Vf | 2.5-3.0V | 2.4-3.0V | 2.7-3.3V |
| Blue Vf | 2.5-3.0V | 2.5-3.1V | 2.7-3.4V |
| Viewing angle | 130 | 120 | 120 |
| Package | 1.6 x 0.8mm | 3 x 1.5mm | 3.5 x 2.8mm |
| Classification | Extended | Extended | Extended |

## Sources

- [current led design](020-simplification.md)
- [Component page and datasheet](https://jlcpcb.com/partdetail/MEIHUA-MHT196RGBCT/C7470856)
