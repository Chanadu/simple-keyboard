# 007 - Hot Swap Sockets

## Context

which sockets to use for the 58 MX switches

## Alternatives

- Kailh
    - can get them with the digikey order if shipping from gateron is too much

## Decision

Gateron Hot-Swap 2.0 (KS-2P02B01-01-a)

## Rationale

70 for $5.60 so i have 12 extra
4 contact points and bigger solder terminals
can solder these on the bottom myself and have JLC do the top

check the pad layout against the drawing before routing

## Sockets

| Criteria | Kailh V1 | HanElectricity CPG151101S11-2 | Gateron 2.0 |
|---|---|---|---|
| Rated Voltage | 2-12V | 2-12V | 2-12V |
| Rated Current | 10uA-10mA | 10uA-10mA | 10uA-10mA |
| Contact Resistance | 100momh max | 100momh max | 100momh max |
| Rated Mechanical Life | 100 cycles | 5000 cycles | 50000 cycles |
| Maximum Insertion Force | 3kgf | 3kgf | 3kgf |
| Mechanical Construction | Standard | Standard | Reinforced |
| Unit Cost | $0.10 | $0.0349 | $0.08 |
| Purchase Cost | $10/100pcs | $3.49/100pcs | $5.60/70pcs |

## Sources

- https://www.gateron.com/products/gateron-hot-swap-pcb-socket
- https://gateron.com/u_file/2311/22/file/GATERONUpgradeHot-swapPCB20Socket-KS-2P02B01-01-a.pdf
- https://www.kailhswitch.com/info/kailh-pcb-socket-for-switch-37972215.html
- https://datasheet.lcsc.com/datasheet/pdf/1ee2260e25d7adfa886a86560701dea9.pdf
