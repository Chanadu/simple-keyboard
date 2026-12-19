# ADR-004: Wireless Protocol

## Context

what protocol to talk from ekyboard to the computer

## Alternatives

- Nordic ESB
    - seems cool 
    - on 2.4G
    - would have to write encryption and pairing from scratch
- ESP-NOW
    - built for uni-cast
- Gazell
    - would need additional work for pairingESP-NOW
        - built for uni-cast
    - is kinda old

## Decision

BLE with a usb reciever

## Rationale

usb reciever can figure out the two sections part
BLE uses very little power
also has a large community that has like encryption and pairing and all that pretty simple
