# 006 - Switch Diode

## Context

how much voltage i can lose across the diode and still read a low

## Alternatives

- BAT54WS (C17702994) has a 320 mV max forward drop at 1 mA and 25 deg C. adds an Extended feeder. [Datasheet](https://datasheet.lcsc.com/lcsc/2309271035_MSKSEMI-BAT54WS_C17702994.pdf)
- RB751S-40 gave 40 mV LOW margin. The 1N5819WS lacks a verified low-current forward limit and has higher leakage

## Decision

Basic 1N4148WS (C2128) for the SMT order, still need to check the voltages

## Rationale

About $0.56 for all 58 before placement. JSCJ specifies a maximum forward drop of 715 mV at 1 mA and 25 °C. Check the GPIO LOW margin at the actual scan current, accounting for temperature, switch resistance, leakage and settling.

[JSCJ 1N4148WS datasheet](https://manuals.plus/m/49ad12d49f3f95bd7111b974d3d7109d4e7095d7cef7f352595b38c19b5caadb) | [JLCPCB C2128 listing](https://jlcpcb.com/partdetail/C2128)
