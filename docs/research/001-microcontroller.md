# 001 - Microcontroller

## Context

which board to use on each half and whether it has enough pins

## Alternatives

- AITRIP SuperMini nRF52840, $13.99 for 2 with loose headers
- custom Raytac carrier
    - would need to add charging and regulation

## Decision

Teyleten Robot Pro Micro nRF52840, $16.99 for 3 with loose headers. One per half and one spare.

## Rationale

The three-pack costs $3 more than the AITRIP pair and gives us a spare for bench tests. The listing photos show the SuperMini-style USB-C layout, the inner three-pin header, and the P0.31 label on a side pin.

Before laying out the PCB, map the pins on a board from the pack. The previous pin budget assumed 18 side GPIOs plus two inner pins, probably P1.01 and P1.02. Measure the header spacing and USB-C overhang for both mounting orientations.

The listing gives no charge current. Check the charger on the bench before plugging in the pack. The Adafruit 258 needs 4.2 V CC/CV at 500 mA or less. Use the connector drawing to check polarity and the USB power tests to check switch behavior.

<https://www.amazon.com/dp/B0CYLNZ6V4> | [Battery](002-battery.md) | [Battery connector](003-battery-connector.md) | [Programming](013-programming.md)
