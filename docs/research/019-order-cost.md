# 019 - Cost

## Context

how much it costs to make one keyboard including the receiver and programmer

## Alternatives

- get the sockets from digikey too
    - 3 packs of 20 Kailh sockets cost $14.85
    - cheaper if gateron shipping is over $9.25
    - check the footprint before switching

## Decision

70 gateron sockets for now, combine the digikey parts into one order

## Rationale

i already have switches and keycaps
only need to buy the programmer once

$104.67 so far for delivery to 60089
still missing pcb fabrication, assembly, JLC and gateron shipping, taxes, import fees, printing and anything that changes after testing

## Quantities

- $91.6158 in the bom
    - add $0.96 for the 12 extra sockets
    - $7.0996 for the 4 extra chargers
    - $4.99 USPS Ground Advantage
- JLC had 0 of both preorder parts
    - 2 radios at $7.9251 each
    - 6 chargers at $1.7749 each
    - check minimums, extra parts for assembly and stock again when uploading
- digikey
    - $11.02 receiver, $5.90 encoders, $1.16 screws
    - 2 packs of 4 feet at $0.95 each, check lead time
    - $2.74 headers and $16.65 programmer
    - assumes access to a micro B data cable and M2 tap
    - $113.92 total with Kailh sockets if digikey shipping stays the same
- check the amazon delivery and return dates
- printing cost is slicer weight times cost per gram

## Assembly

$8.18 setup + $1.53 stencil + $3.07 per chargeable extended part
10 feeders would be $40.41 for one setup or $80.82 for two before joints and x-ray
need the actual feeder list, sides, minimum board count, dimensions, copper, panel and shipping quote

blank costs still need a price
candidate parts still need the checks in the research

## Orders

| Order | Parts | Shipping | Budget |
|---|---:|---:|---:|
| Amazon, two Liter packs | $19.98 | $0 assumed | $19.98 |
| DigiKey, single shipment | $39.37 | $4.99 USPS Ground Advantage | $44.36 |
| Gateron, 70 sockets | $5.60 | Checkout | $5.60 plus freight |
| JLCPCB priced components including preorder minimums | $34.73 | Quote | $34.73 plus freight |
| Known subtotal | | | $104.67 |

## Sources

- [bom](../../hardware/bom.csv)
- [DigiKey domestic freight](https://www.digikey.com/en/help-support/delivery-information/delivery-time-and-cost)
- [Gateron terms](https://www.gateron.com/policies/shipping-delivery)
- [Kailh pack](https://www.adafruit.com/product/4958)
- [DigiKey sockets](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4958/13997772)
- [JLCPCB fees](https://jlcpcb.com/help/article/pcb-assembly-price)
