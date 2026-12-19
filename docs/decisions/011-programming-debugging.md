# ADR-011: Programming Debugging

## Context

how to interface with the MCUs

## Alternatives

- usb bootloader
    - requires an already existing bootloader
    - cannot reasily recover from error
- SWD
    - requires accessible programming pads

## Decision

USB bootloader & SWD

## Rationale

best of both worlds
requires only minimal circuitry
