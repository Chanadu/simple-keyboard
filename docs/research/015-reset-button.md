# 015 - Reset Button

## Context

how to reset the controller and enter the bootloader

## Alternatives

- short RST and GND manually
- external momentary switch

## Decision

XKB TS-1187A-B-A-B (C318884)

## Rationale

- ~$0.02 each, Basic SMT part
- 5.1 x 5.1 x 1.5 mm, normally open
- existing KiCad symbol and footprint
- connect RST to GND when pressed
- accessible through an opening in the case

<https://jlcpcb.com/partdetail/C318884>
