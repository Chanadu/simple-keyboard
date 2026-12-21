# 017 - Programming

## Context

how to get the bootloader onto the keyboard the first time

## Alternatives

- Raspberry Pi 4B
    - already have one but the GPIO is 3.3V
- Pi debug probe
    - $12, same voltage issue

## Decision

NXP MCU-Link and a Samtec FTSH-105-01-L-DV-K header on each half

## Rationale

the module can start at 1.8V
the MCU-Link follows the target voltage from 1.2-5V so i can skip making a separate jig
$16.65 plus $2.74 for both headers
comes with the SWD cable, still need a micro B data cable

## First flash

power the keyboard separately and measure VDD first
check pin 1 on the probe and both boards, the header doesnt have a shroud
check if pin 7 needs to come out for the cable to fit

use CMSIS-DAP with a tool that supports the nRF52
check the device id, access protection and bootloader settings
verify the flash and try booting from usb on both halves
still need to test this with the actual probe
keep the factory DFU on the dongle

## SWD pins

| Cortex 10 pin | Target |
|---|---|
| 1 | VDD sense |
| 2 / 4 | SWDIO / SWCLK |
| 3 / 5 / 9 | Ground |
| 6 / 7 / 8 | Unused for basic SWD |
| 10 | nRESET if configured |

## Sources

- [NXP manual](https://www.nxp.com/docs/en/user-manual/UM11931.pdf)
- [NXP cable confirmation](https://community.nxp.com/t5/Other-NXP-Products/Does-the-MCU-Link-include-a-connector/td-p/1499230)
- [Probe](https://www.digikey.com/en/products/detail/nxp-usa-inc/MCU-LINK/13536147)
- [Header](https://www.digikey.com/en/products/detail/samtec-inc/FTSH-105-01-L-DV-K/1875039)
