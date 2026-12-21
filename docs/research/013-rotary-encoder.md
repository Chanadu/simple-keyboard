# 013 - Encoder and Knob

## Context

what to use for the volume knob on each half

## Alternatives

- EC11E
    - the sofle footprint has custom tabs and pin numbering
- Adafruit 5093
    - $0.75 each if the printed knob slips

## Decision

Bourns PEC11R-4215F-S0024 and a 16mm printed PETG knob

## Rationale

$2.95 each, 24 pulses and a 6mm D shaft
can push down on it too

need 3 GPIO with pull-ups and software debounce
the button is separate from the 29 keys

## Fit

- center (99.2, 106.5), nearest keycap starts at x = 111.5
    - 111.5 - 99.2 - 8 = 4.3mm
- post at (103.8, 120.81) leaves 4.03mm after allowing 3mm around it
- use the Bourns drawing for the slots, common pin and A/B on both sides
- hand solder the encoder and try a small print first to check the plate opening, cap skirts, shaft height and push travel

## Sources

- https://www.digikey.com/en/products/detail/bourns-inc/PEC11R-4215F-S0024/4499665
- https://www.bourns.com/pdfs/pec11r.pdf
- https://www.adafruit.com/product/5093
- https://www.digikey.com/en/products/detail/adafruit-industries-llc/5093/14652773
