# 007 - RGB Leds

## Context

how to get 3 battery lights and one rgb light per side with 6 pins

## Alternatives

- use rgb leds for all 4
    - only hook up green on the 3 battery leds

## Decision

3 KENTO KT-0805G (C2297) and one Kingbright AAA3528LSEEZGKQBKS (C5547384) on Face A of each half

## Rationale

- 470 omh on each green led, cathode to ground. only show the level when i press the button
- Connect the RGB common anode to verified regulated 3.3 V. Sink each color with high-drive GPIO, using 470 omh for red and 330 omh for green and blue. Drive outputs high when off. Verify that the LED and GPIO rails track during shutdown
- At 3.3 V and room temperature, estimated RGB currents are 3.0 mA red and 1.7 mA green and blue. Green and blue can dim at low rail voltage or low temperature. Check both handed light paths in the case and adjust color balance in firmware
- Check the REG0 load budget if applicable. It drops from 25 mA at up to +4 dBm to 5 mA above +4 dBm

[Kingbright datasheet](https://www.kingbrightusa.com/images/catalog/SPEC/AAA3528LSEEZGKQBKS.pdf) | [KENTO green](https://jlcpcb.com/partdetail/C2297) | [Nordic GPIO](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/gpio.html)
