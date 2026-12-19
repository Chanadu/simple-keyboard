# ADR-005: Microcontroller

## Context

which microcontroller to have on both parts of the keyboard

## Alternatives

- ESP32-C3
    - has a higher power consumption
- ESP32-S3
    - higher power consumption
- nRF52832
    - less ram for basically the same price

## Decision

nRF52840

## Rationale

has a nice headroom for firmware and GPIO
native usb support
