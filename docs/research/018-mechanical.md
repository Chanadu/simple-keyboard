# 018 - Case and Plate

## Context

how to fit the battery under the pcb without making the keyboard too tall

## Alternatives

- Wuerth 970200244
    - $8.06 for 10
    - 4mm across the flats but 4.62mm across the corners so they wont fit the 4.1mm holes
- 22mm M2 standoffs
    - alot of the ones listed are M2.5
- FR4 plate
    - more consistent thickness but another order

## Decision

print the case, posts, battery shield and switch plate out of PETG

## Rationale

should have access to a printer
can build the 5 posts into each half and only need screws from the top
can hold the battery in place without sticking anything to it

## Fit

- each half has 28 1u keys, a 1.5u thumb key and an encoder
    - check the extra keycaps for the right sizes and rows
    - 1.5mm thick at the clips, try a 14mm square first with the actual switch and socket
    - check plate flex, thumb rotation and clearance around the knob
- 22mm from the inside floor to the underside of the plate
    - try a 3.6mm round top through the 4.1mm hole, 0.25mm on each side before tolerances
    - keep the wider part below the pcb clear of the sockets
    - M2 x 4mm nylon screws give 2.5mm of thread through the plate
    - tap a test print and see if it strips after opening it a few times
    - check side loads and screw heads under the caps
    - if the posts need to be wider, check copper clearance before enlarging the holes
- 22 - 3.4 - 1.6 - 2 - 12 - 1 = 2mm left after the shield
    - check the actual pins, wires, thermistor, flex and room for expansion
    - round the stops, support the shield from the case and secure the wires and thermistor separately
    - keep pressure off the pouch
- 4 Adafruit 550 feet per half

## Reversible pcb

flipping an assembled half puts the parts on the bottom
need to price assembling opposite faces separately vs putting both layouts on a panel

## Sources

- [Sofle V2 reference](https://github.com/josefadamcik/SofleKeyboard/tree/fb294f7/Sofle_v2)
- [Scale drawing](003-liter-fit.pdf)
- [Posts](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/970200244/9488579)
- [Screws](https://www.digikey.com/en/products/detail/essentra-components/50M020040P006B/26885943)
- [Feet](https://www.digikey.com/en/products/detail/adafruit-industries-llc/550/26735448)
