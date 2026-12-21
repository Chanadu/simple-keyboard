# 001 - RF Module

## Context

which nRF52840 module to use

## Alternatives

- Ebyte E73-2G4M08S1C
    - slightly cheaper per module
    - would have to use standard assembly

## Decision

Raytac MDBT50Q-P1MV2 (C5119772)

## Rationale

the difference between the modules is like 19 cents
using economy assembly saves about $22

the antenna is built in and i still have access to usb and SWD
need to preorder 2 of them and pay for x-ray
the lead time was about 9 days

## Modules

| Criteria | Raytac MDBT50Q-P1MV2 | Ebyte E73-2G4M08S1C |
|---|---|---|
| GPIO | 48 | 30 |
| USB | Yes | Yes |
| SWD | Yes | Yes |
| DC-DC | Yes | Yes |
| Antenna | PCB | Ceramic |
| Price | $7.9251 | $7.74 |
| Economy PCBA | Yes | No |
| X-ray required | Yes | Yes |
| Availability | Pre-order | In stock |

## Sources

- [Raytac datasheet](https://www.raytac.com/product/ins.php?index_id=47)
- [Raytac JLCPCB listing](https://jlcpcb.com/partdetail/C5119772)
- [Ebyte JLCPCB listing](https://jlcpcb.com/partdetail/C356849)
- [Assembly pricing](https://jlcpcb.com/help/article/pcb-assembly-price)
