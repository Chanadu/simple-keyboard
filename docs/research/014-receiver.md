# 014 - USB Receiver

## Context

how to get both halves to show up as one keyboard

## Alternatives

- make the receiver too
    - another pcb, antenna, usb and something else to flash

## Decision

Nordic NRF52840-DONGLE (PCA10059)

## Rationale

$11.02 and i can get it with the encoders
already has a usb bootloader and zephyr supports it

need a usb A port
use nrf52840dongle/nrf52840 and keep the factory DFU bootloader
the receiver needs 2 BLE connections and one usb HID keyboard
still need to try typing on both halves at once, reconnecting and waking the computer
if a half disconnects while holding a key the receiver has to release it

## Sources

- https://www.digikey.com/en/products/detail/nordic-semiconductor-asa/NRF52840-DONGLE/9491124
- https://docs.zephyrproject.org/latest/boards/nordic/nrf52840dongle/doc/index.html
