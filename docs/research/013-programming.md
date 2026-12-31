# 013 - Programming

## Context

how to flash both halves and the receiver

## Alternatives

- SWD
    - good for recovery if usb doesnt work
    - needs a probe and translator

## Decision

Use the Teyleten boards' USB bootloader if one is installed. Keep factory USB DFU on the Nordic receiver.

## Rationale

Use the spare Teyleten board to try a USB flash and locate the SWD pads for recovery. On each assembled half, test whether USB powers the controller with the battery switch off. With USB connected, check whether the pack is isolated or still charges in that position.
