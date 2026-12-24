# 009 - LED State at Startup

## Context

how to keep the leds off while setting up the GPIOs

## Alternatives

- external bias resistors
    - extra parts and placements

## Decision

set the off level before enabling each output

## Rationale

battery leds are active high, so start them low. rgb is active low, so start it high. check for flashes at reset and turn the lights off before sleep.
