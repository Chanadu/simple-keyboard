# 004 - Battery Connector

## Context

what connector comes on the 125054

## Alternatives

- 3 pin JST-GH
    - the old battery had a third wire for the thermistor
    - SM03B-GHS-TB(LF)(SN), C514175, 1A, locking, $0.3526 for two

## Decision

JST S2B-PH-SM4-TB(LF)(SN) (C295747)

## Rationale

the battery already has a 2 pin JST-PHR on it
2mm pitch, right angle, 2A, 28 AWG leads
the thermistor gets its own pads and strain relief

check the pin order with a meter before routing either side
need room to unplug it without pulling on the battery

## Connectors considered for the old battery

| Series | Pitch | Height | Locking Latch | Price |
|---|---:|---:|---|---:|
| JST-SH | 1.0 mm | 2.9 mm | No | $0.1866 |
| JST-GH | 1.25 mm | 4.25 mm | Yes | $0.1763 |
| JST-PH | 2.0 mm | 5.5 mm | No | $0.2638 |
| Lingqiang GH | 1.25 mm | 4.25 mm | Yes (GH-style) | $0.0418 |

## Sources

- [JST S2B-PH-SM4-TB(LF)(SN), C295747](https://jlcpcb.com/partdetail/C295747)
- [seller drawing](https://m.media-amazon.com/images/I/61NnWNZ2rEL._AC_SX679_.jpg)
- [PH drawing](https://www.jst-mfg.com/product/pdf/eng/ePH.pdf)
- https://www.jst-mfg.com/product/pdf/eng/eGH.pdf
- https://jlcpcb.com/partdetail/SM03B-GHS-TB%28LF%29%28SN%29/C514175
