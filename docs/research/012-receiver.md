# 012 - USB Receiver

## Context

how to get both halves to show up as one keyboard

## Alternatives

- make the receiver too
    - another pcb, antenna, usb port and something else to flash

## Decision

Nordic NRF52840-DONGLE (PCA10059), keep the factory DFU

## Rationale

$11.02 and i can get it with the encoders. needs a USB-A port and Zephyr already supports `nrf52840dongle/nrf52840`.

still need to test typing on both halves, reconnecting and waking the computer. the receiver needs 2 BLE connections and one USB HID keyboard. if a half drops while holding a key the receiver has to release it.

<https://www.digikey.com/en/products/detail/nordic-semiconductor-asa/NRF52840-DONGLE/9491124> | <https://docs.zephyrproject.org/latest/boards/nordic/nrf52840dongle/doc/index.html>
