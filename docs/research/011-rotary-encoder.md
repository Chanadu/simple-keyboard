# 011 - Encoder and Knob

## Context

what to use for the volume knob on each half

## Alternatives

- The Sofle EC11E footprint uses different tabs and pin numbering.
- The $0.75 Adafruit 5093 knob is a fallback if the printed knob slips.

## Decision

TT Electronics EN11-HSM1AF15 and a 16 mm printed PETG knob. hand solder the encoder.

## Rationale

- $4.42 each, 20 pulses and 20 detents per turn, 15 mm long 6 mm D shaft. TT specifies up to 350 deg C for 3 seconds when hand soldering.
- Ground the encoder common and one button terminal. Give A, B and push separate pulled-up inputs and debounce in firmware. Verify 3.3 V internal-pull-up operation because TT does not specify minimum contact current.
- The reference layout gives 4.3 mm keycap clearance and 4.03 mm after the post allowance. Verify the slots, shaft height, press travel and plate opening on both halves.

<https://www.digikey.com/en/products/detail/tt-electronics-bi/EN11-HSM1AF15/987-1188-ND/2408766> | <https://www.ttelectronics.com/TTElectronics/media/ProductFiles/Datasheet/EN11.pdf> | <https://www.adafruit.com/product/5093> | <https://www.digikey.com/en/products/detail/adafruit-industries-llc/5093/14652773>
