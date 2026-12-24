# 010 - LED current resistors

## Context

what resistors to use for the battery lights and rgb

## Alternatives

- one resistor value for every color
    - fewer part numbers, less control over brightness

## Decision

eight C17710 470 omh and four C17630 330 omh between both halves

## Rationale

470 omh for the 3 battery lights and red. 330 omh for green and blue. both are Basic 0805 parts so they go in the same SMT pass.

indicator wiring
