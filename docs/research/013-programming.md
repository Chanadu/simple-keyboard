# 013 - Programming

## Context

how to flash both halves and the receiver

## Alternatives

- SWD
    - good for recovery if usb doesnt work
    - needs a probe and translator

## Decision

use the SuperMini usb bootloader if it has one. keep factory usb DFU on the receiver.

## Rationale

Use the onboard USB ports for routine updates. Verify that USB powers each SuperMini with the battery switch off and that the switch isolates the pack from the charger in that position.
