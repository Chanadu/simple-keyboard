# ADR-007: Switch Matrix Architecture

## Context

how the microcontroller reads the switches

## Alternatives

- individual GPIO pins
    - no ghosting
    - requires alot of pins per side
    - limits RF module selection
- GPIO expander
    - use an external IC
    - unecessary bc we have enough pins

## Decision

switch matrix

## Rationale

has individual switch diodes
more similar to sofle V2
standard - more resources
