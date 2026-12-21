# 003 - Battery

## Context

what fits under each half and still gives me at least 2000mAh charged to 4.1V

## Alternatives

- Liter 405675
    - shipping was too much
    - only gets the full 2000mAh at 4.2V
- MakerHawk 103665
    - 65 x 36 x 10mm
    - 2mm thinner but 11mm longer and 1000mAh less
- FLYOUNG 505060AR
    - 2100mAh
    - would need spring contacts, a holder and a 47komh B3950 thermistor circuit

## Decision

Liter 125054

## Rationale

fits between all 5 screws
4000mAh so i have room to charge it to 4.1V
$9.99 each, $19.98 for both with free shipping to 60089 before tax

amazon had the return date before the delivery date so i wouldnt count on returning it

## Battery specs

- 54 x 50 x 12mm, 3.7V, protection board
- 4.20 +-0.03V charge, 2.75V discharge limit
- 0.5C = 2A max charge at 5-45C
    - the drawing also says 0-45C so use 5C for the lower limit

## Fit

- center at (167.5, 85.5) on the original right pcb, mirror for the left
    - x 142.5-192.5, y 58.5-112.5 in mm
    - both plates line up within 0.003mm after shifting the origin
- 11.448mm to the edge and 13.2mm to the closest post center
    - allowing 3mm around each post leaves 10.2mm
    - allowing another 3mm around the battery (56 x 60mm) leaves 7.2mm to the posts and 8.448mm to the edge
- 22mm printed posts - 3.4mm gap - 1.6mm pcb - 2mm sockets - 12mm battery = 3mm left
    - 20mm posts would only leave 1mm
    - check the shield, sensor, switch pins, flex and room for expansion
    - keep screws, solder joints and the antenna clear. leave room for the wires and strain relief
    - dont squeeze the pouch

## Capacity

need to measure this on both halves
check temperature protection, usb limits, current and charge termination first
charge on the keyboard and measure mAh at room temperature under normal use until the keyboard cuts out or the battery reaches its limit, whichever comes first
record voltage, load, temperature and timer faults

the power csv repeats parts already in the main bom

## Old 405675

- 7.4Wh, PCM, 400mA standard charge, 1A max
- 10komh B3435, 50mm wires, 3 pin GH
- $11.20 for two before shipping
- 78 x 57 x 4.1mm max at (164, 89.2), long side front to back
- 3.1mm to the edge and 3.2mm to the post keepouts with 14mm standoffs

## Other batteries before shipping

| Model | Dimensions (mm) | Unit Price | Fit between posts |
|---|---|---:|---|
| Liter 356085 | 87 x 60 x 3.5 | $5.57 | Requires modifications |
| Liter 405675 | 77 x 56 x 4.0 | $5.60 | Yes |
| Liter 455572 | 74 x 55 x 4.5 | $5.70 | Yes |
| YDL 455272 | 74 x 52 x 4.5 | $5.87 | Yes |
| FLYOUNG 505060AR | 63.3 x 50.2 x 5.5 | $2.25 | Yes, requires contact holder |

## Sources

- [Amazon B09FSYGKDB](https://www.amazon.com/dp/B09FSYGKDB)
- [seller drawing](https://m.media-amazon.com/images/I/61NnWNZ2rEL._AC_SX679_.jpg)
- [manufacturer table](https://www.liter-energy-battery.com/index.php?c=show&id=19&s=battery)
- [Scale drawing](003-liter-fit.pdf)
- [Sofle V2 reference](https://github.com/josefadamcik/SofleKeyboard/tree/fb294f7/Sofle_v2)
- [bom](../../hardware/bom.csv)
- [power subset](../../battery-candidate.csv)
- https://liter-energy-battery.com/product/3-7v-2000mah-405675-lithium-polymer-battery-copy/
- https://liter-energy-battery.com/wp-content/uploads/2026/11/Liter-405675-2000mAh-specification.pdf
- https://www.ti.com/product/BQ24079T
- https://jlcpcb.com/partdetail/C49191537
- https://atta.szlcsc.com/upload/public/pdf/source/20250709/6AEDD86F93D3BE14AFBDB314F5560A37.pdf
- https://github.com/josefadamcik/SofleKeyboard/tree/master/Sofle_v2
- https://www.kailhswitch.com/Content/upload/pdf/201815927/PG151101S11.pdf
