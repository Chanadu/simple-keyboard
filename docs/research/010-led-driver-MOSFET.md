# 010 - LED Driver MOSFET (old design)

## Context

how to drive all 24 colors from the switched supply with 3V GPIO

## Alternatives

- SI2302
    - cheaper individually but $3.07 to load the feeder
- dual or quad mosfets
    - either too expensive or hard to get

## Decision

originally AO3400A (C20917)
now using GPIO directly

## Rationale

at 5mA the voltage drop across the AO3400A is negligible
basic part so all 24 came out to $1.87 vs $3.48 for the SI2302 variant including one feeder fee

would have needed a 100komh pull-down on each gate
was going to try PWM without a series gate resistor and check for ghosting

## MOSFETs

| Criteria | SI2302-TD | SI2302 | AO3400A | 2N7002KDW | ALD1106SBL |
|---|---|---|---|---|---|
| Channels | 1 | 1 | 1 | 2 | 4 |
| Package | SOT-23 | SOT-23 | SOT-23 | SOT-363 | SOIC-14 |
| RDS(on) at 2.5V | 75momh | 110momh | 48momh | Unverified | Not specified |
| Unit cost | $0.0171 | $0.0279 | $0.0780 | $0.0390 | $3.4961 |
| Component cost | $0.41 | $0.67 | $1.87 | $0.47 | $20.98 |
| Classification | Extended | Extended | Basic | Unverified | Unverified |
| Cost with feeder fee | $3.48 | $3.74 | $1.87 | - | - |
| Availability | In stock | In stock | In stock | Out of stock | Preorder |
| Full datasheet | No | Yes | Yes | Unverified | Yes |

## Sources

- [current led design](020-simplification.md)
- [Datasheet](https://www.aosmd.com/sites/default/files/res/datasheets/AO3400A.pdf)
- [JLCPCB](https://jlcpcb.com/partdetail/AO3400A/C20917)
