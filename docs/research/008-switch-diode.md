# 008 - Switch Diode

## Context

how much voltage can i lose across the diode and still read a low

## Alternatives

- RB751S-40
    - only 40mV left
- 1N4148WS
    - basic part but the max voltage drop is too high
- 1N5819WS
    - couldnt verify the drop at 1mA

## Decision

MSKSEMI BAT54WS (C17702994)

## Rationale

at 3V i have 410mV to work with
320mV max at 1mA leaves 90mV
thats at 25C so still need to check temperature and leakage with multiple keys down

58 SOD-323 diodes at $0.0119 each, about $0.69 plus the extended part fee

## Diodes

| Criteria | BAT54WS | RB751S-40 | 1N4148WS | 1N5819WS |
|---|---|---|---|---|
| Type | Schottky | Schottky | Silicon | Schottky |
| Maximum Vf at 1 mA, 25C | 320 mV | 370 mV | 715 mV | Unspecified |
| Logic LOW margin at 25C | 90 mV | 40 mV | Insufficient documented margin | Unestablished |
| Reverse leakage | Low | Lower | Very low | High |
| JLCPCB classification | Extended | Extended | Basic | Basic |
| Suitability | Suitable | Suitable at 25C | Not established | Not established |

## Sources

- [Datasheet](https://datasheet.lcsc.com/lcsc/2309271035_MSKSEMI-BAT54WS_C17702994.pdf)
- [JLCPCB Listing](https://jlcpcb.com/partdetail/MSKSEMI-BAT54WS/C17702994)
