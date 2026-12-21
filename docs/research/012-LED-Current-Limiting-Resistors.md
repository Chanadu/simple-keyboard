# 012 - LED Resistors (old design)

## Context

how to keep each color around 5mA max with up to 5.5V on the switched supply

## Alternatives

- 620omh for green and blue
    - would have to pay for another extended part

## Decision

820omh for red, 0603WAF8200T5E (C23253)
680omh for green and blue, 0603WAF6800T5E (C23228)

## Rationale

both are basic 0603 parts, 100mW, 1%
using 680omh makes them a little dimmer but saves the feeder fee

the new circuit runs off 3V and uses 2komh
still need to check the brightness and color balance

## Old values

| Criteria | Red | Green | Blue |
|---|---|---|---|
| Forward voltage at 5mA | 1.6-2.1V | 2.5-3.0V | 2.5-3.0V |
| Calculated resistance at 5.5V | 780omh | 600omh | 600omh |
| Selected resistance | 820omh | 680omh | 680omh |
| Estimated maximum current at 5.5V | 4.76mA | 4.41mA | 4.41mA |
| Quantity | 8 | 8 | 8 |

## Sources

- [current led design](020-simplification.md)
- [820omh resistor](https://jlcpcb.com/partdetail/C23253)
- [680omh resistor](https://jlcpcb.com/partdetail/C23228)
