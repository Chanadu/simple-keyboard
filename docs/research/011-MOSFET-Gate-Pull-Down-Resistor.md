# 011 - Gate Pull-Down (old design)

## Context

how to keep the leds off while the microcontroller resets

## Alternatives

- 10komh
    - uses more current
- 1Momh
    - more sensitive to noise

## Decision

100komh UNI-ROYAL 0603WAF1003T5E (C25803) for the old circuit

## Rationale

100nA of gate leakage gives 10mV
the AO3400A starts at 650mV so thats plenty of room

0603, 100mW, 1%, basic part
only needed these for the mosfets

## Pull-downs

| Criteria | 10komh | 100komh | 1Momh |
|---|---|---|---|
| Current at 3.0V | 300uA | 30uA | 3uA |
| Voltage from 100nA gate leakage | 1mV | 10mV | 100mV |
| Pull-down strength | High | Moderate | Low |
| Noise immunity | Better | Good | Lower |

## Sources

- [current led design](020-simplification.md)
- [JLCPCB listing](https://jlcpcb.com/partdetail/C25803)
