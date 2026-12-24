# 014 - Battery and Status Lights

## Context

when to show the battery level and status

## Alternatives

- leave the battery leds on
    - uses power even when im not checking the level

## Decision

show battery level briefly on a button press. keep rgb on while its status applies

## Rationale

check that the voltage reading comes from the pack. if usb affects the reading, show charging status or skip the battery percentage
