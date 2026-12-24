# 008 - LED Drive

## Context

how to drive the battery and status leds

## Alternatives

- external MOSFETs
    - more parts and pcb space

## Decision

drive the leds directly from GPIO

## Rationale

use standard drive for the three green battery leds and high drive to sink the rgb channels. check brightness at the low battery rail.
